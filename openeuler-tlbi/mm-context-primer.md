# arm64 mm/context 基础：读懂 TLBi 补丁的前置知识

> 目的：25.03 TLBi 补丁碰的是 `arch/arm64/mm/context.c`、`include/asm/mmu_context.h`、`kernel/tlbflush.c`——这是 arm64 的"地址空间切换 + TLB 失效"核心。
> 本文从零讲起：**ASID → 上下文切换 → mm_cpumask → TLB 失效**，然后把每个补丁改动对回基础概念。
> 配套：`openeuler-tlbi-2503-patches.md`（补丁清单 + 代码导读 + 流程图）。

---

## 0. 一句话先记住

**进程切换 = 换 TTBR0（换 ASID），不用刷 TLB；只有改页表/回收 ASID 才需要刷；刷的时候可以"广播"或"IPI 到 mm_cpumask"——TLBi 补丁就是把后者做起来。**

---

## 1. 五个基础概念

### 1.1 页表与 TTBR0_EL1

- 每个进程有自己的页表（PGD）；CPU 用 **TTBR0_EL1** 指向当前进程的用户态页表；
- 内核页表（TTBR1_EL1）全系统共享（本文不展开 KPTI 等细节）；
- 上下文切换（调度器换进程）时，内核要更新 TTBR0_EL1 指向新进程的页表——这是 `switch_mm` 干的活。

### 1.2 TLB 与 ASID：为什么切换进程不用刷 TLB

- TLB 缓存"虚拟地址 → 物理地址"；如果切换进程不刷 TLB，新进程可能命中旧进程的翻译 → **错**；
- 两个办法：
  1. **切换时全刷 TLB**（简单但很贵）；
  2. **ASID（Address Space ID）**：给每条 TLB 项打上"地址空间 ID"标签，CPU 只使用 ASID 匹配的项——切换进程只需换 TTBR0 里的 ASID，旧 TLB 项自然不会被命中。
- arm64：TTBR0_EL1 里带 ASID；ASID 位数有限（8 或 16 位，硬件决定）→ 需要**分配器**（`arch/arm64/mm/context.c`）来分配/回收；
- **有 ASID 后：切进程 ≠ 刷 TLB**；只有"改页表（munmap/mprotect）"或"ASID 回绕/换 ASID"时才需要刷。

### 1.3 地址空间切换：`switch_mm → __switch_mm → check_and_switch_context`

```
调度器换进程
  └─ switch_mm(prev, next, tsk)            [arch/arm64/include/asm/mmu_context.h]
       └─ __switch_mm(next)
            └─ check_and_switch_context(next, cpu)   [arch/arm64/mm/context.c]
                 ├─ 快路径：ASID 已就绪 → cpu_switch_mm(mm->pgd, mm) 写 TTBR0
                 └─ 慢路径：asid_gen 不匹配 → new_context() 分配新 ASID → cpu_switch_mm
```

### 1.4 ASID 分配器（context.c 里的几个符号）

| 符号 | 作用 |
|---|---|
| `asid_map` | ASID 占用位图 |
| `asid_generation` | 代数：ASID 回绕时 +1，防止旧 ASID 被误用 |
| `per_cpu(active_asids, cpu)` | 每个 CPU 当前正在用的 ASID |
| `new_context(mm, cpu)` | 分配新 ASID（找空闲位；找不到 → 回绕 → 全局刷新并重置） |
| `check_and_switch_context()` | 切换主路径：判断 ASID 是否有效、必要时换新、写 TTBR0 |

**关键**：`new_context()` 返回新 ASID 后，旧 ASID 对应的 TLB 项作废（被回收/复用）——所以这里要清 `mm_cpumask`（见 1.5）。

### 1.5 `mm_cpumask(mm)`：谁跑过这个地址空间

- 位图：**这个 mm 在哪些 CPU 上出现过**；
- 用途：**定向 TLB 失效的目标集合**（IPI 只发给这些 CPU）；
- 维护点（01/10 恢复的）：
  - 切到该 mm 时 `cpumask_set_cpu(cpu, mm_cpumask(mm))`（`check_and_switch_context` 快路径）；
  - 换新 ASID 时 `cpumask_clear(mm_cpumask(mm))`（`new_context`）；
  - CPU 上线/下线：`secondary_start_kernel` / `__cpu_disable`（smp.c）。
- **历史背景**：上游 commit `38d96287504a` "arm64: mm: kill mm_cpumask usage" 曾经删掉了 arm64 的 mm_cpumask 维护（因为 arm64 当时靠广播 TLBI，不需要知道谁跑过）；**01/10 把它 revert 回来**——IPI 定向必须知道"该通知谁"。

#### 1.5.1 它到底记了什么？（常见误解）

