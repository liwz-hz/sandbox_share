# openEuler 25.03 TLBi 优化：补丁清单与溯源

> 目的：找到 openEuler 25.03 文档里「TLBi 优化」特性对应的**实际补丁**，给出链接，并把"哪个补丁做什么"对上号。
> 结论先行：25.03 的 TLBi 优化 = **openEuler-1.0-LTS 的一个 10 补丁系列**（2021-12，v1/v2），核心是 **TLBI_IPI**（Host/Guest 用 IPI 定向替代广播）**+ 关闭 HCR_EL2.FB**（guest TLBI 不强制广播）；动机是 Gitee issue **#I4BLL0**（一个 DIE 部署多台 VM 后 unixbench spawn 性能线性度下降）。
>
> ⚠️ **重要修正（2025-03 最终形态）**：25.03 实际分支（`openEuler-25.03`，6.6 基线）最终代码经过两次提交：`ebfca9b4d3`（2025-03-06，移植 1.0-LTS 机制）→ **`056f91a0c5`（2025-03-18，"fix the problem of incorrect TLB flashing"）重写**：**删除了 `disable_tlbflush_is` 引导参数和 `switch` 位**、删除了 `arch/arm64/kernel/tlbflush.c`、删除了 `switch_mm` 里"清 `mm_cpumask(prev)` + `local_flush_tlb_mm(prev)`"；改为 `CONFIG_ARM64_TLBI_IPI=y` 直接生效，只对 `flush_tlb_mm` / `flush_tlb_page` 走 IPI，`mm_cpumask` 满（`cpumask_full`）时回退广播；`flush_tlb_range` 仍为广播。本文 §0–§12 描述的是 1.0-LTS 10 补丁的机制（历史/RFC 形态），25.03 实际代码见 **§13**。

---

## 0. 一张表：25.03 配置 ↔ 补丁

| 25.03 文档要求 | 对应补丁 | 说明 |
|---|---|---|
| `CONFIG_ARM64_TLBI_IPI=y` | 03/10 `arm64/tlb: add CONFIG_ARM64_TLBI_IPI` + 05/10 `arm64/configs: enable TLBI_IPI` | 开启 IPI 定向 TLB 失效 |
| `disable_tlbflush_is=…`（可选） | 04/10 `arm64/tlbi: split disable_tlbflush_is to control flush` | 按 flush 路径（mm/range/page/switch）控制 |
| `CONFIG_ARM64_KVM_HCR_NOFB=y` | 10/10 `KVM: arm64: Allow vcpus running without HCR_EL2.FB` | 关闭 guest 的 HCR_EL2.FB（Force Broadcast） |
| `kvm-arm.hcr_nofb=1` | 10/10 同上 | 补丁引入的 cmdline 参数 |
| （Host 广播关闭的前提） | 01/10 `arm64: mm: Restore mm_cpumask` | 恢复 mm_cpumask 追踪（定向的基础） |
| （IPI 路径恢复） | 02/10、06/10 | 引导参数 + 恢复 IPI 代码路径 |

---

## 1. 背景：Gitee issue #I4BLL0（动机）

- **标题**：`[openEuler-20.03 SP2] ARM64 一个 DIE 上部署多台虚拟机测试 unixbench spawn 性能下降`
- **创建**：2021-09-24，成坚（CHENG Jian）— 链接：https://gitee.com/openeuler/kernel/issues/I4BLL0
- **现象**（原文数据）：一个 DIE 32 核，VM 配置 4U8G，一个 DIE 最多 8 台；VM 越多 unixbench spawn 性能越差：

| 虚拟机数量 | 性能（pct/117/1024） |
|---|---|
| 1 | 3000 / 3900 |
| 2 | 2500 / NA |
| 8 | 850 / 950 |

- 跨 DIE 配置时下降不严重；32U 配置时反而不下降。
- **根因方向**：Kunpeng 920 的 128 个物理 CPU 在同一 Inner Shareable 域；KVM 默认给 vCPU 设置 **HCR_EL2.FB**（Force Broadcast），guest 的 TLBI 被广播到全 IS 域——vCPU 绑定物理核时这些广播都是浪费（见 10/10 补丁原文）。

---

## 2. 补丁清单（openEuler-1.0-LTS，v2 系列，2021-12-20）

> 邮件列表线程（v2，10 补丁）：
> - 首帖（01/10）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/message/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/
> - 同线程视图：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/
> - v1 线程首帖（2021-12-17）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/PRQWYN2FT7GNKBK2HAXGA4I6C6CNB6NX/

| # | 补丁标题 | 作者 | 链接（v2） |
|---|---|---|---|
| 01/10 | `arm64: mm: Restore mm_cpumask (revert commit 38d96287504a "arm64: mm: kill mm_cpumask usage")` | Takao Indoh | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/ |
| 02/10 | `arm64: tlb: Add boot parameter to disable TLB flush within the same inner shareable domain` | — | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/XUBD3BU4G4PNWV3JPQ7NUZM254VZ5C2T/ |
| 03/10 | `arm64/tlb: add CONFIG_ARM64_TLBI_IPI` | — | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BHDNH3QVKBGOUJ4MOA67DJYZJC4WW45M/ |
| 04/10 | `arm64/tlbi: split disable_tlbflush_is to control flush` | Cheng Jian | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/SY3EQKFQTRMCHLQ2O5H3H2TZRLNHHAIB/ |
| 05/10 | `arm64/configs: enable TLBI_IPI` | Cheng Jian | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/6VFQGA5IX7Y4BJ4RSPG7VMHSUGILH2DU/ |
| 06/10 | `arm64/tlb: restore no IPi code` | — | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/L5L6WZXIHJ77Z6GQSUF6PHDHLFSVO3YL/ |
| 07/10 | （同线程内，未单独抓到索引） | — | 见上方 v2 线程链接 |
| 08/10 | （同线程内，未单独抓到索引） | — | 见上方 v2 线程链接 |
| 09/10 | （同线程内，未单独抓到索引） | — | 见上方 v2 线程链接 |
| 10/10 | `KVM: arm64: Allow vcpus running without HCR_EL2.FB` | Zenghui Yu / Nianyao Tang | https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BR64KVMNXCCU232FQJUZW7GTUNM6BJ76/ |

> 说明：v1 系列（2021-12-17）也有对应消息，例如 01/10 v1：`PRQWYN2FT7GNKBK2HAXGA4I6C6CNB6NX`、04/10 v1：`UI3SN3IGK7L2V4QL6K5P5LNJ6HH7RT3V`、05/10 v1：`QLH7SPGODUUQZT5BXYQ22XQ3PTLK42M3`、10/10 v1：`LYCLGET3Z75WGFLYGXX5WWIRGCKF2C3T`（前缀均为 `https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/`）。
> 07–09/10 没在 hyperkitty 搜索索引里单独抓到（同线程回复未渲染）；它们属于同一 v2 系列，可在上述线程里看到。

---

## 3. 两个核心补丁细读

### 3.1 04/10 `arm64/tlbi: split disable_tlbflush_is to control flush`（✅ 原文摘录）

补丁说明："Several control bits are added to control different flush path."

| 控制位 | 语义 |
|---|---|
| `mm` | `flush_tlb_mm` 用 **tlb invalidation IPI** |
| `range` | `flush_tlb_range` 用 **tlb invalidation IPI** |
| `page` | `flush_tlb_page` 用 **tlb invalidation IPI** |
| `switch` | `switch_mm` 时**不做** `local_flush_tlb_mm` |

内核参数文档（Documentation/admin-guide/kernel-parameters.txt）：
```
disable_tlbflush_is= [page,range,switch,]mm
    [ARM64] Disable using TLB instruction to flush all PE within the same
    inner shareable domain.
    range  use tlb invalidation ipi for flush_tlb_range
    page   use tlb invalidation ipi for flush_tlb_page
    mm     use tlb invalidation ipi for flush_tlb_mm
    switch don't local_flush_tlb_mm when switch_mm
```

### 3.2 10/10 `KVM: arm64: Allow vcpus running without HCR_EL2.FB`（✅ 原文摘录）

- 依据 ARM DDI 0487G.a：设置 **HCR_EL2.FB（Force broadcast）** 位会让 EL1 执行的一组 TLBI/IC 指令在 **Inner Shareable 域内广播**（HCR_EL2.TGE=0 时）；
- Kunpeng 920 有 **128 个物理 CPU 在同一 IS 域**，vCPU 绑核时这些广播是浪费；
- 引入新 cmdline 参数 **`kvm-arm.hcr_nofb`**：启动时设置后，所有 vCPU 运行在**不带 HCR_EL2.FB** 的配置下（CONFIG_ARM64_KVM_HCR_NOFB 控制该特性）；
- 代价/注意（原文）：一般情况（vCPU 被加载到新的物理 CPU 时）**必须把整个 vCPU 上下文失效掉**（"we now have to nuke the whole vcpu context in the general case (when vcpu is loaded on to the new physical CPU)"）——否则新 pCPU 可能残留旧映射。

---

## 4. 25.03 文档 ↔ 补丁的映射（✅ 文档原文）

25.03 文档（TLBi 优化）：
- 概述："在 HostOS 中关闭 TLBi 指令的全域广播，在 GuestOS 中将 TLB 刷新范围限定在该虚机进程执行过的 CPU 上……降低 TLB 刷新噪声，提升 unixbench 跑分线性度"；
- 约束：仅 ARM64；`CONFIG_ARM64_TLBI_IPI` + `CONFIG_ARM64_KVM_HCR_NOFB`；启动参数 `kvm-arm.hcr_nofb=1`；
- 验证：`zcat /proc/config.gz | grep CONFIG_ARM64_TLBI_IPI`、`... CONFIG_ARM64_KVM_HCR_NOFB`、`cat /proc/cmdline` 含 `kvm-arm.hcr_nofb=1`。

