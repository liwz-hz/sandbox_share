# openEuler Direct TLBI（KVM arm64 定向 stage-2 TLB 失效）补丁系列研究

> 调研时点：2026-12
> **定位说明（重要）**：本文只讲 **`KVM: arm64: Directed stage-2 TLB invalidation`** 这一组补丁系列（OLK-6.6，Jinqian Yang，最新 **v4 0/9**，2026-12-10 发到 kernel@openeuler.org）。
> 它与另外两组东西**分开**：
> - **openEuler 25.03 的 TLBi 优化特性**（已发布：`CONFIG_ARM64_TLBI_IPI` + `CONFIG_ARM64_KVM_HCR_NOFB` + `kvm-arm.hcr_nofb=1`）——见 `openeuler-targeted-tlbi.md` 方案 A；
> - **FEAT_TLBID / vTLBID**（Armv9.3 硬件域，另一组补丁）——见同文档方案 C。
>
> **合并状态**：截至 v4（2026-12-10），该系列仍是**邮件列表上的评审补丁**，**未合并**到上游 Linux；openEuler 内核树是否已收编需以 atomgit/gitee 分支为准（⚠️）。Kconfig 默认 **n**、标记 **EXPERIMENTAL**，且最后一个补丁还**显式在 openeuler_defconfig 里关掉**——即使合入也默认不启用。

---

## 0. TL;DR

**一句话**：把 KVM 的 stage-2 TLB 失效从"向整个 inner-shareable 域广播 VMID TLBI"改成"**只 kick 这台 VM 的 vCPU，让每个 vCPU 在重入 guest 前本地失效自己的 stage-2**"。

- **收益**：众核 + 多 VM 场景下大幅减少 DVM/广播噪声（不再打搅无关 CPU）；
- **代价**：请求路由、last-pCPU 追踪、范围合并、迁移 flush、运行时开关、排除项（VFIO/Realm/pinned VMID）——复杂度和正确性要求高；
- **状态**：v4 评审中、默认 off、EXPERIMENTAL；**不适用于**需要 SMMU 共享 stage-2（VFIO 直通）或 CCA Realm 的场景（必须回退广播）。

### 0.1 一图看懂：广播 vs 定向

```mermaid
flowchart LR
  subgraph OLD["默认：广播路径"]
    A1["Host 改 guest 映射"] --> A2["广播 VMID TLBI<br/>inner-shareable 全域"]
    A2 --> A3["所有 PE 都要处理<br/>（大量无效劳动）"]
  end
  subgraph NEW["本系列：Directed 路径"]
    B1["Host 改 guest 映射"] --> B2["KVM_REQ_DIRECT_TLBI<br/>只发给本 VM 的 vCPU"]
    B2 --> B3["vCPU 重入前<br/>本地非共享 VMID TLBI"]
    B3 --> B4["只影响相关 pCPU"]
  end
```

### 0.2 名词速查

| 名词 | 含义 |
|---|---|
| TLBI / VMID | TLB 失效指令 / stage-2 的地址空间标识 |
| DVM | 分布式虚拟内存：硬件传播 TLBI 的机制 |
| inner-shareable | 同一一致性域内的所有 PE（通常≈全机） |
| stage-2 | 虚拟化第二层翻译（guest 物理 → 宿主物理） |
| VHE | Virtualization Host Extensions（本系列要求） |
| SMMU | ARM IOMMU；VFIO 直通时共享 stage-2，**依赖广播 DVM** |
| pinned VMID | 被嵌套虚拟化（UMMU）借用的 VMID，不能只本地失效 |
| DAIF/DSB | 中断屏蔽 / 数据同步屏障（保证失效完成） |

---

## 1. 它解决什么问题

### 1.1 KVM 的 stage-2 TLB 失效现状

- Guest 的地址翻译走 **stage-2**（VMID 标记）。Host 修改 guest 内存映射（MMU notifier：`munmap`/`mprotect`/页迁移等）后，必须失效 guest 的 stage-2 TLB；
- 默认实现：**广播 VMID TLBI**（inner-shareable domain 内所有 PE 都处理），依赖 **DVM** 传播；
- 在多 VM / 128 核场景：一次 guest 内存管理可能打搅全机——**大部分通知是"无效劳动"**（该 VM 只在少数 pCPU 上跑）。

