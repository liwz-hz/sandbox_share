# Host（EL1 stage-1）TLBI 主流触发场景与代码核心路径

> 范围：**host 内核、arm64、EL1 stage-1**——即进程用户地址空间（`mm_struct`）的 TLB 失效。KVM stage-2 与 guest 内的 TLBI 不在本文；内核全局映射（vmalloc/module/rodata 等）单独在 §2.6 作对照。
> 源码基线：openEuler-25.03 分支（6.6，`openEuler-25.03`）与主线 6.6 基本一致。
> 配套：`mm-context-primer.md`（mm/context 基础）、`openeuler-tlbi-2503-patches.md` §13（25.03 实际代码形态）。

---

## 0. 入口总览：所有 host stage-1 TLBI 最后落到哪几个函数

| arm64 入口 | 语义 | 25.03 `CONFIG_ARM64_TLBI_IPI=y` 下行为 |
|---|---|---|
| `flush_tlb_mm(mm)` | 整个地址空间（按 `ASID(mm)`） | `mm_cpumask(mm)` 未满 → **IPI**（`on_each_cpu_mask` → `local_flush_tlb_mm` → `aside1`）；满 → 广播 `aside1is` |
| `__flush_tlb_range(vma, start, end, stride, last_level, tlb_level)` | 一个范围 | **始终广播**（`vale1is/vae1is` 循环或 ARMv8.4 TLBI RANGE），**不是 IPI** |
| `flush_tlb_range(vma, start, end)` | 范围薄封装 | 直接调 `__flush_tlb_range(..., PAGE_SIZE, false, 0)` → 广播 |
| `flush_tlb_page(vma, uaddr)` | 单页 | 未满 → **IPI**（`ipi_flush_tlb_page` → `local_flush_tlb_page` → `vale1`）；满 → 广播 `vale1is` |
| `flush_tlb_page_nosync(vma, uaddr)` | 单页、无末尾 DSB | 内联广播 `vale1is`（**不走 IPI**） |
| `flush_tlb_all()` / `flush_tlb_kernel_range()` / `local_flush_tlb_all()` | 全局内核映射 / ASID 回绕全刷 | 广播 `vmalle1is` / `vaale1is` / 本 CPU `vmalle1`，**不走 `mm_cpumask`** |

> 关键事实：25.03 的 IPI 优化只覆盖 **`flush_tlb_mm` 和 `flush_tlb_page`**；`range` 路径仍是广播（见 §3）。

---

## 1. 公共骨架：绝大多数场景都经过 `mmu_gather` → `tlb_finish_mmu()`

大多数"解除映射 / 改 PTE"的路径共享同一骨架：**先改页表并累积标记，最后统一 flush**。

```
改页表（清 PTE / 改 PTE 属性）
  └─ tlb_gather_mmu(&tlb, mm)          [mm/mmu_gather.c]
       ├─ unmap_vmas() / zap_page_range_single() / change_protection() / ...
       │     （清 PTE、释放页，记录 tlb->start/end/freed_tables/cleared_*）
       └─ tlb_finish_mmu(&tlb)
            ├─ tlb_flush_mmu() → tlb_flush_mmu_tlbonly() → tlb_flush(tlb)
            │     [arch/arm64/include/asm/tlb.h]
            │     ├─ tlb->fullmm && !last_level  → flush_tlb_mm(mm)
            │     └─ 否则 → __flush_tlb_range(&vma, tlb->start, tlb->end,
            │                                 tlb_get_unmap_size(tlb),
            │                                 last_level = !tlb->freed_tables,
            │                                 tlb_get_level(tlb))
            └─ tlb_flush_mmu_free()（真正释放页/页表页）
```

- `tlb_gather_mmu_fullmm()`（仅 `exit_mmap()` 等拆整个地址空间时）把 `tlb->fullmm = 1`，于是 arm64 `tlb_flush()` 走 `flush_tlb_mm()` 分支；
- `tlb_get_unmap_size()` 给出 stride（`PAGE_SIZE` / `PMD_SIZE` / `PUD_SIZE` 等），`tlb_get_level()` 给出 TTL hint（leaf-only 时 3/2/1）。

---

## 2. 主流场景（按动作分成 5 类）

### 2.1 解除映射 / 释放内存

