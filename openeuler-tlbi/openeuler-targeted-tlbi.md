# openEuler 定向 TLBI 特性谱系：逐特性的上库状态、流程角色与互斥关系

> 说明：openEuler 的"定向 TLBI"不是单个特性，而是 **7 个相关特性/补丁**的集合。本文按"特性"逐个讲，每个都回答四个问题：
> **是什么 → 上库状态（upstream / openEuler / 补丁系列 vN）→ 在核心业务流程中怎么用 → 和谁互斥/依赖。**
> 状态口径：
> - **✅ upstream**：已进入 Linux 主线；
> - **✅ openEuler**：仅 openEuler 内核树（OLK），已合入/随发行版发布；
> - **🟡 补丁系列**：邮件列表评审中（标注版本与日期）；
> - **⚠️ 待核实**：文档未明确或需按具体版本/硬件确认。

---

## 0. 特性总览（先看这一张表）

| # | 特性 | 配置 / 参数 | 上库状态 | 作用域 | 核心作用 | 互斥 / 依赖 |
|---|---|---|---|---|---|---|
| 1 | **TLBI RANGE** | `CONFIG_ARM64_TLB_RANGE` | ✅ upstream（2020 合入，约 v5.9；stable 回移 4.14.326+） | host/guest mm | 范围失效指令，减少 TLBI 条数 | 与所有特性正交 |
| 2 | **TLBI_IPI** | `CONFIG_ARM64_TLBI_IPI`；`disable_tlbflush_is=` | ✅ openEuler（OLK-1.0-LTS 起，约 2021） | host/guest mm | 用 IPI 定向替代广播 | 与 TLBID 是"同一路径二选一"的机制 |
| 3 | **HCR_NOFB** | `CONFIG_ARM64_KVM_HCR_NOFB`；`kvm-arm.hcr_nofb=1` | ✅ openEuler 25.03 已发布特性 | KVM / guest TLBI | guest TLBI 不被强制广播 | **依赖 #2 配套使用** |
| 4 | **DVMBM** | `kvm-arm.dvmbm_enabled=1`（HiSi） | ✅ openEuler（HiSi，2022 起；2026 运行时开关统一） | KVM（S1 广播域） | HiSi 的 DVM 广播优化 | **与 TLBID 互斥** |
| 5 | **Local-only TLBI** | 无独立配置（`mm_cpumask` 无条件维护） | 🟡 openEuler PR（2026-10-30，atomgit #10207） | host mm | 无其他 CPU 时本地失效 | 与所有特性正交 |
| 6 | **Directed Stage-2 TLBI** | `CONFIG_KVM_ARM_DIRECT_TLBI`；`kvm_direct_tlbi` | 🟡 openEuler 补丁系列 **v4**（2026-12-10，未合并，默认 n，EXPERIMENTAL） | KVM stage-2 | 只 kick 本 VM vCPU，重入前本地失效 | 场景排除：VFIO / Realm / pinned VMID / nVHE；与 DVMBM 不冲突（v3 起）；与 TLBID 独立 |
| 7 | **FEAT_TLBID（+vTLBID）** | `CONFIG_ARM64_TLBID`；`KVM_CAP_ARM_TLBIDOMAIN` | 🟡 upstream **RFC 00/12**（2026-10-01）；openEuler 0/29 + vTLBID 0/8（未合并） | host/guest/KVM | 硬件域定向（TLBIP 带域 ID） | **与 DVMBM 互斥**；依赖 Armv9.x 硬件（⚠️ 版本标注 9.3/9.7 需核实） |

> 一句话逻辑：**#1 减少"发多少条"，#2/#5 决定"给谁发"（软件），#3 管"guest 别强制广播"，#4 是 HiSi 的广播优化，#6 把定向做到 KVM stage-2，#7 用硬件域做到最彻底。**

---

## 1. 背景：为什么 TLB 失效要"定向"

