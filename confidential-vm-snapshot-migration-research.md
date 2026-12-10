# 机密沙箱与快照内存超分研究：TDX / SEV-SNP / CCA

> 调研时点：2026-12-10
> 问题：工业界/学界有没有"针对 TDX/SEV/CCA 的机密沙箱"实现？它们的"基于快照的内存超分"是怎么做的？
> 若没有，机密 VM 的热迁移与快照恢复（最接近的成熟实现）成熟到什么程度？限制与约束是什么？
> 方法：联网检索（arXiv API、GitHub API、官方文档、厂商博客）+ 源文件核对。**每条关键结论标注来源与核实状态**（✅ 已核对原文 / ⚠️ 需进一步核实）。

---

## 摘要（TL;DR）

1. **没有找到成熟的"机密沙箱 + 基于快照的内存超分"实现**（截至 2026-12，工业界与学界均未见面向 TDX/SEV-SNP/CCA 的此类产品/论文）。原因不是没人做，而是**与机密 VM 的安全模型存在结构性冲突**（见第 4 章）。
2. 机密 VM 领域成熟度最高的相关能力是**整机迁移/检查点恢复**：
   - **Intel TDX**：TDX Module **1.5（2025）新增 Live Migration**；机制是 TDX module 在源端导出加密状态、VMM 搬运、目的端导入解密；**明确禁止克隆（non-clonability）**，同一时刻只允许一个实例运行（✅ 原文核对）。
   - **AMD SEV-SNP**：通过 **Migration Agent（MA）** 完成导出/导入，MA 本身是一个被绑定的 SNP VM，负责迁移密钥与策略；支持 guest-assisted migration 提升吞吐（✅ 规范片段核对）。
   - **ARM CCA**：**未见公开的 Realm 迁移实现**；TF-RMM 仓库中无迁移相关代码/文档（✅ 本次核对）。
3. 机密容器生态（CNCF CoCo / Kata）**没有 snapshot/restore 功能**（✅ 官方文档核对）；学术上（TEEMATE、Fasco、NACRE、Reducio、Ditto 等）在解决"启动延迟/内存开销/弹性"，方向是"更轻的机密容器"，**不是快照超分**。
4. 结论：机密 VM 上的"快照"只能做**单实例的一次性暂停/恢复（迁移式 checkpoint）**，**不能做 E2B 式的"一份快照扇出 N 个实例 + 页共享超分"**——后者在机密模型下等价于"克隆"，被 TDX 明确禁止。⚠️ **CCA 需要单独澄清（重要修正）**：基线 RME 的 Realm PAS 使用**全局加密上下文**（MEC 是可选特性），隔离由 **GPT/GPC + RMM 的 RTT** 强制；因此"**多 Realm 只读共享同一枚 Realm-state 模板 granule + 写时 COW**"在架构上**可行**（需 RMM 扩展"共享 granule"簿记），且 host 无法写 Realm granule（完整性天然成立）；限制在于：MEC 平台需"共享加密上下文"扩展，而"快照恢复（vCPU/设备状态导出导入）"在 CCA 1.0 仍无 ABI。

---

## 1. 问题定义：什么是"基于快照的内存超分"，为什么机密 VM 想要它

### 1.1 E2B 式快照超分（作为参照物）

普通 microVM 沙箱（E2B 模式）的密度来自三件事：

1. **模板 = 预启动 VM 的完整快照**（memfile 内存 + rootfs + vmstate）；
2. **创建 = 恢复快照**：内存页经 userfaultfd 按需装入，物理内存只包含"实际触碰过的页"；
3. **共享**：同一模板的多个沙箱共享同一份只读内存页（page cache），fork 时一份快照可以扇出上百个副本。

于是"100 个沙箱"的物理内存远小于 100 × guest RAM——这就是"快照超分"。

### 1.2 机密沙箱想要同样的东西

如果 agent 沙箱要处理医疗/金融等敏感数据，租户不信任云厂商/host，就会要求：

- 沙箱运行在 **TDX TD / SEV-SNP VM / CCA Realm** 里；
- 同时保留 E2B 的密度与秒级启动/分叉能力。

问题自然变成：**机密 VM 能否复用"快照 + 共享 + 惰性加载"？**

### 1.3 一句话答案

**不能复用。** 机密 VM 把"内存内容"从 host 手里拿走了：host 只有密文、没有密钥；而快照超分的每一个杠杆（去重、COW、共享、按需装页、克隆）都要求 host 能解释/复制页内容。机密 VM 的迁移/恢复被设计成**"搬走一台"而不是"复制一台"**，且**克隆被明确禁止**。

---

## 2. 三方技术底座：内存加密与密钥体系（理解约束的前提）

| 平台 | TEE 实体 | 内存保护机制 | 密钥/标识 | 迁移支持（2026-12） |
|---|---|---|---|---|
| **Intel TDX** | TDX module（CPU 内的独立模块） | TD 私有内存（PAMT + secure EPT），VMM 不可读 | 每 TD 一个 **HKID**；内存加密密钥由 TDX module 生成、不暴露 | TDX Module **1.5** 支持 Live Migration（2025）✅ |
| **AMD SEV-SNP** | PSP（平台安全处理器） | 每 VM 独立加密（AES-XTS），RMP 保护页状态 | 每 VM 密钥；ASID/VMPL；**Migration Agent** 管理迁移 | 规范支持（MA 机制）；QEMU 落地中 ✅/⚠️ |
| **ARM CCA** | RMM（Realm Management Monitor） | Realm 私有 granule，delegated 加密 | 每 Realm 密钥，RMM 管理 | **未见公开迁移实现**；TF-RMM 无迁移代码 ✅ |

**三个共性事实**（决定了后面的所有结论）：

