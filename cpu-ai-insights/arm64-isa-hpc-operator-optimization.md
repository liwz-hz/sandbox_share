# ARM64 芯片级加速指令、CPU 甜点场景与算子优化实战指南

> 定位：一份"从指令集到产业落地、再到亲手优化一个算子"的深度调研 + 学习手册。
> 适用读者：熟悉 C/C++、想进入 ARM64 高性能算子/库优化（AI 推理、HPC、密码学、数据库/基础设施）方向的工程师。
> 配套：本目录 `cpu-ai-competitiveness.md`（CPU × AI 竞争力宏观分析）；本文聚焦**指令级能力**与**算子级方法**。
> 验证说明：指令/平台事实标注了来源；文中本机实测数据来自 Apple M5（macOS 26.5.1，Apple clang 21.0.0，OpenSSL 3.6.2），仅作教学示意，不代表服务器峰值。

---

## 0. 任务规划与分解（先看这张表）

用户需求被拆成 8 个工作包，文档即按此组织：

| # | 工作包 | 产出 | 对应章节 | 验收标准 |
|---|---|---|---|---|
| 1 | 明确问题与学习目标 | 心智模型（CPU vs GPU、roofline） | §1 | 能说清"什么时候该在 CPU 上做算子优化" |
| 2 | ARM64 加速指令全景调研 | 分层指令图谱 + 特性矩阵 | §2 | 覆盖 Neon/SVE/SVE2/SME/SME2/矩阵/密码/标量内存/安全 |
| 3 | 芯片与平台生态调研 | 主流 ARM64 服务器/PC/HPC 芯片能力对照表 | §3 | 至少覆盖 10 个代表性芯片/平台，标注 SVE2/SME 等 |
| 4 | 产业界 HPC/数据中心场景调研 | "CPU 甜点 vs GPU"场景表 + 判定清单 | §4 | 每个场景能对应到具体指令和代表产品/软件 |
| 5 | 算子优化通用方法学 | 12 条可迁移思路 + 编译器/手写汇编边界 | §5 | 能解释每步优化的收益来源与验证方法 |
| 6 | 典型场景 A：GEMM 微内核 | 从 naive 到 Neon 微内核的完整代码+实测+演进路线 | §6 | 本地可复现，实测数据与 roofline 解释自洽 |
| 7 | 典型场景 B：AES-GCM 密码算子 | 指令组合、流水线思路、本地 OpenSSL 实测 | §7 | 能说明 AES/PMULL 如何协同、为何小包慢 |
| 8 | 学习路径、误区与资料 | 分阶段练习清单 + 参考链接 | §8/§9/§10 | 读者可按图索骥完成 4 阶段练习 |

执行顺序：**先建模型（§1）→ 认指令（§2/§3）→ 看场景（§4）→ 学方法（§5）→ 做案例（§6/§7）→ 按路径练（§8）**。

---

## 1. 心智模型：CPU 与 GPU 的分工，以及"优化"到底在优化什么

### 1.1 一个比喻

- **GPU** = 一支万人流水线工厂：同一道工序同时铺开几万个工人，吞吐惊人；但换工序（kernel launch）、传物料（PCIe/HBM 拷贝）、处理"每人料不同"（分支/不规则访问）时开销大。
- **CPU** = 一间间带大仓库的精密作坊：每间作坊工人少（每核 2–8 个向量管道），但仓库大（L1/L2/L3 + 大容量 DDR）、换工序几乎零成本（分支预测、乱序执行）、擅长"来料不一、步骤复杂"的活。
- **ARM64 的芯片级加速指令**就是给这些作坊配的**专用工具**：向量流水线（Neon/SVE）、矩阵工作台（SME）、密码机（AES/SHA/PMULL）、字符串搬运机（MOPS）、原子计数器（LSE）等。

### 1.2 Roofline：先判断你的算子卡在"算"还是"搬"

```
性能上限 = min( 峰值算力,  峰值带宽 × 算术强度 )
算术强度 AI = 浮点/整数运算量(FLOP/OP) ÷ 访存字节数(Byte)
```

- **计算受限（compute-bound）**：AI 高，优化方向是"喂饱 FMA/矩阵单元"——寄存器分块、多累加器、指令选择（FMA/dot/matrix）、减少依赖链。典型：大矩阵乘 GEMM、卷积、密码学批量加密（AES 多块流水）。
- **访存受限（memory-bound）**：AI 低，优化方向是"少搬、早搬、并行搬"——算子融合、量化压缩、缓存分块、预取、NUMA 亲和、多线程打满内存通道。典型：GEMV（batch=1 的 LLM decode）、softmax/layernorm、逐元素激活、稀疏/图遍历、数据库扫描、压缩。
- 先测再改：用 `perf stat` 看 IPC、cache-miss、stall；用 roofline 画点，确认离哪条"屋顶线"近，再决定往哪使劲。

### 1.3 为什么 CPU 在"甜点区"能赢 GPU（结论先行，§4 展开）

1. **小批量/低延迟**：LLM decode（batch=1）、MoE 路由、推荐、KV cache、投机解码；GPU kernel launch（µs 级）+ 小 grid 低占用；CPU 单核延迟低、缓存大、无设备拷贝。
2. **分支/不规则/稀疏**：数据库 join/排序/哈希、图计算、JSON/正则、压缩、EDA、离散事件仿真；CPU 乱序执行 + 分支预测 + 大缓存 + SVE2 gather/scatter。
3. **密码学/安全**：TLS/IPsec 终止、大量并发小握手、区块链、机密计算（Arm CCA/Realm）；CPU 有 AES/SHA/PMULL/SM3/SM4 指令，GPU 不适合海量短连接与密钥隔离。
4. **内存容量与一致性**：内存数据库、缓存、图库；CPU 插槽支持大容量 DDR/一致性内存（如 Grace NVLink-C2C），GPU HBM 容量/成本受限。
5. **控制面/虚拟化/OS**：hypervisor、容器、存储网络栈、5G RAN、边缘实时；GPU 跑不了这些。
6. **HPC 强扩展/复杂耦合**：CPU-only 超算（Fugaku/A64FX）在稀疏求解、非规则网格、多物理场耦合上仍有优势；CPU+GPU 异构中 CPU 负责 MPI rank、局部小求解、前后处理。

> 反向结论也要记住：**大 batch 稠密 GEMM/卷积/训练、超大模型吞吐**，GPU/专用加速器仍是王者；CPU 优化是在"甜点区"把每一分硬件能力榨出来，而不是全面替代 GPU。

---

## 2. ARM64 芯片级加速指令全景（按能力分层）

### 2.1 总览图

```
AArch64 指令能力
├─ 基础：整数/分支/FP + Advanced SIMD (Neon, 128-bit, 32 寄存器)   ← 所有 ARMv8/ARMv9 都有
├─ 向量可伸缩：SVE → SVE2（VLA 128–2048b, 谓词, gather/scatter, DSP/密码）
├─ 矩阵可伸缩：SME → SME2（ZA 二维 tile, 外积 FMOPA, streaming SVE, 多向量/LUTI）
├─ AI 数据/矩阵：FP16, DotProd(SDOT/UDOT), I8MM(SMMLA/UMMLA), BF16(BFDOT/BFMMLA), F32MM/F64MM(FMMLA), FP8(Armv9.5)
├─ 密码/校验：AES, PMULL, SHA1/SHA2/SHA3/SHA512, SM3/SM4, CRC32, RNDR/RNDRRS
├─ 标量/内存/同步：LSE/LSE2/LSE128 原子, LRCPC, CSSC(标量短序列), MOPS(CPY*/SET*), LS64, WFxT, HBC
└─ 安全/虚拟化/系统：MTE, PAC, BTI, GCS, RME/CCA, TLBI RANGE, VHE/NV, MPAM, AMU
```

### 2.2 逐类速览（作用、指令例子、甜点、注意点）