| 问题 | 答案 |
|---|---|
| 记的是"谁"？ | **CPU 编号**（`cpumask_t`，每个 bit = 一个物理 CPU / guest 里的一个 vCPU）。不记任务/PID |
| 记在哪？ | **每个 `mm_struct` 里**（`mm_cpumask(mm)` 宏 → `mm->cpu_vm_mask`）。**不是全局表** |
| 记多久？ | **从上次重置以来**"哪些 CPU 加载过这个 mm 的页表"——是一段**历史**，且是保守超集（可能含已不再跑该 mm 的 CPU） |
| 什么时候 set | CPU 切到该 mm：`check_and_switch_context` 快路径（01/10）；CPU 启动 `secondary_start_kernel` |
| 什么时候 clear | 换新 ASID：`new_context`（01/10）；切走且 `switch` 位打开：`switch_mm`（02/10+04/10）；CPU 下线：`clear_tasks_mm_cpumask` |
| 谁读它 | `flush_tlb_mm/page/range` → `on_each_cpu_mask(mm_cpumask(mm), …)`（IPI 目标集合） |

**为什么是 per-mm 而不是全局**：TLB 失效要回答的是"**这个地址空间的 ASID 在哪些 CPU 上可能还有 TLB 项**"——目标集合随 mm 而变。一张全局表（所有 CPU × 所有 mm）没有意义，也没人维护。

**"历史"到什么程度**：不打开 `switch` 位时，bit 只增不减（除非换 ASID/下线/销毁 mm）——保守但正确（多 IPI 几个 CPU，不会漏）。打开 `switch` 位后，切走就清 bit + 本地 flush，集合更精确（IPI 更少），代价是每次切换多一次本地 flush。

**内核线程也算**：kernel 线程借用 `active_mm`，该 mm 的 bit 也会被 set——同样属于"保守"的一部分。

---

## 2. 三条核心路径

### 2.1 上下文切换（`switch_mm`）

```mermaid
sequenceDiagram
  autonumber
  participant S as 调度器
  participant M as switch_mm (mmu_context.h)
  participant C as check_and_switch_context (context.c)
  participant H as 硬件 (TTBR0_EL1)
  S->>M: switch_mm(prev, next, tsk)
  M->>C: __switch_mm(next)
  C->>C: 快路径：ASID 有效？
  alt 快路径
    C->>C: cpumask_set_cpu(cpu, mm_cpumask(next))  ← 01/10 恢复
    C->>H: cpu_switch_mm(mm->pgd, mm)（写 TTBR0）
  else 慢路径
    C->>C: new_context() 分配新 ASID
    C->>C: cpumask_clear(mm_cpumask(mm))  ← 01/10 恢复
    C->>H: cpu_switch_mm(...)
  end
  M->>M: if test_tlbi_ipi_switch() → 清本 CPU 在 prev 的 mm_cpumask 位 + local_flush_tlb_mm(prev)  ← 02/10 + 04/10
```

### 2.2 TLB 失效（`flush_tlb_*`）

```mermaid
flowchart TB
  A["munmap / mprotect<br/>tlb_finish_mmu → flush_tlb_*"] --> B{"test_tlbi_ipi_<flag>()<br/>（disable_tlbflush_is 的 bit）"}
  B -- "false（默认）" --> C["__flush_tlb_*<br/>__tlbi(aside1is / vale1is / vae1is)<br/>→ IS 域广播"]
  B -- "true" --> D["on_each_cpu_mask(mm_cpumask(mm),<br/>ipi_flush_*, arg, true)"]
  D --> E["目标 CPU：ipi_flush_* → local_flush_*<br/>__tlbi(aside1 / vale1 / vae1) + dsb(nsh)"]
```

### 2.3 三者怎么配合

```
切到 mm  ──► 登记 mm_cpumask（以后 IPI 能找到这个 CPU）
切走 mm  ──►（switch 位打开时）清 mm_cpumask + 本地 flush（让集合精确 + 本 CPU 不再留旧翻译）
改页表   ──► 按 mm_cpumask 发 IPI（或广播）→ 目标 CPU 本地 __tlbi(ASID)
换 ASID  ──► 清 mm_cpumask（旧 ASID 的 TLB 项作废，重新积累）
```

---

## 3. 补丁改动逐条映射到基础概念

| 补丁 | 文件/函数 | 改了什么 | 为什么 |
|---|---|---|---|
| **01/10** | `arch/arm64/kernel/smp.c`：`secondary_start_kernel` / `__cpu_disable` | `cpumask_set_cpu` / `clear_tasks_mm_cpumask` | CPU 上线/下线时维护 mm_cpumask |
| **01/10** | `arch/arm64/mm/context.c`：`new_context` | `cpumask_clear(mm_cpumask(mm))` | 换新 ASID → 旧 TLB 项作废 → 集合清空 |
| **01/10** | `arch/arm64/mm/context.c`：`check_and_switch_context` 快路径 | `cpumask_set_cpu(cpu, mm_cpumask(mm))` | 切到该 mm 时登记 CPU |
| **02/10** | `arch/arm64/include/asm/mmu_context.h`：`switch_mm` | 切走 `prev`：`cpumask_clear_cpu(cpu, mm_cpumask(prev))` + `local_flush_tlb_mm(prev)` | 让 mm_cpumask 精确 + 清本地旧翻译 |
| **03/10** | `arch/arm64/Kconfig` | `CONFIG_ARM64_TLBI_IPI`（default n） | 编译开关：不开则保持广播实现 |
| **04/10** | `tlbflush.c` / `mmu_context.h` / `kernel-parameters.txt` | `disable_tlbflush_is=[page,range,switch,]mm` 四个 bit；`switch` 位门控 02/10 的 switch_mm 行为 | 细粒度选择哪条 flush 路径走 IPI |
| **10/10** | `kvm_emulate.h` / `virt/kvm/arm/arm.c` | `kvm-arm.hcr_nofb` → `vcpu_reset_hcr` 清 `HCR_FB`；`kvm_arch_vcpu_load` 迁移时 `__kvm_flush_cpu_context` | guest 的广播型 TLBI 不再强制广播（只对 guest） |