- TLB 缓存"虚拟地址 → 物理地址"；改页表后必须失效对应项，否则读到旧映射（数据损坏）。
- ARM64 的 TLBI 默认**向 inner-shareable 域广播**（同域所有 PE 处理），依赖 **DVM** 传播，完成后要 **DSB** 确认。
- 128 核 / 多 VM 下：一个进程或虚机只在少数 CPU 上跑过，却让全机失效——**大量无效通知**，表现为 TLB 噪音、跑分不线性。
- 定向的三条实现路线：
  1. **软件 IPI**（#2/#5）：算准 `mm_cpumask`，用 IPI 通知目标 CPU 本地失效；
  2. **KVM 请求**（#6）：只 kick 本 VM 的 vCPU，重入前本地失效；
  3. **硬件域**（#7）：TLBIP 指令带域 ID，硬件只通知域内 PE。
- #1 是"少发几条"，#3/#4 是"控制广播行为"，正交于上面三条路线。

---

## 2. 逐特性详解

### 2.1 TLBI RANGE（#1）

| 项 | 内容 |
|---|---|
| **是什么** | Armv8.4-TLBI 的范围失效指令：一次失效一段地址范围（带 scale 粒度） |
| **上库状态** | ✅ **upstream**：2020 年合入主线（约 v5.9），stable 回移到 4.14.326+（⚠️ 版本号以 git 为准）；openEuler 默认包含 |
| **核心流程中的作用** | `flush_tlb_range()` / `flush_tlb_page()` 用 TLBI RANGE 指令减少指令条数；KVM 收集 dirty bitmap 后的 flush 也依赖它（2024 年还有针对其操作数的修复补丁） |
| **互斥/依赖** | 无；与所有特性正交 |
| **收益** | 大范围/连续地址的失效指令数下降；稀疏范围受 scale 粒度限制，仍需多次 |
| **风险** | 低（上游成熟） |

### 2.2 TLBI_IPI（#2）

| 项 | 内容 |
|---|---|
| **是什么** | 用 **IPI** 通知 `mm_cpumask` 中的目标 CPU 做本地失效，替代"广播 TLBI" |
| **上库状态** | ✅ **openEuler-only**：openEuler-1.0-LTS 起（约 2021，含 `openeuler_defconfig` 使能）；**不在 upstream**（上游有类似讨论但未以此形式合入）。10 补丁系列 v2（2021-12-20），补丁清单与链接见 `openeuler-tlbi-2503-patches.md` |
| **核心流程中的作用** | `flush_tlb_*` 走 IPI 路径；`disable_tlbflush_is=[page,range,switch,]mm` 可控制哪些 flush 用 IPI；是 25.03 TLBi 优化的 host 侧基础 |
| **互斥/依赖** | 与 **FEAT_TLBID** 是同一"定向"位置的两套机制：硬件支持 TLBID 时优先 TLBID，否则用 IPI（代码层"二选一"，不是冲突）；与 DVMBM 无直接冲突 |
| **收益** | 广播噪声下降；目标 CPU 少时开销小 |
| **风险** | IPI 有中断/延迟成本；目标 CPU 多时收益下降；需要 `mm_cpumask` 准确 |

### 2.3 HCR_NOFB（#3）

| 项 | 内容 |
|---|---|
| **是什么** | 关闭 **HCR_EL2.FB（Force Broadcast）** 位（ARM DDI 0487G.a：FB 会让 EL1 的 TLBI/IC 指令在 Inner Shareable 域广播；Kunpeng 920 的 128 核在同一 IS 域），让 guest 的 TLBI 不被强制广播；配合 #2 使用（补丁 10/10 原文） |
| **上库状态** | ✅ **openEuler 25.03 已发布特性**（文档 + 内核配置 + 启动参数）；**不在 upstream** |
| **核心流程中的作用** | guest 内部 TLBI → 不强制广播 → 由 guest 的 TLBI_IPI 限定刷新范围（25.03 特性的 Guest 侧） |
| **互斥/依赖** | **依赖 #2**（配套）；与 TLBID 的关系需核实（⚠️ 硬件支持 TLBID 时可能优先 TLBID） |
| **收益** | guest 侧 TLB 噪声下降；众核多虚机跑分线性度提升 |
| **风险** | 配置组合严格（漏一个参数不生效）；HCR_EL2 位语义以补丁/硬件手册为准（⚠️） |

### 2.4 DVMBM（#4）