| 能力 | 关键指令/特性 | 解决什么问题 | 甜点算子/场景 | 注意点 |
|---|---|---|---|---|
| **Neon / Advanced SIMD** | `FMLA/FMLS`、`ADD/MLA`、`LD1/ST1`、`TBL`、`AESE`、`SDOT`、`SMMLA`、`BFMMLA`、`FMMLA` | 128-bit 定长 SIMD；32 个 128-bit 寄存器；基线能力，所有 ARM64 都有 | 图像/音视频、密码学、通用 ML 推理、量化、字符串/解析、小矩阵 | 定长 128-bit（4×fp32/8×fp16/16×int8）；寄存器 32 个；需要手写 tail/边缘处理 |
| **SVE** | 谓词 `P0–P15`、`svfloat32_t`、`svmla`、`svld1`、`svld1_gather`、`svwhilelt`、`FADDV`、`PREFETCH` | 向量长度无关（VLA，128–2048b，步进 128b）；每元素谓词；gather/scatter；首错故障（FFR） | 通用 HPC、科学计算、DSP、基因组、稀疏/不规则访问、数据库过滤 | 代码不能假设固定 VL；按 `svcntb()` 写；不同 CPU VL 不同（V1 256b、V2/N2 128b、A64FX 512b） |
| **SVE2** | SVE 全部 + 整数 DSP、`MATCH`、`HISTCNT`、`BITPERM`、`PMULLB/T`、`AES`/`SHA3`/`SM4` 的 SVE 版（可选扩展） | 在 SVE 基础上补齐窄类型 SIMD、位操作、密码学、查找/直方图等 | 编解码、压缩、字符串匹配、密码学、基因组、图像处理、数据库 | 需要 Armv9 或带 SVE2 的实现；并非所有“支持 SVE”的 CPU 都支持 SVE2（如 A64FX 只有 SVE） |
| **SME** | `ZA` 二维矩阵寄存器堆、`FMOPA/BFMOPA/SMOPA` 外积、`SMSTART/SMSTOP` streaming 模式、`LDR/STR ZA`、tile slice | 面向矩阵的硬件：把两个向量做外积并累加到二维 tile；支持转置/切片 | 中小规模 GEMM、AI 推理/训练、科学矩阵运算、信号处理 | Armv9.2+；需要编译器支持（SME ABI）；VL 与 streaming VL 可不同；主要靠 intrinsics/汇编/库（KleidiAI） |
| **SME2** | 多向量运算（2/4 个向量一组）、多向量谓词、`LUTI4` 查表、多向量点积/FMA、tile 多块 load/store、FP8（Armv9.5 起） | 一条指令干多份向量工作，提升 SME 利用率与吞吐；查表/量化更快 | LLM 量化 GEMV/GEMM、注意力、卷积、量化/反量化、查找表类激活 | Armv9.4+；硬件与工具链较新；是 KleidiAI/llama.cpp 等当前重点优化目标 |
| **FP16 / BF16** | `FMLA`(fp16)、`BFCVT/BFDOT/BFMMLA`、`FMLAL`、`FMMLA`（F32/F64） | 半精度/bf16 算力翻倍、带宽减半；bf16 动态范围接近 fp32 | AI 推理/训练、混合精度 HPC、图像/语音 | 精度/溢出/舍入差异；CPU 支持不一（BF16 需 Armv8.6+）；注意转换开销 |
| **DotProd / I8MM** | `SDOT/UDOT`（4 个 int8 点积→int32）、`SMMLA/UMMLA/USMMLA`（int8 矩阵块）、`BFDOT/BFMMLA` | int8/bf16 量化推理；把乘法吞吐提升 2–4× | 量化 LLM/CNN 推理、推荐、语音 | 量化 scale/零点、溢出/饱和、激活/权重布局；需要 pack |
| **密码学** | `AESE/AESD`、`AESMC/AESIMC`、`PMULL/PMULL2`、`SHA1*/SHA256*/SHA512*`、`SHA3` 系列、`SM3*/SM4E/SM4EKEY`、`CRC32*`、`RNDR/RNDRRS` | 硬件 AES 轮函数、64×64→128 多项式乘（GHASH）、哈希/国密指令、校验、随机数 | TLS/IPsec、VPN、磁盘加密、区块链、密码哈希、国密合规、存储校验 | AES-GCM 需 AES+PMULL 配合；小包延迟与流水线启动开销；多块并行/多流交错；密钥隔离/侧信道 |
| **标量/内存/同步** | `LSE`（`LDADD/CAS/SWP`）、`LSE2`（原子+非特权 load/store）、`LRCPC`、`CSSC`（`ABS/CNT/CLZ/CTZ/REV/RBIT/SMAX/UMAX...`）、`MOPS`（`CPY*/SET*`）、`LS64`（`LD64B/ST64B`） | 原子操作免 LL/SC 重试；短标量序列一条指令；memcpy/memset 硬件优化；64B 原子访问 | 数据库/并发数据结构、分配器、压缩、解析、网络栈、内存拷贝 | LSE 需 Armv8.1+；MOPS 需 Armv8.8+ 且需编译器/内核/libc 使用；CSSC 需 Armv8.7+ |
| **安全/虚拟化/系统** | `MTE`（内存标签）、`PAC`/`BTI`/`GCS`、`RME/CCA`（机密计算）、`TLBI RANGE`、`VHE/NV`、`AMU/MPAM` | 内存安全、控制流完整性、机密 VM、TLB 失效范围优化、虚拟化与性能监控 | 云原生安全、机密计算、多租户、可观测性 | 安全特性通常不是直接提速，而是"可开启/可合规"；TLBI RANGE 是 25.03 定向 TLBI 的基础（见 `openeuler-tlbi/` 系列） |

> 版本速查（简化；各小版本/可选扩展的精确对应以 CPU TRM / Linux HWCAP 为准）：
> Armv8.1 LSE；Armv8.2 FP16、DotProd、SVE；Armv8.4 TLBI RANGE；Armv8.6 BF16、I8MM、F32MM/F64MM；Armv8.7 CSSC 等；Armv8.8 MOPS；Armv9.0 SVE2（+ 密码/安全增强）；Armv9.2 SME；Armv9.4 SME2；Armv9.5 FP8。

### 2.3 三个最容易混的扩展：Neon vs SVE vs SME

| | Neon / ASIMD | SVE / SVE2 | SME / SME2 |
|---|---|---|---|
| 向量宽度 | 固定 128-bit | 可伸缩 128–2048-bit（硬件定） | 可伸缩 SVL（通常 128/256/512-bit 起），另有 ZA 矩阵 |
| 寄存器 | 32 × 128-bit | 32 个 z 寄存器（变长）+ 16 个谓词 p | 32 个 z（streaming）+ 谓词 + ZA 二维阵列 + 额外状态 |
| 编程模型 | 固定 lane 数，手写 tail | **VLA**：循环用 `svwhilelt` 驱动，谓词天然处理 tail；gather/scatter | **外积 + tile 累加**：`FMOPA ZA.S, P0/M, P1/M, Zn.S, Zm.S`；streaming 模式进入/退出 |
| 典型场景 | 通用基线、密码学、小算子、移动/桌面 | 服务器 HPC、编解码、基因组、数据库、AI 向量算子 | 矩阵密集 AI/HPC：GEMM、卷积、注意力、量化推理 |
| 产业例子 | 所有 ARM64；Ampere Altra、Kunpeng 920 | A64FX(512b)、Graviton3(256b SVE)、Graviton4/Grace/N2(128b SVE2) | Apple M4/M5、Armv9.2+ 新核、KleidiAI 微内核 |

---

## 3. 芯片与平台生态调研：谁支持什么

> 选型时不要只看"Armv9"；**要看具体实现了哪些可选扩展**（SVE2？SME？I8MM？BF16？crypto？）。运行时用 `getauxval(AT_HWCAP/AT_HWCAP2)`（Linux）或 `sysctl hw.optional.arm.*`（macOS）探测，做多版本分发。

| 平台/芯片 | 微架构/ISA | 向量/矩阵能力 | 特色/产业位置 |
|---|---|---|---|
| **Fujitsu A64FX** | Armv8.2-A + SVE | **SVE 512-bit**（无 SVE2/SME）；HBM2 ~1 TB/s | 驱动 Fugaku（2020 年 6 月 TOP500 第 1，442 PFLOPS）；CPU-only HPC 标杆 |
| **AWS Graviton3/3E** | Neoverse V1，Armv8.4-A | SVE 256-bit（2×256-bit）、bf16 | 云上 HPC/AI 推理（C7g/Hpc7g） |
| **AWS Graviton4** | Neoverse V2，Armv9.0-A | **SVE2 128-bit**（4×128-bit 管道）；96 核/插槽 | 云通用/HPC/数据库/AI 推理（R8g/M8g/C8g） |
| **AWS Graviton5** | Neoverse V3，Armv9.2-A | SVE2 128-bit；192 核/3.3 GHz（2026 GA，wiki） | 新一代云实例（M9g） |
| **NVIDIA Grace** | Neoverse V2，Armv9.0-A | SVE2 128-bit；72 核/CPU（Grace Superchip 144 核） | LPDDR5X ~1 TB/s、NVLink-C2C 900 GB/s；Grace Hopper/Grace Blackwell HPC+AI 异构 |
| **Microsoft Azure Cobalt 100** | Neoverse N2，Armv9.0-A | SVE2 128-bit | 云原生/Azure 自研 CPU |
| **Google Axion** | Neoverse V2 | SVE2 128-bit | 云数据中心 |
| **Alibaba Yitian 710** | Neoverse N2 | SVE2 128-bit | 阿里云自研 CPU |
| **Ampere Altra / Altra Max** | Neoverse N1，Armv8.2-A | Neon 128-bit（无 SVE） | 高核数云原生（80/128 核）；依赖 Neon/标量优化 |
| **AmpereOne** | Ampere 自研核（Armv8.x 系） | Neon（公开资料未见 SVE/SME） | 云/数据库/媒体编码 |
| **Apple M4 / M5** | Armv9.2-A 系 | **SME**（M4）；**SME/SME2/SME2p1**（M5 本机 sysctl）；无 SVE（但 SME streaming 模式提供 SVE2 子集） | PC/边缘 AI、创作者；Apple 生态（Accelerate/MLX 等可受益） |
| **Huawei Kunpeng 920** | 自研 TaiShan 核，Armv8.2-A | Neon 128-bit（无 SVE）；密码扩展 | 国产服务器/云（openEuler 生态、GaussDB/openGauss、鲲鹏 HPC 使能）；我们前面研究的 openEuler 25.03 TLBi 优化正是鲲鹏 920 场景 |
| **Arm Neoverse N2/N3 / CSS** | Armv9.0 / 9.2 | SVE2 128-bit（N2/N3）；CSS 可集成 | 云/基础设施 IP 授权 |
| **SiPearl Rhea1 / 欧洲 HPC** | Neoverse V1 系 | SVE 256-bit | 欧洲 HPC 芯片（规划/部署中） |
| **Fujitsu MONAKA（后续）** | Armv9 系（公开路线） | 面向 HPC/AI 的新一代 | Fugaku 后继（2020s 末路线） |