---

## 4. 读代码时的 4 个关键问题

1. **为什么切进程不用刷 TLB？** → ASID：每条 TLB 项带地址空间标签，切进程只换 TTBR0 里的 ASID。
2. **什么时候必须刷？** → 改页表（munmap/mprotect）、ASID 回绕/换 ASID。
3. **刷谁？** → 广播（整个 IS 域）或 IPI 到 `mm_cpumask`（跑过该 mm 的 CPU）。
4. **漏刷/多刷的后果？** → 漏刷：旧翻译命中 → 数据损坏；多刷：性能噪声（128 核广播）。

---

## 5. 常见误区

| 误区 | 正解 |
|---|---|
| "switch_mm 每次都要 flush TLB" | 有 ASID 后不需要；只有 `switch` 位打开时才 `local_flush_tlb_mm(prev)`（为了让 mm_cpumask 精确） |
| "mm_cpumask 是 vCPU 集合" | 在 host 是**物理 CPU** 集合；在 guest 是 **vCPU** 集合 |
| "HCR_EL2.FB 影响 host" | 只影响 **guest EL1** 的 TLBI/IC（host 的 EL1 不受 HCR_EL2 管） |
| "ASID 每个 CPU 独立分配" | ASID 是全局分配的；每个 CPU 的 `active_asids` 不同；`generation` 防回绕冲突 |
| "TLBI 广播只影响自己进程" | 广播打到整个 Inner Shareable 域（全机 CPU 都要处理）——这就是优化要解决的噪声 |

---

## 6. 场景驱动：主要代码路径（不逐行）

> 每个场景只给**主路径**（函数链）和**关键点**，不贴源码。

### 场景 1：进程 A 切到进程 B（上下文切换）

```
调度器 → context_switch() → switch_mm(A, B, tsk)
  → __switch_mm(B) → check_and_switch_context(B, cpu)
       ├─ 快路径（ASID 有效）→ cpu_switch_mm(B->pgd, B) 写 TTBR0
       │      └─ [01/10] cpumask_set_cpu(cpu, mm_cpumask(B))   ← 登记"本 CPU 跑过 B"
       └─ 慢路径（需新 ASID）→ new_context(B, cpu) 分配 ASID
              └─ [01/10] cpumask_clear(mm_cpumask(B))          ← 旧 ASID 作废，集合清空
  → [02/10 + 04/10，switch 位打开时] 切走 A：
         cpumask_clear_cpu(cpu, mm_cpumask(A))
         local_flush_tlb_mm(A)    ← 本 CPU 不再留 A 的 TLB 项（本地 non-IS 失效）
```

**关键点**：
- 有 ASID → 切到 B **不需要刷 B 的 TLB**（换 TTBR0 即可）；
- `switch` 位打开才做"切走 A 的清理 + 本地 flush"——让 `mm_cpumask(A)` 精确（以后刷 A 不再 IPI 这个 CPU）；不开则保守保留（以后刷 A 仍会 IPI 它，但结果正确）。

### 场景 2：host 进程 munmap 释放一段内存

```
munmap() → ... → tlb_finish_mmu() → flush_tlb_mm_range() → flush_tlb_mm() / __flush_tlb_range()
  → test_tlbi_ipi_mm()/range()
      ├─ false（默认）→ __flush_tlb_mm → __tlbi(aside1is)         ← 广播整个 IS 域
      └─ true → on_each_cpu_mask(mm_cpumask(mm), ipi_flush_tlb_mm, mm, true)
                  → 目标 CPU：local_flush_tlb_mm → __tlbi(aside1, ASID(mm)) + dsb
```

**关键点**：
- 目标集合 = `mm_cpumask(mm)`（跑过这个 host mm 的物理 CPU）；
- `true` = 等所有 IPI 完成再返回（页表释放前必须完成）；
- `flush_tlb_mm` 的 `aside1/aside1is` 按 **ASID** 失效——所以只会失效这个地址空间的项。

### 场景 3：ASID 回绕 / 换新 ASID

```
check_and_switch_context → asid_gen 不匹配 → new_context(mm, cpu)
  → 找空闲 ASID；找不到 → generation++ → 全局刷新 + 重置 asid_map
  → [01/10] cpumask_clear(mm_cpumask(mm))
```

**关键点**：换新 ASID 后旧 ASID 的 TLB 项作废 → `mm_cpumask` 清空、重新积累。