链接：https://docs.openeuler.org/zh/docs/25.03/server/performance/tlbi/tlbi-optimization-feature-usage-guide.html

**映射**：
```
25.03 TLBi 优化
├─ HostOS：关闭 TLBi 全域广播
│    └─ TLBI_IPI（03/10 CONFIG + 04/10 disable_tlbflush_is + 05/10 defconfig + 06/10 IPI code）
│       └─ 基础：01/10 恢复 mm_cpumask 追踪
└─ GuestOS：限定刷新范围
     └─ 10/10 关闭 HCR_EL2.FB（CONFIG_ARM64_KVM_HCR_NOFB + kvm-arm.hcr_nofb=1）
```

---

## 5. 6.6 内核（OLK-6.6）里的现状

- 25.03 基于 6.6 内核；上述补丁原属 1.0-LTS（4.19），在后续 openEuler 内核里被延续/移植；
- OLK-6.6 邮件列表有后续修复系列 **`[PATCH OLK-6.6 0/2] Fix TLBI broadcast optimization loss and incorrect dvmbm handling`**（多版本），说明该优化已存在于 6.6 内核并在修问题；
  链接：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/YAHQJYWXOIGATSWC2IK24YT4AUGUPP43/
- 想确认 6.6 的精确 commit：可在 openEuler kernel 仓库（atomgit.com/openeuler/kernel / gitee.com/openeuler/kernel）里按 `CONFIG_ARM64_TLBI_IPI`、`CONFIG_ARM64_KVM_HCR_NOFB`、`disable_tlbflush_is` 搜索；或跟踪 issue #I4BLL0 关联的 PR。

---

## 6. 获取补丁的方式

1. **直接点上方 message 链接**（HyperKitty 页面含完整 patch 文本，可复制 `git am` 格式的 diff）；
2. **同一线程**里汇总了全部 10 个补丁（v2 线程链接见 §2）；v1 线程也有对应消息；
3. **openEuler kernel 仓库**：`git log --grep="HCR_EL2.FB"` / `--grep="TLBI_IPI"` / 搜 `disable_tlbflush_is`（atomgit/gitee 的 openEuler-1.0-LTS / OLK-6.6 分支）；
4. **原始 issue**：https://gitee.com/openeuler/kernel/issues/I4BLL0 （含性能数据与讨论）。

---

## 7. 参考链接汇总

- 25.03 文档：https://docs.openeuler.org/zh/docs/25.03/server/performance/tlbi/tlbi-optimization-feature-usage-guide.html
- Issue #I4BLL0：https://gitee.com/openeuler/kernel/issues/I4BLL0
- v2 线程首帖（01/10）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/message/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/
- v2 线程视图：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/NWEVFKEWWJCTTEOPXG7RW5XZIGFCL4XG/
- v1 线程首帖（01/10）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/PRQWYN2FT7GNKBK2HAXGA4I6C6CNB6NX/
- 02/10 v2：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/XUBD3BU4G4PNWV3JPQ7NUZM254VZ5C2T/
- 03/10 v2：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BHDNH3QVKBGOUJ4MOA67DJYZJC4WW45M/
- 04/10 v2：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/SY3EQKFQTRMCHLQ2O5H3H2TZRLNHHAIB/
- 05/10 v2：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/6VFQGA5IX7Y4BJ4RSPG7VMHSUGILH2DU/
- 06/10 v2：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/L5L6WZXIHJ77Z6GQSUF6PHDHLFSVO3YL/
- 10/10 v2：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BR64KVMNXCCU232FQJUZW7GTUNM6BJ76/
- OLK-6.6 后续修复系列（0/2）：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/YAHQJYWXOIGATSWC2IK24YT4AUGUPP43/

---

## 8. 代码导读（关键片段 + 上下文）

> 阅读顺序：**Kconfig → 参数解析（tlbflush.c）→ 分发（flush_tlb_*）→ 指令级（tlbflush.h）→ switch_mm / mm_cpumask → KVM（kvm_emulate.h + arm.c）**。
> 下面每段都是补丁里的真实 hunk（v2 系列）。

### 8.1 阅读地图

| 文件 | 函数/符号 | 看什么 |
|---|---|---|
| `arch/arm64/Kconfig` | `ARM64_TLBI_IPI` | 编译开关（default n） |
| `arch/arm64/kernel/tlbflush.c` | `disable_tlbflush_is`、`test_tlbi_ipi_*`、`flush_tlb_mm/page/range` | 参数解析 + 分发到 IPI 或广播 |
| `arch/arm64/include/asm/tlbflush.h` | `local_flush_tlb_mm`（`aside1`，非 IS）vs `#else` 里的 `aside1is/vale1is`（IS 广播） | **指令级的"本地 vs 广播"** |
| `arch/arm64/include/asm/mmu_context.h` | `switch_mm()` | 切 mm 时是否清 `mm_cpumask` + 本地 flush |
| `arch/arm64/kernel/smp.c`、`arch/arm64/mm/context.c` | `mm_cpumask` 维护 | "该通知谁"的位图 |
| `arch/arm64/include/asm/kvm_emulate.h`、`virt/kvm/arm/arm.c` | `HCR_FB`、`kvm_hcr_nofb`、`kvm_arch_vcpu_load` | guest 侧关 FB + vCPU 迁移时 nuke 上下文 |

### 8.2 开关与参数解析（03/10 + 04/10）

```kconfig
# arch/arm64/Kconfig (03/10)
config ARM64_TLBI_IPI
	bool "IPI based ARM64 TLB invalidation"
	depends on ARM64
	default n
	help
	  adds new boot parameter 'disable_tlbflush_is' to disable TLB flush
	  within the same inner shareable domain ...
```

```c
// arch/arm64/kernel/tlbflush.c (04/10)
unsigned int disable_tlbflush_is;
#define FLAG_TLBFLUSH_RANGE	0x0001
#define FLAG_TLBFLUSH_PAGE	0x0002
#define FLAG_TLBFLUSH_SWITCH	0x0004
#define FLAG_TLBFLUSH_MM	0x0008

#define TEST_TLBFLUSH_FLAG_EXTERN(flag, FLAG)			\
bool test_tlbi_ipi_##flag(void)					\
{								\
	return !!(disable_tlbflush_is & FLAG_TLBFLUSH_##FLAG);	\
}

static int __init disable_tlbflush_is_setup(char *str)
{
	unsigned int flags = 0;
	while (isalpha(*str)) {
		if (!strncmp(str, "range,", 6)) { str += 6; flags |= FLAG_TLBFLUSH_RANGE; continue; }
		if (!strncmp(str, "page,", 5))  { str += 5; flags |= FLAG_TLBFLUSH_PAGE;  continue; }
		if (!strncmp(str, "switch,", 7)){ str += 7; flags |= FLAG_TLBFLUSH_SWITCH; continue; }
		if (!strcmp(str, "mm"))         { str += 2; flags |= FLAG_TLBFLUSH_MM; break; }
		pr_warn("disable_tlbflush_is: Error, unknown flag\n");
		return 0;
	}
	disable_tlbflush_is = flags;
	pr_info("DISABLE_TLBFLUSH_IS : [%s] [%s] [%s] [%s]\n", ...);
	return 0;
}
early_param("disable_tlbflush_is", disable_tlbflush_is_setup);
```

**读法**：
- 4 个 bit 对应 4 条 flush 路径（`mm/page/range/switch`）；
- `mm` 必须放**最后**（`strcmp` 而非 `strncmp`），前面用 `strncmp` 吃掉带逗号的 flag；
- 改成 `early_param`：在启动很早解析，之后任何 flush 都能看到最终值；
- `pr_info` 会打印哪几个 flag 生效——**看 dmesg 就能确认**；
- `#ifndef CONFIG_ARM64_TLBI_IPI` 时 `test_tlbi_ipi_*` 恒返回 `false`（编译期裁剪）。

### 8.3 分发核心：`flush_tlb_*` 走 IPI 还是广播（04/10）

```c
// arch/arm64/kernel/tlbflush.c
void flush_tlb_mm(struct mm_struct *mm)
{
#ifdef CONFIG_ARM64_TLBI_IPI
	if (unlikely(test_tlbi_ipi_mm()))
		on_each_cpu_mask(mm_cpumask(mm), ipi_flush_tlb_mm,
				 (void *)mm, true);
	else
#endif
		__flush_tlb_mm(mm);
}

void flush_tlb_page_nosync(struct vm_area_struct *vma, unsigned long uaddr)
{
	...
#ifdef CONFIG_ARM64_TLBI_IPI
	if (unlikely(test_tlbi_ipi_page()))
		on_each_cpu_mask(mm_cpumask(vma->vm_mm),
				 ipi_flush_tlb_page_nosync, &addr, true);
	else
#endif
		__flush_tlb_page_nosync(vma, uaddr);
}

void __flush_tlb_range(struct vm_area_struct *vma, unsigned long start,
		       unsigned long end, ...)
{
	...
#ifdef CONFIG_ARM64_TLBI_IPI
	if (unlikely(test_tlbi_ipi_range())) {
		struct tlb_args ta = { .ta_start = start, .ta_end = end, ... };
		on_each_cpu_mask(mm_cpumask(vma->vm_mm),
				 ipi_flush_tlb_range, &ta, true);
	} else
#endif
		... /* 广播路径 */
}
```

