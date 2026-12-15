# openEuler 定向 TLBI（Targeted TLB Invalidation）方案研究

> 调研时点：2026-12
> 对象：openEuler 社区围绕 ARM64 TLB 失效的"定向化"优化（25.03 TLBi 优化特性 + OLK-6.6 的 KVM directed stage-2 / FEAT_TLBID / vTLBID / TLBI RANGE / local-only TLBI 补丁系列）。
> 目标：讲清方案的上下文（为什么做）、原理（怎么做）、上下文流程（一次 TLB 失效走哪条路）、优缺点与收益（值不值得用）。
> 来源：openEuler 官方文档、openEuler kernel 邮件列表（mailweb.openeuler.org）补丁系列、Linux/ARM 架构资料。

---

## 0. TL;DR

**"定向 TLBI"不是一个补丁，而是 openEuler 在四层上的一套组合拳：**

| 层 | 方案 | 一句话 | 状态/依赖 |
|---|---|---|---|
| **L1 可用层** | **TLBi 优化特性**（Host 关闭全域广播 + Guest 限定刷新范围） | 用 IPI 定向替代 TLBI 广播；众核多虚机下降低刷新噪声、提升 UnixBench 线性度 | openEuler 25.03 文档；`CONFIG_ARM64_TLBI_IPI` + `CONFIG_ARM64_KVM_HCR_NOFB` + `kvm-arm.hcr_nofb=1`；仅 ARM64 |
| **L2 KVM 层** | **Directed stage-2 TLB invalidation** | KVM 不再向整个 inner-shareable 域广播 VMID TLBI，只 kick 该 VM 的 vCPU，让每个 vCPU 在重入 guest 前**本地**失效自己的 stage-2 上下文 | OLK-6.6 补丁系列（v1–v4，2026）；`CONFIG_KVM_ARM_DIRECT_TLBI`（VHE-only，可运行时开关） |
| **L3 硬件层** | **FEAT_TLBID（Armv9.3）+ vTLBID** | TLB 失效可以带"域 ID"：只打到一个域内的 PE；KVM 给 guest 暴露虚拟域（vDomain），guest 的 TLBI 只到达运行其 vCPU 的物理 CPU | Armv9.3 硬件；OLK-6.6 大系列（0/29、vTLBID 0/8） |
| **L4 辅助层** | TLBI RANGE（Armv8.4）、local-only TLBI、批量/延迟 shootdown | 减少 TLBI 指令数量、厂内单核时本地失效、延迟合并刷新 | 已在/逐步进入 openEuler 内核 |

**收益数据（补丁实测）**：仅 "local-only TLBI（mm_cpumask 判定）" 一项，UnixBench 3 轮平均：**Process Creation +8.0%、Execl +7.7%、Shell Scripts +5.7%**（✅ 补丁原文）。

**一句话结论**：定向 TLBI 的本质是**把"广播给所有 PE"改成"只通知真正持有该地址空间映射的 CPU"**——软件上用 `mm_cpumask`/vCPU 追踪，硬件上用 TLBID 域。收益在众核/多虚机场景显著，代价是复杂度、硬件依赖与正确性风险。

### 0.1 一图看懂：问题 → 四层方案 → 收益

```mermaid
flowchart TB
  P["问题：TLBI 默认广播到整个 inner-shareable 域<br/>128 核/多 VM 下大量无效失效，跑分不线性"]
  P --> L1["L1 25.03 TLBi 优化（已发布）<br/>Host 关闭全域广播 + Guest 限定范围"]
  P --> L2["L2 KVM Directed Stage-2（评审中）<br/>只 kick 本 VM 的 vCPU，重入前本地失效"]
  P --> L3["L3 FEAT_TLBID（Armv9.3）<br/>TLBIP 指令带域 ID，只打域内 PE"]
  P --> L4["L4 辅助：TLBI RANGE / local-only / 批量延迟"]
  L1 --> R["收益：DVM/IPI 噪声下降<br/>众核线性度提升（local-only 实测 +5.7%~+8.0%）"]
  L2 --> R
  L3 --> R
  L4 --> R
```