| 场景 | 入口 | mm 核心路径 | arm64 最终入口 |
|---|---|---|---|
| `munmap()` | `__do_sys_munmap` → `do_vmi_munmap` → `unmap_region`（mm/mmap.c L2403） | `tlb_gather_mmu` → `unmap_vmas` + `free_pgtables` → `tlb_finish_mmu` | **`__flush_tlb_range`**（广播） |
| 进程退出 / exec 换掉旧 mm | `exit_mmap`（mm/mmap.c L3325） | `tlb_gather_mmu_fullmm` → `unmap_vmas` + `free_pgtables` → `tlb_finish_mmu`（fullmm） | **`flush_tlb_mm`**（IPI 或满回退广播） |
| `MADV_DONTNEED` / `MADV_FREE` / `MADV_REMOVE` | `madvise_dontneed_single_vma` → `zap_page_range_single`（mm/madvise.c L885） | `zap_page_range_single`：`tlb_gather_mmu` → `unmap_single_vma` → `tlb_finish_mmu`（mm/memory.c L2054-2063） | **`__flush_tlb_range`**（广播） |
| `MADV_COLD` / `MADV_PAGEOUT` | `madvise_cold_page_range` / `madvise_pageout_page_range`（mm/madvise.c L632/L675） | 清 PTE（换出/冷页处理）→ `tlb_finish_mmu` | **`__flush_tlb_range`**（广播） |
| truncate / hole punch / tmpfs 回收 | `unmap_mapping_range` / `unmap_mapping_pages`（mm/memory.c L3847+） | 对 mapping 内每个 VMA → `zap_page_range_single` → `tlb_finish_mmu` | **`__flush_tlb_range`**（广播） |
| memory-failure / hwpoison | `unmap_mapping_range`（mm/memory-failure.c L1725） | 同上 | **`__flush_tlb_range`**（广播） |

### 2.2 修改权限 / 属性

| 场景 | 入口 | mm 核心路径 | arm64 最终入口 |
|---|---|---|---|
| `mprotect()` / `pkey_mprotect()` | `do_mprotect_pkey` → `mprotect_fixup` → `change_protection`（mm/mprotect.c L515） | `change_protection_range` → `change_pte_range`：`ptep_modify_prot_start/commit`（arm64 commit 只是 `set_pte_at`，arm64/mm/mmu.c L1585）→ 循环结束 `tlb_finish_mmu(&tlb)`（mprotect.c L829） | **`__flush_tlb_range`**（广播） |
| exec 初始化栈 VMA 权限 | `setup_arg_pages`：`mprotect_fixup` + `tlb_finish_mmu`（fs/exec.c L820-823） | 同上 | **`__flush_tlb_range`**（广播） |
| userfaultfd 写保护（`UFFDIO_WRITEPROTECT` / unregister） | `change_protection(&tlb, ...)` + `tlb_finish_mmu`（mm/userfaultfd.c L840-841） | 同上 | **`__flush_tlb_range`**（广播） |
| NUMA balancing（自动 NUMA 提示缺页） | `task_numa_work` → `change_prot_numa`（`MM_CP_PROT_NUMA` → `newprot = PAGE_NONE`） | 走同一套 `change_protection` 机器 | **`__flush_tlb_range`**（广播） |
| `/proc/<pid>/clear_refs`（soft-dirty 清位） | `clear_refs_write`（fs/proc/task_mmu.c L1315-1319） | `walk_page_range` 清 PTE 位 → 直接 **`flush_tlb_mm(mm)`** | **`flush_tlb_mm`**（IPI 或满回退广播） |
| mprotect 命中 ARM64 erratum 2645198（exec→非 exec 需 BBM） | `ptep_modify_prot_start` → `ptep_clear_flush`（arm64/mm/mmu.c L1580） | `ptep_clear_flush` → `flush_tlb_page`（mm/pgtable-generic.c L94-101） | **`flush_tlb_page`**（IPI 路径） |

> clear_refs 是"整 mm 范围"的 soft-dirty 重置，所以直接 `flush_tlb_mm`，是少见的 IPI 受益场景。

### 2.3 页表批量安装 / 地址移动

| 场景 | 入口 | mm 核心路径 | arm64 最终入口 |
|---|---|---|---|
| `fork()`（COW 写保护父进程页表） | `dup_mmap`（kernel/fork.c L807-810） | `copy_page_range` 把父页表 PTE 改只读后，末尾 `flush_tlb_mm(oldmm)` | **`flush_tlb_mm`**（IPI 路径） |
| `mremap()` 移动映射 | `move_page_tables`（mm/mremap.c L217/295/345） | 移动 PTE/PMD/PUD 后直接 `flush_tlb_range(vma, old..., ...)` | **`__flush_tlb_range`**（广播） |
| userfaultfd `UFFDIO_COPY/ZEROPAGE/MOVEPAGES` | `mfill_atomic_pte` 安装页表 | 安装 PTE（缺页上下文，通常随 fault 返回；`UFFDIO_WRITEPROTECT` 走 `change_protection`） | 视路径：`__flush_tlb_range` / 无显式 flush |
| UFFD-WP 延迟 flush 兜底（写 fault 需要复制前） | `do_wp_page`（mm/memory.c L3788-3790） | `if (userfaultfd_wp(vma) && mm_tlb_flush_pending(mm)) flush_tlb_page(vma, addr)` | **`flush_tlb_page`**（IPI 路径） |

