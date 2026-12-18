# Agent 沙箱镜像机制研究（E2B / Firecracker）

围绕 E2B 开源运行时与 Firecracker 的 agent 沙箱机制做的一轮系统调研，产出六份互相引用的文档。

## 文档索引（建议按此顺序阅读）

| 文档 | 内容 |
|---|---|
| [agent-sandbox-image-research.md](agent-sandbox-image-research.md) | **行业全景**：E2B/Daytona/Modal/Docker/Cloudflare/Azure/OpenAI 等家的镜像构建方式、"是不是内存镜像"的三流派判定、冷启动 vs 快照恢复对比 |
| [e2b-overlayfs-uffd-mechanism.md](e2b-overlayfs-uffd-mechanism.md) | **深度机制**：OverlayFS 机制与 Firecracker 交互接口、guest 内 vs 宿主侧两条 COW 路线、UFFD 页面状态机、NBD 用户态块栈、路线 A/B 主流性与厂家映射、进程装配（unshare/cgroup/netns） |
| [e2b-orchestrator-explained.md](e2b-orchestrator-explained.md) | **白话版**：orchestrator（每节点一个的"沙箱管家"）的核心流程，用酒店/存档比喻讲清创建/运行/暂停/分叉四大阶段与五件"法宝" |
| [e2b-uffd-lifecycle.md](e2b-uffd-lifecycle.md) | **UFFD 流程**：microVM 拉起八步、增量内存快照何时"结晶"、base+增量层链如何"合体但不合并"、uffd 底层接口与 UDS/memfd 交接源码级讲解 |
| [e2b-mini-verification-lab.md](e2b-mini-verification-lab.md) | **动手实验**：不用装 E2B，用几条 curl + Firecracker 原生快照/UFFD 能力亲手验证全流程（内网友好） |
| [e2b-uffd-code-reading-map.md](e2b-uffd-code-reading-map.md) | **代码走读地图**：10 站走读路线（官方示例 → E2B uffd 包 → block 栈 → Firecracker Rust 侧），函数名全部经源码验证 |
| [firecracker-snapshot-uffd-demo-guide.md](firecracker-snapshot-uffd-demo-guide.md) | **官方资产盘点**：Firecracker 仓库自带的示例/集成测试如何覆盖"快照+uffd"完整场景（test_uffd.py 全链路、23 个快照用例、性能基准），及官方能力与 E2B 生产层的分界线 |
| [uffd-analysis/](uffd-analysis/uffd-analysis.md) | **内核侧调研（连载中）**：基于 Linux 7.4-rc2 源码的 userfaultfd 一手分析——"内核负责检测与暂停、用户态负责策略与填充"的设计哲学、UAPI/数据结构/注册与缺页路径。与本系列"消费端视角"（FC/E2B）互补的"实现端视角"；章节持续填充中，后续同步更新 |
| [confidential-vm-snapshot-migration-research.md](confidential-vm-snapshot-migration-research.md) | **机密 VM 专题**：TDX/SEV-SNP/CCA 的机密沙箱现状、为什么"基于快照的内存超分"在机密模型下结构性不可行（加密不可见/禁止克隆/信任反转）、TDX 1.5/SEV-SNP/CCA 的迁移与检查点恢复成熟度、限制约束与对 agent 沙箱的启示（含来源与核实状态标注） |
| [cpu-ai-insights/cpu-ai-competitiveness.md](cpu-ai-insights/cpu-ai-competitiveness.md) | **CPU × AI 竞争力洞察**：ARM 服务器 CPU（Neoverse/SVE2/SME/SME2/KleidiAI/带宽/CXL 3.0）为主、x86 AMX/AVX-512 对照；推理经济学（decode 带宽/compile 算力）、agent 负载画像（多 agent 核数与内存模型）、六个可发挥的独特价值与风险（附论文/厂商来源） |
| [cpu-ai-insights/arm64-isa-hpc-operator-optimization.md](cpu-ai-insights/arm64-isa-hpc-operator-optimization.md) | **ARM64 芯片级加速指令与算子优化实战**：Neon/SVE/SVE2/SME/SME2、DotProd/I8MM/BF16/FP8、AES/PMULL/SHA/SM3/SM4、MOPS/CSSC/LSE 全景；Fugaku/Graviton/Grace/Apple M/Kunpeng 平台对照；CPU 甜点场景 vs GPU；12 条优化方法学 + 编译器 vs 手写汇编边界；GEMM 微内核实测（1→32.5 GFLOPS）与 AES-GCM 实测；8 周学习路径与练习；§11 大模型数值类型选择（int8/fp16/bf16/fp8/int4 的判断依据、决策树、训练/推理配方） |
| [model-quantization/quantization-guide.md](model-quantization/quantization-guide.md) | **量化全流程教程**：直觉与数字账 → 原理（仿射/outlier/GPTQ/AWQ/SmoothQuant/旋转）→ 格式与工具速查 → Qwen4-35B-A3B（MoE）实战（AWQ/GPTQ/FP8/GGUF 命令）→ KV cache 量化专章 → 混合精度 → 评估与避坑清单 |
| [openeuler-tlbi/openeuler-targeted-tlbi.md](openeuler-tlbi/openeuler-targeted-tlbi.md) | **openEuler 定向 TLBI 特性谱系（逐特性重写版）**：7 个特性分开讲——TLBI RANGE（upstream）、TLBI_IPI（openEuler）、HCR_NOFB（25.03）、DVMBM（HiSi）、Local-only（PR）、Directed Stage-2（v4 未合并）、FEAT_TLBID/vTLBID（RFC/未合并）；每个特性标注上库状态、核心流程角色、互斥/依赖；附总览表、互斥矩阵与流程图 |
| [openeuler-tlbi/openeuler-direct-tlbi-kvm.md](openeuler-tlbi/openeuler-direct-tlbi-kvm.md) | **Direct TLBI 专题（未合并补丁系列）**：KVM arm64 `Directed stage-2 TLB invalidation`（OLK-6.6 v4）——不广播 VMID TLBI、只 kick 本 VM vCPU、重入前本地失效；机制细节、上下文流程、v1→v4 演进、VFIO/Realm/pinned 排除项与风险评估（明确区别于 25.03 已发布特性与 FEAT_TLBID） |
| [openeuler-tlbi/openeuler-tlbi-2503-patches.md](openeuler-tlbi/openeuler-tlbi-2503-patches.md) | **25.03 TLBi 优化补丁清单与溯源**：openEuler-1.0-LTS 10 补丁系列（2021-12，v1/v2）逐条链接；Gitee issue #I4BLL0 动机数据；`disable_tlbflush_is` 与 `HCR_EL2.FB`（kvm-arm.hcr_nofb）两项核心补丁细读；25.03 配置 ↔ 补丁映射；OLK-6.6 后续修复线索；§8 代码导读、§10 流程图、§11 核心路径 |
| [openeuler-tlbi/mm-context-primer.md](openeuler-tlbi/mm-context-primer.md) | **arm64 mm/context 前置知识**：ASID/TTBR0/switch_mm/context.c ASID 分配器/mm_cpumask 从零讲起；上下文切换、TLB 失效、mm_cpumask 三条核心路径（Mermaid 图）；补丁改动逐条映射；常见误区 |
| [openeuler-tlbi/host-s1-tlbi-scenarios.md](openeuler-tlbi/host-s1-tlbi-scenarios.md) | **Host EL1 stage-1 TLBI 主流场景与代码路径**：释放（munmap/exit/MADV_DONTNEED/truncate）、改权限（mprotect/userfaultfd WP/NUMA/clear_refs）、迁移（fork COW/mremap）、rmap（回收/迁移/KSM/writeback/THP）、ASID 回绕；mmu_gather→tlb_finish_mmu→arm64 tlb_flush 主干；25.03 哪些走 IPI 哪些仍广播（range 仍广播） |

## 核心结论速览

- 主流 agent 沙箱的"镜像"= Dockerfile/OCI → 平台构建成模板/快照 → 创建沙箱即恢复快照；
- microVM 系（E2B 等）的模板字面上就是**内存快照（memfile）+ rootfs + vmstate**，启动靠 userfaultfd 惰性取页 + COW 共享；
- 磁盘侧与内存侧是同一套 COW 模式的两个实例（E2B 源码中同一 `block` 栈同时服务 UFFD 与 NBD）。

信息来源：E2B 开源仓库（github.com/e2b-dev/infra）、Firecracker 官方文档与源码、Linux 内核文档、各家官方文档与博客，全部交叉验证。