### 场景 4：guest 内进程 munmap（VM 内）

```
guest 内核 flush_tlb_*（与 host 同一份代码，但 guest 的 mm_cpumask = vCPU 集合）
  ├─ guest 开了 TLBI_IPI → guest IPI（SGI）到其他 vCPU → 每个 vCPU 本地 __tlbi(aside1)
  └─ guest 没开 → 广播型 TLBI（aside1is 等）：
         FB=1（默认）→ 硬件在 IS 域广播 → 打搅全 host CPU
         FB=0（kvm-arm.hcr_nofb=1）→ 只本地失效 → 其他 vCPU 漏刷（必须配 TLBI_IPI）
```

**关键点**：HCR_EL2.FB 只影响 guest EL1；guest 的"定向"靠 guest 自己的 TLBI_IPI（SGI 到 vCPU）。

### 场景 5：vCPU 迁到另一个物理 CPU

```
kvm_arch_vcpu_load(vcpu, cpu)
  ├─ *last_ran != vcpu->vcpu_id → __kvm_flush_cpu_context（原有路径：同 pCPU 换 vCPU）
  └─ [10/10] kvm_hcr_nofb && vcpu->pre_pcpu != cpu && !flushed → __kvm_flush_cpu_context
```

**关键点**：FB 关了后 guest TLBI 不广播；vCPU 换 pCPU 若不清上下文，新 pCPU 可能留旧翻译 → 兜底 nuke。

### 场景 6：CPU 热插拔

```
secondary_start_kernel() → cpumask_set_cpu(cpu, mm_cpumask(mm))
__cpu_disable()          → clear_tasks_mm_cpumask(cpu)
```

**关键点**：新上线的 CPU 要登记进 mm_cpumask（否则以后 IPI 漏它）；下线 CPU 要从所有 mm 的 mask 里清掉。

### 一张表：场景 → 主要路径 → 关键函数

| 场景 | 主路径 | 关键函数/文件 |
|---|---|---|
| 进程切换 | switch_mm → __switch_mm → check_and_switch_context → cpu_switch_mm | `mmu_context.h`、`context.c` |
| 改页表 TLB 失效 | flush_tlb_* → test_tlbi_ipi_* → on_each_cpu_mask → ipi_flush_* → local_flush_* | `tlbflush.c`、`tlbflush.h` |
| ASID 回绕 | new_context → cpumask_clear | `context.c` |
| guest 内失效 | guest flush_tlb_* → guest IPI(SGI) / FB 控制 | guest 内核 + `kvm_emulate.h` |
| vCPU 迁移 | kvm_arch_vcpu_load → __kvm_flush_cpu_context | `virt/kvm/arm/arm.c` |
| CPU 热插拔 | secondary_start_kernel / __cpu_disable | `kernel/smp.c` |

---

## 7. 补充问答：`mm_cpumask` 清理时机 & IPI 中断路径

### 7.1 `mm_cpumask` 什么时候清？

| 时机 | 代码 | 清什么 |
|---|---|---|
| **换新 ASID** | `context.c: new_context()` → `cpumask_clear(mm_cpumask(mm))`（01/10） | 整个位图清零（旧 ASID 的 TLB 项作废，重新积累） |
| **切走 + switch 位打开** | `mmu_context.h: switch_mm()` → `cpumask_clear_cpu(cpu, mm_cpumask(prev))` + `local_flush_tlb_mm(prev)`（02/10+04/10） | 只清"本 CPU"这一位 |
| **CPU 下线（热插拔）** | `kernel/smp.c: __cpu_disable()` → `clear_tasks_mm_cpumask(cpu)` | 把所有任务 mm 里该 CPU 的位清掉 |
| **mm 销毁** | `mm_struct` 释放（`mmput`/`mmdrop` 路径） | 整个位图随 mm 一起没了 |

**注意**：不打开 `switch` 位时，切走**不清**——bit 只增不减（保守超集，多 IPI 几个 CPU，不会漏）。

### 7.2 IPI 是什么中断？要改中断处理吗？

**不是 LPI**。arm64 Linux 的 IPI 走 **GIC SGI（Software Generated Interrupt，0–15）**，不是 LPI（LPI 是给 MSI/PCIe ITS 用的）。调用链（Linux 5.10 / arm64）：

```
on_each_cpu_mask(mm_cpumask(mm), ipi_flush_tlb_mm, arg, true)
  → smp_call_function_many(...)            [kernel/smp.c]
      → arch_send_call_function_ipi_mask() [arch/arm64/kernel/smp.c]
          → smp_cross_call(mask, IPI_CALL_FUNC)
              → irq_desc->irq_data.chip->ipi_send_mask = gic_ipi_send_mask()  [drivers/irqchip/irq-gic-v3.c]
                  → gic_send_sgi() 写 ICC_SGI1R_EL1（GICv3 发 SGI）
  → 目标 CPU：ipi_handler() → do_handle_IPI(IPI_CALL_FUNC)   [arch/arm64/kernel/smp.c]
      → generic_smp_call_function_interrupt()
          → flush_smp_call_function_queue(): llist_del_all(&per_cpu(call_single_queue, cpu))
              → csd->func(csd->info) = ipi_flush_tlb_mm(arg)
                  → local_flush_tlb_mm(mm) → __tlbi(aside1) + dsb
              → csd_unlock(csd)  ← 通知发送方完成
```