### 1.2 目标

- 只让"**运行过该 VM vCPU 的物理 CPU**"执行失效；
- 不改变语义（页表更新完成前不能释放旧页表）；
- 可回退（广播兜底）、可开关、可逐步启用。

---

## 2. 设计总览（v4 的 9 个补丁）

| # | 补丁 | 作用 |
|---|---|---|
| 1 | Add `CONFIG_KVM_ARM_DIRECT_TLBI` | 新配置项（VHE-only，默认 n，EXPERIMENTAL） |
| 2 | Add non-shareable VMID TLB invalidation primitive | **本地**失效当前 pCPU 上该 VM 的 stage-2 上下文（不广播） |
| 3 | Track the last pCPU each vCPU ran on | 记录每个 vCPU 最后运行的物理 CPU（KABI 扩展） |
| 4 | Routing predicate + directed request machinery | `kvm_direct_tlbi_available()` 决定走定向还是广播；`KVM_REQ_DIRECT_TLBI` 请求机制 |
| 5 | Flush the local stage-2 on migration | vCPU 迁移时本地 flush（防止新 pCPU 残留旧映射） |
| 6 | Route remote TLB flushes through the request machinery | 远程失效改走定向请求 |
| 7 | Route the shared range flush | `kvm_tlb_flush_vmid_range()` 也走定向（range 合并 + 回退） |
| 8 | Make the directed flush switchable at runtime | `kvm_direct_tlbi` 运行时开关（有序切换） |
| 9 | Keep the direct TLBI config off in openeuler_defconfig | 默认不启用（合入也关闭） |

**架构示意**：

```
Host 修改 guest 映射（MMU notifier）
        │
        ▼
KVM 更新 stage-2 页表（DSB ISHST 发布）
        │
        ▼
kvm_flush_remote_tlbs() / kvm_tlb_flush_vmid_range()
        │
        ├─ kvm_direct_tlbi_available()? ── 否 ──► 广播 VMID TLBI（回退）
        │        是
        ▼
为本 VM 的每个 vCPU 置 KVM_REQ_DIRECT_TLBI（WAIT | NO_WAKEUP）
        │
        ├─ vCPU 正在 guest 中运行 → kick（IPI），退出到 host
        │
        ▼
vCPU 重入 guest 前：本地执行"非共享 VMID TLBI"（当前 pCPU）+ DSB
        │
        ▼
重入 guest
```

---

## 3. 机制细节

### 3.1 请求：`KVM_REQ_DIRECT_TLBI`

- v1 用通用的 `KVM_REQ_TLB_FLUSH`；**v2 起**换成 arm64 专用 `KVM_REQ_DIRECT_TLBI`（带 `WAIT | NO_WAKEUP` 标志）；
- 路由判定集中在 `kvm_direct_tlbi_available()`，在**调用点**一次性决定（避免每个请求重复判断）；
- 请求只发给**该 VM 的 vCPU**（不是全机）。

### 3.2 本地失效原语

- 新增"非共享 VMID TLB 失效"：在**当前 pCPU** 上本地失效该 VM 的 stage-2 上下文；
- 与广播 TLBI 的区别：不向 inner-shareable 域传播；因此必须在**每个曾运行该 vCPU 的 pCPU** 上执行（last-pCPU 追踪 + 迁移 flush 保证覆盖）。

### 3.3 last-pCPU 追踪（补丁 3）

- 每个 vCPU 记录"最后运行的物理 CPU"（KABI 扩展）；
- 定向失效时据此判断"要不要给这个 vCPU 发请求/是否已覆盖"；
- 迁移时（补丁 5）本地 flush，防止 vCPU 迁到新 pCPU 后旧映射残留。

### 3.4 范围失效与回退（补丁 7）