**读表要点**：
- 云上最常见的高性能 ARM64（Graviton4、Grace、Axion、Cobalt 100）都是 **SVE2 128-bit**，不是 256/512；
- **SVE 不等于 SVE2**：Graviton3/A64FX 只有 SVE；需要 SVE2 指令（MATCH/HISTCNT/BITPERM/SVE2 密码等）时要用 HWCAP2 检测；
- **SME/SME2 目前主要在 Apple M4/M5、Armv9.2+ 新核**；服务器侧支持仍在扩散；
- **国产鲲鹏 920 是 Armv8.2-A（Neon，无 SVE）**，面向它的优化要用 Neon + crypto + 标量/内存优化；不要照搬 SVE 代码。

---

## 4. 产业界 HPC / 数据中心：CPU 甜点场景（比 GPU 有优势的领域）

| 领域 | 典型负载 | 为什么 CPU 有优势（vs GPU） | 用到的 ARM64 加速能力 | 产业/软件例子 |
|---|---|---|---|---|
| **AI 小批量推理 / LLM decode** | batch=1/小 batch GEMV、MoE 路由、KV cache 读写、采样、tokenizer | 延迟敏感；GPU launch/PCIe 开销大、小 grid 占用低；CPU 大内存容量/带宽（Grace 1 TB/s）可放整模型 | Neon/SVE2 FMA、`SDOT/UDOT`、`SMMLA`、`BF16`、SME/SME2 外积、LUTI4 | KleidiAI 微内核（llama.cpp/PyTorch/ExecuTorch 等集成）、oneDNN/ACL、ArmPL、Apple M 系 SME2 |
| **HPC 科学计算** | 天气/CFD/FEA、分子动力学、量子化学、FFT、稀疏求解、stencil | 强扩展、复杂依赖、非规则网格、多物理场耦合；GPU 适合规则稠密但 CPU 在中小规模/稀疏/混合负载更灵活 | SVE/SVE2（VLA、gather/scatter、谓词）、SME 矩阵、FP64、大缓存 | Fugaku/A64FX（SVE 512b + HBM2）、Grace、OpenFOAM/GROMACS/LAMMPS/Quantum ESPRESSO/OpenBLAS/ArmPL |
| **数据库 / 实时分析** | SQL 执行、hash join、排序、过滤/聚合、事务、索引 | 分支多、数据不规则、强一致性/事务；CPU 大缓存 + 乱序执行 + 原子指令；内存容量大 | LSE/LSE2 原子、CRC32、SVE2 `MATCH/HISTCNT/BITPERM`、gather/scatter、MOPS | Graviton4/Cobalt/Axion 云数据库（PostgreSQL/MySQL/Redis/RocksDB 等）、ClickHouse/分析引擎 SIMD |
| **密码学 / 安全 / 机密计算** | TLS/IPsec 握手与批量加密、VPN、磁盘加密、区块链、国密、密码哈希 | 海量并发短连接、低延迟、密钥隔离；GPU 不适合密钥隔离与海量小包；CPU 有专用密码指令 | AES/PMULL（GCM）、SHA1/2/3/512、SM3/SM4、CRC32、RNDR、RME/CCA、MTE | OpenSSL/BoringSSL/Linux kernel crypto（`arch/arm64/crypto`）、TLS 终止、机密 VM（CCA） |
| **压缩 / 存储 / 网络** | zstd/zlib/LZ4、校验和、JSON/CSV 解析、DPDK/网络包处理、5G vRAN L1 | 内存/分支密集、逐包低延迟；CPU 可编程、与内核/网卡亲和 | MOPS、CRC32、SVE2 `MATCH/HISTCNT`、Neon `TBL`、LSE 原子、L1 向量指令 | zlib-ng/zstd、DPDK、5G RAN、SmartNIC/DPU 控制面 |
| **基因组 / 生物信息** | 序列比对（Smith-Waterman）、k-mer 计数、变异检测、单细胞分析 | 大量短序列/不规则访问；CPU + 大内存；SVE gather/scatter/谓词适合 | SVE/SVE2、Neon、大缓存/内存带宽 | Fugaku 基因组分析、云端基因组流水线（Graviton/Neoverse） |
| **图计算 / 推荐 / 稀疏** | BFS/SSSP/PageRank、图数据库、稀疏矩阵乘、推荐召回 | 不规则访存、分支、小 frontier；GPU 利用率低；CPU 缓存层级 + 乱序执行 | SVE gather/scatter、SVE2、LSE 原子、大容量内存 | 图数据库/分析框架、推荐系统召回/排序特征处理 |
| **金融 / 低延迟** | 风控、订单撮合、Monte Carlo、定价、实时流处理 | 微秒级延迟、确定性、单线程性能；GPU 传输/启动延迟不划算 | 高主频核、大缓存、AES/CRC、标量/向量混合 | 交易/风控系统、实时分析 |
| **边缘 / 汽车 / 机器人 / 移动** | 端侧 AI、SLAM、音频/图像、实时控制 | 功耗/面积受限、实时性、集成度；CPU 直接跑 OS + 推理 | Neon、SVE2（部分）、SME/SME2（新端侧/PC）、CSSC/MOPS | 手机 SoC、Apple M 系、车载/机器人平台 |
| **控制面 / 虚拟化 / 云原生** | Hypervisor、容器、编排、存储栈、无服务器 | 通用计算+OS 调度+虚拟化；GPU 无法替代 | VHE/NV、RME/CCA、MTE、PAC/BTI、TLBI RANGE | 云厂商 ARM 实例、机密容器/VM、openEuler/KVM 优化（TLBi、HCR_NOFB 等） |

### 4.1 "这个负载该不该用 CPU 优化"判定清单

```
[ ] 延迟敏感（p99 < ms）或小批量（batch=1~32）？          → CPU 更合适
[ ] 分支/不规则/稀疏访问占比高？                         → CPU 更合适
[ ] 每个请求要独立密钥/权限隔离（TLS、机密计算）？         → CPU 更合适
[ ] 数据量超出 GPU HBM 或需要大容量 DDR/NUMA 内存？        → CPU 更合适
[ ] 已有 CPU 侧前后处理占大头（tokenizer、采样、数据库、调度）？ → 在 CPU 上做融合/向量化收益大
[ ] 稠密大 GEMM/卷积/训练、batch 很大、吞吐优先？          → GPU/NPU 更合适（CPU 做辅助）
```

---

## 5. 算子优化的通用方法学（可迁移的 12 条思路）

> 记住：**大部分性能来自"数据搬运/循环结构/并行"而不是"把 C 写成汇编"**。汇编/内建函数是放大器，不是起点。

### 5.1 思路清单（按收益优先级）