**读法**：三条路径同一模板——**`test_tlbi_ipi_<flag>()` 为真 → `on_each_cpu_mask(mm_cpumask(mm), ipi_flush_*, arg, true)`；否则广播**。
- `on_each_cpu_mask(..., true)` 的 `true` = **等所有目标 IPI 完成再返回**（shootdown 语义：页表释放前必须完成）；
- 目标集合 = `mm_cpumask(mm)`——这就是为什么 01/10 要恢复 `mm_cpumask`。

### 8.4 指令级：`aside1`（本地）vs `aside1is`（广播）

```c
// arch/arm64/include/asm/tlbflush.h (06/10 的 #ifdef 结构)
#ifdef CONFIG_ARM64_TLBI_IPI
static inline void local_flush_tlb_mm(struct mm_struct *mm)
{
	unsigned long asid = __TLBI_VADDR(0, ASID(mm));
	dsb(nshst);
	__tlbi(aside1, asid);          // ← 没有 "is"：本地（non-shareable）
	__tlbi_user(aside1, asid);
	dsb(nsh);
}
#else
static inline void flush_tlb_mm(struct mm_struct *mm)
{
	unsigned long asid = __TLBI_VADDR(0, ASID(mm));
	dsb(ishst);
	__tlbi(aside1is, asid);        // ← 带 "is"：Inner Shareable 广播
	__tlbi_user(aside1is, asid);
	dsb(ish);
}
static inline void flush_tlb_page_nosync(...)
{ ... __tlbi(vale1is, addr); ... }
static inline void __flush_tlb_range(...)
{ ... __tlbi(vale1is / vae1is, addr); ... }
#endif
```

**读法**：`is` 后缀 = inner-shareable 广播；`local_flush_tlb_mm` 用不带 `is` 的 `aside1` + `dsb(nsh*)`——**IPI 到的每个 CPU 在本地执行这个本地失效**。`#ifdef CONFIG_ARM64_TLBI_IPI` 把广播版 inline 函数换成"外部实现 + 本地版"。

### 8.5 `switch_mm`：切 mm 时的 `mm_cpumask` 清理（04/10）

```c
// arch/arm64/include/asm/mmu_context.h
if (prev != next) {
	__switch_mm(next);
#ifdef CONFIG_ARM64_TLBI_IPI
	if (unlikely(test_tlbi_ipi_switch())) {
		cpumask_clear_cpu(cpu, mm_cpumask(prev));
		local_flush_tlb_mm(prev);
	}
#endif
}
```

**读法**：`switch` flag 打开时，切走 `prev` 时**清本 CPU 在 `prev` 的 mm_cpumask 位**（以后 flush `prev` 不用再 IPI 本 CPU）并**本地 flush `prev`**（`local_flush_tlb_mm` 的非 IS 版）。
⚠️ 注意：参数文档写 "switch  don't local_flush_tlb_mm when switch_mm"，但代码里 `test_tlbi_ipi_switch()` 为真才执行 `clear + local_flush_tlb_mm`——**读代码以这里为准**（文档措辞容易误读）。

**澄清**：这里**不比较 CPU、不给"之前的 CPU"发 IPI**；`prev`/`next` 是 mm（地址空间），`cpu` 是当前执行 switch 的 CPU。`local_flush_tlb_mm(prev)` 就是本 CPU 上按 `ASID(prev)` 的整地址空间失效（`aside1`，非 IS），不是全机 flush。`switch` 位的意义正是让 `mm_cpumask` 的范围可控：切走即"摘掉自己 + 本地清 prev"，使 mask ≈ 当前正在跑该 mm 的 CPU 集合；不开则 bit 只增不减（保守超集，IPI 扇出变大）。任务迁移（A→B）时，B 登记进新 mm 的 mask、A 的位要等 A 下次切走时才清——期间 `flush_tlb_mm(M)` 会同时 IPI 到 A 和 B，不漏刷。详见 `mm-context-primer.md` §7.6。

### 8.6 `mm_cpumask` 维护（01/10）

```c
// arch/arm64/kernel/smp.c
secondary_start_kernel():  cpumask_set_cpu(cpu, mm_cpumask(mm));
__cpu_disable():           clear_tasks_mm_cpumask(cpu);

// arch/arm64/mm/context.c
new_context():             cpumask_clear(mm_cpumask(mm));   // 分配新 ASID 时重置
check_and_switch_context(): cpumask_set_cpu(cpu, mm_cpumask(mm)); // 切到该 mm 时登记
```

**读法**：`mm_cpumask` 是"**这个地址空间在哪些 CPU 上出现过**"的位图——IPI 定向的目标集合。01/10 是 revert "kill mm_cpumask usage"（上游曾把 arm64 的 mm_cpumask 用法去掉），把它恢复回来作为定向基础。

### 8.7 KVM 侧：`HCR_EL2.FB` 与 `kvm-arm.hcr_nofb`（10/10）

```c
// arch/arm64/include/asm/kvm_emulate.h
extern bool kvm_hcr_nofb;
static inline void vcpu_reset_hcr(struct kvm_vcpu *vcpu)
{
	vcpu->arch.hcr_el2 = HCR_GUEST_FLAGS;
	...
	if (!vcpu_el1_is_32bit(vcpu))
		vcpu->arch.hcr_el2 |= HCR_TID3;
	if (unlikely(kvm_hcr_nofb))
		vcpu->arch.hcr_el2 &= ~HCR_FB;   // ← 去掉 Force Broadcast 位
}
```

```c
// virt/kvm/arm/arm.c
bool kvm_hcr_nofb;
static int __init early_hcr_nofb_cfg(char *buf)
{
	return strtobool(buf, &kvm_hcr_nofb);
}
early_param("kvm-arm.hcr_nofb", early_hcr_nofb_cfg);
...
void kvm_arch_vcpu_load(struct kvm_vcpu *vcpu, int cpu)
{
	int *last_ran; kvm_host_data_t *cpu_data; bool flushed = false;
	...
	if (*last_ran != vcpu->vcpu_id) {
		kvm_call_hyp(__kvm_flush_cpu_context, vcpu);
		*last_ran = vcpu->vcpu_id;
		flushed = true;
	}
	/*
	 * If FB (Force broadcast) is cleared, we have to nuke the
	 * vcpu context as well in case it is loaded on to the new
	 * physical CPU.
	 */
	if (unlikely(kvm_hcr_nofb) && vcpu->pre_pcpu != cpu && !flushed)
		kvm_call_hyp(__kvm_flush_cpu_context, vcpu);
	vcpu->cpu = cpu;
	...
}
```

**读法**：
- `vcpu_reset_hcr` 构造 guest 的 `HCR_EL2`；正常 `HCR_GUEST_FLAGS` 带 `HCR_FB`（Force Broadcast：EL1 的 TLBI/IC 会在 IS 域广播）。`kvm-arm.hcr_nofb=1` 时 `&= ~HCR_FB`；
- `kvm_arch_vcpu_load` 在每次 vCPU 调度上 CPU 时调用：`*last_ran != vcpu->vcpu_id` 路径本来就会 `__kvm_flush_cpu_context`（同一 pCPU 换 vCPU 的优化路径）；**新增**分支：FB 被清 + `vcpu->pre_pcpu != cpu`（vCPU 迁到新物理 CPU）+ 没被前一个分支 flush 过 → 也要 nuke 整个 vCPU 上下文；
- 原因：**FB 关了之后，guest 的 TLBI 不再广播**——vCPU 换了 pCPU 若不清上下文，新 pCPU 可能留着旧翻译。这就是补丁说的 "nuke the whole vcpu context"。

### 8.8 串起来（读代码时的心智模型）

```
[Host 用户态] munmap/mprotect → flush_tlb_*()
    ├─ test_tlbi_ipi_<flag>()? ── 否 → 广播 TLBI（aside1is/vale1is/vae1is）
    └─ 是 → on_each_cpu_mask(mm_cpumask(mm), ipi_flush_*, arg, true)
                └─ 每个目标 CPU：本地 TLBI（aside1/vale1/vae1）+ dsb，等全部完成
[KVM guest] vcpu_reset_hcr: 若 kvm-arm.hcr_nofb → 清 HCR_FB
            → guest 的 TLBI 不再强制广播
            → vCPU 迁到新 pCPU：kvm_arch_vcpu_load 里 __kvm_flush_cpu_context 兜底
```

---

## 9. Host 侧 vs Guest 侧：谁受影响、各自怎么控

| 谁发起的 TLB 失效 | 机制 | 控制点 | 25.03 覆盖？ |
|---|---|---|---|
| **Host 自己的进程**（含 QEMU 的 host 用户态 mm） | 主机内核 `flush_tlb_*` → `on_each_cpu_mask(mm_cpumask(mm), …)` | `CONFIG_ARM64_TLBI_IPI` + `disable_tlbflush_is=[page,range,switch,]mm` | ✅ |
| **Guest 内部**（guest EL1 的 TLBI） | 清 `HCR_EL2.FB`（`kvm-arm.hcr_nofb=1`）+ guest 内 TLBI_IPI | `CONFIG_ARM64_KVM_HCR_NOFB` + `kvm-arm.hcr_nofb=1`；guest 内核也需 TLBI_IPI | ✅ |
| **KVM stage-2**（VMID TLBI） | `kvm_call_hyp(__kvm_tlb_flush_vmid)` 等，仍广播 | 不在本系列 | ❌ 属 Directed Stage-2 TLBI（v4 未合并） |

### 9.1 Host 侧怎么控