1. **加密是"每 VM 密钥 + 地址相关 tweak"**：同一段明文在不同 VM、不同物理/guest 地址上，密文都不同 → **宿主侧无法按内容做去重/比较**，连密文去重也不成立（除非密钥+地址都相同，跨 VM 不可能）。
2. **host 只能搬运密文**：读写 guest 内存会得到密文或触发异常；解密只发生在 TEE 内。
3. **密钥不随快照导出**：TDX 迁移**不迁移 HKID 和内存密钥**，目的端生成新密钥重新加密（✅ 原文）；SEV 由 PSP/MA 管理迁移密钥；CCA 同理（RMM 带密钥）。

---

## 3. 业界与学界现状盘点

### 3.1 机密容器/机密沙箱：能跑，但没有快照

| 项目/产品 | 形态 | 快照/恢复 | 备注 |
|---|---|---|---|
| **CNCF Confidential Containers (CoCo)** | Kata Containers + SEV-SNP/SGX/TDX | **无**（官方文档功能清单只有 attestation/secret，无 snapshot/restore/checkpoint）✅ | 工业界机密容器的"标准答案"；启动是冷启动 |
| Azure / GCP / AWS EC2 | 机密 VM 实例（SEV-SNP；Azure 另有 TDX 机型） | 实例级迁移/维护，非沙箱快照 | ⚠️ 各家的"机密 VM live migration"支持状态需按机型/区域核实（本次抓取受网络限制，见 §6） |
| AWS Nitro Enclaves | 实例内 enclave（非 TDX/SEV VM） | 无 | 与 TDX/SEV 不同的隔离模型 |
| E2B / Daytona / Modal 等 agent 沙箱 | 普通 Firecracker microVM | 有（E2B 快照/fork） | **均未提供 TDX/SEV 机密沙箱** |

学术界的机密容器研究（2024–2026，均为 arXiv）：

| 论文 | 解决的问题 | 与"快照超分"的关系 |
|---|---|---|
| **TEEMATE**（2024-11，2411.11423） | 用"共享 enclave"降低机密容器**内存不可共享**带来的开销 | 直接点出痛点：enclave 内存不可共享 → 内存占用大；方案是共享 enclave，不是快照 |
| **Fasco**（2026-05，2605.26018） | ARM CCA 上的轻量机密容器；指出 microVM 式机密容器**启动慢、资源开销大**，不适合短生命周期负载 | 用更轻的运行时换启动/密度，不碰快照 |
| **NACRE**（2026-09，2609.03849） | RISC-V 原生机密容器（硬件-软件协同） | 架构级方案，非快照 |
| **EBCC / Arca / Dstack / INTCC** | SGX/机密容器运行时/零信任框架/交互式机密计算 | 均不涉及快照超分 |
| **Reducio**（2026-08，2608.30171） | 机密 serverless 部署优化 | 部署/调度层优化 |
| **Ditto**（2024-09，2409.15542） | 机密 VM 的弹性 CPU 伸缩（安全动态扩缩） | 弹性研究，非内存快照 |
| **C-Spinlock**（2026-12，2612.14544） | CVM 中的自旋锁性能（信任反转导致硬件 spin 检测不可用、半虚拟化依赖不可信 host） | 说明**"依赖 host 合作的 paravirt 机制在 CVM 里全部要重新设计"** |
| **RealmEye**（2026-08，2608.12822） | CCA Realm 的 VM 内省（租户侧安全审计） | 运维/安全方向 |

> 说明：**没有找到任何"机密沙箱 + 基于快照的内存超分"的论文或产品**。检索覆盖 arXiv（confidential VM/container/sandbox × snapshot/overcommit/dedup/migration 等组合）与主流厂商文档。

### 3.2 机密 VM 迁移/快照恢复：最接近的成熟实现

#### 3.2.1 Intel TDX Live Migration（TDX Module 1.5，2025）

**成熟度信号**：Google 与 Intel 在 2025 Q2/Q3 联合做了 TDX 1.5 的安全评估，覆盖 **Live Migration** 与 **TD Partitioning（TD 内嵌套 VM）**，并基于可运行 TDX 的节点构建了 live testing 工具与 PoC（arXiv 2602.11434 ✅ 摘要核对）。

**机制（✅ 机制文档核对）**：

```
源端 TD                          目的端 TD
  │ ① Setup Session（迁移策略/承诺/版本协商）
  │ ② 导出不可变状态（TDR/TDCS → TDH.EXPORT.STATE.IMMUTABLE）
  │ ③ 迭代拷贝脏页（TD 持续运行，模块跟踪脏页）
  │ ④ 暂停源 TD，拷贝剩余状态（内存 + vCPU）
  └──→ VMM 只负责搬运密文 ──→ ⑤ TDH.IMPORT.* 导入并解密
                              ⑥ 目的端分配新 HKID、生成新内存密钥
                              ⑦ 设备状态由 VMM 迁移（virtio-net/blk 等）
```

**硬性约束（原文要点）**：

- **Non-clonability（禁止克隆）**："Only one instance of the TD may run at a time. Either the source or the destination may run, but never both. **Cloning a TD is not allowed.**" 理由是克隆会给 VMM 提供攻击面（例如重放旧页/制造状态分裂）（✅）。
- **状态一致性**：迁移完成时目的端必须与源端状态完全一致，否则迁移机制本身可被用于篡改（重放旧页、增删页）（✅）。
- **密钥不迁移**：TD Migration 不迁移 TD 的私有 HKID 与内存加密密钥；目的端分配新 HKID 并生成新密钥（✅）。
- **设备状态在 TDX 模型之外**：virtio 设备状态由 VMM 迁移；TDX Connect 直通设备（TDI）另有一套模型（✅）。
- 迁移策略（Migration Policy）、迁移承诺（Migration Commitment）、setup session、export/import 错误处理等均为协议的一部分（✅ 章节存在）。

**实现状态（⚠️ 需持续跟踪）**：QEMU 官方文档（master）中 TDX 章节仍写 **"Live Migration — Future work"**（✅ 文档原文）；Linux KVM 的 TDX 文档暂无迁移章节（✅ 本次核对）。即：**硬件/模块能力（1.5）已就位，软件栈（QEMU/KVM 迁移路径）仍在落地**——2026 年的安全评估与 PoC 也说明它处于"可用但早期"的阶段。