- `kvm_tlb_flush_vmid_range()` 也走定向；
- 多个范围合并成 **bounding box**（不设生产者侧上限）；
- 超过 `MAX_TLBI_RANGE_PAGES` 时**回退整 VMID**（在消费者侧做决定，与广播路径对齐）。

### 3.5 运行时开关（补丁 8）

- `CONFIG_KVM_ARM_DIRECT_TLBI`（VHE-only）+ knob `kvm_direct_tlbi`；
- **有序切换**：
  - 打开：先武装全局 gate（`tlbi_remote_stale`），再允许第一个定向 flush；
  - 关闭：先停止新的定向 flush，**广播所有 VM**，最后清 gate；
- 这样避免"开关过渡期"出现 stale 映射。

### 3.6 排除项（关键的"不能定向"场景）

| 场景 | 为什么必须广播 | 处理 |
|---|---|---|
| **VFIO 直通设备** | SMMU 与 KVM 共享 stage-2 页表，靠**广播 TLBI 的 DVM snooping**失效它自己的 TLB；本地 TLBI 不会失效 SMMU TLB → 设备 DMA 可能访问已释放页 | 首个 VFIO 设备分配时**永久关闭该 VM 的定向**（实现 `kvm_arch_start_assignment`/`kvm_arch_has_assigned_device`），并广播一次关闭路由竞态 |
| **pinned VMID**（UMMU 嵌套 stage-2 借用 VMID） | 同一 VMID 被另一个使用者（shadow stage-2）共享 → 本地失效只覆盖一个使用者 | 用 pinned 引用计数排除 |
| **CCA Realm VM** | Realm 的 stage-2 由 RMM/CCA 体系管理，KVM 不能擅自本地失效 | 显式排除 |
| **nVHE 模式** | 定向路径依赖 VHE 的 host 侧执行环境 | 编译期排除（`has_vhe()` 决定） |
| **DVMBM** | 补丁说明：DVMBM 只限制 **S1 广播域**，与定向路径不冲突（v3 起移除排除） | 保持原状 |

```mermaid
flowchart TB
  A["需要失效 stage-2"] --> B{"VHE 环境？"}
  B -- "否" --> Z["广播 VMID TLBI"]
  B -- "是" --> C{"Realm VM 或 pinned VMID？"}
  C -- "是" --> Z
  C -- "否" --> D{"有 VFIO 直通设备？"}
  D -- "是" --> Z
  D -- "否" --> E{"kvm_direct_tlbi 开关打开？"}
  E -- "否" --> Z
  E -- "是" --> F["定向：kick 本 VM vCPU<br/>重入前本地失效"]
```

---

## 4. 上下文流程（完整时序）

### 4.1 正常路径（vCPU 正在 guest 运行）

```
MMU notifier（host munmap/mprotect/迁移）
   │
   ▼
KVM 更新 stage-2 PTE（DSB ISHST 发布新映射）
   │
   ▼
kvm_flush_remote_tlbs() → 判定 kvm_direct_tlbi_available()=true
   │
   ▼
对 VM 的每个 vCPU：设置 KVM_REQ_DIRECT_TLBI（WAIT|NO_WAKEUP）
   │
   ├─ vCPU 在 guest 中 → IPI kick → 退出到 host
   │        │
   │        ▼
   │   检查请求 → 本地非共享 VMID TLBI（当前 pCPU）→ DSB
   │        │
   │        ▼
   │   重入 guest
   │
   └─ vCPU 不在运行 → 下次进入前处理（不会漏）
```

```mermaid
sequenceDiagram
  autonumber
  participant OS as Host 内核
  participant K as KVM
  participant V as vCPU（guest 运行中）
  participant P as 物理 CPU
  OS->>K: MMU notifier（munmap/mprotect/迁移）
  K->>K: 更新 stage-2 页表 + DSB ISHST
  K->>K: kvm_direct_tlbi_available() 判定
  alt 定向可用
    K->>V: 置 KVM_REQ_DIRECT_TLBI + IPI kick
    V->>P: 退出 guest
    P->>P: 本地非共享 VMID TLBI + DSB
    V->>P: 重入 guest
  else 不可用（VFIO/Realm/pinned/开关关）
    K->>P: 广播 VMID TLBI（inner-shareable）
  end
  Note over V: vCPU 不在运行 → 下次进入前处理
```