| 项 | 内容 |
|---|---|
| **是什么** | **HiSilicon（鲲鹏）平台**的 DVM 广播优化能力；KVM 探测并配置（限制 S1 广播域） |
| **上库状态** | ✅ **openEuler-only（HiSi）**：openEuler-5.10 起（2022，"Probe and configure DVMBM capability on HiSi CPUs"）；2026 年统一运行时开关（`tlbi_dvmbm_enable` / `kvm-arm.dvmbm_enabled`） |
| **核心流程中的作用** | 影响 KVM 的 DVM 广播行为（S1 广播域）；与 stage-2 定向失效无冲突（v3 起明确只限制 S1） |
| **互斥/依赖** | **与 TLBID 互斥**（vTLBID 补丁原文："Because DVMBM and TLBID are mutually exclusive"）；非 HiSi 平台无意义 |
| **收益** | HiSi 平台广播开销下降 |
| **风险** | 平台绑定；与 TLBID 不能同时用 |

### 2.5 Local-only TLBI（#5）

| 项 | 内容 |
|---|---|
| **是什么** | 无条件维护 `mm_cpumask`；若除本 CPU 外没有其他 CPU 跑过该 mm → **本地 TLBI**，不发 DVM 广播 |
| **上库状态** | 🟡 **openEuler PR**：2026-10-30 补丁（bugzilla atomgit #10207），已转 PR；**不在 upstream** |
| **核心流程中的作用** | `flush_tlb_begin()` 判定 scope：无其他 CPU → 本地失效（关中断 + `DSB ISHST` 发布页表更新）；没有 TLBID 也能用 |
| **互斥/依赖** | 无；与所有特性正交（是"最小范围"的快路径） |
| **收益** | **UnixBench 3 轮平均：Process Creation +8.0%、Execl +7.7%、Shell Scripts +5.7%**（补丁原文） |
| **风险** | 低；依赖 `mm_cpumask` 准确性（lazy TLB 维护） |

### 2.6 KVM Directed Stage-2 TLBI（#6）

| 项 | 内容 |
|---|---|
| **是什么** | KVM 的 stage-2 TLB 失效不再广播 VMID TLBI，只 kick **本 VM 的 vCPU**，每个 vCPU 在重入 guest 前**本地**失效自己的 stage-2 上下文 |
| **上库状态** | 🟡 **openEuler 补丁系列，未合并**：OLK-6.6 v1→v4（v4 2026-12-10）；`CONFIG_KVM_ARM_DIRECT_TLBI` 默认 n、EXPERIMENTAL，且最后一个补丁在 `openeuler_defconfig` 里显式关闭 |
| **核心流程中的作用** | MMU notifier → stage-2 更新（DSB ISHST）→ `KVM_REQ_DIRECT_TLBI`（WAIT\|NO_WAKEUP）→ kick 运行中的 vCPU → 重入前本地非共享 VMID TLBI；range 合并/回退整 VMID；迁移时本地 flush |
| **互斥/排除** | **场景排除**：VFIO 直通（SMMU 依赖广播 DVM）、pinned VMID（UMMU 嵌套）、Realm VM（CCA）、nVHE；**与 DVMBM 不冲突**（v3 移除排除）；**与 TLBID 独立**（v4 恢复 baseline 路径） |
| **收益** | 多 VM/众核场景 DVM/广播噪声显著下降 |
| **风险** | 正确性要求高（漏失效=数据损坏）；复杂度高；未合并、默认 off |

> 详细设计、v1→v4 演进与验证步骤见同目录 **`openeuler-direct-tlbi-kvm.md`**。

### 2.7 FEAT_TLBID + vTLBID（#7）

| 项 | 内容 |
|---|---|
| **是什么** | Armv9.x 的 **TLBI 域（TLBI Domain）**：TLBIP 指令带域 ID，只通知域内 PE；KVM 用 **vTLBID** 给 guest 暴露虚拟域（vDomain） |
| **上库状态** | 🟡 **upstream RFC 00/12**（Kristina Martšenko, Arm，2026-10-01，未合并）；🟡 **openEuler**：FEAT_TLBID 0/29（2026-09-30）+ vTLBID 0/8（2026-10-14）+ QEMU virt TLBI domain 0/4（配套，均未合并） |
| **核心流程中的作用** | host：`flush_tlb_mm()`/`range()`/`page()` 用 TLBIP 按域失效；KVM：维护 vDomain→pCPU 映射，vCPU load 时重编程 `VTLBID(n)_EL2`，guest 的 TLBI 只达域内 pCPU；域映射不变时跳过 IPI |
| **互斥/依赖** | **与 DVMBM 互斥**；依赖 Armv9.x 硬件（⚠️ 资料标注 9.3 / 9.7 不一致，以 Arm 架构手册为准）；与 directed stage-2 独立 |
| **收益** | 硬件级定向，最彻底；domain map 不变时零 IPI |
| **风险** | 硬件依赖强（鲲鹏 920 是 Armv8.2，不适用）；生态早期；与 DVMBM 不能同时用 |