**要不要改中断处理？不需要——只挂回调，不改调用链本身**：
- 复用现有 `smp_call_function_many` / `IPI_CALL_FUNC` 通用机制（`on_each_cpu_mask` 就是它的封装）；
- 新代码只是"回调函数"（`ipi_flush_tlb_mm/page_nosync/range`），在目标 CPU 的硬中断上下文里执行（关中断）；
- 不新增中断号、不动 GIC、不改 `handle_IPI` / `arch_send_call_function_ipi_mask` / `smp_cross_call`（核对整组补丁的 `diff --git`：`smp.c` 只改了 `mm_cpumask` 维护，没碰 `handle_IPI`）；
- guest 侧同理：guest 的 IPI 是虚拟 SGI（KVM VGIC 注入），guest 的 `handle_IPI` 走的还是同一套代码。

**`true` 的含义**：`on_each_cpu_mask(..., true)` 会等所有目标 CPU 执行完回调才返回（completion）——保证页表释放前 shootdown 已完成。

### 7.3 这个系列同时优化了 Host 进程和 Guest vCPU 两侧

| 半边 | 补丁 | 代码层 | 控制开关 |
|---|---|---|---|
| Host 进程 TLB（含 QEMU host mm）定向 shootdown | 01–06/10 | 通用内核 `arch/arm64/{kernel/tlbflush.c,mm/context.c,include/asm/tlbflush.h,mmu_context.h}` | host `CONFIG_ARM64_TLBI_IPI` + host cmdline `disable_tlbflush_is` |
| Guest vCPU 禁广播（不再打搅全 host CPU） | 10/10 | KVM 专属 `kvm_emulate.h` + `virt/kvm/arm/arm.c` | host `CONFIG_ARM64_KVM_HCR_NOFB` + `kvm-arm.hcr_nofb=1` |
| Guest 内定向（vCPU 间） | 复用 TLBI_IPI 代码 | guest 内核自己的 `tlbflush.c`（`mm_cpumask` = vCPU 集合） | guest `CONFIG_ARM64_TLBI_IPI` + guest cmdline |
| KVM stage-2（VMID） | ❌ 不在本系列 | 仍广播 | Directed Stage-2（v4 未合并） |

详见 `openeuler-tlbi-2503-patches.md` §12。

### 7.4 源码级：`on_each_cpu_mask` 怎样真正在目标 CPU 上执行（5.10 / arm64）

**先回答三个疑问**：

1. **不是没发 IPI**：发送方只对本机执行 `func(info)`；**远端 CPU 确实收到 GIC SGI**，在各自硬中断上下文里跑到回调。
2. **也不是"直接遍历所有 CPU 调用 `ipi_flush`"**：发送方的 `for_each_cpu` 循环只是**往每个目标 CPU 的 `call_single_queue` 链表里放 csd**，然后一次 `gic_ipi_send_mask()` 发 SGI。`func` 本体由目标 CPU 自己执行。
3. **"马上执行"不保证瞬时**：SGI 是异步中断——目标 CPU 若在关中断/高优先级中断里，会晚一点响应；但 `wait=true` 时发送方会在 `csd_lock_wait()` 自旋**等到目标 CPU 执行完并 `csd_unlock` 后才返回**（完成语义，不是"立刻执行"语义）。

#### 发送侧（调用 `on_each_cpu_mask` 的 CPU）

`kernel/smp.c`：

```c
void on_each_cpu_mask(const struct cpumask *mask, smp_call_func_t func,
			void *info, bool wait)
{
	int cpu = get_cpu();

	smp_call_function_many(mask, func, info, wait);   // ① 远端 CPU：填 csd + 发 IPI
	if (cpumask_test_cpu(cpu, mask)) {                // ② 本机在 mask 里？直接本地跑
		unsigned long flags;
		local_irq_save(flags);
		func(info);                               //    直接调，不走 IPI
		local_irq_restore(flags);
	}
	put_cpu();
}
```

`smp_call_function_many_cond()`（核心）：

```c
for_each_cpu(cpu, cfd->cpumask) {                     // 循环目标 CPU（不含本机）
	call_single_data_t *csd = per_cpu_ptr(cfd->csd, cpu);
	...
	csd_lock(csd);
	if (wait)
		csd->flags |= CSD_TYPE_SYNC;              // wait → SYNC 类型
	csd->func = func;                             // 回调 = ipi_flush_tlb_mm
	csd->info = info;                             // 参数 = mm
	if (llist_add(&csd->llist, &per_cpu(call_single_queue, cpu)))
		__cpumask_set_cpu(cpu, cfd->cpumask_ipi); // 队列从空→非空才需要发 IPI
}
arch_send_call_function_ipi_mask(cfd->cpumask_ipi);   // ③ 发 SGI（所有需要敲的 CPU 一次发）

if (wait) {                                           // ④ 自旋等每个目标 CPU 完成
	for_each_cpu(cpu, cfd->cpumask)
		csd_lock_wait(per_cpu_ptr(cfd->csd, cpu));    // 等 csd->flags 的 LOCK 被清
}
```