### 2.4 反向映射 / 页回收 / 迁移 / KSM / THP（内核后台触发）

| 场景 | 入口 | mm 核心路径 | arm64 最终入口 |
|---|---|---|---|
| 页回收 / swapout（unmap 页） | `try_to_unmap` → `try_to_unmap_one`（mm/rmap.c） | 普通 PTE：清 PTE 后 `set_tlb_ubc_flush_pending` → `arch_tlbbatch_add_pending`（arm64：`__flush_tlb_page_nosync`，即 `vale1is` 广播、不 DSB，rmap.c L654/1749）；收尾 `try_to_unmap_flush` → `arch_tlbbatch_flush` → `dsb(ish)`（rmap.c L620）。**批量延迟 flush** | **广播 `vale1is` + 一次 `dsb(ish)`** |
| 页迁移 / compaction / memory hotplug / NUMA migrate | `try_to_migrate` → `try_to_migrate_one` | 同上批量路径（rmap.c L2086/2120）；`huge_pmd_unshare` 时直接 `flush_tlb_range` | 广播 |
| page writeback 清 dirty / 写保护（`page_mkclean`→`folio_mkclean`） | `page_mkclean_one` → `page_vma_mkclean_one`（mm/rmap.c L995） | `ptep_clear_flush(vma, addr, pte)` → `flush_tlb_page`（mm/pgtable-generic.c L94-101）→ 改回读 PTE | **`flush_tlb_page`**（IPI 路径） |
| KSM 合并写保护 | `write_protect_page`（mm/ksm.c L1141） | `ptep_clear_flush(vma, addr, pte)` → `flush_tlb_page` | **`flush_tlb_page`**（IPI 路径） |
| KSM unmerge / 替换页 | `break_ksm` / `replace_page` | `ptep_clear_flush`（ksm.c L1266）→ `flush_tlb_page` | **`flush_tlb_page`**（IPI 路径） |
| reclaim 清 young（page_referenced） | `ptep_clear_flush_young`（arm64 L935-950） | `__ptep_clear_flush_young` → `flush_tlb_page_nosync`（注释：省略末尾 DSB，最坏延迟回收，下次上下文切换的 DSB 兜底） | **广播 `vale1is`（nosync）** |
| THP 拆分 | `__split_huge_pmd` / `split_huge_pmd` | `pmdp_invalidate` 等更新 PMD 后 flush（通常经 `flush_tlb_page`/range） | 视具体路径（广播/IPI 均有） |
| khugepaged 合并失败回滚 | `collapse_huge_page` abort（mm/khugepaged.c L1692-1693） | 已清零的 PTE 需要恢复可见性 → `flush_tlb_mm(mm)` | **`flush_tlb_mm`**（IPI 路径） |

### 2.5 地址空间生命周期 / ASID 回绕

| 场景 | 代码 | 说明 |
|---|---|---|
| 进程退出 / exec 释放旧 mm | `exit_mmap` → `tlb_gather_mmu_fullmm` → `tlb_finish_mmu` → arm64 `tlb_flush` 见 `tlb->fullmm && !last_level` → `flush_tlb_mm(mm)` | 见 §2.1；注意 fullmm 时 TLB 项由 ASID 分配器保证不复用，只需按 ASID 失效/清 walk cache |
| fork 给父进程页表加写保护 | `dup_mmap` → `flush_tlb_mm(oldmm)` | 见 §2.3 |
| ASID 回绕（`new_context()` 找不到空闲 ASID） | `flush_context()`（arch/arm64/mm/context.c L109-137）：`cpumask_setall(&tlb_flush_pending)`；之后每个 CPU 在 `check_and_switch_context()` 里 `if (cpumask_test_and_clear_cpu(cpu, &tlb_flush_pending)) local_flush_tlb_all();`（context.c L260-261） | 广播/本地全刷，不走 `mm_cpumask`；全 CPU 各自在下一次上下文切换时刷本 CPU 全部 TLB |
| CPU 上线 | `secondary_start_kernel`：`cpumask_set_cpu(cpu, mm_cpumask(mm))`（smp.c L227-228） | 登记 mm_cpumask，供以后 IPI 找到该 CPU |