#### 3.2.2 AMD SEV-SNP 迁移

**机制（✅ 规范片段核对）**：

- 迁移通过 **Migration Agent（MA）**：MA 本身是一个 SNP VM，在 launch 阶段与主 VM 绑定；一个 MA 可管理多个主 VM；MA 负责提供 VMRK 并执行迁移策略。
- 源端：hypervisor 请求 guest 或其 MA 导出数据（PSP 导出请求，Table 25）；目的端：hypervisor 用 `SNP_GCTX_CREATE` 创建 guest context，交给 MA 导入（Table 28）。
- 可选 **Guest Assisted Migration**：guest 携带 Initial Migration Image（IMI）可协助提升迁移吞吐（✅）。
- 传输加密由 PSP 管理的迁移密钥完成；宿主全程只搬密文。

**约束**：MA 必须在 launch 阶段绑定、迁移策略由 guest/MA 控制、依赖 PSP 固件与平台代际兼容；本质是**"搬走"语义**（同一 VM 的状态转移到目的端）。

**实现状态（⚠️）**：QEMU 官方文档（master）仍把 SEV 的 **Snapshot/Restore 与 Live Migration 标为 TODO**（✅ 文档原文）；但 QEMU 代码库中持续有 SEV/SNP 迁移相关提交（如 2026-02 的 "i386/sev: add migration blockers only once sev_launch_finish()…"，✅ 提交记录）——**文档滞后于代码，能力在演进**。

#### 3.2.3 ARM CCA Realm 迁移

- TF-RMM（Arm CCA RMM 参考实现）仓库中**没有迁移相关代码或文档**（✅ 本次核对：全仓库文档路径无 "migration"）。
- 学术侧有 Realm 内省（RealmEye 2608.12822）、嵌套虚拟化（2612.14153）等工作，但**未见 Realm 迁移/快照的公开实现**。
- 结论：CCA 的机密快照/迁移仍处于**规范与研究阶段**，短期不可用于生产。

### 3.3 云厂商与平台层的现状（⚠️ 部分需核实）

- **Google Cloud**：Compute Engine 有通用 Live Migration 文档（✅ 抓取到页面）；但"机密 VM 是否支持 live migration"未取得直接官方声明（机密 VM 文档 URL 变更，404）。⚠️
- **Azure**：官方文档抓取受网络限制（SSL EOF），**未能核实**其机密 VM 的迁移支持状态。⚠️ 据公开资料 Azure 有 SEV-SNP 与 TDX（DCesv5）机密 VM 机型，迁移支持需按机型/区域确认。
- **AWS**：EC2 提供 SEV-SNP 机型；PandaStack（Firecracker 平台）在其 2026-07 的超分文章中提到 EC2 上的 **"confidential mode"**：每沙箱额外开销约 **2 MiB + 每 virtio 设备 16 MiB**（✅ 文章数据），并给出"机密模式下父实例看不到 guest 内存"的实测（direct 模式 1,994 次命中 vs confidential 模式 0 次）。⚠️ 该数据来自第三方平台文章，非 AWS 官方。
- **agent 沙箱厂商**：E2B/Daytona/Modal 等**均无 TDX/SEV 机密沙箱产品**（✅ 公开资料）。

---

## 4. 为什么"快照内存超分"在机密 VM 上不成立（核心分析）

把 E2B 模式的每个杠杆对着机密模型检查一遍：

| E2B 超分杠杆 | 依赖什么 | 在机密 VM 上的命运 | 原因 |
|---|---|---|---|
| **页级去重/共享**（同模板 100 个沙箱共享热页） | host 能读页内容并比较 | **不可行** | 加密后 host 只见密文；每 VM 密钥不同 + 地址相关 tweak → 相同明文密文不同 |
| **COW（写时复制）** | host 在页粒度复制/拦截写 | **不可行（host 侧）** | host 无法写 guest 明文页；写保护/缺页由 TEE/模块语义接管，且次数/模式会泄露信息 |
| **惰性装页（UFFD 从共享 memfile 取页）** | host 持有可读的模板内存镜像 | **不可行** | 模板内存镜像若在 host 明文保存 = 机密性破产；若加密保存，host 无法按页喂给 guest（密钥在 TEE） |
| **fork/克隆（一份快照扇出 N 份）** | 允许同一状态多实例并存 | **被禁止** | TDX 明文 non-clonability（防重放/状态分裂）；SEV 迁移是"搬走"；克隆会直接破坏安全保证 |
| **balloon 回收（宿主回收不透明页）** | guest 配合交出页；host 只回收不解释 | **可行** | balloon 不需要 host 读内容——这是机密 VM 里少数仍然可行的密度手段 |
| **快照/恢复（暂停→保存→恢复）** | TEE 导出加密状态；目的端导入 | **可行但受限** | 只能"单实例、一次性"（迁移式）；密钥在目的端重新生成；设备状态由 VMM 保存（TEE 之外） |

### 4.1 结构性矛盾的本质

机密 VM 的安全模型把"内存内容的解释权"完全收进 TEE：

- **超分的本质是"让多个 guest 共享同一份物理页"**；
- **机密性的本质是"任何物理页只能被其所属 TEE 解密"**。

这两者在页粒度上直接冲突；更根本上，**"从同一快照恢复多次"本身就是机密 VM 眼中的攻击**（重放/回滚/状态分裂）。所以不是工程没做好，而是模型不允许。

### 4.2 还有一个常被忽略的点：设备状态不在 TEE 里

TDX 的迁移文档明确：**设备状态迁移在 TDX 模块的迁移模型之外，由 VMM 负责**（✅ 原文）。也就是说，即便内存/vCPU 状态有 TEE 保护，virtio 设备状态（队列、配置）在 VMM 手里——快照/恢复的"设备部分"天然是可信边界之外的，需要额外协议保证一致性。

### 4.3 一个值得推演的想法：把"页缓存"做进 ARM CCA 的 RMM？