**要点**：
- `csd->func` / `csd->info` 是**写在内存里的**，目标 CPU 收到 IPI 后去 `per_cpu(call_single_queue, cpu)` 链表里取；
- `llist_add` 返回 true = 之前队列为空 → 才把该 CPU 加进 `cpumask_ipi` 发 IPI；已有排队说明 CPU 迟早会处理，不重复敲；
- `wait=true` 时 `csd_lock_wait()` 是 `smp_cond_load_acquire(&csd->flags, !(VAL & CSD_FLAG_LOCK))` + `cpu_relax()` 自旋。

**发 SGI 的硬件层**：

```c
// arch/arm64/kernel/smp.c
void arch_send_call_function_ipi_mask(const struct cpumask *mask)
{
	smp_cross_call(mask, IPI_CALL_FUNC);
}
static void smp_cross_call(const struct cpumask *target, unsigned int ipinr)
{
	trace_ipi_raise(target, ipi_types[ipinr]);
	__ipi_send_mask(ipi_desc[ipinr], target);   // → irq_chip->ipi_send_mask
}

// drivers/irqchip/irq-gic-v3.c
static void gic_ipi_send_mask(struct irq_data *d, const struct cpumask *mask)
{
	wmb();                                       // 先让内存写入对其他 CPU 可见
	for_each_cpu(cpu, mask) {
		u64 cluster_id = MPIDR_TO_SGI_CLUSTER_ID(cpu_logical_map(cpu));
		tlist = gic_compute_target_list(&cpu, mask, cluster_id);
		gic_send_sgi(cluster_id, tlist, d->hwirq);   // 写 ICC_SGI1R_EL1
	}
	isb();                                       // 确保 SGI 写完才继续
}
```

#### 接收侧（目标 CPU）——IPI 中断处理函数在哪

`arch/arm64/kernel/smp.c`：

```c
// GIC 驱动初始化时：set_smp_ipi_range(base_sgi, 8)      [irq-gic-v3.c: gic_smp_init]
// 为每个 SGI 注册 percpu 中断：
request_percpu_irq(ipi_base + i, ipi_handler, "IPI", &cpu_number);

static irqreturn_t ipi_handler(int irq, void *data)   // ← 硬件 IPI 中断入口
{
	do_handle_IPI(irq - ipi_irq_base);
	return IRQ_HANDLED;
}

static void do_handle_IPI(int ipinr)                  // ← switch 分发
{
	switch (ipinr) {
	case IPI_CALL_FUNC:
		generic_smp_call_function_interrupt();    // = generic_smp_call_function_single_interrupt()
		break;
	...
	}
}
```

`kernel/smp.c`：

```c
void generic_smp_call_function_single_interrupt(void)
{
	flush_smp_call_function_queue(true);
}

static void flush_smp_call_function_queue(bool warn_cpu_offline)
{
	head = this_cpu_ptr(&call_single_queue);
	entry = llist_del_all(head);                     // 把本 CPU 的队列全取走
	...
	llist_for_each_entry_safe(csd, csd_next, entry, llist) {
		if (CSD_TYPE(csd) == CSD_TYPE_SYNC) {
			smp_call_func_t func = csd->func;
			void *info = csd->info;
			csd_lock_record(csd);
			func(info);                              // ★ 真正执行：ipi_flush_tlb_mm(mm)
			csd_unlock(csd);                         // ★ 放行发送方的 csd_lock_wait
			csd_lock_record(NULL);
		}
		...
	}
}
```

**结论**：中断处理函数本体就在 `arch/arm64/kernel/smp.c` 的 `ipi_handler() → do_handle_IPI()`；`generic_smp_call_function_single_interrupt()`（`flush_smp_call_function_queue()`）负责从 per-cpu 队列取 `csd` 并调 `csd->func`。25.03 补丁**不改这些函数**，只是把自己的 `ipi_flush_tlb_*` 塞进 `csd->func` 里。

#### 时序图

```mermaid
sequenceDiagram
  autonumber
  participant A as 发送 CPU（跑 flush_tlb_mm 的 CPU）
  participant Q as per-cpu call_single_queue（每个目标 CPU 一份）
  participant G as GICv3（SGI 分发）
  participant B as 目标 CPU B（中断上下文）
  A->>A: on_each_cpu_mask(mask, ipi_flush_tlb_mm, mm, true)
  alt 本机 A 在 mask 中
    A->>A: local_irq_save + 直接调 ipi_flush_tlb_mm(mm)
  end
  A->>Q: 对每个目标 CPU：填 csd(func/info, CSD_TYPE_SYNC)，llist_add 入队
  A->>G: arch_send_call_function_ipi_mask → smp_cross_call → gic_ipi_send_mask
  G->>B: 写 ICC_SGI1R_EL1 → SGI 投递到目标 CPU
  Note over B: 目标 CPU 开中断时进入 ipi_handler() → do_handle_IPI(IPI_CALL_FUNC)
  B->>B: flush_smp_call_function_queue：llist_del_all + 调 csd->func → local_flush_tlb_mm → __tlbi(aside1)
  B->>A: csd_unlock（smp_store_release 清 LOCK）
  A->>A: csd_lock_wait 自旋观察到 LOCK 清零 → 返回
```