### 0.2 名词速查（先扫一眼）

| 名词 | 含义 |
|---|---|
| TLBI | TLB 失效指令；默认向 inner-shareable 域广播 |
| DVM | 分布式虚拟内存：硬件传播 TLBI 的机制 |
| inner-shareable | 同一缓存一致性域内的所有 PE（通常≈全机） |
| VMID | stage-2 TLB 的地址空间标识（每个 VM 一个） |
| stage-2 | 虚拟化第二层地址翻译（guest 物理地址 → 宿主物理地址） |
| VHE | Virtualization Host Extensions（KVM 的 host 模式） |
| mm_cpumask | 记录"哪些 CPU 跑过该地址空间"的位图 |
| SMMU | ARM 的 IOMMU；VFIO 直通时共享 stage-2，依赖广播 DVM |
| pinned VMID | 被嵌套虚拟化（UMMU）借用的 VMID，不能只本地失效 |
| TLBID / vDomain | Armv9.3 的 TLBI 域 / KVM 给 guest 的虚拟域 |

---

## 1. 背景：ARM64 的 TLB 失效为什么贵

### 1.1 TLB 失效的基本模型

- CPU 用 TLB 缓存"虚拟地址 → 物理地址"的翻译；改页表后必须失效对应 TLB 项，否则会读到旧映射（数据损坏）；
- ARM64 用 **TLBI 指令**做失效；默认语义是**向 inner-shareable domain 广播**（同域所有 PE 都要处理），并可能依赖 **DVM（Distributed Virtual Memory）**机制传播；
- 失效完成后需要 **DSB** 等屏障确认完成，之后才能安全释放旧页表。

### 1.2 为什么在众核/虚拟化下变成瓶颈

- **广播成本**：128 核服务器上一次 `munmap` 的 TLB shootdown 可能要通知几十个核、跨 NUMA 互联；每个核都要处理 IPI/执行 TLBI；
- **无关通知**：一个进程/虚机只在少数 CPU 上跑过，却让**所有** CPU 失效——大量"无效劳动"；
- **虚拟化放大**：KVM 的 stage-2 TLB（用 VMID 标记）失效默认也是广播；多 VM 场景下，每次 guest 内存管理（MMU notifier）都可能向全机广播；
- **噪声与线性度**：众核上跑分（如 UnixBench 的进程创建/exec）对 TLB 刷新噪声极敏感——核越多，广播越贵，跑分越不线性。

### 1.3 关键抓手：mm_cpumask 与 vCPU 追踪

- 内核用 **`mm_cpumask(mm)`** 记录"哪些 CPU 跑过这个地址空间"——如果某 CPU 从没跑过该 mm，就没必要让它失效（Linux 文档明确这是优化点）；
- 虚拟化场景对应的是"**哪些物理 CPU 跑过该 VM 的 vCPU**"——KVM 可以用 per-vCPU 的 last-pCPU 追踪；
- 定向 TLBI 的所有方案，本质都是**把这个"应该通知谁"的集合算准，并用比广播更便宜的方式通知**。

---

## 2. 方案全景

```
                    ┌────────────────────────────────────────────┐
                    │  目标：只让"真正需要失效"的 CPU 做失效      │
                    └────────────────────────────────────────────┘
       软件定向（现有硬件）                硬件定向（新硬件）
   ┌──────────────────────────┐      ┌──────────────────────────┐
   │ L1 Host/Guest TLBi 优化   │      │ L3 FEAT_TLBID（域）      │
   │  - 关闭全域广播           │      │  - TLBI 带域 ID（TLBIP） │
   │  - mm_cpumask/IPI 定向    │      │  - 域=一组 PE            │
   ├──────────────────────────┤      │  - KVM vTLBID 虚拟域     │
   │ L2 KVM directed stage-2   │      └──────────────────────────┘
   │  - 只 kick 本 VM 的 vCPU  │
   │  - vCPU 重入前本地失效    │      ┌──────────────────────────┐
   └──────────────────────────┘      │ L4 辅助：RANGE/local/批量│
                                     └──────────────────────────┘
```