步骤速记：

1. Host 改映射 → KVM 更新 stage-2（`DSB ISHST` 发布）；
2. `kvm_direct_tlbi_available()` 决定定向/广播；
3. 定向：给本 VM 的 vCPU 置 `KVM_REQ_DIRECT_TLBI`，kick 正在运行的 vCPU；
4. vCPU 重入 guest 前，在**当前 pCPU** 本地失效 + DSB；
5. 不在运行的 vCPU 下次进入前处理；不可用时走广播。

### 4.2 vCPU 迁移路径

```
vCPU 从 pCPU-A 迁到 pCPU-B
   │
   ▼
本地 flush：在 B 上失效该 VM 的 stage-2（防止 B 上残留旧映射）
   │
   ▼
继续运行
```

### 4.3 回退路径（VFIO / Realm / pinned / 开关关闭）

```
kvm_direct_tlbi_available()=false
   │
   ▼
广播 VMID TLBI（inner-shareable）→ 全部 PE 处理（含 SMMU 的 DVM snooping）
```

### 4.4 与"25.03 TLBi 优化"的区别

| 维度 | 25.03 TLBi 优化（已发布） | Direct TLBI（本系列，未合并） |
|---|---|---|
| 作用域 | Host mm + Guest（IPI 定向 + NOFB） | **KVM stage-2**（VMID 失效） |
| 机制 | IPI 定向代替广播；guest 刷新范围限定 | vCPU 请求 + 重入前本地 TLBI |
| 状态 | 25.03 文档发布，配置+启动参数启用 | v4 评审中，默认 off，EXPERIMENTAL |
| 依赖 | ARM64；内核配置+cmdline | VHE；CONFIG_KVM_ARM_DIRECT_TLBI |

---

## 5. 版本演进（v1 → v4）

| 版本 | 关键变化 |
|---|---|
| **v1（0/5）** | 通用 `KVM_REQ_TLB_FLUSH` kick vCPU；本地失效；排除 VFIO 直通 VM |
| **v2（0/8）** | 专用 `KVM_REQ_DIRECT_TLBI`（WAIT\|NO_WAKEUP）；路由判定集中到 `kvm_direct_tlbi_enabled()`；请求侧 `DSB ISHST`；排除 Realm VM 与 pinned VMID；首次 VFIO 分配广播一次；重新拆分系列 |
| **v3（0/9）** | 重命名 `kvm_direct_tlbi_*`；VFIO 排除折叠进 `pinned` refcount（UMMU 嵌套 stage-2 借用 VMID 是唯一真实共享场景）；DVMBM 排除移除（只限制 S1 广播域）；range 合并为 bounding box、回退整 VMID 移到消费者侧；迁移 flush 改为按 `kvm_direct_tlbi_available()` + `tlbi_remote_stale` gate |
| **v4（0/9）** | 请求机制移到独立 `kvm_direct_tlbi.c`（只有路由谓词内联，供 nVHE 编译期折叠）；knob 可在任意模式配置；切换顺序严格化（开：先武装 gate；关：先停定向→广播所有 VM→清 gate）；最后一补丁在 `openeuler_defconfig` 里**关闭**该特性 |

---

## 6. 优缺点与收益分析

### 6.1 收益

| 收益 | 说明 |
|---|---|
| **减少 DVM/广播噪声** | 只 kick 本 VM 的 vCPU；众核 + 多 VM 场景下不再打搅无关 CPU |
| **改善大规模虚拟化线性度** | 与 25.03 的 Host/Guest 优化叠加，进一步降低 TLB 刷新开销 |
| **可回退、可开关** | 广播兜底、运行时开关、有序切换、默认 off |
| **对特定负载收益明显** | 多 VM、vCPU 分布稀疏、guest 内存映射频繁变更的场景 |

### 6.2 代价与风险