**设想**：CCA 的 RMM 处在特殊位置——它是 Realm 的 TCB、管理 Realm 的 stage-2 与 granule 状态（RIPAS），并且能参与 stage-2 缺页处理。那么，能不能把 E2B 式的"模板页按需装入/页缓存共享"挪进 RMM，从而获得快照能力？

**分两半回答**：

**(a) "惰性快照加载"——机制上成立（这是 RMM 真正能做的事）**

- CCA 的 Realm 内存由 RMM 通过 stage-2 管理：RMM 可以把 IPA 标记为"空"（RIPAS_EMPTY），在 Realm 首次访问时触发 stage-2 缺页，由 RMM 决定"填入哪一页"——这正是按需装页的钩子。
- 于是"模板 Realm / 模板快照 → 新 Realm 只装触碰页"在 RMM 中是**可以实现**的：未触碰页保持 EMPTY 不分配物理内存，RMM 在缺页时从模板（明文或 RMM 密钥加密的存储）取页、拷贝进一枚新 granule、再映射给该 Realm。
- 收益 = **E2B 的"惰性加载"那一半**：物理内存只包含触碰页，冷启动变快。

**(b) "页共享/去重"——硬件层面不成立（拿不到 E2B 的另一半收益）**

- 机密内存加密是**按 granule（页）绑定的**：一枚物理页同一时刻只属于一个 Realm、只被一个 Realm 的密钥解密。
- 让两个 Realm 共享同一物理页，只有两条路：
  1. **共享密钥**（如"模板页共享域"）：两个 Realm 都能解密同一页 → 破坏"Realm 内存只能被所属 Realm 解密"的基本性质，需要**硬件/规范级的新 granule 状态**（类似 SGX 的 shared enclave 思路，TEEMATE 论文正是这条路）；
  2. **RMM 拷贝**：解密模板页 → 用目标 Realm 的密钥重新加密 → 写入目标私有页。这是 **copy，不是 share**——每个 Realm 触碰过的页都要各自占一份物理页。
- 所以 RMM 页缓存最多实现"按需复制"（省的是**未触碰页**），实现不了"一份热页 N 个 Realm 共享"（省的是**已触碰页**）。E2B 的密度魔法主要来自后者。

**(c) 还有三道坎（规范与工程）**

1. **快照 ABI 缺失**：CCA 1.0 没有 Realm 状态导出/导入（RMM 规范未定义 migration；本次核对 TF-RMM 仓库无迁移代码）。要在 RMM 做快照，需要扩展规范——类比 TDX 1.5 的 `TDH.EXPORT.*/IMPORT.*`：定义 vCPU/内存状态的加密导出、恢复、密钥轮换、attestation/测量语义。
2. **克隆红线**：与 TDX 同理，"同一状态恢复多次"= 克隆 → 需要定义防重放/状态分裂策略；RMM 若实现，大概也只能是**单实例暂停/恢复**，不是 fork 扇出。
3. **RMM 的定位**：RMM 是"小而可验证的 monitor"（无 OS/线程/网络、内存有限），把数据面（页服务）塞进去会迅速扩大 TCB 与上下文切换开销。更合理的分层是：**RMM 只做策略/密钥/状态机，页存储放在受 TEE 保护的辅助组件**（管理 Realm，或 host 加密存储 + RMM 解密）。

**结论**：RMM 页缓存能让 CCA 获得"惰性快照加载"，但**拿不到"页共享超分"**——后者要么等硬件/规范引入"共享只读 granule + 共享密钥"（研究级，非 CCA 1.0），要么接受"copy-on-demand"的物理内存成本。

### 4.4 更进一步：host 管理"公共基础镜像 + 共享读 + COW"方案推演

**设想**：host 保存一份公共基础镜像（不加密、可独立验证），Realm 启动基于它；缺页交给 host 管理；读页共享填入共享内存页；写时 COW 分配私有页并建页表。

**逻辑层成立**——这就是 Firecracker 的"只读 base + COW overlay"搬到 Realm 内存；先例是 SGX 的 shared enclave（TEEMATE：多个 enclave 共享同一份只读状态）。但按原描述实现，会撞上三处硬约束：

1. **共享的载体要选对：Realm-state 模板 granule（基线 RME 可行），而不是 NS 页**
   - **关键修正（RME 加密语义）**：基线 RME 中 **Realm PAS 使用一个全局加密上下文**——"The encryption key or tweak, or encryption context, used with each of these PASes is **global within that PAS**... for the Realm PAS, all Realm memory uses the same encryption context."；**MEC（per-Realm 加密上下文）是可选特性**，官方定位是"additional defense in depth to the isolation already provided in RME"（✅ Arm RME 资料核对）。**隔离由 GPT/GPC 强制执行**（检查失败 → Granule Protection Fault）。
   - 推论：在**非 MEC** 的 RME 系统上，跨 Realm 共享同一枚 **Realm-state granule** 在加密层**没有障碍**——隔离完全由 GPT/GPC + RMM 的 RTT 所有权保证（host 不能访问 Realm granule）。
   - 因此：把模板页放进 **Realm-state granule**，由 RMM 把它**只读**映射进多个 Realm 的 stage-2 → 多 Realm 读共享；**host 无法写**（GPC 拒绝 NS 访问）→ **完整性天然成立**（没有 NS 方案的 TOCTOU 问题）。
   - 前提：RMM 的所有权簿记目前假定 granule 1:1 属于一个 Realm，需要扩展"共享 granule"的簿记与 RMI 能力（"RMM 里做好管理和标记"——正是要做的改动）。
   - **MEC 平台**：per-Realm MECID 会让共享页无法被其他 Realm 解密 → 需要"共享加密上下文"扩展，或该功能仅在 MEC 关闭时可用（⚠️ 需核实 MECID 是否可按 granule 指定共享上下文）。