- **L1/L2 是"软件定向"**：不需要新硬件，靠"算准目标集合 + 用 IPI/本地失效"替代广播；
- **L3 是"硬件定向"**：Armv9.3 的 TLBID 让失效指令自带域 ID，硬件只通知域内 PE；
- **L4 是"减少失效次数/范围"**：RANGE 批量、local-only、延迟合并。

---

## 3. 方案 A：openEuler 25.03 的 TLBi 优化（Host/Guest）

### 3.1 官方描述（✅ 文档原文）

> "本特性通过在 HostOS 中关闭 TLBi 指令的全域广播，以及在 GuestOS 中将 TLB 的 tlb 刷新范围限定在该虚机进程执行过的 CPU 上，优化了 TLB 的广播范围，从而在众核多虚机场景下，降低 TLB 刷新低噪，有效提升 unixbench 的跑分线性度。"

### 3.2 原理拆解

1. **HostOS 侧：关闭 TLBi 全域广播**
   - 把"一条 TLBI 广播给整个 inner-shareable 域"改成"**IPI 定向通知**"：只给 `mm_cpumask`（或 VM 的 vCPU 集合）里的 CPU 发 IPI，让它们在本地执行失效；
   - 对应内核配置 `CONFIG_ARM64_TLBI_IPI`（IPI-based TLB invalidation）。
2. **GuestOS 侧：限定刷新范围**
   - Guest 内核同样启用 IPI 定向失效，只向"跑过该 mm/进程的 vCPU"发通知；
   - 配合 KVM 的 `CONFIG_ARM64_KVM_HCR_NOFB` 与启动参数 `kvm-arm.hcr_nofb=1`：让 guest 的 TLBI 不强制广播（NOFB = no-force-broadcast，具体 HCR_EL2 位语义以补丁/硬件手册为准，⚠️）；
   - 效果：guest 内部的 TLB 维护不再"穿透"成全机广播。
3. **组合效果**：Host 和 Guest 两层都"只通知该通知的核"，众核 + 多虚机场景下 TLB 噪声显著下降。

### 3.3 上下文流程（Host 侧一次 TLB 失效）

```
进程 A 修改页表（munmap/mprotect）
        │
        ▼
flush_tlb_*()  ← 计算失效范围（地址/页数）
        │
        ├── 本 CPU 是否跑过该 mm？→ 本地 TLBI
        │
        ├── mm_cpumask 里还有哪些 CPU？→ 逐个 IPI（而不是广播 TLBI）
        │        │
        │        ▼
        │   目标 CPU：本地 TLBI + DSB，回 ack
        │
        ▼
等待所有目标完成（IPI ack / DSB），然后才允许释放旧页表
```

```mermaid
flowchart TB
  A["进程改页表<br/>（munmap / mprotect）"] --> B["flush_tlb_*()<br/>计算失效范围"]
  B --> C{"除本 CPU 外<br/>mm_cpumask 里还有 CPU？"}
  C -- "没有" --> D["本地 TLBI（L4 local-only）"]
  C -- "有" --> E{"硬件支持 TLBID？"}
  E -- "是" --> F["TLBIP 带域 ID<br/>只通知域内 CPU（L3）"]
  E -- "否" --> G["IPI 定向通知<br/>逐个目标 CPU（L1）"]
  D --> H["DSB 完成 → 可释放旧页表"]
  F --> H
  G --> H
```

### 3.4 启用方式（✅ 文档原文）