### 2.6 内核全局映射（对照：不是用户 mm，不走 `mm_cpumask`）

| 场景 | 入口 | 指令 |
|---|---|---|
| `vmalloc()` / `vfree()`、module 卸载、`set_memory_*`（rodata、BPF JIT、linear map 权限）、fixmap 等 | `flush_tlb_kernel_range()`（arch/arm64/mm/mmu.c L523/935/964/997/1235 等） | `vaale1is` 广播（或大范围回退 `flush_tlb_all`） |
| 全局内核映射失效 | `flush_tlb_all()` | `vmalle1is` 广播 |
| 本地全刷（ASID 回绕等） | `local_flush_tlb_all()` | `vmalle1`，只本 CPU |

---

## 3. 25.03 TLBI_IPI 下：哪些主流场景走 IPI，哪些仍广播

| 最终入口 | 25.03 行为 | 覆盖的主流场景 |
|---|---|---|
| `flush_tlb_mm` | **IPI**（`mm_cpumask` 未满）/ 广播回退 | `fork()` 的 `dup_mmap`、`clear_refs` soft-dirty、khugepaged abort、`exit_mmap` fullmm |
| `flush_tlb_page` | **IPI** / 广播回退 | `page_mkclean`（writeback 清 dirty）、KSM `write_protect_page` / `replace_page`、UFFD-WP 延迟 flush 兜底、mprotect erratum 2645198 的 `ptep_clear_flush` |
| `__flush_tlb_range`（经 `mmu_gather`） | **广播**（`vale1is/vae1is` / TLBI RANGE） | **`munmap`、`mprotect`、`MADV_DONTNEED/FREE/REMOVE`、`unmap_mapping_range`（truncate/hole punch/tmpfs）、userfaultfd WP、NUMA balancing、exec setup_arg_pages** |
| `flush_tlb_range`（直接调用） | **广播** | `mremap`、`try_to_unmap/try_to_migrate` 的 `huge_pmd_unshare` |
| `flush_tlb_page_nosync` / `arch_tlbbatch_*` | **广播**（`vale1is`，批量+一次 `dsb(ish)`） | 页回收/swapout（`try_to_unmap`）、页迁移/compaction/hotplug（`try_to_migrate`）、清 young（`__ptep_clear_flush_young`） |
| `flush_tlb_kernel_range` / `flush_tlb_all` / `local_flush_tlb_all` | 广播/本 CPU 全刷 | vmalloc/module/set_memory、ASID 回绕 |

**结论**：25.03 里**最常见的 unmap/mprotect 路径（mmu_gather → `__flush_tlb_range`）并没有走 IPI，仍是广播**；IPI 只覆盖整 mm（fork 写保护、soft-dirty 清零、khugepaged abort、exit fullmm）和单页（writeback/KSM/UFFD-WP）这两类。range 的 IPI 化只在 1.0-LTS 的 10 补丁 v2 里做过，25.03 重写时没有保留。

---

## 4. 核心路径流程图

```mermaid
flowchart TB
  subgraph S1["① 范围失效类（mmu_gather）"]
    A1["munmap / mprotect / MADV_DONTNEED<br/>unmap_mapping_range / userfaultfd WP / NUMA balance"]
    A1 --> A2["tlb_gather_mmu → 改/清 PTE → tlb_finish_mmu"]
    A2 --> A3["tlb_flush_mmu_tlbonly → tlb_flush() (asm/tlb.h)"]
    A3 --> A4["__flush_tlb_range → __flush_tlb_range_op<br/>vale1is / vae1is / TLBI RANGE → dsb(ish)"]
  end
  subgraph S2["② 整 mm 失效类"]
    B1["fork → dup_mmap → flush_tlb_mm(oldmm)<br/>clear_refs soft-dirty / khugepaged abort<br/>exit_mmap fullmm"]
    B1 --> B2{"cpumask_full<br/>mm_cpumask(mm)?"}
    B2 -- "否" --> B3["on_each_cpu_mask(mm_cpumask, local_flush_tlb_mm, mm, 1)<br/>目标 CPU：aside1 + dsb(nsh)"]
    B2 -- "是" --> B4["flush_tlb_mm_nosync：aside1is 广播 + dsb(ish)"]
  end
  subgraph S3["③ 单页失效类"]
    C1["page_mkclean / KSM write_protect<br/>ptep_clear_flush / UFFD-WP 延迟 flush<br/>mprotect erratum 2645198"]
    C1 --> C2{"cpumask_full?"}
    C2 -- "否" --> C3["on_each_cpu_mask(mm_cpumask, ipi_flush_tlb_page, &ta, 1)<br/>目标 CPU：vale1 + dsb(nsh)"]
    C2 -- "是" --> C4["flush_tlb_page_nosync：vale1is 广播 + dsb(ish)"]
  end
  subgraph S4["④ 批量延迟类（rmap）"]
    D1["try_to_unmap / try_to_migrate<br/>(reclaim / swapout / migration)"]
    D1 --> D2["arch_tlbbatch_add_pending → __flush_tlb_page_nosync<br/>(vale1is 广播，无 DSB)"]
    D2 --> D3["try_to_unmap_flush → arch_tlbbatch_flush<br/>dsb(ish)"]
  end
  subgraph S5["⑤ 全局 / ASID 回绕"]
    E1["flush_tlb_kernel_range / flush_tlb_all<br/>(vmalloc/module/set_memory)"] --> E2["vaale1is / vmalle1is 广播"]
    E3["ASID 回绕 new_context → flush_context"] --> E4["tlb_flush_pending 全置位<br/>各 CPU 下次 check_and_switch_context → local_flush_tlb_all"]
  end
```