2. **"缺页交给 host"的准确路径与完整性边界**
   - CCA 中 stage-2 缺页先进入 **RMM**；RMM 把"该 IPA 需要 backing"的退出交给 host，host 再通过 RMI 创建/映射页（分配 granule、`RMI_DATA_CREATE` 从 NS 页拷贝内容、设置 S2AP 权限），由 **RMM 修改 RTT**——host **不能直接编辑页表**。
   - 对共享只读映射的**写故障**（COW）：**要按页的来源区分**——
     - **host 自己产出的基础镜像页**：host 持有明文（它当初就是 `RMI_DATA_CREATE` 从 NS 页填进去的），COW 时 host 正常再 `DATA_CREATE` 一枚私有 granule 即可——**这就是普通 Realm 启动时 host 填充页面的流程**（✅ 关键修正：我此前"host 不能拷贝"说过头了）。
     - **guest 运行期自己写出的页**（runtime memory snapshot）：host 没有明文，**不能**由 host 填充；需要 guest 导出或 RMM 支持（见下）。
   - 结论：trap 路径是"RMM 决策 → host 分配/填充（若 host 有内容）→ RMM 改 RTT"；只有"host 无明文"的页才需要 RMM/guest 参与拷贝。

**关于"快照导入/导出"：没有标准 ABI ≠ 不能做**（用户已用 demo 验证）。可选路径：

- **(a) guest-assisted export**：guest 主动把内存/系统寄存器写进 NS 共享缓冲区，host 保存；恢复时 host `DATA_CREATE` 回注。可先由 guest 用 Realm 内密钥加密导出（避免明文落 host）。
- **(b) `REC_ENTER` run-struct 的 GPR 捕获**：host 在 REC exit 时可读写通用寄存器，可实现部分 vCPU 状态保存；但系统寄存器（TTBR/SCTLR 等）与 GIC 状态不在 run struct 里，覆盖不完整。
- **(c) 自定义 RMI/RMM 补丁**：在 RMM 中增加 export/import 命令（最接近 TDX 1.5 的 `TDH.EXPORT.*/IMPORT.*`）；RMM 是 TCB，测量可进 attestation。
- **(d) QEMU/RME 模拟环境**：host（QEMU）直接读写 guest RAM，快照/恢复演示最容易成立，但**不能代表真机约束**（真机上 GPC 会拦住 host 对 Realm 页的访问）。

⚠️ 待澄清：用户 demo 属于哪一类、覆盖了哪些状态（RAM / GPR / 系统寄存器 / GIC / 设备）、跑在真机还是模拟环境——这决定方案的"完整度"和"安全属性"。

3. **"快照"的另一半缺失：vCPU/设备状态**
   - CCA 1.0 没有 Realm vCPU 状态导出/导入 ABI。该方案实际是"从共享镜像**冷启动** + 按需分页"，不是"从内存快照**恢复执行**"。
   - 好处：启动比全量拷贝快；代价：没有 E2B 的 100ms 级恢复；设备状态仍需平台另行持久化。

**若做研究原型，正确架构应是**：

```
[模板镜像 + 测量清单(Merkle)]  ← 模板页放入 Realm-state granule（host 不可写）
        │
① 新 Realm：RMM 把模板 granule **只读**映射进多个 Realm 的 stage-2（共享）
        │  可写段 → RIPAS_EMPTY，缺页
② 缺页：RMM 退出 → host 分配 backing → RMM 映射
③ 写：stage-2 写故障 → RMM/guest 保留原内容（COW）→ 分配私有 granule（Realm 密钥）→ 重映射
④ 引导完成：vCPU 状态来自正常启动（或未来 ABI 导入）
```

**今天不改架构能做的近似**：virtio-pmem / 只读块设备承载基础镜像 + guest 内需求分页 + overlayfs COW + **host page cache 跨 Realm 共享** + warm pool。能拿到"基础镜像页共享 + 惰性加载"；拿不到"快照恢复/分叉"。

**安全提醒**：共享只读页引入跨 Realm 侧信道（Flush+Reload、执行路径推断）——公共代码场景可接受但需评估；每实例状态（熵/ID/密钥派生）必须 COW 或由 guest 重新生成；模板版本/测量必须绑定进 attestation。

**结论（最终修正版）**：你的方案**在基线 RME（MEC 关闭）上是可行的**——"Realm-state 模板 granule（host 不可写）+ 多 Realm 只读共享映射 + 写时 COW 到私有 granule"在架构上成立，且完整性天然优于 NS 页方案。**快照/恢复也可以自建**（guest-assisted export / REC_ENTER GPR / 自定义 RMM 补丁；demo 已证明可行），关键在"状态覆盖度"与"安全语义（克隆/重放）"。需要补齐的是：① RMM 的"共享 granule"簿记与 RMI 能力（主要工程量）；② 对"host 无明文"的 runtime 页，COW 拷贝需要 guest/RMM 参与；③ MEC 平台的"共享加密上下文"扩展；④ 若要与 TDX 1.5 对等，需要定义标准的导出/导入语义（当前 CCA 1.0 无）。

### 4.5 实践案例：真机 + TF-RMM 扩展（用户 demo）

用户实践（信息待补充）：**真实 CCA 硬件**；基于 **TF-RMM** 参考实现；**新增了几个 SMC（RMM↔EL3/ATF 接口）**；实现了 Realm 内存快照/恢复——"没有标准导入导出 ABI"但可以自建。

**这印证了本文的架构判断**：

- CCA 的隔离 = 内存 delegate（NS→RMM）+ RMM 调 ATF 划分世界（GPT）+ 硬件 GPC 检查；**策略与状态机全在软件（RMM/ATF）**。
- 与 TDX 1.5 的 `TDH.EXPORT.*/IMPORT.*` 对应，CCA 侧可以在 RMM 中做同等能力（导出/导入 REC 状态与内存、共享 granule、COW）。

**"只要 RMM 能实现"的三个边界**：

1. **硬件固定的语义**：PAS 访问矩阵、granule 状态机、MECID 语义——RMM 只能选择状态/映射，不能改变检查规则（host 永远不能访问 Realm granule；一页不能同时属于两个 MEC 上下文）。
2. **MEC**：若平台启用 MEC，RMM 有自己的 MECID，读不到 Realm 页；非 MEC（全局 Realm PAS 上下文）下无此限制。
3. **RMM 之外的状态**：GIC/virtio 设备状态、部分系统寄存器（REC 布局由实现定义）——完整快照需覆盖它们（guest 协作或 RMM/ATF 扩展）。