1. **先定位瓶颈**：roofline + `perf stat`（cycles、instructions、IPC、cache-miss、stall）；分清 compute-bound / memory-bound / latency-bound。
2. **换循环顺序 / 提升局部性**：如 GEMM 的 `i-j-k` → `i-k-j`，让 B、C 行连续；这是很多算子 10× 收益的来源。
3. **缓存分块（cache blocking）**：让工作集装进 L1/L2/L3（典型 L1 32–64KB、L2 0.5–2MB、L3 几十 MB）；MC/KC/NC 分块。
4. **寄存器分块 / 微内核（microkernel）**：MR×NR 小块累加器常驻寄存器；外层循环分块+打包；这是 BLAS/KleidiAI 的核心结构。
5. **数据打包（packing）**：按微内核访存顺序重排 A/B 面板，保证连续、对齐、无跨步；权重一次 pack 多次复用（推理场景）。
6. **向量化与指令选择**：Neon → SVE（VLA+谓词）→ SME（外积）；选对指令：`FMLA`、`SDOT/UDOT`、`SMMLA/UMMLA`、`BFDOT/BFMMLA`、`FMOPA`、`AES+PMULL`。
7. **延迟隐藏 / ILP**：多个独立累加器打断 FMA 依赖链（FMA 延迟 ~3–5 cycle，吞吐 1–2/cycle）；软件流水；独立块交错（AES 多块、SHA 多流）。
8. **尾部/边界处理**：SVE 用 `svwhilelt` 谓词天然处理 tail；Neon 用标量/掩码收尾；避免为 tail 写复杂分支。
9. **内存系统优化**：对齐（64B cache line）、预取（`PRFM`/`__builtin_prefetch`）、huge page/THP、NUMA first-touch、避免 false sharing、控制拷贝（零拷贝/融合）。
10. **多线程与调度**：OpenMP/pthreads；线程绑核（`taskset`/`sched_setaffinity`）；按 NUMA 节点切分；负载均衡；避免过度同步；小任务批处理（提升并行粒度）。
11. **算法/数学级优化**：算子融合（GEMM+epilogue、softmax+quant、RMSNorm+量化）、量化（fp32→fp16/bf16/int8/fp8）、稀疏/剪枝、查表/多项式近似（exp/sigmoid/gelu）、减少重复计算、混合精度。
12. **多版本分发 + 验证**：运行时探测 HWCAP，按 CPU 选择 Neon/SVE2/SME2 实现；随机长度/对齐/边界差分测试；sanitizer；性能回归基准。

### 5.2 编译器 vs 手写汇编：到底差在哪、值不值

**编译器擅长**：规则循环自动向量化（`-O3 -mcpu=neoverse-v2`）、常量折叠、内联、简单展开、指令调度。
**编译器不擅长 / 手写（或 intrinsics）更有优势的地方**：
- **微内核级寄存器分配与分块**：C 编译器很难自己发明"4×8 寄存器分块 + 累加器常驻 + 面板打包"；你不写微内核，它通常只能生成"每 k 次迭代读写 C 内存"的代码（实测差 ~1.8×，§6）；
- **SME/SME2 外积与 tile 调度**：需要显式 ZA tile 使用、streaming 模式、多向量组合，自动向量化基本覆盖不到（KleidiAI 手写微内核）；
- **密码学指令组合**：AES 轮函数 + PMULL GHASH 规约 + 多块交错，编译器不会自动把 GHASH 变成 Karatsuba/多块流水；
- **特殊指令**：`SDOT/UDOT`、`SMMLA`、`BFDOT`、`MOPS`、`CRC32`、`MATCH/HISTCNT` 等需要 intrinsics/asm 或特定 pattern；
- **精细调度**：指令延迟/端口竞争、循环展开与预取距离、寄存器 spill 规避——可用 `llvm-mca` 看调度模型；
- **固定 ABI / 尾处理 / 零拷贝**：库级微内核需要稳定 ABI、无动态分配、支持分片并行（KleidiAI 的 API 设计）。

**现实预期**：
- 先写好的 C + 正确编译选项（`-O3 -mcpu=... -ffp-contract=fast`）+ 合适循环顺序/分块，往往能拿到大头（本机 naive→ikj 18×）；
- 再用 **ACLE intrinsics**（`arm_neon.h` / `arm_sve.h` / `arm_sme.h`）写微内核，通常能拿到比自动向量化 1.5–3× 的算子收益（本机 1.8×），并且可维护；
- 纯汇编只在最热的内层循环、且 profiling/llvm-mca 证明有收益时使用；不要整库手写汇编。**可移植性**：Neon 基线通用；SVE VLA 代码要避免硬编码 VL；SME/SME2 要处理 ABI 和运行时探测。

### 5.3 验证与评测纪律

- **正确性**：与标量参考实现差分；覆盖随机长度/tail/非对齐/边界（0、1、MR-1、NR-1、大 N）；整数溢出/饱和、FP 精度/NaN；ASan/UBSan/MTE（若有）。
- **性能**：预热 + 多次取中位数/最小值；绑核；避免频率波动；报告 GFLOPS/GB/s 与 roofline 位置；用 `perf stat` 看 IPC/stall/cache-miss；固定编译器版本与 flags；记录硬件型号/频率。
- **不要只测大 N**：小尺寸（如 16/64/256）常是推理/真实场景的主战场，tail 和 launch 开销会改变结论。

---

## 6. 典型实战场景 A：GEMM 微内核（算子优化"皇冠上的明珠"）

> 选它的原因：GEMM 是 AI/科学计算最核心算子，且**训练了所有算子优化的通用套路**：循环顺序 → 寄存器分块 → 指令选择 → 打包 → 分块 → 并行 → 矩阵扩展。

### 6.1 实验环境与目标

- 本机：Apple M5（10 核，ARM64），macOS 26.5.1，Apple clang 21.0.0；
- 问题：`C[N×N] = A[N×N] × B[N×N]`，float32，N=1024（每个矩阵 4 MB，共 12 MB）；
- 运算量：2·N³ = 2.147 GFLOP；单线程；取 5 次最短时间；
- 代码见 §6.6（完整可编译）。

### 6.2 三步演进与实测

| 版本 | 关键改动 | 时间 (s) | 性能 (GFLOPS) | 相对 naive |
|---|---|---|---|---|
| `naive` | 循环 `i-j-k`；内层按列访问 B、标量累加 C | 2.14 | **1.00** | 1× |
| `ikj_auto` | 循环改 `i-k-j`；`-O3 -mcpu=native` 自动向量化 j 循环 | 0.117 | **18.4** | ~18× |
| `neon_4x8` | Neon intrinsics 微内核：4 行 × 8 列（2 个 `float32x4_t`/行），8 个累加器常驻寄存器 | 0.066 | **32.5** | ~32× |

> 正确性：`neon_4x8` 与 `naive` 的 max abs diff = 0.0（同序 FMA 累加）。  
> 数据仅代表本机单核、N=1024 的小实验；真实库（OpenBLAS/ArmPL/KleidiAI）还有打包、分块、多线程、SVE/SME 等，性能会更高。

### 6.3 为什么 `naive` 只有 1 GFLOPS？

- 内层 `k` 访问 `B[k][j]`：跨步 N（4 KB），每次读一个新 cache line，几乎每条指令都在等内存；
- `C[i][j]` 每次迭代读改写同一地址，依赖链串行；
- 没有向量化（标量 FMA 一次 2 FLOP）。

### 6.4 为什么 `ikj_auto` 一下到 18.4 GFLOPS？

```c
for (int i = 0; i < n; i++)
    for (int k = 0; k < n; k++) {
        float a = A[i*n + k];
        const float *brow = &B[k*n];
        float *crow = &C[i*n];
        for (int j = 0; j < n; j++)
            crow[j] += a * brow[j];      // 连续访问 B 行、C 行 → 编译器自动用 FMLA 向量化
    }
```

- B、C 都是行连续，编译器用 4-wide `FMLA` 向量化 `j` 循环；
- 但每次 `k` 迭代都要把 C 的整行读回/写回内存（C 流量 = 2·N²·N 次 load+store），带宽成为瓶颈——所以只有 18 GFLOPS。

### 6.5 为什么 `neon_4x8` 到 32.5 GFLOPS？

```c
/* MR=4 行, NR=8 列（每行 2 个 float32x4_t 累加器） */
for (int i = 0; i < n; i += 4) {
  for (int j = 0; j < n; j += 8) {
    float32x4_t c00=0,c01=0, c10=0,c11=0, c20=0,c21=0, c30=0,c31=0;
    for (int k = 0; k < n; k++) {
      const float *b = &B[k*n + j];
      float32x4_t b0 = vld1q_f32(b);
      float32x4_t b1 = vld1q_f32(b + 4);
      float32x4_t a0 = vdupq_n_f32(A[(i+0)*n + k]);
      float32x4_t a1 = vdupq_n_f32(A[(i+1)*n + k]);
      float32x4_t a2 = vdupq_n_f32(A[(i+2)*n + k]);
      float32x4_t a3 = vdupq_n_f32(A[(i+3)*n + k]);
      c00 = vfmaq_f32(c00, a0, b0); c01 = vfmaq_f32(c01, a0, b1);
      c10 = vfmaq_f32(c10, a1, b0); c11 = vfmaq_f32(c11, a1, b1);
      c20 = vfmaq_f32(c20, a2, b0); c21 = vfmaq_f32(c21, a2, b1);
      c30 = vfmaq_f32(c30, a3, b0); c31 = vfmaq_f32(c31, a3, b1);
    }
    /* vst1q_f32 把 8 个累加器写回 C 的 4×8 块 */
  }
}
```