- **`disable_tlbflush_is` 四个 bit 就是控制旋钮**：`mm`/`range`/`page` 分别让对应路径走 IPI，`switch` 控制 `switch_mm` 时是否清 `mm_cpumask` + `local_flush_tlb_mm`；不选就保持广播。
- **目标集合 = `mm_cpumask(mm)`**（01/10 恢复）：只 IPI 跑过该 host mm 的 CPU（例如 QEMU 线程所在的 pCPU）。
- **默认关闭**（`CONFIG_ARM64_TLBI_IPI default n`）：不配置 → 零影响。

### 9.2 Guest 对 host 的影响怎么控

- **FB 置位时**：guest EL1 的 TLBI/IC 在 Inner Shareable 域广播 → 打到**全 host CPU**（Kunpeng 920 128 核都在同一 IS 域）——这就是 guest 对 host 的噪声污染。
- **清 FB 后**：guest 的广播型 TLBI 变成本地语义；guest 必须靠自己的 TLBI_IPI（guest `mm_cpumask` → SGI 到其他 vCPU）通知其他 vCPU——这些 SGI 只到 vCPU 所在 pCPU，**不再打搅无关 host CPU**。
- **代价/正确性**：FB 清掉后 vCPU 换 pCPU 可能留旧翻译 → 10/10 在 `kvm_arch_vcpu_load` 里 `__kvm_flush_cpu_context` 兜底；guest 若没启用 TLBI_IPI（仍发广播 TLBI），FB=0 会让它变本地失效 → 漏刷，**必须配套**（guest 内核也要 `CONFIG_ARM64_TLBI_IPI` + 相应 `disable_tlbflush_is` 配置）。

### 9.3 没覆盖的：KVM stage-2

- 25.03 的优化**不改变 KVM 自己的 stage-2 失效**（VMID TLBI 广播）；那由 **Directed Stage-2 TLBI**（v4 未合并）处理，且后者有 VFIO/Realm/pinned 等排除。
- 如果 host 噪声主要来自 KVM stage-2（guest 频繁 mmap/munmap/内存热迁移），25.03 这套不够，需要 Directed Stage-2。

---

## 10. 流程图：Host / Guest 的影响范围与执行路径

### 10.1 总览：两个世界、三条失效路径

```mermaid
flowchart TB
  subgraph HOST["Host 世界（物理 CPU）"]
    HP["host 进程<br/>(QEMU / 数据库 / unixbench)"] --> HF["host 内核 flush_tlb_*"]
    HF --> HD{"disable_tlbflush_is<br/>对应 bit 开了吗？"}
    HD -- "没开（默认）" --> HB["广播 TLBI (aside1is)<br/>→ 所有 host CPU 都处理"]
    HD -- "开了" --> HI["IPI 到 mm_cpumask(mm)<br/>→ 只通知跑过该 mm 的 host CPU"]
    HI --> HL["目标 CPU 本地 TLBI (aside1)"]
  end
  subgraph GUEST["Guest 世界（vCPU）"]
    GP["guest 进程<br/>(VM 内 unixbench)"] --> GF["guest 内核 flush_tlb_*"]
    GF --> GD{"guest 内核<br/>TLBI_IPI 开了吗？"}
    GD -- "开了" --> GI["guest IPI (SGI) 到<br/>guest mm_cpumask 里的 vCPU"]
    GI --> GL["vCPU 本地 TLBI (aside1)"]
    GD -- "没开（广播型）" --> GB["广播型 TLBI<br/>受 HCR_EL2.FB 控制"]
    GB --> GFB{"HCR_EL2.FB?"}
    GFB -- "1（默认）" --> GBR["IS 域广播<br/>→ 打搅全 host CPU（噪声）"]
    GFB -- "0（kvm-arm.hcr_nofb=1）" --> GBL["仅本地失效 → 会漏刷<br/>（必须配 guest TLBI_IPI）"]
  end
```

### 10.2 Host 路径（序列图）

```mermaid
sequenceDiagram
  autonumber
  participant P as Host 进程 (mm)
  participant K as Host 内核
  participant C1 as 物理 CPU A（跑过该 mm）
  participant C2 as 物理 CPU B（跑过该 mm）
  participant C3 as 物理 CPU C（无关）
  P->>K: munmap / mprotect → flush_tlb_*
  K->>K: test_tlbi_ipi_<flag>()?
  alt bit 未开（默认）
    K->>C1: 广播 TLBI（aside1is，IS 域）
    K->>C2: 广播 TLBI
    K->>C3: 广播 TLBI（无关也被打扰）
  else bit 已开（disable_tlbflush_is=...）
    K->>C1: IPI（mm_cpumask 里有它）
    C1->>C1: 本地 TLBI（aside1）+ DSB
    C1-->>K: 完成
    K->>C2: IPI
    C2->>C2: 本地 TLBI + DSB
    C2-->>K: 完成
    Note over C3: 不被通知（省了）
  end
```

### 10.3 Guest 路径（序列图）

```mermaid
sequenceDiagram
  autonumber
  participant G as Guest 进程
  participant GK as Guest 内核
  participant V1 as vCPU 1（pCPU A）
  participant V2 as vCPU 2（pCPU B）
  participant H as 无关 host CPU
  G->>GK: munmap / mprotect
  GK->>GK: test_tlbi_ipi_<flag>()?（guest 内核自己的配置）
  alt guest 开了 TLBI_IPI
    GK->>V1: guest IPI（SGI）→ vCPU 1
    V1->>V1: 本地 TLBI（aside1）+ DSB
    GK->>V2: guest IPI（SGI）→ vCPU 2
    V2->>V2: 本地 TLBI + DSB
    Note over H: 不受影响
  else guest 没开（广播型 TLBI）
    GK->>V1: 广播型 TLBI（受 FB 控制）
    Note over V1,V2: FB=1：IS 域广播（含 H，噪声）
    Note over V1,V2: FB=0：仅本地失效 → 其他 vCPU 漏刷
  end
```

### 10.4 HCR_EL2.FB 的作用

```mermaid
flowchart LR
  A["guest EL1 执行广播型 TLBI<br/>(如 aside1is)"] --> B{"HCR_EL2.FB"}
  B -- "FB=1（默认）" --> C["硬件广播到 Inner Shareable 域<br/>（全 host CPU 都处理）"]
  B -- "FB=0（kvm-arm.hcr_nofb=1）" --> D["硬件只做本地失效<br/>（不再广播）"]
  D --> E["guest 必须靠自己的 TLBI_IPI<br/>通知其他 vCPU（否则漏刷）"]
```

### 10.5 谁影响谁（速查）

| 发起者 | 失效对象 | 影响范围 | 控制开关 |
|---|---|---|---|
| host 进程 | host mm | IPI：mm_cpumask(mm)；广播：全 host | host cmdline `disable_tlbflush_is` |
| guest 进程 | guest mm（stage-1） | IPI：guest vCPUs；FB=1：全 host 广播 | guest 内核 TLBI_IPI + host `kvm-arm.hcr_nofb` |
| KVM（stage-2） | guest stage-2 | 全 host（VMID 广播） | 未覆盖（Directed Stage-2 未合并） |

---

## 11. 代码核心路径流程解读（函数级）

> 这一节把"图"落到函数：一次 TLB 失效从入口到 `__tlbi` 指令的完整调用链 + 关键代码。

### 11.1 Host 路径：一次 `munmap` 的完整调用链

```
用户态 munmap()
  └─ vm_munmap() → do_munmap() → unmap_region()
       └─ tlb_finish_mmu() → flush_tlb_mm_range() / flush_tlb_range()
            └─ arch/arm64 的 flush_tlb_*  ← 下面的分支点
```

分支点（`arch/arm64/kernel/tlbflush.c`）：

```c
void flush_tlb_mm(struct mm_struct *mm)
{
	if (unlikely(test_tlbi_ipi_mm()))          // ← disable_tlbflush_is 的 mm bit
		on_each_cpu_mask(mm_cpumask(mm),    // ← 目标 = 跑过该 host mm 的物理 CPU
				 ipi_flush_tlb_mm, (void *)mm, true);  // true=等全部完成
	else
		__flush_tlb_mm(mm);                 // 广播：__tlbi(aside1is) 整个 IS 域
}

static inline void ipi_flush_tlb_mm(void *arg)  // ← IPI 处理器（每个目标 CPU 上执行）
{
	struct mm_struct *mm = arg;
	local_flush_tlb_mm(mm);                     // ← dsb(nshst); __tlbi(aside1); dsb(nsh)
}
```

**三条路径同一模板**：

| 入口 | 判断 | IPI 处理器 | 本地指令 |
|---|---|---|---|
| `flush_tlb_mm(mm)` | `test_tlbi_ipi_mm()` | `ipi_flush_tlb_mm` → `local_flush_tlb_mm` | `__tlbi(aside1)`（非 IS） |
| `flush_tlb_page_nosync(vma,uaddr)` | `test_tlbi_ipi_page()` | `ipi_flush_tlb_page_nosync` → `__local_flush_tlb_page_nosync` | `__tlbi(vale1)` |
| `__flush_tlb_range(vma,start,end,…)` | `test_tlbi_ipi_range()` | `ipi_flush_tlb_range` → `__local_flush_tlb_range` | `__tlbi(vale1/vae1)` |

**粒度保持（不放大）**：三条路径各自独立、各自一个 flag bit；IPI 目标 = `mm_cpumask(mm) ∩ online`；page 在目标 CPU 只重放单个 `vale1`，range 按原 `stride` 循环重放同样条数（`ipi_flush_tlb_range` 里 `for (addr = ta_start; addr < ta_end; addr += ta_stride)`），mm 才用 `aside1`。range 超过 `MAX_TLBI_OPS * stride` 回退 `flush_tlb_mm()` 是上游原有逻辑（回退看 `mm` 位）；`flush_tlb_all()`（`vmalle1is`，全局内核映射）不在本系列内、仍广播——四个位里的 `mm` 是"地址空间级"，不是 `all`。详见 `mm-context-primer.md` §7.5。