---

## 3. 核心业务流程：特性如何协同

### 3.1 Host 进程 mm 失效（方向：越靠上越优先）

```mermaid
flowchart TB
  A["进程改页表<br/>（munmap / mprotect）"] --> B["flush_tlb_*()<br/>计算失效范围"]
  B --> R["TLBI RANGE（#1）<br/>减少指令条数"]
  B --> C{"除本 CPU 外<br/>mm_cpumask 里还有 CPU？"}
  C -- "没有" --> D["Local-only TLBI（#5）<br/>本地失效"]
  C -- "有" --> E{"硬件支持 TLBID？"}
  E -- "是" --> F["TLBIP 带域 ID（#7）<br/>只通知域内 CPU"]
  E -- "否" --> G["TLBI_IPI（#2）<br/>IPI 定向目标 CPU"]
  D --> H["DSB 完成 → 可释放旧页表"]
  F --> H
  G --> H
```

### 3.2 KVM stage-2 失效

```mermaid
sequenceDiagram
  autonumber
  participant OS as Host 内核
  participant K as KVM
  participant V as vCPU（guest 运行中）
  participant P as 物理 CPU
  OS->>K: MMU notifier（munmap / mprotect / 迁移）
  K->>K: 更新 stage-2 + DSB ISHST
  K->>K: 判定 kvm_direct_tlbi_available()（#6）
  alt 定向可用
    K->>V: KVM_REQ_DIRECT_TLBI + IPI kick
    V->>P: 退出 guest
    P->>P: 本地非共享 VMID TLBI + DSB
    V->>P: 重入 guest
  else 不可用（VFIO / Realm / pinned / 开关关）
    K->>P: 广播 VMID TLBI（回退）
  end
  Note over K: DVMBM（#4，HiSi）影响 S1 广播域；与 #6 不冲突
```

### 3.3 Guest 内部 TLBI

```mermaid
sequenceDiagram
  autonumber
  participant G as Guest 内核
  participant K as KVM
  participant H as 物理 CPU（PE）
  G->>K: （可选）KVM_ARM_VCPU_SET_VDOMAIN（#7）
  K->>K: 维护 vDomain → pCPU 映射
  K->>H: vCPU load 重编程 VTLBID(n)_EL2
  G->>H: TLBI（带 vDomain ID）
  H-->>H: 只通知域内 PE
  Note over G: 无 vTLBID 时：TLBI_IPI（#2）+ HCR_NOFB（#3）限制范围
```

### 3.4 vCPU 迁移

- #6：vCPU 迁到新 pCPU 时**本地 flush**，防止新 pCPU 残留旧映射；
- #7：vCPU load 时**重编程 `VTLBID(n)_EL2`**，保证虚拟域映射跟随 vCPU；
- 兜底：不满足定向条件时广播。

---

## 4. 互斥 / 依赖矩阵

| | #1 RANGE | #2 TLBI_IPI | #3 HCR_NOFB | #4 DVMBM | #5 Local-only | #6 Directed | #7 TLBID |
|---|---|---|---|---|---|---|---|
| **#1 RANGE** | — | 正交 | 正交 | 正交 | 正交 | 正交 | 正交 |
| **#2 TLBI_IPI** | 正交 | — | **配套**（#3 依赖 #2） | 无冲突 | 正交 | 无冲突 | **同一位置二选一**（TLBID 优先） |
| **#3 HCR_NOFB** | 正交 | **依赖** | — | ⚠️ 待核实 | 正交 | 无冲突 | ⚠️ 待核实 |
| **#4 DVMBM** | 正交 | 无冲突 | ⚠️ | — | 正交 | 无冲突（v3 起） | **互斥** |
| **#5 Local-only** | 正交 | 正交 | 正交 | 正交 | — | 正交 | 正交 |
| **#6 Directed** | 正交 | 无冲突 | 无冲突 | 无冲突 | 正交 | — | 独立（v4 恢复 baseline） |
| **#7 TLBID** | 正交 | 二选一 | ⚠️ | **互斥** | 正交 | 独立 | — |