**实践含义**：CCA 上"机密沙箱 + 快照 + 共享模板"不是"不能做"，而是"**标准件没有，需要自己补 RMM/ATF**"；代价是非标准 SMC 的可移植性与安全评审（新增 SMC 必须保持隔离/测量/重放不变量）。

⚠️ 待补充的 demo 细节（用于完善本节）：硬件型号/ATF 版本；新增 SMC 列表；快照覆盖的状态（RAM/GPR/系统寄存器/GIC/设备）；MEC 是否开启；多次恢复的 attestation/重放策略。

---

## 5. 机密 VM 能实现什么样的"快照/恢复"（能力边界）

| 能力 | TDX | SEV-SNP | CCA | 说明 |
|---|---|---|---|---|
| 整机迁移（搬走） | ✅ TDX 1.5 | ✅ MA 机制 | ❌ 未见实现 | 单实例、源/目的二选一 |
| 暂停/恢复（同一实例） | ✅（迁移协议的暂停阶段） | ✅（MA 协议） | ❌ | 等价于"慢速迁移到本地存储/再恢复" |
| **多次恢复（快照扇出）** | ❌ 禁止（non-clonability） | ⚠️ 迁移语义，非克隆 | ❌ | 与安全模型冲突 |
| 页级去重/共享 | ❌（加密页） | ❌（加密页） | ⚠️ 基线 RME 可共享 **Realm-state 只读 granule**（需 RMM 扩展）；MEC 平台需共享加密上下文 | 基线 Realm PAS 用全局加密上下文；MEC 为可选 per-Realm 加密 |
| balloon 回收（超分） | ✅（guest 配合） | ✅ | ⚠️ 取决于 guest 支持 | 唯一可用的密度杠杆 |
| 加密 swap/分层 | ✅（宿主换出不透明页） | ✅ | ⚠️ | 需 host 侧存储加密与完整性 |
| warm pool（预启动独立实例） | ✅ | ✅ | ⚠️ | 每实例独立密钥，不能是"克隆" |

---

## 6. 对 agent 沙箱的启示（如果要做"机密沙箱"）

1. **放弃"快照扇出"幻想**：机密 agent 沙箱不能复制 E2B 的 fork/共享模型。密度只能来自 balloon、加密 swap/分层、以及 warm pool（预启动 N 个独立 TD）。
2. **启动成本是主要矛盾**：机密 TD 的创建/attestation/密钥协商本身有成本（Fasco 指出 microVM 式机密容器启动慢、开销大）；研究界的答案（Fasco/NACRE/Ditto/Reducio）是更轻的运行时与弹性调度，而非快照。
3. **"暂停/恢复"可用但语义要改**：用迁移式 checkpoint 实现"挂起沙箱、稍后恢复"，但必须接受：单实例、恢复即回滚（重放防护由 TEE 负责）、设备状态由平台另行持久化。
4. **研究方向（开放问题）**：
   - TEE 内的应用级 checkpoint（加密+完整性+attestation 的导出格式）；
   - confidential warm pool 的调度与密钥生命周期管理；
   - balloon + 加密 swap 的密度上限建模；
   - 设备状态（virtio/TDI）与 TEE 状态的一致恢复协议；
   - "确定性加密 + 可控泄露"是否能在不破坏机密性的前提下获得部分哈希/去重能力（目前学界无成熟答案）。

---

## 7. 结论

1. **"机密沙箱 + 基于快照的内存超分"目前不存在成熟实现**——不是检索不到，而是与 TDX/SEV/CCA 的安全模型结构性冲突（加密不可见、密钥不共享、克隆被禁止）。
2. **最接近的成熟能力是整机迁移/检查点恢复**：TDX 1.5（2025）已具备模块级 Live Migration（含 non-clonability、迁移承诺、目的端换钥）；SEV-SNP 有 Migration Agent 机制；CCA 尚未就绪。
3. **实现成熟度**：TDX 迁移"硬件/模块就绪、软件栈早期"（QEMU 文档仍写 Future work，2025 年完成安全评估与 PoC）；SEV 迁移"规范成熟、QEMU 落地中"（文档 TODO，代码持续演进）；CCA"研究阶段"。
4. **对 agent 沙箱**：机密性 vs 快照密度是一个真实的取舍——要么普通 microVM + E2B 式超分（无机密性），要么机密 VM + warm pool/balloon/加密 swap（放弃 fork 与页共享）。

---

## 8. 参考来源与核实状态

### 8.1 一手规范/文档（✅ 已核对）