`__flush_tlb_range` 的细节（02/10 原始实现，04/10 只是把 `disable_tlbflush_is` 换成按位判断）：

```c
void __flush_tlb_range(struct vm_area_struct *vma, unsigned long start,
		       unsigned long end, unsigned long stride, bool last_level)
{
	unsigned long asid = ASID(vma->vm_mm);
	start = round_down(start, stride);
	end = round_up(end, stride);

	if ((end - start) >= (MAX_TLBI_OPS * stride)) {   // 范围太大 → 退化成 flush_tlb_mm
		flush_tlb_mm(vma->vm_mm);
		return;
	}
	stride >>= 12;                                  // 换算成 4K 单位
	start = __TLBI_VADDR(start, asid);
	end = __TLBI_VADDR(end, asid);

	if (disable_tlbflush_is) {
		struct tlb_args ta = {
			.ta_start = start, .ta_end = end,
			.ta_stride = stride, .ta_last_level = last_level,
		};
		on_each_cpu_mask(mm_cpumask(vma->vm_mm), ipi_flush_tlb_range, &ta, true);
	} else { ... /* 广播循环：__tlbi(vale1is/vae1is) */ }
}
```

**读法**：
- 入口函数 `flush_tlb_mm/page_nosync/__flush_tlb_range` 都在 `arch/arm64/kernel/tlbflush.c`；
- **判断 → `on_each_cpu_mask(mm_cpumask(mm), ipi_flush_*, arg, true)` → 目标 CPU 跑 `ipi_flush_*` → `local_flush_*` → `__tlbi(非 IS)`**；
- `true` = 等所有 IPI 完成才返回（shootdown 语义：页表释放前必须完成）；
- 范围太大时退化成 `flush_tlb_mm`（避免软锁死）。

### 11.2 Guest 路径：同一套代码在 guest 内核里

```
guest 用户态 munmap()
  └─ guest 内核 flush_tlb_*  ← 与 host 完全相同的代码（arch/arm64/kernel/tlbflush.c）
       ├─ guest 开了 TLBI_IPI（guest cmdline disable_tlbflush_is）
       │     → on_each_cpu_mask(guest mm_cpumask, ipi_flush_*, arg, true)
       │     → 目标 vCPU 收到 guest IPI（SGI）→ local_flush_* → __tlbi(aside1/vale1/vae1)（本地）
       └─ guest 没开（广播型）
             → 发 __tlbi(aside1is/vale1is)（广播型指令）
             → 硬件看 HCR_EL2.FB：
                  FB=1（默认）→ 在 IS 域广播 → 全 host CPU 处理（噪声）
                  FB=0（kvm-arm.hcr_nofb=1）→ 只本地失效 → 其他 vCPU 漏刷（所以必须配 TLBI_IPI）
```

**guest 与 host 的差别只在"CPU 集合"**：host 的 `mm_cpumask` 是物理 CPU 集合，guest 的 `mm_cpumask` 是 vCPU 集合；guest 的 IPI 是 SGI（走 GIC 到其他 vCPU），不是 host 的 IPI。

### 11.3 KVM 的 FB 路径（`kvm_emulate.h` + `arm.c`）

```c
// 每次 vCPU 上 CPU 时调用：kvm_arch_vcpu_load(vcpu, cpu)
if (*last_ran != vcpu->vcpu_id) {                 // 原有路径：同 pCPU 换 vCPU
	kvm_call_hyp(__kvm_flush_cpu_context, vcpu);
	*last_ran = vcpu->vcpu_id;
	flushed = true;
}
/* FB 清除后，vCPU 迁到新 pCPU 也必须 nuke 上下文（否则新 pCPU 留旧翻译） */
if (unlikely(kvm_hcr_nofb) && vcpu->pre_pcpu != cpu && !flushed)
	kvm_call_hyp(__kvm_flush_cpu_context, vcpu);
```

调用链：`kvm_arch_vcpu_load()` → `kvm_call_hyp(__kvm_flush_cpu_context, vcpu)`（EL2 hyp stub，arch/arm64/kvm/hyp/ 下）→ 失效 vCPU 的上下文/EL1 翻译缓存。

### 11.4 KVM stage-2 路径（不在 25.03 内，作对照）

```
kvm_flush_remote_tlbs() / kvm_tlb_flush_vmid_range()
  → kvm_call_hyp(__kvm_tlb_flush_vmid / __kvm_tlb_flush_vmid_range)
  → __tlbi(vmalls12e1is / range)     ← VMID 广播，仍是全 IS 域
```
→ 这就是 Directed Stage-2 TLBI 系列（v4 未合并）要替换的部分。

### 11.5 代码锚点速查

| 文件 | 函数/符号 | 看什么 |
|---|---|---|
| `arch/arm64/kernel/tlbflush.c` | `disable_tlbflush_is_setup`、`test_tlbi_ipi_*`、`flush_tlb_mm/page_nosync/__flush_tlb_range`、`ipi_flush_tlb_*` | 参数解析、按位判断、分发、IPI 处理器 |
| `arch/arm64/include/asm/tlbflush.h` | `local_flush_tlb_mm`（`aside1`，nsh）vs `#else` 的 `aside1is/vale1is/vae1is`（ish） | 指令级"本地 vs 广播" |
| `arch/arm64/include/asm/mmu_context.h` | `switch_mm()` | 切 mm 时 `test_tlbi_ipi_switch()` → 清 `mm_cpumask` + `local_flush_tlb_mm` |
| `arch/arm64/kernel/smp.c`、`arch/arm64/mm/context.c` | `mm_cpumask` 维护 | "该通知谁"的位图（01/10） |
| `arch/arm64/include/asm/kvm_emulate.h` | `vcpu_reset_hcr()` | `kvm_hcr_nofb` → `&= ~HCR_FB` |
| `virt/kvm/arm/arm.c` | `early_hcr_nofb_cfg`、`kvm_arch_vcpu_load()` | `kvm-arm.hcr_nofb` 解析；vCPU 迁移时 `__kvm_flush_cpu_context` |

### 11.6 一张图串起代码路径

```mermaid
flowchart TB
  A["用户态 munmap/mprotect"] --> B["tlb_finish_mmu → flush_tlb_*"]
  B --> C{"test_tlbi_ipi_<flag>()"}
  C -- "false（默认/bit 未开）" --> D["__flush_tlb_* → __tlbi(aside1is/vale1is) 广播"]
  C -- "true（bit 已开）" --> E["on_each_cpu_mask(mm_cpumask(mm), ipi_flush_*, arg, true)"]
  E --> F["目标 CPU 上 ipi_flush_*"]
  F --> G["local_flush_* → __tlbi(aside1/vale1) + dsb(nsh)"]
  D --> H["返回"]
  G --> H
```

---

## 12. 两个关键澄清

### 12.1 改 IPI 中断处理函数了吗？——没有，只是插了回调

核对 v2 系列各补丁 `diff --git` 涉及的文件：

| 补丁 | 涉及文件 |
|---|---|
| 01/10 | `arch/arm64/kernel/smp.c`、`arch/arm64/mm/context.c` |
| 02/10 | `arch/arm64/kernel/tlbflush.c`、`include/asm/tlbflush.h`、`include/asm/mmu_context.h`、`kernel/Makefile`、`Documentation/.../kernel-parameters.txt` |
| 03/10 | `arch/arm64/Kconfig`、`mmu_context.h`、`smp.c`、`tlbflush.c`、`context.c`（只加 `#ifdef CONFIG_ARM64_TLBI_IPI`） |
| 04/10 | `tlbflush.c`、`include/asm/tlbflush.h`、`mmu_context.h`、`kernel-parameters.txt` |
| 06/10 | `tlbflush.c`、`tlbflush.h`、`kernel/Makefile` |
| 10/10 | `arch/arm64/include/asm/kvm_emulate.h`、`virt/kvm/arm/arm.c` |

**全系列都没有碰**：`arch/arm64/kernel/smp.c` 里的 IPI 处理函数（5.10 里是 `ipi_handler()` → `do_handle_IPI()`，新内核叫 `handle_IPI()`）、`arch_send_call_function_ipi_mask()`、`smp_cross_call()`，也没有任何 GIC / 中断号相关改动。

`smp.c` 在 01/10 和 03/10 里被改，只是 `secondary_start_kernel()` / `__cpu_disable()` 中的 `mm_cpumask` 维护（03/10 只是给它套 `#ifdef`）。

真正新增的 `ipi_flush_tlb_mm / ipi_flush_tlb_page_nosync / ipi_flush_tlb_range` 只是作为 `smp_call_function_many()` 的 `csd->func` **回调**，在**已有的** `IPI_CALL_FUNC` 处理路径里执行：

```
on_each_cpu_mask(mm_cpumask(mm), ipi_flush_tlb_mm, mm, true)
  → smp_call_function_many()                     ← 现成通用框架
      → arch_send_call_function_ipi_mask()       ← 现成 arm64 SGI 发送（smp_cross_call → gic_ipi_send_mask → ICC_SGI1R_EL1）
  → 目标 CPU：ipi_handler() → do_handle_IPI(IPI_CALL_FUNC)   ← 现成中断处理（未改）
      → generic_smp_call_function_interrupt()
          → flush_smp_call_function_queue(): llist_del_all(per_cpu call_single_queue)
              → csd->func(csd->info) = ipi_flush_tlb_mm(mm)   ← 本系列新增的回调
                  → local_flush_tlb_mm(mm) → __tlbi(aside1) + dsb
              → csd_unlock(csd)（放行发送方的 csd_lock_wait）
```