### 7.5 粒度保持：page / range / mm 各自独立，不放大到 all

**是的，三种粒度各自一条 IPI 路径，目标 CPU 上重放的是同粒度的本地失效指令，不会放大到 all。** 目标集合也始终是 `mm_cpumask(mm) ∩ cpu_online_mask`（跑过该 mm 的 CPU），不是所有 CPU。

| 入口 | 判断位 | IPI 回调 | 目标 CPU 本地指令 | 失效范围 |
|---|---|---|---|---|
| `flush_tlb_page_nosync(vma, uaddr)` | `test_tlbi_ipi_page()`（`page`） | `ipi_flush_tlb_page_nosync` → `__local_flush_tlb_page_nosync(addr)` | `dsb(nshst); __tlbi(vale1, addr); __tlbi_user(vale1, addr); dsb(nsh)` | **单个地址** |
| `__flush_tlb_range(vma, start, end, stride, last_level)` | `test_tlbi_ipi_range()`（`range`） | `ipi_flush_tlb_range` → 循环 `__local_flush_tlb_range(addr, last_level)` | `dsb(nshst); __tlbi(vale1/vae1, addr); ...; dsb(nsh)` 每条 stride 一次 | **原 range 内每条 stride**（与广播版 `___flush_tlb_range` 循环次数相同） |
| `flush_tlb_mm(mm)` | `test_tlbi_ipi_mm()`（`mm`） | `ipi_flush_tlb_mm` → `local_flush_tlb_mm(mm)` | `dsb(nshst); __tlbi(aside1, asid); __tlbi_user(aside1, asid); dsb(nsh)` | **整个地址空间**（按 ASID，只有调用方本来就要 flush 整个 mm 时才会走） |

range 回调的实际代码（02/10）：

```c
static inline void ipi_flush_tlb_range(void *arg)
{
	struct tlb_args *ta = (struct tlb_args *)arg;
	unsigned long addr;

	for (addr = ta->ta_start; addr < ta->ta_end; addr += ta->ta_stride)
		__local_flush_tlb_range(addr, ta->ta_last_level);
}
```

**需要注意的两个既有回退/例外（都不是本优化引入的放大）**：

1. **range 超长回退到 `flush_tlb_mm`（上游原有逻辑）**：
   ```c
   if ((end - start) >= (MAX_TLBI_OPS * stride)) {   // MAX_TLBI_OPS = PTRS_PER_PTE = 512
   	flush_tlb_mm(vma->vm_mm);
   	return;
   }
   ```
   范围超过 512 条 stride 时退化为整 mm 失效（为避免软锁死）。回退后走 `flush_tlb_mm()`，**看的是 `mm` 位**：`disable_tlbflush_is=range` 单独打开时，回退的 `flush_tlb_mm` 仍走广播；`range,mm` 都开时，这次整 mm 失效也只 IPI `mm_cpumask`。无论哪种，都不会变成全机 all-cpu 广播（除非 `mm` 位没开时的原有广播行为）。
2. **`flush_tlb_all()`（全局内核映射失效，`vmalle1is`）不在本系列范围内**：它没有 per-mm 目标集合，仍保持广播。四个参数位里的 **`mm` ≠ `all`**——`mm` 是按 ASID 失效该进程地址空间（`aside1`），不是 `flush_tlb_all()`。

另外，`flush_tlb_page()`（非 nosync 版本）仍是 `flush_tlb_page_nosync()` + 调用方 `dsb(ish)`；`flush_tlb_range()` 对 vma 的薄封装最终都落到 `__flush_tlb_range()` 或 `flush_tlb_mm()`，所以没有第三条"变成 all"的路径。

**实现细节**：IPI 版 range 在目标 CPU 上每个地址都各带一对 `dsb(nshst)/dsb(nsh)`（`__local_flush_tlb_range` 内部），而广播版是整个循环只有一个 `dsb(ishst)` + 结尾一个 `dsb(ish)`——粒度没变，但目标 CPU 上屏障次数更多，这是代码实现层面的差异。

### 7.6 `switch_mm` 清的是"本 CPU 在 prev 的位"，不是给"之前的 CPU"发 flush

**先纠正两个容易混淆的点**：

1. `switch_mm(prev, next, tsk)` 里 **没有比较 CPU**：`prev`/`next` 是两个 `mm_struct *`（地址空间），条件 `prev != next` 表示"要换地址空间"；`cpu = smp_processor_id()` 是**当前正在执行这次 switch 的 CPU**（即将运行 `next` 的那个 CPU）。
2. **不给"之前的 CPU"发 IPI**，也不做整机 TLB 全清。`switch` 位打开时只做两件事，且**只作用于本 CPU**：