### 4.1 一次 `munmap()` 的完整路径

```
__do_sys_munmap → do_vmi_munmap → unmap_region (mm/mmap.c L2403)
  tlb_gather_mmu(&tlb, mm)
  unmap_vmas → unmap_single_vma → unmap_page_range → zap_pte_range（清 PTE）
  free_pgtables（释放空页表页，记录 freed_tables）
  tlb_finish_mmu(&tlb)                     [mm/mmu_gather.c L437]
    → tlb_flush_mmu → tlb_flush_mmu_tlbonly → tlb_flush(tlb)  [asm/tlb.h]
        last_level = !tlb->freed_tables；stride = tlb_get_unmap_size(tlb)
        → __flush_tlb_range(&vma, tlb->start, tlb->end, stride, last_level, tlb_level)
            → __flush_tlb_range_nosync（vale1is/vae1is 或 TLBI RANGE）→ dsb(ish)
```

### 4.2 一次 `mprotect()` 的完整路径

```
__do_sys_mprotect → do_mprotect_pkey (mm/mprotect.c L829)
  tlb_gather_mmu(&tlb, mm)
  mprotect_fixup → change_protection → change_protection_range
    → change_pte_range：ptep_modify_prot_start / ptep_modify_prot_commit（仅 set_pte_at）
  tlb_finish_mmu(&tlb) → tlb_flush(tlb) → __flush_tlb_range → 广播
```

### 4.3 单页类：`page_mkclean` / KSM

```
page_mkclean_one → page_vma_mkclean_one (mm/rmap.c L995)
  ptep_clear_flush(vma, address, pte)        [mm/pgtable-generic.c L94-101]
    → 清 PTE → flush_tlb_page(vma, address)
        → 25.03: cpumask_full ? 广播 vale1is : on_each_cpu_mask(..., ipi_flush_tlb_page, ...)
```

---

## 5. 速查表（函数 ↔ 文件 ↔ 25.03 走 IPI？）

| 符号/路径 | 文件 | 25.03 IPI？ |
|---|---|---|
| `tlb_flush()`（arm64 定义） | `arch/arm64/include/asm/tlb.h` | 内部按 fullmm/range 分流 |
| `tlb_finish_mmu()` | `mm/mmu_gather.c` L437 | — |
| `flush_tlb_mm()` / `flush_tlb_mm_nosync()` | `arch/arm64/include/asm/tlbflush.h` L291-310 | ✅ IPI（满回退广播） |
| `flush_tlb_page()` / `ipi_flush_tlb_page()` | 同上 L318-364 | ✅ IPI（满回退广播） |
| `__flush_tlb_range()` / `flush_tlb_range()` | 同上 L497-543 | ❌ 广播 |
| `flush_tlb_page_nosync()` / `__flush_tlb_page_nosync()` | 同上 L278-289、L339-343 | ❌ 广播 |
| `arch_tlbbatch_add_pending()` / `arch_tlbbatch_flush()` | 同上 L381-411 | ❌ 广播 + `dsb(ish)` |
| `flush_tlb_kernel_range()` / `flush_tlb_all()` | 同上 L245-251、L545-563 | ❌ 广播（不走 mm_cpumask） |
| `ptep_modify_prot_start/commit`, `ptep_clear_flush` | `arch/arm64/mm/mmu.c` L1570-1589；`mm/pgtable-generic.c` L94-101 | 视调用：commit 不 flush（延后到 range） |
| `flush_context()` / `check_and_switch_context()` | `arch/arm64/mm/context.c` L109-137、L260-261 | ❌ `local_flush_tlb_all()` |