**收益来源拆解**（这是最值得学的部分）：
1. **累加器常驻寄存器**：8 个 `float32x4_t` 在 k 循环中一直在寄存器里，C 只在最后写一次——消除了 `ikj_auto` 每 k 次的 C 读写（访存大减）；
2. **数据复用**：每个 B 向量（`b0/b1`）被 4 行复用（4×），每个 A 标量广播被 2 列向量复用（2×）→ 每 k 次迭代 6 次 load（2 B + 4 A 广播）换 8 次 FMA；
3. **ILP 打断依赖链**：8 个独立累加器让 FMA 流水线持续有活干（单累加器会被 FMA 延迟卡住）；
4. **FMA 一条顶两**：`vfmaq_f32` = 4 路 float32 乘加，每指令 8 FLOP（2 个 FMA 单元时峰值更高）；
5. **访问顺序友好**：B 行连续、A 4 行流式（每行一个标量/步），对缓存/预取器友好。

**为什么不是一步到位？** 这个 4×8 微内核还没有：B/A 面板打包、MC/KC/NC 分块、软件预取、循环展开、SVE/SME、多线程。真实库还会在这些层面继续拿 2–10×（取决于尺寸/平台）。

### 6.6 可复现代码与命令

```c
/* gemm_bench.c — 教学用最小微内核（无 tail 处理，N 为 8 的倍数） */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <time.h>
#include <arm_neon.h>
#define N 1024
static double now_s(void){ struct timespec ts; clock_gettime(CLOCK_MONOTONIC,&ts); return ts.tv_sec+ts.tv_nsec*1e-9; }
static void fill(float*a,int n,unsigned s){ for(int i=0;i<n*n;i++){ s=s*1664525u+1013904223u; a[i]=(float)((s>>8)&0xffff)/65536.0f-0.5f; } }
static void gemm_naive(int n,const float*A,const float*B,float*C){
  for(int i=0;i<n;i++) for(int j=0;j<n;j++){ float s=0; for(int k=0;k<n;k++) s+=A[i*n+k]*B[k*n+j]; C[i*n+j]=s; } }
static void gemm_ikj(int n,const float*A,const float*B,float*C){
  memset(C,0,sizeof(float)*(size_t)n*n);
  for(int i=0;i<n;i++) for(int k=0;k<n;k++){ float a=A[i*n+k]; const float*brow=&B[k*n]; float*crow=&C[i*n];
    for(int j=0;j<n;j++) crow[j]+=a*brow[j]; } }
static void gemm_neon(int n,const float*A,const float*B,float*C){
  memset(C,0,sizeof(float)*(size_t)n*n);
  for(int i=0;i<n;i+=4) for(int j=0;j<n;j+=8){
    float32x4_t c00=vdupq_n_f32(0),c01=vdupq_n_f32(0),c10=vdupq_n_f32(0),c11=vdupq_n_f32(0);
    float32x4_t c20=vdupq_n_f32(0),c21=vdupq_n_f32(0),c30=vdupq_n_f32(0),c31=vdupq_n_f32(0);
    for(int k=0;k<n;k++){
      const float*b=&B[k*n+j]; float32x4_t b0=vld1q_f32(b), b1=vld1q_f32(b+4);
      float32x4_t a0=vdupq_n_f32(A[(i+0)*n+k]), a1=vdupq_n_f32(A[(i+1)*n+k]);
      float32x4_t a2=vdupq_n_f32(A[(i+2)*n+k]), a3=vdupq_n_f32(A[(i+3)*n+k]);
      c00=vfmaq_f32(c00,a0,b0); c01=vfmaq_f32(c01,a0,b1);
      c10=vfmaq_f32(c10,a1,b0); c11=vfmaq_f32(c11,a1,b1);
      c20=vfmaq_f32(c20,a2,b0); c21=vfmaq_f32(c21,a2,b1);
      c30=vfmaq_f32(c30,a3,b0); c31=vfmaq_f32(c31,a3,b1);
    }
    vst1q_f32(&C[(i+0)*n+j],c00); vst1q_f32(&C[(i+0)*n+j+4],c01);
    vst1q_f32(&C[(i+1)*n+j],c10); vst1q_f32(&C[(i+1)*n+j+4],c11);
    vst1q_f32(&C[(i+2)*n+j],c20); vst1q_f32(&C[(i+2)*n+j+4],c21);
    vst1q_f32(&C[(i+3)*n+j],c30); vst1q_f32(&C[(i+3)*n+j+4],c31);
  } }
int main(void){
  int n=N; float*A=aligned_alloc(64,sizeof(float)*(size_t)n*n),*B=aligned_alloc(64,sizeof(float)*(size_t)n*n);
  float*C=aligned_alloc(64,sizeof(float)*(size_t)n*n),*R=aligned_alloc(64,sizeof(float)*(size_t)n*n);
  fill(A,n,1); fill(B,n,2);
  typedef void(*fn)(int,const float*,const float*,float*);
  const char*names[]={"naive","ikj_auto","neon_4x8"}; fn fns[]={gemm_naive,gemm_ikj,gemm_neon};
  for(int t=0;t<3;t++){ double best=1e30; for(int r=0;r<5;r++){ double t0=now_s(); fns[t](n,A,B,C); double d=now_s()-t0; if(d<best)best=d; }
    printf("%-10s time=%.4fs GFLOPS=%.2f\n",names[t],best,2.0*n*n*n/best/1e9); }
  gemm_naive(n,A,B,R); gemm_neon(n,A,B,C);
  float md=0; for(int i=0;i<n*n;i++){ float d=fabsf(C[i]-R[i]); if(d>md)md=d; }
  printf("maxdiff=%.3e\n",md); return 0;
}
```

```bash
# macOS（Apple Silicon）
clang -O3 -mcpu=native -ffp-contract=fast gemm_bench.c -o gemm_bench -lm && ./gemm_bench
# Linux ARM64（Neoverse V2 / Graviton4）
clang -O3 -mcpu=neoverse-v2 -ffp-contract=fast gemm_bench.c -o gemm_bench -lm
perf stat -e cycles,instructions,cache-misses,L1-dcache-load-misses ./gemm_bench
llvm-mca -mcpu=neoverse-v2 -iterations=100 <(objdump -d ./gemm_bench | awk '/<gemm_neon>:/,/^$/')
```

### 6.7 继续深入的路线（从教学微内核到"真库"）

1. **打包（packing）**：把 B 按 NR=8/16 重排成连续面板（`B_pack[k][j..j+NR]`），A 按 MR 重排；避免每步跨步与缓存冲突，支持向量对齐加载；
2. **多级分块**：MC（L3/L2）、KC（L1/L2）、NC；外层 `for jc/kc/ic`，每次打包一块并调用微内核；这是 OpenBLAS/ArmPL 的标准结构；
3. **预取与展开**：`PRFM PLDL1KEEP` / `__builtin_prefetch` 提前 1–2 个 k 块；k 循环 2×/4× 展开；软件流水；
4. **SVE/SVE2 版**：用 `svfloat32_t`、`svwhilelt` 写 VLA 微内核；在 VL=128（Graviton4/Grace）与 VL=256（Graviton3）上同一份代码跑；`svmla` 累加；注意 NR 要按 `svcntw()` 缩放；
5. **int8 / 量化 GEMM**：`SDOT`/`UDOT`（dotprod）或 `SMMLA`/`UMMLA`（i8mm）；int8 权重 + int32 累加 + 反量化 epilogue；比 fp32 吞吐高数倍；学习 KleidiAI 的 `kai_matmul_clamp_*` 命名与 pack API；
6. **SME/SME2**：`FMOPA` 外积累加到 ZA tile（如 bf16/f16/int8→f32/i32）；SME2 多向量 + `LUTI4`；KleidiAI 中已有 SME2 mopa/dot 变体（如 `kai_matmul_clamp_bf16_qai8dxp4vsx4_qsi8cxp16vsx4_4vsx16vs_sme2_mopa` 这类微内核）；
7. **多线程**：按 MC/NC 分块给线程（每线程独立 pack 自己的 B 面板或共享只读 B_pack）；OpenMP 调度 + 绑核；注意 NUMA first-touch；
8. **框架集成**：把微内核按 KleidiAI 的"无依赖、无动态分配、只处理输出分片"的 API 风格封装，接入 PyTorch/llama.cpp/自研推理引擎。

### 6.8 从 GEMM 学到的"可迁移套路"