所以准确说法是：**复用现有的 IPI 中断处理调用链（SGI + `IPI_CALL_FUNC` + `generic_smp_call_function_single_interrupt`），只挂了一个新回调**；不改中断控制器、不改 IPI 处理函数、不加中断号。回调运行在目标 CPU 的硬中断上下文（关中断）。

**完整源码级讲解**（`on_each_cpu_mask` 的发送侧/接收侧代码、`csd_lock_wait` 如何等目标 CPU 完成、SGI 如何经 GICv3 `ICC_SGI1R_EL1` 发出）见 `mm-context-primer.md` §7.4。

### 12.2 优化范围 = Host 进程 TLB + Guest vCPU 两侧

是的，这个系列同时包含两半，但**不是同一层代码**：

| 半边 | 补丁 | 代码位置 | 影响对象 | 控制开关 |
|---|---|---|---|---|
| **Host 进程 TLB 定向失效** | 01–06/10 | `arch/arm64/kernel/tlbflush.c`、`include/asm/tlbflush.h`、`mmu_context.h`、`smp.c`、`context.c`（**通用内核核心**） | host 上所有进程（含 QEMU 的 host 用户态 mm）的 `flush_tlb_mm/page/range` 与 `switch_mm` | host 内核 `CONFIG_ARM64_TLBI_IPI` + host cmdline `disable_tlbflush_is=...` |
| **Guest vCPU 禁广播** | 10/10 | `arch/arm64/include/asm/kvm_emulate.h`、`virt/kvm/arm/arm.c`（**KVM 专属**） | guest EL1 的 TLBI/IC：清 `HCR_EL2.FB` 后不再在 IS 域广播；vCPU 换 pCPU 时 `__kvm_flush_cpu_context` 兜底 | host 内核 `CONFIG_ARM64_KVM_HCR_NOFB` + host cmdline `kvm-arm.hcr_nofb=1` |
| （guest 内定向） | 复用同一份 TLBI_IPI 代码 | guest 内核自己的 `tlbflush.c` | guest 内的 `mm_cpumask` = vCPU 集合，guest IPI = 虚拟 SGI | guest 内核 `CONFIG_ARM64_TLBI_IPI` + guest cmdline `disable_tlbflush_is=...` |
| KVM stage-2 | ❌ 不在本系列 | `__kvm_tlb_flush_vmid*` → `__tlbi(vmalls12e1is)` 仍广播 | — | Directed Stage-2 TLBI（v4 未合并） |

**一句话**：

- **`disable_tlbflush_is` + TLBI_IPI**（01–06）是**通用内核能力**：host 进程的 TLB shootdown 从"全 IS 域广播"变成"IPI 到 `mm_cpumask(mm)` + 本地失效"；guest 内核用同一套代码做 vCPU 间的定向失效（SGI）。
- **`kvm-arm.hcr_nofb` + 清 `HCR_EL2.FB`**（10）是 **KVM 侧专属**：让 guest 的广播型 TLBI 不再打到全 host CPU，配合 guest 自己的 TLBI_IPI 完成定向；代价是 vCPU 迁移到新 pCPU 时要 nuke 整个 vCPU 上下文。
- **KVM stage-2（VMID）不在其中**。

```mermaid
flowchart TB
  subgraph S1["① Host 进程 TLB 优化（01–06/10，通用内核）"]
    H1["host 进程 munmap/mprotect"] --> H2["flush_tlb_* → test_tlbi_ipi_*"]
    H2 --> H3["on_each_cpu_mask(mm_cpumask(mm), ipi_flush_*, arg, true)"]
    H3 --> H4["目标物理 CPU：local __tlbi(aside1) 本地失效"]
    H5["switch_mm + switch 位"] --> H6["清 mm_cpumask 本 CPU 位 + local_flush_tlb_mm"]
  end
  subgraph S2["② Guest vCPU 优化（10/10 KVM 专属 + guest 内核 TLBI_IPI）"]
    G1["kvm-arm.hcr_nofb=1"] --> G2["vcpu_reset_hcr: 清 HCR_EL2.FB"]
    G2 --> G3["guest EL1 广播型 TLBI 不再打到全 host"]
    G4["guest 内核 TLBI_IPI"] --> G5["guest IPI(SGI) 到 guest mm_cpumask 的 vCPU"]
    G5 --> G6["各 vCPU 本地 __tlbi"]
    G2 --> G7["vCPU 换 pCPU → kvm_arch_vcpu_load → __kvm_flush_cpu_context 兜底"]
  end
  subgraph S3["③ KVM stage-2（未覆盖）"]
    K1["__kvm_tlb_flush_vmid → vmalls12e1is 仍广播"]
  end
```

---

## 13. 25.03 实际代码形态（`openEuler-25.03` 分支 / 6.6 基线）：没有 `switch` 位

> 这一节纠正 §0–§12：那些是 1.0-LTS（4.19）10 补丁的机制；25.03 分支最终代码已被 `056f91a0c5` 重写。

### 13.1 两个提交

| 提交 | 日期 | 说明 |
|---|---|---|
| `ebfca9b4d3` | 2025-03-06 | "tlbi: Do not force the broadcasting of TLBI and ICache, and add TLB flush helpers based on IPI."（kunpeng inclusion，bugzilla #I4BLL0）— 移植 1.0-LTS 机制：`disable_tlbflush_is`（`mm`/`page`/`switch` 位）、`switch_mm` 清位 + 本地 flush、`tlbflush.c`、`new_context` 清 mask、CPU 下线清 mask |
| `056f91a0c5` | 2025-03-18 | "tlbi: fix the problem of incorrect TLB flashing"（bugzilla #IBU2Y1，Fixes `ebfca9b4d3c1`）— **重写**：删除 `disable_tlbflush_is` 参数和全部 flag（含 `switch`）；删除 `tlbflush.c`；删除 `switch_mm` 里的清位/本地 flush；删除 `new_context` 清位与 `__cpu_disable` 清位；改为 `tlbflush.h` 内联实现 + `cpumask_full` 回退 |

### 13.2 25.03 最终代码（`arch/arm64/include/asm/tlbflush.h`，`CONFIG_ARM64_TLBI_IPI` 下）

```c
static inline void flush_tlb_mm(struct mm_struct *mm)
{
	if (unlikely(cpumask_full(mm_cpumask(mm)))) {      // mask 满了 → 广播回退
		flush_tlb_mm_nosync(mm);                   // aside1is 广播
		dsb(ish);
	} else {
		on_each_cpu_mask(mm_cpumask(mm), (smp_call_func_t)local_flush_tlb_mm, mm, 1);
	}
}

static inline void flush_tlb_page(struct vm_area_struct *vma, unsigned long uaddr)
{
	...
	if (unlikely(cpumask_full(mm_cpumask(vma->vm_mm)))) {
		flush_tlb_page_nosync(vma, uaddr);         // vale1is 广播
		dsb(ish);
	} else {
		on_each_cpu_mask(mm_cpumask(vma->vm_mm), ipi_flush_tlb_page, &ta, 1);
	}
}
```

- **只有 `flush_tlb_mm` 和 `flush_tlb_page` 走 IPI**；`__flush_tlb_range_nosync` / `__flush_tlb_range` 仍用 `vale1is/vae1is`（含 ARMv8.4 TLBI RANGE 的 `__flush_tlb_range_op`）→ **range 不优化**；
- **没有 `disable_tlbflush_is` 引导参数**：`CONFIG_ARM64_TLBI_IPI=y` 即编译生效，运行时用 `cpumask_full(mm_cpumask(mm))` 在"IPI 定向"与"广播回退"之间自动选择；
- **没有 `switch` 位 / switch_mm 收缩**：
  ```c
  static inline void __switch_mm(struct mm_struct *next)
  {
  #ifdef CONFIG_ARM64_TLBI_IPI
  	unsigned int cpu = smp_processor_id();
  	cpumask_set_cpu(cpu, mm_cpumask(next));   // 只 set，不 clear prev
  #endif
  	...
  }
  static inline void switch_mm(struct mm_struct *prev, struct mm_struct *next, struct task_struct *tsk)
  {
  	if (prev != next)
  		__switch_mm(next);               // 无 clear_cpu(prev) / local_flush_tlb_mm(prev)
  	update_saved_ttbr0(tsk, next);
  }
  ```
  `new_context()` / `__cpu_disable()` 的清位也被删除 → 25.03 里 `mm_cpumask` **运行时只 set 不 clear**，随调度历史增长；满员后由 `cpumask_full` 自动回退广播兜底（范围可控性靠回退，而不是靠 switch 位收缩）。

### 13.3 开关状态（25.03 分支）

| 项 | 状态 |
|---|---|
| `arch/arm64/configs/openeuler_defconfig` | `# CONFIG_ARM64_TLBI_IPI is not set`、`# CONFIG_ARM64_KVM_HCR_NOFB is not set`（**默认未开**，需按文档 menuconfig 手动打开） |
| `arch/arm64/Kconfig` → `ARM64_TLBI_IPI` | `bool "IPI based ARM64 TLB invalidation(EXPERIMENTAL)"`，default n，help 写 "used for learning and debugging only. Please don't enable it on commercial products." |
| `arch/arm64/kvm/Kconfig` → `ARM64_KVM_HCR_NOFB` | `bool "Disable HCR_EL2.FB on kvm(EXPERIMENTAL)"` |
| `disable_tlbflush_is` 参数 | **不存在**（`switch` 位随之不存在） |
| `kvm-arm.hcr_nofb` 参数 | 仍在：`arch/arm64/kvm/arm.c` `early_param("kvm-arm.hcr_nofb", early_hcr_nofb_cfg)`；`kvm_emulate.h` 的 `vcpu_reset_hcr()` 里 `if (unlikely(kvm_hcr_nofb)) vcpu->arch.hcr_el2 &= ~HCR_FB;`；`kvm_arch_vcpu_load()` 里 `if (unlikely(kvm_hcr_nofb) && vcpu->pre_pcpu != cpu && !flushed) kvm_call_hyp(__kvm_flush_cpu_context, mmu);` |