| 风险 | 说明 | 缓解 |
|---|---|---|
| **正确性** | 漏失效 → stage-2 旧映射被使用 → 数据损坏（尤其页表释放后） | last-pCPU 覆盖、迁移 flush、重入前失效、DSB 顺序、回退路径 |
| **VFIO 直通不可用** | SMMU 依赖广播 DVM snooping，本地 TLBI 不失效 SMMU TLB | 首个直通设备分配时永久关闭该 VM 的定向 |
| **pinned VMID / UMMU** | 共享 VMID 的嵌套 stage-2 不能只本地失效 | refcount 排除 |
| **Realm（CCA）** | RMM 管理 stage-2，KVM 不能本地失效 | 显式排除 |
| **VHE-only** | nVHE 模式不支持 | 编译期/运行期排除 |
| **复杂度** | 请求路由、范围合并、开关过渡、排除项 | 系列严格拆分、默认 off、EXPERIMENTAL |
| **未合并/非 upstream** | 可移植性与维护成本 | 等待上游评审或跟踪 openEuler 分支 |

### 6.3 适用/不适用

- **适用**：ARM64 VHE、多 VM、vCPU 分布稀疏、无 VFIO 直通、无 CCA Realm 的 KVM 场景；
- **不适用/收益有限**：单 VM 占满全机（定向≈广播）、VFIO 直通、Realm、nVHE。

---

## 7. 如何使用/验证（如果你想动手）

1. **取补丁**：从 kernel@openeuler.org 邮件列表取 v4 系列（9 个补丁），`git am` 到 OLK-6.6 内核树；
2. **配置**：`CONFIG_KVM_ARM_DIRECT_TLBI=y`（VHE 环境；注意默认 n，且 openeuler_defconfig 里被关闭）；
3. **打开 knob**：`kvm_direct_tlbi=1`（运行时开关，确认切换顺序逻辑）；
4. **验证**：
   - 多 VM + 内存映射频繁变更（`mmap`/`munmap`/`mprotect`/页迁移）压力；
   - 对比广播路径的 DVM/IPI 计数与吞吐；
   - 重点回归：VFIO 直通（应回退广播）、Realm VM（排除）、vCPU 迁移、页表释放（无 stale）；
5. **注意**：这是评审中的 EXPERIMENTAL 补丁，生产使用需完整正确性验证。

---

## 8. 结论

**Direct TLBI 是"把 KVM stage-2 的 TLB 失效从广播改成定向"的评审补丁系列**：机制清晰（vCPU 请求 + 重入前本地失效 + last-pCPU 覆盖），收益在多 VM/众核场景，代价是复杂度与排除项（VFIO/Realm/pinned/VHE）。它与 25.03 已发布的 Host/Guest TLBi 优化、FEAT_TLBID 硬件域是**三个独立的东西**——本文只覆盖这一个。

---

## 9. 参考来源

- [PATCH OLK-6.6 0/5] KVM: arm64: Directed stage-2 TLB invalidation（v1）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/GAGXIF2Q4K5P6UQ7HDCOGQ2WE5DNKH6Z/
- [PATCH OLK-6.6 v2 0/8]（含 VFIO 排除、KVM_REQ_DIRECT_TLBI）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/H6LRCSX2R3WK5IWUCFWXRA5FHC64ISY5/
- [PATCH OLK-6.6 v3 0/9]：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/IOIKDHNU2NOGYOIHBVAUOB5B5DODQT54/
- [PATCH OLK-6.6 v4 0/9]（最新，2026-12-10）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/HKUMJGBAWVSHBGAUKBTVTL7MQAIW3J2W/
- 相关：openEuler 25.03 TLBi 优化文档（另一方案）：https://docs.openeuler.org/zh/docs/25.03/server/performance/tlbi/tlbi-optimization-feature-usage-guide.html
- 相关：FEAT_TLBID/vTLBID 系列（另一方案）：https://mailweb.openeuler.org/archives/list/kernel@openeuler.org/thread/6R2WPCV4NOYDKDS24STBTRHBRMIJPRN4/