| 来源 | 内容 | 链接 |
|---|---|---|
| Intel TDX 迁移机制文档（dedekind-share, 2026） | 迁移流程、non-clonability、HKID/换钥、设备状态边界、迁移承诺 | https://github.com/dedekind/dedekind-share/blob/master/2026/tdx-live-migration.md |
| QEMU TDX 文档（master） | "Live Migration — Future work" | https://github.com/qemu/qemu/blob/master/docs/system/i386/tdx.rst |
| QEMU AMD 内存加密文档（master） | "Snapshot/Restore — TODO；Live Migration — TODO" | https://github.com/qemu/qemu/blob/master/docs/system/i386/amd-memory-encryption.rst |
| Linux KVM TDX 文档 | 概述/attestation（无迁移章节） | https://github.com/torvalds/linux/blob/master/Documentation/virt/kvm/x86/intel-tdx.rst |
| AMD SEV-SNP ABI 规范 | Migration Agent、导出/导入、Guest Assisted Migration（Table 25/28） | https://docs.amd.com/v/u/en-US/56860_PUB_SEV_SNP |
| AMD SEV 开发者页 | SEV/SEV-ES/SEV-SNP 规范与白皮书索引 | https://www.amd.com/en/developer/sev.html |
| TF-RMM（Arm CCA RMM 参考实现） | 仓库内无 migration 代码/文档（Realm 迁移未实现） | https://github.com/TF-RMM/tf-rmm |
| CNCF Confidential Containers 文档 | 功能清单含 attestation/secret，**无 snapshot/restore/checkpoint** | https://confidentialcontainers.org/docs/ |
| PandaStack《Memory Overcommit & Page Sharing in MicroVMs》（2026-07-05） | COW 页共享、balloon、overcommit 记账、confidential mode 开销、EC2 实测 | https://www.pandastack.ai/blog/overcommit-microvm-density/ |
| Arm RME / MEC 架构资料（Arm ARM DDI 0487 · FEAT_MEC） | MEC 是**可选** RME 特性（"additional defense in depth"）；基线 Realm PAS 使用**全局加密上下文**；隔离由 GPT/GPC 强制（GPF） | https://developer.arm.com/documentation/ddi0487/latest （⚠️ 具体章节 URL 待补） |
| Firecracker 安全公告 GHSA-48ww-rqpp-2mgm | File 内存后端 + balloon/virtio-mem 的快照恢复缺陷（影响 v0.23.0–v1.16.1；Uffd 后端不受影响；v1.16.2/v1.17.0 修复） | https://github.com/firecracker-microvm/firecracker/security/advisories/GHSA-48ww-rqpp-2mgm |

### 8.2 论文（arXiv，✅ 摘要核对）

| 论文 | arXiv ID | 与本主题的关系 |
|---|---|---|
| Security Assessment of Intel TDX with support for Live Migration（Google + Intel, 2026-02） | 2602.11434 | TDX 1.5 迁移 + TD Partitioning 的安全评估与 PoC |
| Shielded but Lightweight: Practical Confidential Containers with ARM CCA（Fasco, 2026-05） | 2605.26018 | CCA 机密容器；指出 microVM 机密容器启动慢/开销大 |
| NACRE: Native Architectural Support for Confidential Containers（2026-09） | 2609.03849 | RISC-V 原生机密容器 |
| TEEMATE: Fast and Efficient Confidential Container using Shared Enclave（2024-11） | 2411.11423 | enclave 内存不可共享 → 开销大；共享 enclave 方案 |
| Performance Study of Serverless Workloads in Confidential VMs（2026-09） | 2609.04478 | 机密 serverless 的性能影响 |
| Reducio: Optimized Confidential Serverless Deployments（2026-08） | 2608.30171 | 机密 serverless 部署优化 |
| Ditto: Elastic Confidential VMs with Secure Dynamic CPU Scaling（2024-09） | 2409.15542 | 机密 VM 弹性 |
| C-Spinlock: Efficient Spinlocks for CVMs（2026-12） | 2612.14544 | CVM 信任反转导致 paravirt 失效的典型例证 |
| RealmEye: VM Introspection for Arm CCA Realm VMs（2026-08） | 2608.12822 | CCA Realm 运维/内省 |
| Nested Virtualization for Arm CCA（2026-12） | 2612.14153 | CCA 嵌套虚拟化 |
| EBCC / Arca / Dstack / INTCC | 2605.13676 / 2601.01214 / 2509.11555 / 2609.35552 | 机密容器运行时/框架 |
| Formal Security Analysis of the AMD SEV-SNP Software Interface（2024-03） | 2403.10296 | SEV-SNP 软件接口形式化分析 |

### 8.3 需进一步核实（⚠️ 本次网络受限）

- **Azure 机密 VM 的 live migration 支持状态**：learn.microsoft.com 抓取失败（LLG 节点对该站 SSL EOF），未能取得官方声明；据公开资料 Azure 提供 SEV-SNP 与 TDX 机型，迁移支持需按机型/区域确认。
- **Google Cloud 机密 VM 的 live migration 支持状态**：Compute Engine 通用 live migration 文档存在；机密 VM 专页 URL 变更（404），未取得直接声明。
- **AWS EC2 "confidential mode" 细节**：PandaStack 文章给出的开销数字（2 MiB + 16 MiB/virtio 设备）与"父实例不可见内存"实测可作为数据点，但非 AWS 官方文档。
- **TDX Module 1.5 的正式版本号/发布时间线**：论文与安全评估指向 2025 年，具体发布版本建议以 Intel 官方 TDX 文档核对。

---

## 附录：一句话回答清单

- 有 TDX/SEV/CCA 的**机密沙箱**吗？→ 有"机密容器"（CoCo/Kata）与机密 VM，但没有"机密沙箱"产品。
- 有**基于快照的内存超分**吗？→ 没有现成实现；**CCA 在基线 RME 下可通过 RMM/ATF 扩展实现**（共享只读模板 granule + COW + 快照，见附录 B）；TDX/SEV-SNP 受 non-clonability 等约束。
- **快照恢复**成熟吗？→ TDX 1.5 有迁移式实现（早期）；SEV 有 MA 机制；CCA 无标准 ABI，但可自建（真机 demo 已验证，见 §4.5）。
- 机密 VM 能 **fork** 吗？→ TDX 明文禁止克隆；SEV 是迁移语义；CCA 无规范限制，可通过 attestation nonce/epoch 在单机内实现。
- 机密 VM 能用 **balloon 超分**吗？→ 能（guest 配合回收不透明页）；CCA 场景下**共享只读模板 granule** 是另一个（更强的）密度杠杆（见附录 B）。

---

## 附录 B：单服务器可行性流程设计（自定 ABI，可行性优先）

> 前提（按用户环境）：真实 CCA 硬件；基于 TF-RMM 参考实现 + 自增 SMC；**单服务器内部**；接受非标准 ABI、不追求可移植性；目标 = 机密沙箱 + 共享模板 + 快照/恢复（跑通即可）。

### B.1 设计取舍