```bash
# 1) 内核配置
make openeuler_defconfig
# make menuconfig 打开：
#   CONFIG_ARM64_TLBI_IPI=y
#   CONFIG_ARM64_KVM_HCR_NOFB=y
# 2) 启动参数（/etc/default/grub 的 GRUB_CMDLINE_LINUX 追加）
kvm-arm.hcr_nofb=1
# 3) 更新 grub 并重启；验证：
zcat /proc/config.gz | grep CONFIG_ARM64_TLBI_IPI      # =y
zcat /proc/config.gz | grep CONFIG_ARM64_KVM_HCR_NOFB  # =y
cat /proc/cmdline                                      # 含 kvm-arm.hcr_nofb=1
```

### 3.5 约束

- **仅 ARM64**；
- 依赖内核配置 + 启动参数（漏一个就不生效）；
- Guest 侧要生效，Guest 内核也需是支持该特性的 openEuler 内核（⚠️ 版本组合需验证）。

---

## 4. 方案 B：KVM directed stage-2 TLB invalidation（OLK-6.6 补丁系列）

### 4.1 问题

KVM 修改 guest 的 stage-2 页表（MMU notifier：host munmap/mprotect、页迁移等）后，要失效 guest 的 stage-2 TLB。默认做法是**向整个 inner-shareable 域广播 VMID TLBI**——即使这台 VM 只在 2 个物理核上跑，也会打扰全机。

### 4.2 原理（✅ 补丁 cover letter）

> "This series replaces KVM's broadcast stage-2 TLB invalidation with a directed one: instead of a TLBI over the whole inner-shareable domain, KVM kicks only the vCPUs of the VM via KVM_REQ_TLB_FLUSH and lets each of them locally invalidate its own stage-2 context before re-entering the guest."

关键机制：

1. **专用请求**：`KVM_REQ_TLB_FLUSH` → arm64 专用 `KVM_REQ_DIRECT_TLBI`（WAIT | NO_WAKEUP）；
2. **路由判定**：`kvm_direct_tlbi_available()` 在调用点一次性决定"走定向还是广播"；
3. **本地失效原语**：新增"非共享 VMID TLB 失效"——在**当前 pCPU** 上本地失效该 VM 的 stage-2 上下文，而不是广播；
4. **last-pCPU 追踪**：每个 vCPU 记录最后运行的物理 CPU（KABI 扩展）；
5. **请求机制**：标记 VM 的所有 vCPU；正在 guest 里跑的 vCPU 被 kick 出来，在**重入 guest 前**执行本地失效；不在运行的 vCPU 下次进入时处理；
6. **range 合并**：把多个失效范围合并成 bounding box；超过 `MAX_TLBI_RANGE_PAGES` 时回退整 VMID（与广播路径对齐）；
7. **迁移**：vCPU 迁移时本地 flush（防止新 pCPU 上残留旧映射）；
8. **排除项**：Realm VM（CCA）、pinned VMID（VFIO/UMMU 借用 VMID 的嵌套域）；首次 VFIO 设备分配时广播一次，关闭"路由检查竞态"；
9. **运行时开关**：`CONFIG_KVM_ARM_DIRECT_TLBI`（仅 VHE；knob `kvm_direct_tlbi`）；开关顺序有讲究——**打开时先武装全局 gate 再允许定向 flush；关闭时先停定向、广播所有 VM、最后清 gate**。

### 4.3 上下文流程（KVM stage-2 失效）

```
Host 修改 guest 内存映射（MMU notifier）
        │
        ▼
KVM 更新 stage-2 页表（DSB ISHST 发布）
        │
        ▼
kvm_flush_remote_tlbs()  /  kvm_tlb_flush_vmid_range()
        │
        ├─ kvm_direct_tlbi_available()? ──否──► 广播 VMID TLBI（回退路径）
        │       是
        ▼
标记该 VM 所有 vCPU：KVM_REQ_DIRECT_TLBI（WAIT|NO_WAKEUP）
        │
        ├─ vCPU 正在 guest 运行 → kick（IPI），退出到 host
        │
        ▼
vCPU 重入 guest 前：本地执行"非共享 VMID TLBI"（当前 pCPU）
        │
        ▼
DSB 完成 → 重入 guest
```