```c
// arch/arm64/include/asm/mmu_context.h（04/10 版本）
if (prev != next) {
	__switch_mm(next);          // → check_and_switch_context(next, cpu)：快路径 cpumask_set_cpu(cpu, mm_cpumask(next))（01/10）
				    //   慢路径 new_context() 先 cpumask_clear(mm_cpumask(next)) 再回到快路径 set 本 CPU
#ifdef CONFIG_ARM64_TLBI_IPI
	if (unlikely(test_tlbi_ipi_switch())) {          // 只有 cmdline 带 switch 位才做
		cpumask_clear_cpu(cpu, mm_cpumask(prev)); // ① 摘掉"本 CPU"在 prev 的位
		local_flush_tlb_mm(prev);                 // ② 本 CPU 上按 ASID(prev) 失效（aside1 / dsb nsh，非 IS、不广播）
	}
#endif
}
```

- `local_flush_tlb_mm(prev)` 清的是 **prev 这个地址空间在本 CPU 上的全部 TLB 项**（`__tlbi(aside1, ASID(prev))`），不是整个 CPU 的 TLB 全清（不是 `vmalle1` / `flush_tlb_all`），也不影响其他 CPU。

**任务迁移（CPU A → CPU B）的时间线**：

| 步骤 | 动作 | 结果 |
|---|---|---|
| 1. CPU B 上 `switch_mm(prev=旧mm, next=M)` | `__switch_mm(M)` 把 B 登记进 `mm_cpumask(M)`；清 B 在旧 mm 的位 + 本地 flush 旧 mm | **不碰 A**；`mm_cpumask(M)` 此时含 A、B |
| 2. 期间若有人 `flush_tlb_mm(M)` | IPI 目标 = `mm_cpumask(M)` = {A, B} | A 的旧项也会被 flush → 不漏刷 |
| 3. CPU A 下次 `switch_mm(prev=M, next=其他)` | 清 A 在 `mm_cpumask(M)` 的位 + 本 CPU `local_flush_tlb_mm(M)` | A 的旧项在切走时被本地清掉 |
| 4. 之后 | `mm_cpumask(M)` 只剩 B | 再 flush M 只 IPI B |

若切到 kernel 线程 / `prev == next`（lazy TLB、借用 `active_mm`），则**不清**——保守保留该位。

**所以"只有这样才能维护 `mm_cpumask` 范围可控"是对的**：

- **不开 `switch` 位**：bit 只增不减（只有 `new_context()` 换 ASID、CPU 下线 `clear_tasks_mm_cpumask`、mm 销毁时清）→ 保守超集：一个长期存在的进程被调度到过的 CPU 都留在 mask 里，IPI 扇出随时间变大；
- **开 `switch` 位**：切走即"摘掉自己 + 本地 flush"→ `mm_cpumask` ≈ **当前正在运行该 mm 的 CPU 集合**（加上 lazy borrow 的保守残留），范围小且精确；
- **正确性前提**：摘 bit 必须与清本 CPU 上 prev 的 TLB 项绑在一起——先 `cpumask_clear_cpu` 再 `local_flush_tlb_mm(prev)`；否则清位后未来 flush prev 不再 IPI 本 CPU，而本 CPU 还留着旧翻译 → 漏刷；
- **代价**：每次上下文切换多一次本地 `aside1 + dsb(nsh)`，所以单独给一个 `switch` 位按需开启；
- **另一处收缩**：`new_context()` 换新 ASID 时 `cpumask_clear(mm_cpumask(mm))`（01/10）——旧 ASID 的 TLB 项作废，mask 清零后当前 CPU 再由快路径 set 自己。

> ⚠️ **25.03 实际代码没有 switch 位**：openEuler-25.03（6.6 基线）最终由提交 `056f91a0c5` 重写了实现——删除 `disable_tlbflush_is` 参数及 `switch` 位，`switch_mm` 只 `cpumask_set_cpu(cpu, mm_cpumask(next))`，不清 prev、不 local flush；`mm_cpumask` 运行时只增不减，满员由 `cpumask_full()` 自动回退广播（`flush_tlb_mm`/`flush_tlb_page` 走 IPI，range 仍广播）。上面 §7.6 的 switch 位机制属于 1.0-LTS 10 补丁系列（及 6.6 上最初移植 `ebfca9b4d3`），已被 25.03 删除。详见 `openeuler-tlbi-2503-patches.md` §13。

---

## 8. 参考

- 补丁 01/10（mm_cpumask 恢复）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/
- 补丁 02/10（boot param + 实现）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/XUBD3BU4G4PNWV3JPQ7NUZM254VZ5C2T/
- 补丁 04/10（disable_tlbflush_is 分位控制）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/SY3EQKFQTRMCHLQ2O5H3H2TZRLNHHAIB/
- 补丁 10/10（HCR_EL2.FB）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BR64KVMNXCCU232FQJUZW7GTUNM6BJ76/
- Linux 文档：core-api/cachetlb（TLB 刷新与 mm_cpumask 优化）
