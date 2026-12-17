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

## 6. 参考

- 补丁 01/10（mm_cpumask 恢复）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/
- 补丁 02/10（boot param + 实现）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/XUBD3BU4G4PNWV3JPQ7NUZM254VZ5C2T/
- 补丁 04/10（disable_tlbflush_is 分位控制）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/SY3EQKFQTRMCHLQ2O5H3H2TZRLNHHAIB/
- 补丁 10/10（HCR_EL2.FB）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BR64KVMNXCCU232FQJUZW7GTUNM6BJ76/
- Linux 文档：core-api/cachetlb（TLB 刷新与 mm_cpumask 优化）