- **把最热的数据块留在寄存器**（累加器/权重块）是收益最大的一步；
- **循环顺序服务于访存连续性**；
- **微内核尺寸由寄存器数量决定**：Neon 32 个 128-bit 寄存器 → MR×NR 要让累加器 + A/B 加载 + 广播 ≤ 32；SVE/SME 有更多/二维寄存器，可放大；
- **复用比"更宽的向量"更重要**：一个 B 向量给多行用、一个 A 标量给多列用；
- **多累加器 = 免费 ILP**；
- **打包/分块/多线程是后续倍增器**；SIMD 只是其中一环。

---

## 7. 典型实战场景 B：AES-GCM / ChaCha20-Poly1305 加密算子

### 7.1 为什么密码学是 CPU 甜点

- TLS 1.3 / IPsec / VPN / 存储加密里，**每个连接/记录的数据量小、连接数巨大**；GPU 不适合海量短连接 + 密钥隔离；
- ARM64 有专用密码指令：AES 轮函数、PMULL（GHASH）、SHA 系列、SM3/SM4、CRC32、RNDR；OpenSSL/BoringSSL/Linux 内核都有成熟 ARM64 汇编实现；
- 机密计算（Arm CCA/Realm、MTE、PAC）让"CPU 侧安全处理"更重要。

### 7.2 AES-GCM 的指令级拆解

AES-GCM = **AES-CTR（加密/解密）** + **GHASH（认证标签）**：

```
AES 加密一个 16B 块：
  vld1q_u8  x  ← 明文/计数器块
  vaeseq_u8(x, key)   // AddRoundKey + SubBytes + ShiftRows
  vaesmcq_u8(x)       // MixColumns（最后一轮省略）
  ... 重复 10/12/14 轮（AES-128/192/256）...
  veorq_u8(x, key_final)

GHASH（GF(2^128) 上的乘法）：
  PMULL/PMULL2：64×64→128-bit 无进位多项式乘
  128×128 乘法用 Karatsuba（3 次 PMULL）或 4 次 PMULL；
  再按多项式 x^128 + x^7 + x^2 + x + 1 规约（移位+XOR 组合）；
  多个 16B 块可并行（4/8 路），隐藏 AES 与 PMULL 的延迟。
```

**优化要点（和 GEMM 一脉相承）**：
1. **多块并行**：AES 单块依赖链长（10–14 轮），同时处理 4–8 个计数器块填满流水线；
2. **stitched 模式**：把 AES-CTR 与 GHASH 交错排布，让 AES 单元和 PMULL/ALU 单元同时干活；
3. **bit-reflection 技巧**：GCM 的位序与 ARM PMULL 的自然位序相反，用 `REV64/REV32` 或预反转密钥/表，减少每块转换；
4. **小包优化**：小记录（16–256B）下，流水线启动/函数调用/标签比较开销占比高；批量/多缓冲（multi-buffer）同时处理多条连接可提高吞吐，但会牺牲单连接延迟——这是 TLS 服务器常见权衡；
5. **密钥调度**：AES 密钥扩展可预计算复用；多线程按连接分片。

### 7.3 本机实测（Apple M5，OpenSSL 3.6.2，单线程）

```
$ openssl speed -seconds 1 -evp aes-128-gcm
type             16 bytes     64 bytes    256 bytes   1024 bytes   8192 bytes  16384 bytes
AES-128-GCM     113732.43k   412257.86k  1291788.67k  3014382.93k  4335648.77k  4474585.09k
（单位：1000 bytes/s；16KB ≈ 4.47 GB/s，16B ≈ 113.7 MB/s）

ChaCha20-Poly1305   292828.78k   448995.17k   848896.00k  1237738.50k  1230528.51k  1231454.21k
（16KB ≈ 1.23 GB/s）

sha256          131698.61k   465843.52k  1017248.26k  1432769.54k  1685301.27k  1681817.60k
（16KB ≈ 1.68 GB/s）
```

**解读**：
- 大块（8–16KB）时 AES-GCM 单核 ~4.5 GB/s，明显高于 ChaCha20-Poly1305（~1.2 GB/s）和 SHA256（~1.7 GB/s）——说明 AES+PMULL 硬件指令的吞吐优势；
- 小包（16B）时 AES-GCM 掉到 ~114 MB/s（不到大块的 1/40）——**每个 TLS record 的固定开销/流水线启动主导**；这就是"批量/多缓冲/多连接交错"的价值，也是 CPU 在"大量小包"场景需要仔细优化的原因；
- 注意：这是 macOS 上 OpenSSL 的实测（可能走了 Apple 平台特定实现），但趋势与 ARMv8 密码指令的架构特性一致；服务器上用 `openssl speed -evp aes-128-gcm` 可复现自己的基线。

### 7.4 动手练习

1. 读 OpenSSL ARM64 汇编：`crypto/aes/asm/aesv8-armx.pl`、`crypto/modes/asm/ghashv8-armx.pl`（或 BoringSSL `crypto/fipsmodule/aes/asm/`）；看它如何把 4 个块交错、如何做 GHASH 规约；
2. 用 ACLE intrinsics 写一个最小 AES-CTR 单块/4 块版本（`vaeseq_u8`/`vaesmcq_u8`/`vaesdq_u8`/`vaesimcq_u8`，`-march=armv8-a+crypto`），与参考实现比对；再用 `openssl speed` 对照；
3. 尝试 GHASH：先写简单 `pmull` 实现（4 次 PMULL + 规约），再用 Karatsuba 减到 3 次，测 cycles/byte；
4. 看国密：Linux `arch/arm64/crypto/sm3-ce.c`、`sm4-ce.c`、`sm4-neon.c`（openEuler/鲲鹏场景常用），理解 `SM3SS1/SM3TT*/SM3PARTW*`、`SM4E/SM4EKEY` 的用法。

---

## 8. 学习路径（4 阶段，约 8–12 周）

| 阶段 | 目标 | 练习 | 验收标准 |
|---|---|---|---|
| **0. 工具链与测量**（1 周） | 能编译/反汇编/测性能 | `clang -O3 -mcpu=neoverse-v2`（或本机 native）、`objdump`、`llvm-mca`、`perf stat`、`getauxval` 探测 HWCAP；跑通 §6 代码 | 能解释 IPC/cache-miss/stall 指标；能画出你的算子 roofline 点 |
| **1. Neon 微内核**（2 周） | 掌握寄存器分块/ILP/循环顺序 | 手写 §6 的 `neon_4x8`，再试 `4x16` 或 `8x8` 变体；加 tail 处理；加打包；测不同 N | 相比 `ikj_auto` 提升 ≥1.5×；能解释每条指令的作用与寄存器占用 |
| **2. SVE/SVE2 与 int8**（2–3 周） | VLA 编程 + 量化指令 | 用 `svfloat32_t`/`svwhilelt` 重写 GEMM/axpy/softmax；用 `SDOT`/`SMMLA` 写 int8 GEMV/GEMM；在 Graviton4/A64FX 或 QEMU 上测 | 同一份 VLA 代码在 VL=128/256/512 下正确运行；int8 版本吞吐高于 fp32（同精度要求下） |
| **3. SME2 与密码学**（2–3 周） | 接触矩阵扩展与密码指令 | 读 KleidiAI 一个 SME2 微内核（pack + matmul）；在 Apple M5/支持 SME2 的硬件上试 `FMOPA` 示例；写 AES-GCM/ChaCha20 Neon 实现并对照 OpenSSL | 能说出 SME 外积/tile 调度与 KleidiAI 的 API 结构；crypto 实现通过 NIST 向量测试 |
| **4. 系统级与集成**（2 周） | 多线程、NUMA、框架接入 | 多线程 GEMM（OpenMP + 绑核）；按 KleidiAI 风格封装微内核；加 runtime dispatch（Neon/SVE2/SME2） | 多核扩展效率、正确性回归、性能基准报告 |

**推荐阅读顺序**：
1. Arm ACLE 文档（Neon/SVE/SME intrinsics）：https://arm-software.github.io/acle/main/
2. KleidiAI 仓库（微内核结构与 SME2 变体）：https://github.com/ARM-software/kleidiai
3. OpenBLAS（AArch64/SVE 微内核）：https://github.com/OpenMathLib/OpenBLAS
4. OpenSSL ARM64 asm：https://github.com/openssl/openssl
5. Linux arm64 crypto 源码：https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/arm64/crypto
6. Linux arm64 HWCAP 文档：https://www.kernel.org/doc/html/latest/arch/arm64/elf_hwcaps.html
7. llvm-mca：https://llvm.org/docs/CommandGuide/llvm-mca.html
8. Fujitsu A64FX/Fugaku：https://en.wikipedia.org/wiki/Fujitsu_A64FX