**三条关键互斥/依赖**：

1. **DVMBM ↔ TLBID：互斥**（vTLBID 补丁原文）；
2. **TLBI_IPI ↔ TLBID：二选一**（同一"定向"位置，硬件支持时优先 TLBID，否则 IPI）；
3. **HCR_NOFB 依赖 TLBI_IPI**（25.03 特性是二者的组合）。

**场景排除（不是特性互斥，是"必须回退广播"）**：Directed stage-2 在 **VFIO 直通 / Realm / pinned VMID / nVHE** 下不可用。

---

## 5. 收益与代价汇总

| 特性 | 收益 | 代价/风险 | 今天能用吗 |
|---|---|---|---|
| #1 TLBI RANGE | 指令数下降 | 低 | ✅ 是（upstream） |
| #2 TLBI_IPI | 广播噪声下降 | IPI 成本；非 upstream | ✅ 是（openEuler） |
| #3 HCR_NOFB | guest 噪声下降 | 配置严格；非 upstream | ✅ 是（25.03） |
| #4 DVMBM | HiSi 平台收益 | 平台绑定；与 TLBID 互斥 | ✅ 是（HiSi） |
| #5 Local-only | **+5.7%~+8.0%**（UnixBench） | 低 | 🟡 PR 阶段 |
| #6 Directed stage-2 | 多 VM/众核收益 | 复杂度/正确性；未合并 | ❌ 评审中（v4） |
| #7 TLBID/vTLBID | 硬件级定向，最彻底 | 硬件依赖；未合并 | ❌ 评审中（RFC/0/29） |

---

## 6. 结论与选型建议

- **今天就能用**：#1（upstream）+ #2/#3（openEuler 25.03）+（HiSi）#4；
- **评审中/未来**：#5（PR）、#6（v4）、#7（upstream RFC + openEuler 系列）；
- **选型顺序**（按硬件与场景）：
  1. 硬件支持 TLBID → 优先 #7（等其合入），与 DVMBM 二选一；
  2. HiSi 平台 → #4（注意与 TLBID 互斥）；
  3. 通用 ARM64 → #2 + #3（25.03），叠加 #1；
  4. 多 VM、无 VFIO/Realm → 关注 #6（评审中）；
  5. 所有场景 → #5（若合入）。

---

## 7. 参考来源（按特性）

| 特性 | 来源 |
|---|---|
| #1 TLBI RANGE | LWN 825747（2020）；`CONFIG_ARM64_TLB_RANGE` 配置页（stable 4.14.326+）；openEuler 补丁 `MB3764NL423DQWR7C2RIEZTKAZVXTRCE` |
| #2 TLBI_IPI | openEuler-1.0-LTS 补丁（含 defconfig 使能，约 2021）；`disable_tlbflush_is` 参数 |
| #3 HCR_NOFB | openEuler 25.03 文档（tlbi-optimization-feature-usage-guide）；补丁 10/10 `KVM: arm64: Allow vcpus running without HCR_EL2.FB`：https://mailweb.openeuler.org/hyperkitty/list/kernel@openeuler.org/message/BR64KVMNXCCU232FQJUZW7GTUNM6BJ76/ |
| #4 DVMBM | openEuler-5.10 "Probe and configure DVMBM capability on HiSi CPUs"（2022）；2026 运行时开关补丁（`SZHMFBDT7CFV2UZMQZHC5UDZYH5DOLLC`） |
| #5 Local-only | OLK-6.6 补丁（2026-10-30，atomgit #10207，含 UnixBench 数据） |
| #6 Directed stage-2 | OLK-6.6 v4 0/9（2026-12-10）：`HKUMJGBAWVSHBGAUKBTVTL7MQAIW3J2W`；详见 `openeuler-direct-tlbi-kvm.md` |
| #7 TLBID/vTLBID | upstream RFC 00/12（2026-10-01，LWN 1098191）；openEuler 0/29（2026-09-30）+ vTLBID 0/8（2026-10-14）；QEMU virt TLBI domain 0/4 |
| 背景 | Linux 文档 core-api/cachetlb；Arm 架构参考（HCR_EL2、TLBI） |