**回答"当前这个优化有没有开 switch"**：**没有**——25.03 的最终实现没有 `switch` 位/开关；`switch` 只存在于 1.0-LTS 的 v2 系列和 6.6 上最初移植的 `ebfca9b4d3` 中，被 `056f91a0c5` 整体删除。25.03 默认 defconfig 里 `CONFIG_ARM64_TLBI_IPI` / `CONFIG_ARM64_KVM_HCR_NOFB` 也都没开，需要按 25.03 文档手动开启 + 加 `kvm-arm.hcr_nofb=1`。

### 13.4 没有 `switch` 的代价：`mm_cpumask` 单调增长，以及 IPI vs TLBI IS 的交叉点

没有 `switch` 位后，`mm_cpumask` 运行时**只 `cpumask_set_cpu` 不 `cpumask_clear_cpu`**（`new_context()`、`switch_mm()`、`__cpu_disable()` 里的清位都删了）。后果：

1. **per-mm 累积进程内所有线程的调度历史**：`mm_cpumask` 属于 mm（整个进程），不是线程；QEMU 的 IO 线程、创建/迁移阶段的任意线程只要在某物理 CPU 上跑过，bit 就留下。长期运行/多线程进程最终会在很多 CPU 上留位，趋近 `cpumask_full`。
2. **`cpumask_full` 时回退广播，不会比基线差**：
   ```c
   if (unlikely(cpumask_full(mm_cpumask(mm)))) {
       flush_tlb_mm_nosync(mm);   // aside1is 广播 = 原来的 TLBI IS
       dsb(ish);
   } else {
       on_each_cpu_mask(mm_cpumask(mm), local_flush_tlb_mm, mm, 1);
   }
   ```
   满 mask 时走的是 `aside1is` 广播，**和没开优化时的指令路径相同**（多一个 `cpumask_full` 判断），不会变成"IPI 打全机"。
3. **但在"大而不满"的区间（如 128 核里 mask 有 100 个），IPI 确实可能不如 TLBI IS**：
   - IPI 路径成本 ≈ O(k)（k = 目标 CPU 数）：发起方对 k 个 per-CPU `csd` 缓存行写/读（cache line bouncing）、发 k 个 SGI、k 个目标 CPU 各进一次 `ipi_handler` + `dsb(nshst)+aside1+dsb(nsh)` + `csd_unlock`，发起方还要 `csd_lock_wait` 等 k 个完成；
   - 广播 TLBI IS：发起方一条 `aside1is`，由互连/硬件扩散到整个 IS 域（所有 CPU 都要处理，包括无关 CPU），没有 csd 内存流量和 IPI 中断开销；
   - 交叉点：k 小（1~几个 CPU，如绑核 vCPU）→ IPI 明显优；k 大 → 广播优。**25.03 代码只判断 `cpumask_full`，没有按 `cpumask_weight` 阈值回退**，所以"大而不满"的窗口里 IPI 可能比广播更贵；而且因为从不 clear，mask 一旦沾满很多 CPU 就基本永久失去优化收益（直到 mm 销毁）。
4. **为什么 25.03 还这么改**：修复对应的 bug 是 Gitee **#IBU2Y1**（"百虚机并发，基础性能线性度>80%需求未达标"，Kunpeng 920，120 VM unixbench 线性度仅 ~48–55%，commit `056f91a0c5` "fix the problem of incorrect TLB flashing"，Fixes `ebfca9b4d3c1`）。原 `switch` 位版每次上下文切换都做 `local_flush_tlb_mm(prev)` + 清位，热路径开销/正确性风险导致回退；25.03 选择"只 set + 满则回退广播"以换稳定与性能。这也解释了 Kconfig 标 `EXPERIMENTAL` 及 "learning and debugging only" 的提示。
5. **若要继续改进**（25.03 未做）：按权重阈值选择（`cpumask_weight(mm_cpumask(mm)) >= 某个比例 * num_online_cpus()` 时广播）；或恢复安全版的 `new_context()`/ASID 回收清位、或修好 ordering 后重新引入可选的 `switch` 收缩；或在绑核 vCPU 场景下用更小粒度的跟踪。

---

## 14. Guest 的 TLBI 需要被 KVM 捕获执行吗？——不需要，KVM 不 trap

### 14.1 结论

**Guest EL1 的 TLBI 指令不被 KVM 捕获/模拟**：它就在 vCPU 所在的物理 CPU 上由硬件直接执行（和 guest 其他普通指令一样）。KVM 只在三处参与：设置 `HCR_EL2`（`HCR_FB`）、vCPU 载入/迁移时清上下文、以及 **KVM 自己改 stage-2 页表时**主动发 VMID TLBI。

### 14.2 为什么不 trap（25.03 / 6.6 代码证据）

- `arch/arm64/include/asm/kvm_arm.h` 的 `HCR_GUEST_FLAGS`（KVM 给 guest 的 `HCR_EL2` 默认值）：
  ```c
  #define HCR_GUEST_FLAGS (HCR_TSC | HCR_TSW | HCR_TWE | HCR_TWI | HCR_VM | \
                           HCR_BSU_IS | HCR_FB | HCR_TACR | \
                           HCR_AMO | HCR_SWIO | HCR_TIDCP | HCR_RW | HCR_TLOR | \
                           HCR_FMO | HCR_IMO | HCR_PTW | HCR_TID3)
  ```
  - **没有** `HCR_TTLB` / `HCR_TTLBIS` / `HCR_TTLBOS`（虽然 kvm_arm.h 里定义了这三个 trap 位，但 KVM 没设）→ guest EL1 的 TLB 维护指令不进 EL2；
  - **有 `HCR_FB`**（bit 9）→ 默认把 guest EL1 的 TLBI/IC 维护操作**广播到 Inner Shareable 域**（打到全 host CPU，噪声来源）。`kvm-arm.hcr_nofb=1` 时 `vcpu_reset_hcr()` 做 `vcpu->arch.hcr_el2 &= ~HCR_FB;` → 这些指令变为仅本地生效。
- 硬件用 **VMID（来自 `VTTBR_EL2`）+ ASID** 给 TLB 项打标签：guest EL1 的 `TLBI VAE1/ASIDE1/...` 只失效"当前 VMID 下对应 ASID/VA"的项，**不会影响 host 或其他 VM**。arm64 KVM 用硬件 stage-2 页表（不是影子页表），不需要靠 trap TLBI 来同步；所以 KVM 不必、也没有 trap 它。
- guest 内核里跑的是与 host 同一份 `arch/arm64/kernel/tlbflush.c`（或 25.03 的 `tlbflush.h` 内联）代码；guest 的 `mm_cpumask` = **vCPU 集合**（guest CPU id），IPI = **虚拟 SGI**（经 GICv3 虚拟化 / KVM vGIC 投递到目标 vCPU）。注意：**TLBI 本身不 trap，但 guest IPI（SGI）的注入由 vGIC 完成**；目标 vCPU 收到虚拟中断后在自己的 pCPU 上执行本地 `tlbi`。

### 14.3 KVM 真正参与的三件事

| KVM 动作 | 代码 | 说明 |
|---|---|---|
| 配置 `HCR_EL2.FB` | `vcpu_reset_hcr()`（kvm_emulate.h）：默认 `HCR_GUEST_FLAGS` 带 `HCR_FB`；`kvm_hcr_nofb` 时 `&= ~HCR_FB` | FB=1：guest TLBI 广播全 IS 域；FB=0：仅本地 → guest 必须靠自己的 TLBI_IPI（虚拟 SGI）通知其他 vCPU，否则漏刷 |
| vCPU 载入 / 迁移到新 pCPU 时清上下文 | `kvm_arch_vcpu_load()`（arch/arm64/kvm/arm.c L592-608）：原有 `*last_ran != vcpu_id` 路径 + 10/10 新增 `kvm_hcr_nofb && pre_pcpu != cpu && !flushed` 路径 → `kvm_call_hyp(__kvm_flush_cpu_context, mmu)` | hyp 实现（hyp/nvhe/tlb.c L229-242）：切到该 VMID 后本地执行 `__tlbi(vmalle1)` + `ic iallu` + `dsb(nsh)` + `isb()` —— 清 TLB 与 I-cache 的整个 vCPU 上下文（"nuke the whole vcpu context"） |
| **KVM 自己改 stage-2 页表**时发 VMID TLBI | hyp/nvhe/tlb.c：`__kvm_tlb_flush_vmid()` → `vmalls12e1is` + `dsb(ish)` + `isb()`；`__kvm_tlb_flush_vmid_ipa()` → `ipas2e1is` + `vmalle1is`；`__kvm_tlb_flush_vmid_range()` → `vmalle1is` | 触发场景：MMIO 缺页处理完、memslot 变更、dirty log / page aging 写保护、hugepage 拆分等。**这些是 KVM 主动发出的 stage-2 失效，不是对 guest TLBI 的 trap**；且仍是全机广播（Directed Stage-2 TLBI v4 未合并要改的就是它们） |

### 14.4 一句话总结