---

## 9. 常见误区与边界

| 误区 | 正解 |
|---|---|
| "ARMv9 就一定有 SVE2/SME" | 架构版本包含哪些可选扩展取决于实现；用 HWCAP/TRM 确认（Graviton3/A64FX 只有 SVE 没有 SVE2；Apple M4/M5 无 SVE 但有 SME/SME2） |
| "SVE 代码里写死 256-bit 就行" | SVE 是 VLA，同一二进制应在 128–2048b 都能跑；用 `svcntb()`/`svwhilelt`，不要假设 VL |
| "手写汇编一定比编译器快很多" | 大头常来自循环顺序/分块/打包/融合；先拿 C+编译器+intrinsics 的收益，汇编只在热内层且经 profiling 验证时用 |
| "SIMD 越宽越好" | 寄存器数量、指令吞吐、内存带宽、SME ABI、tail 处理都影响结果；VL=128 的 SVE2 也可能胜过 VL=256 的 SVE（SVE2 指令更全） |
| "GPU 慢，所以全用 CPU" | 大 batch 稠密训练/推理仍是 GPU/NPU 主场；CPU 优化的是延迟敏感、不规则、小批量、密码/控制面等甜点区 |
| "只看峰值 GFLOPS" | 要看 roofline 位置与真实场景尺寸；小 N、非对齐、多线程扩展、功耗/成本都重要 |
| "整数/浮点优化可以随便近似" | 注意溢出/饱和/舍入/NaN/`-ffast-math` 对精度和可复现性的影响；做差分测试 |
| "MTE/PAC/BTI 能提速" | 它们主要是安全/调试特性；不要期待性能收益，反而可能有少量开销 |

---

## 10. 参考资料（按主题）

**指令集与架构**
- AArch64 / Armv9 特性列表（Wikipedia，含各版本新增扩展）：https://en.wikipedia.org/wiki/AArch64
- ARM 架构扩展总览（Wikipedia）：https://en.wikipedia.org/wiki/ARM_architecture_family
- Arm SME 技术页：https://www.arm.com/technologies/sme
- Arm ACLE（Neon/SVE/SME intrinsics 规范）：https://arm-software.github.io/acle/main/
- Linux arm64 ELF HWCAP 文档：https://www.kernel.org/doc/html/latest/arch/arm64/elf_hwcaps.html
- Linux arm64 crypto 源码：https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/arm64/crypto

**芯片与平台**
- ARM Neoverse（V1/V2/V3/N2/N3 特性）：https://en.wikipedia.org/wiki/Neoverse
- AWS Graviton（Graviton3/4/5 规格与代际）：https://en.wikipedia.org/wiki/AWS_Graviton
- AWS Graviton 产品页：https://aws.amazon.com/ec2/graviton/
- NVIDIA Grace CPU：https://www.nvidia.com/en-us/data-center/grace-cpu/
- Fujitsu A64FX：https://en.wikipedia.org/wiki/Fujitsu_A64FX
- Apple M4（SME/无 SVE）：https://en.wikipedia.org/wiki/Apple_M4

**软件与算子库**
- Arm KleidiAI（AI 微内核库，Neon/SVE/SME/SME2）：https://github.com/ARM-software/kleidiai
- KleidiAI 微内核表：https://github.com/ARM-software/kleidiai/blob/main/docs/microkernel_tables.md
- OpenBLAS：https://github.com/OpenMathLib/OpenBLAS
- OpenSSL（ARM64 汇编实现）：https://github.com/openssl/openssl
- llvm-mca（指令调度分析）：https://llvm.org/docs/CommandGuide/llvm-mca.html

**本机实测数据来源**
- Apple M5（10 核，macOS 26.5.1），Apple clang 21.0.0，OpenSSL 3.6.2；命令与输出见 §6/§7。

---

## 11. 附：大模型数值类型选择（int8 / fp16 / bf16 / fp8 / int4 的判断依据）

> 一句话指导思想：**精度选择是"任务精度 × 数值范围 × 内存/带宽/算力 × 硬件内核支持"的多目标权衡；不是越低越省，也不是越高越好。先保正确性（范围/溢出/累加），再按瓶颈（访存 vs 计算）和敏感度分层降精度。**

### 11.1 先看数字格式本身：范围与精度是两件事

| 格式 | 位宽（符号/指数/尾数） | 动态范围（约） | 有效精度（约） | 典型用途 | 关键风险 |
|---|---|---|---|---|---|
| FP32 | 1/8/23 | ±3.4e38，最小正规 ~1.2e-38 | ~7 位十进制 | 基线、master 权重、优化器状态、归约/softmax/LayerNorm/loss | 显存/带宽 4 字节/元素 |
| TF32 | 1/8/10（仅矩阵乘输入舍入，FP32 累加） | 同 FP32 范围 | ~3 位 | NVIDIA GPU 上替代 FP32 matmul | 仅 NV 平台；非存储格式 |
| FP16 | 1/5/10 | ±65504，最小正规 ~6.1e-5；更小会 subnormal/下溢 | ~3.3 位 | 推理/训练（配 loss scaling）、GPU 常见 | **范围窄**：大激活溢出、小梯度下溢；必须 loss scaling + FP32 累加 |
| BF16 | 1/8/7 | **同 FP32**（±3.4e38） | ~2.4 位 | 现代 LLM 训练/推理默认；CPU/GPU/TPU 广泛 | 尾数少，对精度极敏感的小算子/归约不宜单独用 |
| FP8 E4M3 | 1/4/3（FN） | ±448 | ~2 位 | 推理权重/激活、训练前向（需 scaling） | 范围小，必须 per-tensor/per-block scale |
| FP8 E5M2 | 1/5/2 | ±57344（含 Inf/NaN） | ~1.4 位 | 训练反向梯度（范围比 E4M3 大） | 精度最粗；需 scale/延迟缩放 |
| INT8 | 8-bit 整数（±127 或 0–255） | 线性映射由 scale 决定 | 256 级 | 推理主力（W8A8 / 权重 only）、QAT | 离群值（outlier）敏感；必须 scale/zero-point；乘→int32 |
| INT4/NF4 | 4-bit（16 级） | 由 group scale 决定 | 16 级 | 推理权重 only（GPTQ/AWQ/QLoRA NF4）、极低内存 | 精度降幅大，需 group-wise scale/校准；常需反量化到 int8/bf16 再算 |
| FP4/MXFP4 | 4-bit 浮点（E2M1 等） | 极小 | 极粗 | 最新 GPU 推理/训练实验、OCP microscaling | 生态/内核新，任务精度需严格验证 |

**两个铁律**：
1. **动态范围 vs 精度**：深度学习（尤其 LLM 的激活/梯度）对**指数范围**比对尾数精度更敏感——所以同样 16 位，**BF16 通常比 FP16 更适合训练/LLM**（同 FP32 范围，牺牲尾数）；FP16 需要 loss scaling 防下溢/溢出。
2. **乘法低精度、累加高精度**：`int8×int8 → int32`、`fp16/bf16/fp8 → fp32` 累加；softmax/LayerNorm/RMSNorm/loss/归约保持 FP32；否则累加溢出或精度塌陷（GPU Tensor Core/CPU SDOT/I8MM/SME 都是这样设计的）。

### 11.2 判断流程（决策树）

```mermaid
flowchart TB
  A["开始：训练还是推理？"] --> B{"训练？"}
  B -- "是" --> C["默认：BF16 计算 + FP32 master 权重/优化器状态/归约<br/>（无 BF16 时 FP16 + loss scaling）"]
  C --> D{"硬件/框架支持<br/>FP8 训练？"}
  D -- "是" --> E["FP8 前向 E4M3 + 反向 E5M2 + scaling<br/>(per-tensor 延迟缩放 / per-block 缩放)<br/>先小规模验证 loss 稳定性"]
  D -- "否" --> F["保持 BF16；敏感层/归约 FP32"]
  B -- "否（推理）" --> G["基线：BF16/FP16（质量最稳）"]
  G --> H{"瓶颈是什么？"}
  H -- "访存受限（decode/GEMV、内存放不下）" --> I["权重 only 降位：INT8 → INT4/FP8 weights<br/>+ group/per-channel scale + 反量化内核<br/>KV cache 可 FP8/INT8（带 per-head scale）"]
  H -- "计算受限（prefill/大 batch GEMM）" --> J["W8A8：FP8 或 INT8（需硬件算力内核）<br/>per-token 激活 + per-channel 权重<br/>outlier 层保留高精度"]
  I --> K["验证：困惑度/下游任务/长上下文/生成质量<br/>+ 延迟/内存/tokens/s + 内核支持"]
  J --> K
  E --> K
  F --> K
  K --> L{"达标？"}
  L -- "是" --> M["上线，保留高精度回退路径"]
  L -- "否" --> N["回退更高精度 / 更细粒度 scale / 混合精度分层"]
```