**正确性要点**：页表更新必须先发布（DSB ISHST），失效必须覆盖所有曾在该 VM stage-2 下运行过的 pCPU（last-pCPU 追踪 + 迁移 flush），且在释放旧页表前完成——这套机制用"vCPU 重入前本地失效"保证"任何再次使用该 stage-2 的 CPU 都先看到有效映射"。

### 4.4 与广播的差异

| 维度 | 广播 TLBI | Directed（openEuler） |
|---|---|---|
| 通知范围 | 整个 inner-shareable 域 | 仅该 VM 的 vCPU 所在 pCPU |
| 开销 | 与核数/VM 数相关，噪声大 | 与 VM 的活动 pCPU 数相关 |
| 复杂度 | 低 | 高（请求路由、last-pCPU、迁移、回退） |
| 风险 | 较低 | 漏失效=数据损坏；需要严格的同步语义 |
| 适用 | 通用 | 众核/多 VM、VHE 环境 |

---

## 5. 方案 C：FEAT_TLBID（Armv9.3 TLBI Domains）+ vTLBID

### 5.1 硬件概念（✅ 补丁描述）

- **TLBI 域（TLBI Domain）**：一组 PE 的集合，每个域有域 ID；
- **TLBIP 指令**：带域 ID 的 TLB 失效指令——**只通知域内的 PE**；
- **SYSINSTR128**：128 位系统指令支持；
- `TLBIDIDR_EL1`（域数量等信息）、`VTLBID(n)_EL2`（虚拟域寄存器）；
- **DVMBM 与 TLBID 互斥**（补丁明确："Because DVMBM and TLBID are mutually exclusive"；DVMBM 只限制 S1 广播域）。

### 5.2 内核侧（OLK-6.6 FEAT_TLBID 系列，0/29）

- 检测：`SYSINSTR128`、`TLBID` cpufeature；`ID_AA64MMFR4_EL1` 处理；
- **追踪"任务跑过哪些 CPU"**，构造域映射；`get_domain_cpumask()`；
- **`flush_tlb_mm()` 用 TLBID**：当 mm 只在部分 CPU 上活跃时，只失效相关 CPU（✅ 补丁标题："Optimize flush_tlb_mm() by using TLBID"）；
- `flush_tlb_range()` / `flush_tlb_page()` 用 **TLBIP**（带域 ID）；
- ACPI TLBI Domains：从 ACPI 表发现平台域拓扑（`drivers/acpi/arm64/tlbid.c`）；
- `arch/arm64/mm/tlbidomain.c`（~371 行）+ 自测（test_tlbidomain.c）。

### 5.3 KVM 侧（vTLBID，0/8）

- Guest 可以把 TLB 失效**限定到虚拟域（vDomain）**；
- 新能力：`KVM_CAP_ARM_TLBIDOMAIN`；VM ioctl `KVM_ARM_GET_VDOMAIN_NUM`；per-vCPU ioctl `KVM_ARM_VCPU_SET_VDOMAIN`（vDomain 位图）；
- KVM 维护"vDomain → 运行其成员 vCPU 的物理 CPU"映射，并在**每次 vCPU load 时重编程 `VTLBID(n)_EL2`**；
- 效果：guest 发出的、带 vDomain ID 的 TLBI **只到达当前运行该 vDomain 成员 vCPU 的物理 CPU**；
- 优化：**domain map 未变化时跳过 TLB 失效与 vCPU IPI**（✅ 补丁标题）。

### 5.4 上下文流程（vTLBID）

```
Guest 创建虚拟域 vDomain（vCPU 分组）
        │  KVM_ARM_VCPU_SET_VDOMAIN（位图）
        ▼
KVM：维护 vDomain → 物理 CPU 映射
        │
        ▼
vCPU 调度进入（vCPU load）
        │  重编程 VTLBID(n)_EL2 = 本 vDomain 的域 ID
        ▼
Guest 内 TLBI（带 vDomain ID）
        │  硬件只通知"域内 PE"
        ▼
仅运行该 vDomain vCPU 的物理 CPU 执行失效
```