- **guest TLBI：不 trap** —— 硬件在 vCPU 的 pCPU 上原生执行，VMID/ASID 隔离；`HCR_EL2.FB` 决定它是"广播全 IS 域"还是"只本地"。
- **guest 要"定向"**：靠 guest 内核自己的 TLBI_IPI 发虚拟 SGI 让其他 vCPU 各自本地 `tlbi`（vGIC 负责投递 SGI）。
- **KVM 侧只做**：设/清 `HCR_FB`、vCPU 迁移时 `__kvm_flush_cpu_context` 兜底、以及 stage-2 变更时自己发 VMID TLBI（`vmalls12e1is` 广播，属 Directed Stage-2 的范围）。

### 14.5 延伸：GICv4 / GICv4.1 对 guest IPI（SGI）的支持

TLBI_IPI 在 guest 里要靠 IPI（虚拟 SGI）通知其他 vCPU。GIC 的"直通/直接注入"是**虚拟中断注入路径**的硬件加速，和 host 物理 IPI（SGI 0–15，由 GIC 直接送 CPU、host 内核 `ipi_handler()` 处理）不是一回事。

| GIC 版本 | 直接注入（direct injection）能力 | guest SGI（IPI）路径 |
|---|---|---|
| GICv3 | 无（全靠 vGIC 软件 + `ICH_LR<n>_EL2` 列表寄存器） | guest 写 `ICC_SGI1R_EL1` → trap 到 EL2 → `access_gic_sgi()`（sys_regs.c）→ `vgic_v3_dispatch_sgi()`（vgic-mmio-v3.c）逐 vCPU 找目标 → 置 pending + LR 注入 → 需要 maintenance interrupt 维护 |
| **GICv4.0** | **vLPI 直接注入**（ITS/MSI；需 `vgic_has_its(kvm)`，VFIO 转发的 MSI 映射成 vLPI 后由 GIC 直接投递，见 `vgic-v4.c`） | **没有** vSGI 直接注入：`vgic_v4_enable_vsgis()` 只在 `has_gicv4_1` 时启用 |
| **GICv4.1** | vLPI 直接注入 + **vSGI 直接注入**（`GICR_VSGIR` / `GICR_VSGIPENDR` 命令寄存器；`GICD_TYPER2.nASSGIcap` 能力、guest 置 `GICD_CTLR.nASSGIreq` 启用，即 "No Active vSGI" 模式） | guest 写 `ICC_SGI1R_EL1` **仍 trap 到 EL2**（`access_gic_sgi → vgic_v3_dispatch_sgi`），但 KVM 对 `irq->hw=true` 的 SGI 不再走 list register：调 `irq_set_irqchip_state(host_irq, PENDING, true)` → GIC 驱动写 `GICR_VSGIR`（`irq-gic-v3-its.c`：`writel_relaxed(vpe->vpe_id, base + GICR_VSGIR)` 并轮询 `GICR_VSGIPENDR.BUSY`）→ **硬件直接向目标 vPE 注入 vSGI**，无 LR/维护中断，硬件只管 pending（不维护 active 状态） |

- KVM 侧对应代码：`vgic_v4_configure_vsgis()` / `vgic_v4_enable_vsgis()` / `vgic_v4_disable_vsgis()`（`arch/arm64/kvm/vgic/vgic-v4.c` L116-206）；`GICD_CTLR.nASSGIreq` 读写协商在 `vgic-mmio-v3.c` L95/L128-140；host 驱动侧 `gic_dist_config()` 在 `GICD_TYPER2_nASSGIcap` 存在时置 `GICD_CTLR_nASSGIreq`（`irq-gic-v3.c` L1192-1195）。

### 14.6 单 vCPU 迁移场景（A → B → C → A → B）：回来时怎么处理？

**结论**：不是"给整个 VM 广播一次 TLBI"，而是 vCPU **下次在目标 pCPU 上被调度（`kvm_arch_vcpu_load`）时，在那个 pCPU 本地做一次 VMID 级全上下文失效**：`__kvm_flush_cpu_context()` → 切到该 VM 的 VMID 后执行 `__tlbi(vmalle1)` + `ic iallu` + `dsb(nsh)` + `isb()`。只影响当前 pCPU，不发 IPI、不影响其他 pCPU。

#### 触发点：`kvm_arch_vcpu_load(vcpu, cpu)`（arch/arm64/kvm/arm.c L572-608）

```c
mmu = vcpu->arch.hw_mmu;
last_ran = this_cpu_ptr(mmu->last_vcpu_ran);   // 每 pCPU 一份：该 VM 上次跑的是哪个 vCPU

if (*last_ran != vcpu->vcpu_id) {              // 分支 1：同 VM 不同 vCPU 共享过该 pCPU
	kvm_call_hyp(__kvm_flush_cpu_context, mmu);
	*last_ran = vcpu->vcpu_id;
	flushed = true;
}
#ifdef CONFIG_ARM64_KVM_HCR_NOFB
/* FB 清除后，vCPU 换到新物理 CPU 必须 nuke 上下文 */
if (unlikely(kvm_hcr_nofb) && vcpu->pre_pcpu != cpu && !flushed)   // 分支 2：本 vCPU 迁移了
	kvm_call_hyp(__kvm_flush_cpu_context, mmu);
#endif
vcpu->cpu = cpu;
```

- `vcpu->pre_pcpu`：在 `kvm_arch_vcpu_put()` 里设为 `vcpu->pre_pcpu = vcpu->cpu`（上次运行的 pCPU），初值 `-1`（virt/kvm/kvm_main.c L509）；
- 分支 1 是 KVM 原有逻辑：保证"TLB 和 I-cache 对每个 vCPU 私有"——guest 不会去清同 VM 另一个 vCPU 在同一个 pCPU 上留下的项，所以换 vCPU 时 KVM 清；
- 分支 2 是 10/10 新增：**FB=0 后 guest 的 TLBI/IC 不再广播**，本 vCPU 换到新 pCPU 时，新 pCPU 可能还留着它上次在这里跑的旧项 → 必须清。

#### 单 vCPU 的 A → B → C → A → B 逐站

| 时刻 | 进入时 `last_ran`（该 pCPU） | `pre_pcpu` | 哪个分支触发 | 动作 |
|---|---|---|---|---|
| 首次到 A | `-1` | `-1` | 分支 1（`!= v`） | A 上 `__kvm_flush_cpu_context`；`last_ran[A]=v`；put 时 `pre_pcpu=A` |
| 迁到 B | `-1` | `A` | 分支 1（`!= v`） | B 上 flush；`last_ran[B]=v`；`flushed=true` 使分支 2 跳过；put 时 `pre_pcpu=B` |
| 迁到 C | `-1` | `B` | 分支 1 | C 上 flush；`last_ran[C]=v`；put 时 `pre_pcpu=C` |
| **回到 A** | **`v`**（还是它） | `C` | 分支 1 不触发；**分支 2（`C != A`）触发** | **A 上本地 `vmalle1` + `ic iallu`，清掉 A 上次留下的旧项**；put 时 `pre_pcpu=A` |
| 再到 B | `v` | `A` | 分支 1 不触发；**分支 2 触发** | B 上本地 flush |
| 一直在同一 pCPU 重调度 | `v` | `cpu` 相同 | 都不触发 | 不需要清（上下文没换） |

#### 为什么"回来"要清、且清在目标 pCPU 而不是离开时清旧 pCPU

- guest 以为 TLB/I-cache 是它这个 vCPU 私有的；FB=0 时 guest 的本地 TLBI/IC 维护只作用于当前 pCPU。离开 pCPU 时若不清，A 上会残留该 VMID 的旧翻译/旧指令缓存；等 vCPU 再回到 A，若不处理就可能命中旧项。
- KVM 选择**延迟到 `vcpu_load` 时在目标 pCPU 本地清**：
  - 别的 VM 跑在 A 上？VMID 不同，互不干扰（硬件 VMID 标签隔离）；
  - 同 VM 的另一个 vCPU 来跑 A？分支 1（`last_ran != vcpu_id`）会清；
  - 本 vCPU 回到 A？分支 2（`pre_pcpu != cpu`）会清；
  - 所以旧 pCPU 不用主动发 IPI，正确性由"下次 load 时本地 nuke"保证。

#### `__kvm_flush_cpu_context` 到底做了什么（hyp/nvhe/tlb.c L229-242）

```c
void __kvm_flush_cpu_context(struct kvm_s2_mmu *mmu)
{
	struct tlb_inv_context cxt;

	__tlb_switch_to_guest(mmu, &cxt, false);   // 切 VTTBR_EL2 到该 VM 的 VMID
	__tlbi(vmalle1);                           // 本地（无 IS 后缀）：清当前 VMID 的全部 EL1&0 TLB 项
	asm volatile("ic iallu");                  // 本地：清全部 I-cache
	dsb(nsh);                                  // 等失效完成
	isb();
	__tlb_switch_to_host(&cxt);                // 切回 host VMID
}
```

- 是 **VMID 级**（作用于该 VM 的项，不误伤 host/其他 VM），也是 **本地**（`vmalle1` 不带 `is`，不发广播、不发 IPI）；
- 对比 KVM 自己改 stage-2 时用的 `__kvm_tlb_flush_vmid()` → `__tlbi(vmalls12e1is)` + `dsb(ish)`（全 IS 域广播，属 Directed Stage-2 要改的对象）；
- 所以回答"回来时进行 vm 级别的 tlbi？"——是"**该 VMID 在本 pCPU 的本地全刷**"，不是全机广播；而且发生在 `kvm_arch_vcpu_load`（每次 vCPU 被调度上某个 pCPU 时），不只是"回来时"。