### 11.3 训练 vs 推理：各组件该用什么精度

| 组件 | 训练 | 推理 | 说明 |
|---|---|---|---|
| **权重（master）** | FP32（或 BF16 + FP32 残差/优化器状态） | BF16/FP16 或 INT8/INT4/FP8（量化） | 训练更新需要高精度累加；推理只读可压缩 |
| **前向/反向计算** | BF16（首选）或 FP16+loss scaling；FP8（新硬件+框架） | BF16/FP16；INT8/FP8（内核支持时） | 矩阵乘走 Tensor Core/SDOT/I8MM/SME；乘低精、累加 FP32/int32 |
| **梯度** | BF16/FP16；FP8 用 E5M2（范围大） | — | 梯度动态范围大，FP16 需 loss scaling；FP8 梯度需 scaling |
| **优化器状态（Adam m/v）** | FP32（或 8-bit optimizer/ZeRO 分片） | — | 对更新误差敏感，通常保留 FP32 |
| **归约/softmax/LayerNorm/RMSNorm/loss** | FP32 | 推荐 FP32（或局部 FP32 累加） | 数值稳定性关键；别在 FP16 里做长归约 |
| **激活 / KV cache** | BF16/FP16 | BF16/FP16；FP8/INT8 KV（长上下文省显存） | KV cache 用 per-head/group scale；注意长上下文误差累积 |
| **Embedding / 输出层 logits** | FP32/FP16 视规模；输出层常保留高精度 | 通常保留 BF16/FP16，除非量化校准充分 | 词表大、logits 影响采样；首/尾层对量化更敏感 |
| **偏置/小参数/短向量** | FP32 | 尽量高精度 | 低精度收益小、风险大 |

### 11.4 分层/敏感度：不要"一刀切"

- **比较耐受**：MLP/Attention 的大线性层权重矩阵（参数量大、冗余高）→ 量化收益最大；
- **更敏感**：LayerNorm/RMSNorm 参数与激活、attention softmax/缩放、残差流（常有 outlier 通道）、首层/末层、输出分类头、小维度算子、长上下文中的 KV 值；
- **离群值（outliers）**：LLM 少数激活通道可达均值的数百倍 → 导致 per-tensor int8/fp8 误差爆炸。应对：
  - 更细粒度：per-channel（权重）/ per-token（激活）/ per-group（int4 常见 32/64/128）；
  - 算法：SmoothQuant（把激活难度迁移到权重）、AWQ（保护显著通道）、GPTQ（Hessian 误差补偿）、LLM.int8() 的 outlier 混合精度通道；
  - 混合精度：离群通道/敏感层保持 FP16/BF16，其余量化。

### 11.5 硬件与内核是"能不能落"的一票否决项

低精度只有在**目标硬件有高效内核**时才转化为速度：
- **Arm CPU**：INT8 `SDOT/UDOT`（Armv8.2 DotProd）、`SMMLA/UMMLA`（Armv8.6 I8MM）、BF16 `BFDOT/BFMMLA`、FP16 `FMLA`、SME/SME2 外积/多向量、FP8（Armv9.5 起）；KleidiAI 的微内核按 dtype+arch feature 分变体（Neon/SVE/SME2 的 int8/bf16/f16/转置/反量化融合）；
- **GPU**：Tensor Core 支持 FP16/BF16/TF32/FP8（Hopper/Blackwell）、FP4（Blackwell）；INT8 Tensor Core；没有对应低精度指令时，反量化回 FP16 的开销可能吃掉收益；
- **访存 vs 算力**：decode（batch=1）是访存受限，**权重位宽减半 ≈ 速度翻倍**（INT8/INT4/FP8 权重收益立竿见影）；prefill/大 batch 是计算受限，必须用硬件支持的低精度 GEMM（FP8/INT8 Tensor Core / SME2）否则转换开销反而拖慢；
- 还要看 **packing/布局/scale 开销**、**对齐**、**多线程/NUMA**、**算子融合（dequant+GEMM / GEMM+epilogue）**。

### 11.6 评估与落地纪律

1. **基线**：FP32 或 BF16 参考；记录困惑度/任务分、延迟、内存、tokens/s；
2. **单点降精度**：一次只改一个组件（权重→激活→KV→梯度/优化器），定位哪一步开始掉点；
3. **校准数据**代表真实分布（领域/长度/多语言），覆盖长上下文/边界输入；
4. **看任务指标**（LLM：perplexity、MMLU/GSM8K 等、长上下文 needle、生成重复/截断/拒答；CV/语音看各自任务），不只看 MSE；
5. **稳定性**：NaN/Inf/溢出/下溢、loss 曲线震荡（尤其 FP16/FP8 训练）、不同 seed/硬件的一致性；
6. **性能**：区分 prefill/decode、batch 大小、是否 compute-bound；确认内核实际走了哪条路径（Arm HWCAP / GPU kernel 名称 / KleidiAI kernel feature 日志）；
7. **保留回退**：高精度权重/路径可切换；量化方案带版本/校准信息。

### 11.7 业界默认配方（经验值）

- **LLM 预训练**：BF16 计算 + FP32 master 权重/优化器/归约（Megatron/DeepSpeed 主流）；无 BF16 的老硬件用 FP16 + dynamic loss scaling；前沿硬件用 FP8 混合精度（E4M3 前向 + E5M2 梯度 + per-tensor/per-block scaling，如 DeepSeek-V3 细粒度 FP8 训练、NVIDIA Transformer Engine）；
- **微调**：BF16 LoRA/full FT；省显存用 QLoRA（NF4 基座 + BF16 adapter）或 INT8 基座；
- **推理**：BF16/FP16 基线；显存/带宽受限用权重-only INT8（per-channel）→ INT4（GPTQ/AWQ，group 128/64）；计算受限 prefill 用 W8A8 FP8/INT8（per-token 激活 + per-channel 权重 + outlier 保护）；KV cache 默认 FP16/BF16，长上下文可 FP8/INT8 per-head；
- **CPU 推理**：优先 BF16/FP16（若支持）→ INT8（SDOT/I8MM/SME2，KleidiAI/llama.cpp Q8_0/Q4_0 等微内核）→ 权重-only INT4 需反量化内核；FP32 保底兼容所有 ARM64。

### 11.8 九条指导思想（速记）

1. **任务精度优先**：精度是手段，任务指标是验收标准；
2. **范围优先于精度**：动态范围不够先溢出/下溢；BF16 常优于 FP16；
3. **乘低精、累加高精**：int8→int32，fp16/bf16/fp8→fp32；
4. **分层分组件**：权重/激活/梯度/KV/优化器状态分别选；
5. **细粒度 + 离群保护**：per-channel/per-token/per-group/block scale；
6. **训练保守、推理激进**：训练保 FP32 关键路径；推理优先压权重/KV；
7. **看硬件内核与 roofline**：访存受限降位宽直接换速度；计算受限要硬件低精度算力；
8. **单变量验证 + 回退**：一次降一处，确认不达标能退回；
9. **稳定性与合规**：loss scaling/NaN/校准数据/版本/安全隔离（机密计算场景）。

---

## 附：一页速记（Cheat Sheet）

```
选指令：
  基线/密码/小算子 → Neon (+ AES/PMULL/SHA/SM3/SM4/CRC32)
  服务器 HPC/不规则/大向量 → SVE/SVE2（VLA + 谓词 + gather/scatter）
  矩阵密集 AI/HPC → SME/SME2（ZA 外积 FMOPA + streaming + LUTI）
  量化推理 → SDOT/UDOT (dotprod) → SMMLA/UMMLA (i8mm) → SME2
  bf16/fp16 → BFDOT/BFMMLA/FMLAL/FMLA
  内存/字符串 → FEAT_MOPS；原子 → LSE/LSE2；标量短序列 → CSSC

优化顺序：
  测瓶颈(roofline/perf) → 循环顺序 → 缓存分块 → 寄存器微内核(MR×NR) → 打包
  → 指令选择(向量/dot/matrix/crypto) → 多累加器ILP/流水/预取 → 融合/量化
  → 多线程/绑核/NUMA → 运行时多版本分发 → 差分测试+性能回归

典型场景：
  GEMM/Conv/Attention → 计算受限：微内核+分块+打包+SME/SVE2
  GEMV/softmax/LayerNorm → 访存受限：融合+量化+带宽+多线程
  AES-GCM/SHA/SM4 → 密码：多块流水+AES/PMULL/SM3/SM4 指令
  数据库/压缩/图/解析 → 分支/不规则：SVE2+大缓存+原子+MOPS
  HPC 科学计算 → SVE/SME+大内存带宽（Grace/A64FX）+强扩展
```