- **模板**：host 自产的基础镜像（内核/rootfs/应用）→ 放入**共享只读 Realm granule**（host 不可写 → 完整性天然成立）；多 Realm 只读映射。
- **运行时**：写 → stage-2 写故障 → COW 到私有 granule（Realm 密钥，非 MEC 全局上下文）。
- **快照**：暂停时导出私有页 + REC 上下文；恢复时回注；支持多次恢复（单机内视为克隆，接受）。
- **不做**：跨服务器迁移、标准 ABI、MEC 平台（默认非 MEC；若启用 MEC 需 guest 协助导出）。

### B.2 新增接口草图（SMC/RMI，示例命名）

| 接口 | 作用 |
|---|---|
| `SMC_TEMPLATE_CREATE(pa_range)` | 将 granule 标记为模板共享（refcount=0，只读） |
| `SMC_TEMPLATE_MAP(rec, ipa, pa_range, RO)` | 把模板 granule 映射进 Realm stage-2（只读） |
| `SMC_TEMPLATE_REF(id, ±1)` | 引用计数（模板生命周期） |
| `SMC_COW_FAULT(rec, ipa)` | 写故障：分配私有 granule、拷贝内容、改映射 RW |
| `SMC_REC_EXPORT(rec, ns_buf)` / `SMC_REC_IMPORT(rec, ns_buf)` | REC 上下文（GPR + 系统寄存器）导出/导入 |
| `SMC_MEM_EXPORT(rec, ipa_range, ns_buf)` | 私有页导出（RMM 读 Realm 页；非 MEC） |
| `SMC_ATTEST(rec, nonce)` | 单机 freshness（克隆/重放策略） |

### B.3 流程 A：模板创建（一次性）

1. 准备基础镜像（host 侧文件：kernel、rootfs、应用层）；
2. host 为每个页 `RMI_DATA_CREATE` 填充到 Realm-state granule（**普通启动流程**；内容来自 host 镜像，host 有明文）；
3. RMM 把该 granule 集合标记为"模板共享"（refcount=0，RO），记录测量（可选 per-page hash 清单）；
4. 写入模板注册表（template_id → pa 范围 + 测量 + 元数据）。

### B.4 流程 B：沙箱创建（共享模板 + 惰性 COW）

1. Orchestrator 创建 Realm（新 REC），用 `SMC_TEMPLATE_MAP` 映射模板 granule 为只读共享；可写区域标 `RIPAS_EMPTY`；
2. host 设置 virtio 设备（块/网/vsock），准备 REC 入口；
3. Realm 运行：
   - **读模板页** → 直接命中共享 granule（无拷贝）；
   - **首次写** → stage-2 权限故障 → RMM（`SMC_COW_FAULT`）：分配 Delegated 私有 granule → 从模板 granule 拷贝内容（非 MEC，RMM 可读）→ 映射 RW → 恢复；
   - 后续写 → 原生写入私有页；
4. 计量：模板共享页 = 1 份；每沙箱私有页 = 触碰页。

### B.5 流程 C：快照（暂停）

1. 暂停：host 停止进入 REC（通过定时器/设备中断让 vCPU 退出），等待 REC exit；
2. 导出 REC 上下文：`SMC_REC_EXPORT`（GPR + 系统寄存器；GIC 虚拟状态在 host 侧另存）；
3. 导出私有页：`SMC_MEM_EXPORT`（RMM 读私有页 → NS 缓冲；非 MEC）；或 guest-assisted export（guest 用 Realm 内密钥加密后写共享缓冲）；
4. 存快照：私有页 + REC 上下文 + 设备状态（host 侧）+ 元数据（nonce/epoch、模板版本、测量）；
   - 若需对 host 保密：guest 侧加密或 RMM 用服务器密钥加密（可选）；
5. 按策略销毁/保留原 Realm。

### B.6 流程 D：恢复 / 分叉

1. 创建新 Realm；`SMC_TEMPLATE_MAP` 映射模板共享页（RO）；
2. 回注私有页：host 从快照取页 → `RMI_DATA_CREATE` 到新的 Delegated granule（若加密则先解密——host 持密钥或恢复后由 guest 解密）；
3. `SMC_REC_IMPORT` 导入 REC 上下文；恢复 GIC/设备状态（host 侧）；
4. 进入 REC 继续执行；
5. **分叉**：同一快照恢复 N 次；每次独立私有页、共享模板页；attestation 加 nonce/epoch（单机策略）。

### B.7 状态覆盖清单（完整性检查）

| 状态 | 存放位置 | 导出/恢复 |
|---|---|---|
| RAM 私有页 | Realm granule | RMM/guest 导出；host `DATA_CREATE` 回注 ✅ |
| REC GPR/系统寄存器 | REC（RMM 内存） | `SMC_REC_EXPORT/IMPORT` ⚠️ 布局实现定义 |
| GIC 虚拟状态（dist/redist/ICC） | host 侧 VGIC + REC 内 ICC_* | host 保存 + REC 导出 ⚠️ |
| virtio 设备状态 | host（VMM） | host 侧保存（在 TEE 边界外）⚠️ |
| 时间/定时器 | guest 内核 | 恢复后重同步（clocksource） |
| 随机数/ID/密钥派生 | guest | 重新生成或 COW |

### B.8 单服务器安全边界（用户接受的取舍）

- 模板 granule host 不可写 → **模板完整性 ✅**
- 私有页由 Realm 上下文保护（非 MEC 全局上下文）✅
- 快照导出到 NS 缓冲 → **host 可读 ⚠️**（需保密则 guest 加密 / RMM 加密）
- 共享页侧信道 ⚠️（单机接受）
- 克隆/重放 → attestation nonce/epoch ⚠️（单机策略）
- RMM 新增 SMC 是 **TCB 扩展**：需审计状态机、refcount、COW 原子性、异常路径

### B.9 最小验证路径（demo 步骤）

1. **RMM**：模板共享 granule + RO 映射（两个 Realm 读同一页）；
2. **COW**：写触发私有页 + 内容一致性；
3. **快照/恢复**（先不带共享模板）：REC + 私有页；
4. **组合**：快照 + 共享模板 + COW；fork 2 个实例；
5. **度量**：共享页数、私有页数、启动时间、恢复时间。