```mermaid
sequenceDiagram
  autonumber
  participant G as Guest 内核
  participant K as KVM
  participant H as 物理 CPU（PE）
  G->>K: KVM_ARM_VCPU_SET_VDOMAIN（vDomain 位图）
  K->>K: 维护 vDomain → pCPU 映射
  K->>H: vCPU load 时重编程 VTLBID(n)_EL2
  G->>H: TLBI（带 vDomain ID）
  H-->>H: 只通知域内 PE（运行该 vDomain vCPU 的 pCPU）
```

### 5.5 依赖与限制

- **Armv9.3+ 硬件**（鲲鹏 920 是 Armv8.2，**不适用**；适合新一代服务器芯片——⚠️ 具体型号以厂商为准）；
- 与 DVMBM 互斥；
- 域拓扑需要平台/ACPI 配合（域数量、成员关系）；
- KVM 侧需要 vTLBID 支持（guest 内核与 KVM 版本匹配）。

---

## 6. 方案 D：辅助优化（RANGE / local-only / 批量延迟）

### 6.1 TLBI RANGE（Armv8.4-TLBI）

- 范围失效指令：一次失效一段地址范围（带 scale 粒度），减少 TLBI 指令数量；
- `CONFIG_ARM64_TLB_RANGE`（✅ 补丁："Use the TLBI RANGE feature in arm64"、"enable tlbi range instructions"）；
- 与定向方案正交：先缩小"给谁"，再减少"发多少条"。

### 6.2 Local-only TLBI（mm_cpumask 判定，✅ 补丁 + 数据）

- 无条件启用 `mm_cpumask` 追踪，使 mask 在没有 FEAT_TLBID 的系统上也可用；
- `flush_tlb_begin()`：若 mask 里没有其他 CPU → **本地 TLBI**，不发 DVM 广播；
- 顺序保证：关中断 + `DSB ISHST` 发布页表更新；
- **UnixBench（3 轮平均）：Process Creation +8.0%、Execl +7.7%、Shell Scripts +5.7%**（✅ 补丁原文）。

### 6.3 批量/延迟 TLB shootdown

- 页回收/迁移场景下把多次失效合并/延迟（OLK-5.10 补丁："support batched/deferred tlb shootdown during page reclamation/migration"）；
- 减少 IPI 次数与等待时间。

---

## 7. 上下文流程总图（把四层串起来）

```
用户态                    内核（Host）                      KVM / Guest
──────                    ───────────                      ───────────
mmap/munmap/mprotect ──► 修改页表
                          │
                          ├─ 本 CPU 跑过该 mm? → 本地 TLBI（L4）
                          ├─ 其他 CPU? → IPI 定向（L1）或 TLBID 域（L3）
                          │
                          └─ 页表释放前等待完成（DSB/ack）
                                                    │
   guest 内存管理 ◄────────────────────────────────┘
        │
        ▼
   KVM 更新 stage-2 ──► directed：kick 本 VM vCPU（L2）→ 各 vCPU 重入前本地失效
        │                 broadcast：广播 VMID TLBI（回退）
        ▼
   guest 内部 TLBI（L3 vTLBID：只打到域内 pCPU）
```

---

## 8. 优缺点与收益分析

### 8.1 收益

| 收益 | 说明 | 证据 |
|---|---|---|
| **减少广播噪声** | 只通知真正相关的 CPU，众核上 DVM/IPI 大幅减少 | 25.03 文档：提升 UnixBench 线性度 ✅ |
| **多虚机场景提升** | KVM stage-2 定向失效，减少 VM 间干扰 | OLK-6.6 directed series ✅ |
| **进程创建/exec 类负载提升** | local-only TLBI：UnixBench +5.7%~+8.0% | 补丁实测 ✅ |
| **guest 内 TLB 维护更轻** | vTLBID 让 guest TLBI 只达域内 pCPU | vTLBID 系列 ✅ |
| **可回退/可开关** | 定向路径有广播回退、运行时开关、排除 Realm/VFIO 场景 | 补丁设计 ✅ |

### 8.2 成本与风险

| 风险 | 说明 | 缓解 |
|---|---|---|
| **正确性** | 漏失效 → 旧映射被使用 → 数据损坏 | last-pCPU 追踪、迁移 flush、DSB 顺序、vCPU 重入前失效 |
| **硬件依赖** | TLBID 需 Armv9.3；鲲鹏 920 等旧芯片只能用 L1/L2 软件定向 | 分层方案：老硬件用 IPI 定向，新硬件用 TLBID |
| **复杂度** | mm_cpumask/lazy TLB/range 合并/请求路由/开关顺序 | 补丁系列严格拆分；回退路径 |
| **配置依赖** | 需要内核配置 + 启动参数（漏一个不生效） | 文档提供验证步骤 |
| **排除场景** | Realm VM、pinned VMID/VFIO、DVMBM 与 TLBID 互斥 | 补丁显式排除并广播兜底 |
| **非 upstream** | openEuler 自有补丁，可移植性/维护成本 | 关注 upstream 对应方案（如 x86 的 RAR/INVLPGB、Arm 的 TLBI 优化） |

### 8.3 适用/不适用

- **适用**：ARM64 众核服务器、多虚机/多进程负载、UnixBench/进程创建/数据库类对 TLB 噪声敏感的负载；
- **不适用/收益有限**：单核/低核数、单 VM 独占全机（定向≈广播）、硬件不支持 TLBID 且无法用 IPI 定向的场景。

---

## 9. 一句话总结

**openEuler 的定向 TLBI = "算准该通知谁"（mm_cpumask / vCPU 追踪）+ "用比广播便宜的方式通知"（IPI / 本地失效 / TLBID 域）。** 25.03 的 Host/Guest TLBi 优化是"今天就能用"的软件定向；KVM directed stage-2 与 FEAT_TLBID/vTLBID 是"把定向做到 stage-2 和硬件域"的进阶；TLBI RANGE/local-only 是"少发几条、能本地就本地"的辅助。收益在众核/多虚机场景显著（实测 +5.7%~+8.0% 级），代价是复杂度与硬件依赖。

---

## 10. 参考来源

- openEuler 25.03 文档 · TLBi优化（含配置与验证步骤）：https://docs.openeuler.org/zh/docs/25.03/server/performance/tlbi/tlbi-optimization-feature-usage-guide.html （✅）
- OLK-6.6 · KVM: arm64: Directed stage-2 TLB invalidation（v4 0/9，2026-12）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/HKUMJGBAWVSHBGAUKBTVTL7MQAIW3J2W/ （✅）
- OLK-6.6 · Add support for FEAT_TLBID（00/29，2026-09）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/6R2WPCV4NOYDKDS24STBTRHBRMIJPRN4/ （✅）
- OLK-6.6 · Add support for vTLBID（0/8，2026-10）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/CRQWCGGBHPECGVS7PJ5ORK3XG2FB2HQD/ （✅）
- OLK-6.6 · arm64: tlbflush: Optimize flush_tlb_mm() by using TLBID（0/6，2026-04）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/7JKBJYHMRJQ6J4YACTTK75FTSMFYQ6TS/ （✅）
- OLK-6.6 · arm64: tlb: Enable local TLBI on systems without FEAT_TLBID（2026-10，含 UnixBench 数据）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/6XKS67ADWMWUIAKNXAVLCSNLXJLZEFUB/ （✅）
- Armv8.4-TLBI RANGE 补丁：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/message/MB3764NL423DQWR7C2RIEZTKAZVXTRCE/ （✅）
- Linux 核心文档（TLB/cache 刷新、mm_cpumask）：https://docs.kernel.org/core-api/cachetlb.html （✅）
- 相关上游讨论（ARM64 TLB flush 广播与 IPI）：linux-arm-kernel / LKML 历史邮件（⚠️ 背景参考）
