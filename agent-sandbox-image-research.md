# Agent 沙箱镜像技术调研：镜像是怎么做的？都是内存镜像吗？

> 调研时间：2026-11
> 覆盖对象：E2B、Daytona、Modal、Docker Sandboxes、Cloudflare、Azure Container Apps Sandboxes、Vercel Sandbox、OpenAI Code Interpreter、Claude Code、阿里云 AgentRun
> 信息来源：各家官方文档、开源代码（e2b-dev/infra）、官方博客、第三方安全分析，交叉验证

---

## TL;DR

1. **"镜像"的通用做法**：几乎所有平台都让用户用 **Dockerfile / OCI 镜像**（或代码化 DSL）来定义环境，平台的构建服务把它变成一个**"模板 / 快照（template / snapshot）"**，存进对象存储或 OCI registry。运行时"创建沙箱"实际上是**恢复这个模板**，而不是现场装环境。

2. **"是不是内存镜像"要分三个流派**：

   | 流派 | 代表 | 镜像本质 |
   |---|---|---|
   | **快照恢复派（microVM 系）** | E2B、Azure ACA Sandboxes、Vercel Sandbox、Daytona 的 VM 类、迁移中的 Modal | 模板 = **预启动 VM 的完整快照：内存镜像（memfile）+ ext4 rootfs + CPU 状态**。对这一派，"模板就是内存镜像"字面成立——创建沙箱 = 从内存快照恢复 |
   | **容器派** | Docker Sandboxes、Cloudflare Sandbox、Daytona 容器类、经典 Modal、OpenAI Code Interpreter | **磁盘上的 OCI 镜像 + 懒加载 + 只读层共享/页缓存**，没有整份内存镜像 |
   | **无镜像派** | Cloudflare Dynamic Workers（V8 isolate） | **没有镜像**，代码直接跑在 isolate 里，毫秒级启动 |

3. **行业关键词其实不是"内存镜像"**，而是：**写时复制（COW）+ 惰性加载（lazy restore / lazy pulling）+ 快照恢复 + 预热池（warm pool）**。内存快照只是 microVM 派的核心手段；而"把整个 rootfs 塞进内存"只是可选优化（如 E2B 的 `overlay_root=ram`）——没有人真的给每个沙箱复制一整份内存镜像，都是靠共享 + 惰性取页把边际成本压到极低。

---

## 1. 全景对比

| 产品 | 隔离层 | 镜像/模板产物 | 创建沙箱 = ? | 暂停 / 快照 |
|---|---|---|---|---|
| **E2B** | Firecracker microVM（每沙箱一个） | 预启动 VM 快照：**memfile + ext4 rootfs + VM 状态**，存对象存储 | **恢复快照**（userfaultfd 惰性取内存页 + rootfs COW overlay） | pause（内存/磁盘 diff 上传）、fork（checkpoint 运行中 VM，一次最多 100 个）、filesystem-only 模板冷启 |
| **Daytona** | 容器 + VM 双 sandbox class | snapshot 存**内部 OCI registry** | 从 snapshot 创建 + **warm pool 预热** | VM 类可从运行中的沙箱直接拍快照 |
| **Modal** | gVisor 容器（经典）→ Cloud Hypervisor 自研 microVM（新） | `modal.Image`，由 **ImageFS 懒加载文件系统**呈现 | 亚秒冷启动（只预取元数据） | 目录快照、GPU mem-snapshot |
| **Docker Sandboxes** | 本地 Docker Desktop VM 内容器 / 云沙箱 | 标准 OCI 镜像（默认模板 + kits） | sbx CLI 编排 | 每沙箱独立 Docker daemon 状态，不跨沙箱共享镜像层 |
| **Cloudflare Sandbox** | Cloudflare Containers（Workers + DO + Container） | Docker 镜像 | DO 管理生命周期 | Durable Object 持久身份，resume 同一实例 |
| **Cloudflare Dynamic Workers** | **V8 isolate** | **无镜像** | 毫秒级（isolate 启动 ms 级、MB 级内存，官方称比容器快约 100 倍） | — |
| **Azure ACA Sandboxes**（GA） | **硬件隔离 microVM** | 自带容器镜像或内置镜像 | 秒级启动；**内置 suspend/resume，停机不计费** | 是 GitHub Copilot 云沙箱、Foundry Hosted Agents 的底座 |
| **Vercel Sandbox** | Firecracker microVM + 专用内核 | 私有文件系统 | 从 Git worktree 副本创建 | durable FS，resume-by-id |
| **OpenAI Code Interpreter** | gVisor 容器（据第三方分析） | 平台预置，用户不可自定义 | — | /mnt/data 存储 |
| **Claude Code** | 本地操作系统级进程沙箱 + 域名白名单 | **无镜像概念** | 即时 | — |

---

## 2. 镜像/模板是怎么构建的：四条代表性管线

### 2.1 E2B —— 最完整的"内存镜像"案例

**构建**（`e2b template build` 或代码化 Template API）：

1. 输入：Dockerfile（子集）或 `Template().from_dockerfile() / from_image()`。Build System 2.0 之后可以完全**不写 Dockerfile，直接写代码**，首次执行时自动构建；
2. **分层构建**：每层内容 hash 并缓存（类似 Docker layer cache）；
3. 把 Docker 文件系统 **export 并打成 ext4 rootfs**（一个完整的 Linux 用户空间，内置沙箱守护进程 `envd`：通过 Connect RPC/REST 暴露进程、PTY、文件、端口转发，支持运行中热升级）；
4. 用这个 rootfs **把模板 VM 真正开机一次**（envd 就绪、服务起来）；
5. **打快照**：内存镜像（memfile）+ 磁盘 + vCPU 状态 → 对象存储。最后有一道 **optimize pass，记录开机实际触碰过的页面**（热页，恢复时优先加载）。

**运行**：

- 创建沙箱 = **恢复快照**，不重新 boot 内核。内存页在缺页中断时经 **userfaultfd 惰性加载**；rootfs 是只读模板上的 **COW overlay**——每个沙箱只加载自己真正碰到的数据；
- overlayfs 细节（E2B 官方博客）：只读 `rootfs.img`（第一块盘）+ 可写 `overlay.ext4`（第二块盘），内核参数 `init=/sbin/overlay-init overlay_root=/vdb`；**不需要持久化时用 `overlay_root=ram`，覆盖层直接是内存 ramdisk**。只读 rootfs 跨所有实例共享，不用每个实例复制几百 MB；
- **pause**：把内存和磁盘**与模板做 diff**，只上传差异到对象存储；resume 优先调度到仍持有本地缓存的节点；空闲自动 pause，有流量自动唤醒；
- **fork**：checkpoint 运行中的沙箱，从该快照批量起新沙箱（单次最多 100 个副本），原沙箱继续跑不受影响；
- 也支持 **filesystem-only 模板**（checkpoint 时 `memory: false`）：只导出 rootfs、不带 memfile，创建的沙箱走冷启动路径。

### 2.2 Daytona —— "镜像 → OCI registry → 预热池"模式

- **Snapshot builder**（API 进程内组件）从 Dockerfile 或 registry 镜像构建 snapshot，推入**实现 OCI distribution 规范的内部 snapshot registry**；
- 两种 sandbox class：**容器沙箱**（支持 Dockerfile / 镜像 / 声明式构建）与 **VM 沙箱**（LINUX_VM / Windows，必须来自镜像引用，或**直接从运行中的沙箱拍快照**）；
- **warm pool**：每个 snapshot 可关联预热池，池里是提前创建、等待认领的 warm sandbox——用户请求直接领取，压低启动延迟；
- 计算平面组件：sandbox runners（宿多沙箱的算力节点，跨 region 横向扩展）+ sandbox daemon（沙箱内环境访问）+ snapshot store + volumes（跨沙箱持久卷）。

### 2.3 Modal —— 懒加载容器文件系统 + 向 microVM 迁移

- `modal.Image` 用 Python DSL 分层定义（apt/pip/…），可继承 docker registry 里的现成镜像；
- **ImageFS**（自研，Rust FUSE）：启动只预取**元数据索引（毫秒级）**，文件内容按需从**分层内容寻址缓存**取（本地内存 → 区域 CDN → 全局 blob storage），后台智能预取；只读属性让内核激进缓存 FUSE 请求——传统 Docker pull/unpack 要数分钟，这里**亚秒冷启动**；
- **Directory Snapshots** 与懒加载整合，大镜像快照后也能 1 秒内启动；
- 2026 年起构建基于 **Cloud Hypervisor** 的自研 microVM 运行时：保留同一套 API（`modal.Image`、亚秒冷启、CPU/内存突发），叠加 host filesystem、懒加载、memory bursting、快照技术；GPU 场景有 **mem-snapshot**（内存快照）能力。

### 2.4 其他家

- **Docker Sandboxes**：默认模板 `docker/docker-agent-sbx-templates:latest`（官方仓库 Dockerfile 构建，叠加 `docker/sandbox-templates:shell-docker` 等层）。本地模式 agent 跑在 Docker Desktop VM 内，工作目录读写挂载、配置与 kit 只读挂载；文档明确"Docker Agent 不自己实现沙箱、不跑裸 `docker run`，而是编排所选的 sandbox CLI"。**每个沙箱有独立的 Docker daemon 状态和镜像缓存，多沙箱不共享镜像层**（与云原生的共享思路相反，安全优先）；挂载的工作目录默认启用 virtiofs 缓存。
- **Cloudflare**：Sandbox = Workers（应用逻辑）+ Durable Objects（生命周期、路由、持久身份，同一 sandbox ID 永远路由到同一实例）+ Containers（隔离 Linux 环境，跑代码/装包/管文件）；OpenAI Agents SDK 有开箱即用的集成。**Dynamic Workers** 则在运行时动态创建 Worker 跑不可信的 JS / Python / WebAssembly——isolate 毫秒级启动、MB 级内存占用，官方称比典型容器快约 100 倍、内存效率高 10–100 倍，**根本没有"镜像"**。
- **Azure ACA Sandboxes**（已 GA）：每个沙箱独占**硬件隔离 microVM**，与宿主、平台、其他沙箱完全隔离；自带容器镜像或用内置镜像；秒级启动、可扩到数千实例、**停机期间不收计算费**（内置 suspend/resume）；它是 GitHub Copilot 云沙箱、Foundry Hosted Agents、ACA Express 的底层设施。
- **Vercel Sandbox**：每个沙箱独占 **Firecracker microVM + 专用内核**，与 Vercel 构建基础设施同栈（内部代号 Hive，跨 region 编排 microVM 集群）；沙箱间进程/文件系统/网络互不可见；durable filesystem 支持 resume-by-id，可为 agent 的运行结果直接暴露预览端口。
- **OpenAI Code Interpreter**：官方文档称"container 是完全沙箱化的虚拟机"；2026-11 的第三方安全分析推断其实现为 **gVisor 沙箱容器 + Jupyter kernel**（supervisor/nginx，`/mnt/data` 持久路径，未发现逃逸）。
- **Claude Code**：走的是另一条路线——不给完整 VM/镜像，而是**操作系统级进程沙箱**（命令跑在带网络域名白名单的受限环境里），适合"agent 直接在你机器上干活"的场景。
- **阿里云 AgentRun**：面向 Agentic AI 的全托管 serverless 平台，含多模态开发、模型治理、沙箱隔离、端到端可观测（与开源项目 Parcha-ai/agentrun 同名但不是一个东西）。

---

## 3. 重点回答："内存镜像"到底是什么？

"内存镜像"在 agent 沙箱语境下有三层含义，逐层说清楚：

### 含义 A：VM 内存快照（memfile）—— microVM 派的核心，"是"

- Firecracker 原生支持 snapshot（**内存文件 + 磁盘 + CPU 状态**），AWS Lambda 是这个模式在大规模上的先驱；
- E2B 把它产品化为"模板"：**模板 = 预启动 VM 的内存快照 + rootfs**，创建、恢复、fork、暂停走的是同一条快照路径；
- Modal GPU mem-snapshot、Azure ACA suspend/resume、Daytona 从运行中沙箱拍快照，同一思路：**把"环境"从『装出来的』变成『恢复出来的』**；
- 收益：启动毫秒~亚秒级、可 fork、可暂停省成本（ACA 停机不计费，E2B 空闲自动 pause）。

### 含义 B：rootfs 整体放进内存（ramdisk / tmpfs）—— 可选优化，"不普遍"

- E2B：`overlay_root=ram`（无持久化需求时，可写层就是内存盘）；
- 懒加载 + 页缓存事实上让"热"数据都驻留内存（ImageFS 明确让内核激进缓存 FUSE 请求；userfaultfd 按缺页取，热门页自然留下）；
- 但**没人把整个镜像无脑塞进内存**：几百 MB rootfs × 每沙箱不可行，必须配合 COW/共享。

### 含义 C：跨沙箱内存/磁盘共享 —— 真正的成本关键

- **只读 base + COW**：E2B 用 overlayfs 共享只读 rootfs（官方博客原话：不再为每个实例复制几百 MB）；OCI 分层只读挂载同理；
- **惰性取页**：userfaultfd / 懒加载 → 每沙箱边际内存 ≈ 实际触碰的数据量；
- **预热池**：Daytona warm pool 池化预热；E2B resume 优先本地缓存节点。

**直接回答**：
- microVM 快照系（E2B / ACA / Vercel / Firecracker 系、Daytona VM 类）：**是**——模板字面上就是"内存镜像 + 磁盘镜像"，创建沙箱 = 恢复快照；
- 容器系（Docker / Cloudflare / Daytona 容器类 / 经典 Modal / OpenAI）：**不是**——是磁盘 OCI 镜像 + 懒加载 + 共享缓存；
- isolate 系（Dynamic Workers）：**无镜像**。
- 2025–2026 的整体趋势是**从"容器冷启动"向"microVM 快照恢复"迁移**，所以"内存镜像"确实越来越主流，但实现上永远是 **快照 + COW + 惰性加载** 的组合，而不是简单把镜像拷进内存。

---

## 4. 趋势与事件（2026）

1. **快照恢复取代冷启动**：E2B 全量快照化；Modal 从 gVisor 转向 Cloud Hypervisor 自研运行时并保留快照/突发能力；ACA 把 suspend/resume 做成一等公民并停机不计费。
2. **安全事件推动分层防御**：2026-11 OpenAI 发布"AI 发现的内核提权漏洞"研究，建议用 **Firecracker + gVisor 分层防御**；同期 Google 将 **gVisor 及新的 Agent Substrate 运行时捐给 CNCF**（gvisor.dev，2026-10-02），文中称 Modal 是少数出售通用 gVisor 算力的厂商。同期 AWS 披露 Firecracker **CVE-2026-122192**（特定宿主内存条件下，guest root 可读写 Firecracker 进程内存）——单一防御层都不够，行业在往"VM 套容器沙箱"的叠层走。
3. **构建面代码化**：E2B Build System 2.0（免 Dockerfile、自动构建、层缓存）、Modal Python DSL、Daytona declarative builder——"镜像"正从静态制品变成由代码推导、可缓存、可复现的制品。
4. **预热普遍化**：warm pool（Daytona）、原节点缓存（E2B）、快照模板（E2B/ACA/Modal）成为标配手段。
5. **轻量端**：isolate 路线（Cloudflare Dynamic Workers，毫秒级、MB 级）适合纯代码执行场景；但要跑"完整开发环境"（浏览器、Docker-in-Docker、GUI）仍需 microVM。

---

## 5. 想自己搭一套？E2B 开源配方

E2B Runtime 已完全开源（github.com/e2b-dev/infra），README 给出的最小架构：

```
SDK/CLI ──REST──▶ API ──gRPC──▶ orchestrator ──▶ Firecracker microVM ──▶ envd ──▶ 你的进程
                     │                │
                     ├── PostgreSQL    ├── 对象存储（模板、快照）
                     └── Redis / ClickHouse
```

- **单机版**：E2B Embed——一个 Linux + KVM 宿主机就能跑全套（含真实 Firecracker 沙箱）；
- **rootfs**：docker export → ext4；只读 rootfs + overlayfs 第二块盘（可选 ramdisk）；
- **模板**：开机一次 → Firecracker 快照（memfile + rootfs）→ 对象存储；
- **运行**：userfaultfd 惰性恢复 + COW overlay；
- **隔离**：每沙箱独立 cgroup + 网络命名空间 + nftables 出站防火墙 + SNI/Host 域名黑白名单。

---

## 6. 术语速查

| 术语 | 含义 |
|---|---|
| template / snapshot | 平台预构建的环境制品；E2B 模板 = 预启动 VM 快照，Daytona snapshot 存 OCI registry |
| memfile | VM 内存快照文件（Firecracker snapshot 的 memory 部分） |
| rootfs | 根文件系统磁盘镜像（E2B 用 ext4） |
| userfaultfd | Linux 系统调用，让用户态进程在缺页时提供页内容——E2B 用它做惰性内存恢复 |
| overlayfs / COW | 写时复制联合文件系统；只读 base 层共享 + 可写覆盖层 |
| lazy loading / lazy pulling | 不预下载整个镜像，按需取文件/页（ImageFS、stargz 同类思路） |
| warm pool | 预创建好的沙箱池，请求来了直接领取 |
| pause / resume / checkpoint | 暂停（快照+释放资源）/ 恢复 / 运行中打快照 |
| fork | 从运行中沙箱的 checkpoint 批量派生新沙箱（E2B 单次最多 100 个） |

---

## 7. 参考来源

- E2B Runtime（开源后端）：https://github.com/e2b-dev/infra
- E2B 文档（Template / Persistence / Forks）：https://docs.e2b.dev/
- E2B 博客 · Scaling Firecracker using OverlayFS：https://e2b.dev/resources/scaling-firecracker-using-overlayfs-to-save-disk-space
- E2B 博客 · Introducing Build System 2.0：https://e2b.dev/resources/introducing-build-system-2-0
- 中文《E2B 源码解析》第 4 章 · 微 VM 实现（基于 Firecracker）：https://e2b-book.myhubs.dev/chapters/04-micro-vm.html
- Modal Sandboxes 文档：https://modal.com/docs/guide/sandboxes
- Modal 博客（gVisor 系列维护者 / ImageFS / mem-snapshots）：https://modal.com/blog/modal-gvisor-maintainer
- gVisor 加入 CNCF：https://gvisor.dev/blog/2026/10/02/gvisor-cncf/
- Daytona 文档（Architecture / Sandboxes / Snapshots）：https://www.daytona.io/docs/en/architecture
- Docker Sandboxes 架构：https://docs.docker.com/ai/sandboxes/architecture/
- Cloudflare Sandbox SDK 架构：https://developers.cloudflare.com/sandbox/sdk/concepts/architecture/
- Cloudflare Dynamic Workers：https://developers.cloudflare.com/dynamic-workers/
- Azure ACA Sandboxes（GA 公告）：https://techcommunity.microsoft.com/blog/appsonazureblog/azure-container-apps-sandboxes-now-generally-available/4559125
- OpenAI Code Interpreter：https://developers.openai.com/api/docs/guides/tools-code-interpreter
- Vercel Sandbox：https://vercel.com/docs/sandbox
- Claude Code 沙箱：https://code.claude.com/docs/en/sandboxing
- 阿里云 AgentRun：https://www.alibabacloud.com/help/en/agentrun/what-is-agentrun

---

## 附录 A：E2B 如何拉起 Firecracker microVM（冷启动 vs 快照恢复）

> 依据：e2b-dev/infra 仓库 `docs/ARCHITECTURE.md`（Sandbox creation / Pause and resume / Template build 序列图）与中文《E2B 源码解析》第 4 章。

### A.1 快照恢复路径（生产默认）

```
SDK ──POST /sandboxes {templateID}──▶ API
API：鉴权 → 解析模板别名→就绪 build → 签发 envd access token
API：best-of-K 选节点 ──gRPC SandboxService.Create──▶ Orchestrator
Orchestrator：
  1. 取模板（本地缓存 → NFS → 对象存储）
  2. 分配 network slot + NBD rootfs overlay + uffd 内存
  3. 建独立 cgroup + netns（nftables 出站防火墙 + SNI/Host 域名黑白名单）
  4. 拉起 jailed Firecracker 进程，经 unix socket HTTP API 配置 machine/drives/network/snapshot
  5. load snapshot, resume VM（见下）
  6. POST /init 给 envd（env 变量、token），阻塞至 envd 确认
API ◀──Create OK──  Redis 记录 running sandbox ──201 {sandboxID, domain, token}──▶ SDK
```

- **恢复即启动**：Firecracker 恢复 VM 时**不预载内存**；userfaultfd handler 在 guest 缺页时直接从模板 memfile 取页，只读真正触碰的页；可选 prefetcher 预热"热页"（模板构建 optimize 阶段记录的 boot 触碰页）。
- 沙箱元数据（sandbox ID、envd token hash）经 MMDS 注入 guest；vCPU 限额通过 max_vcpus + 内核参数 `maxcpus=` + cgroup `cpu.max`（仅约束 fc_vcpu 线程）实现。
- API 阻塞在 Create、Create 阻塞在 envd `/init`——**客户端拿到 201 时沙箱已完全可用**。
- 架构文档原话：**"Fresh creates are internally a resume of the template's base snapshot"（新创建内部就是一次模板快照的恢复）**。

### A.2 冷启动路径（什么时候发生）

冷启动 = 正常 Firecracker 引导：分配 vCPU/内存 → 只读 rootfs + overlay 盘 → 加载 vmlinux → 引导内核（`init=/sbin/overlay-init overlay_root=/vdb|ram`）→ systemd → envd 就绪 → 通知 Orchestrator。

三种触发条件：
1. **模板构建期**：template-manager 拉镜像 → 注入 envd → 抽取 ext4 rootfs → 按阶段反复 boot VM（provision → user steps → resize → finalize → optimize）→ 最终上传 `{buildID}/memfile、rootfs.ext4、snapfile、metadata`——每个模板都从冷启动"长"出来；
2. **filesystem-only 模板**：checkpoint 时 `memory: false` → 只有 rootfs、无 memfile → 该模板的所有沙箱都冷启动；
3. **显式自救**：resume/connect 时 `memory: false` 强制 `RebootSandbox` 冷启动——用于"恢复的内存状态不可用"时的自服务救援；placement 会把冷启动绑到 `fs-only-resume-cpu-model`。冷启动前还能用 jailed `debugfs` 在 rootfs 里替换 envd 二进制做离线升级。

### A.3 对比与主流结论

| 维度 | 冷启动（boot） | 快照恢复（resume，默认） |
|---|---|---|
| 路径 | vmlinux → init → systemd → envd | 直接恢复 CPU/设备/内存状态，**跳过整个引导** |
| 就绪时间 | 亚秒~秒级（受 init 链长度限制） | ~100ms 级 |
| 内存成本 | 从零开始 | 惰性：缺页从 memfile 取页 + 热页预取，边际内存 = 实际触碰数据 |
| 状态语义 | 全新干净状态 | 指令指针级延续；支持 pause（脏页 diff 上传）、fork（一次最多 100 副本） |
| 兼容约束 | 无 | 快照恢复受 CPU model / 模板元数据约束 |
| 适用 | 构建、fs-only 模板、内存态损坏自救 | 生产创建 / resume / fork（三者同一条路径） |

**结论**：在 E2B，快照恢复是压倒性的生产主流（新创建本身就是 resume）；冷启动是构建期与兜底路径。在整个 microVM 系 agent 沙箱品类（E2B、Azure ACA suspend/resume、Modal、Fly/Lambda warm start 同源思想）中，快照恢复同样是主流趋势；而更广的容器系市场（Docker、Cloudflare、Daytona 容器类、OpenAI）本质上仍是镜像冷启动，两者服务不同场景并存。

### A.4 快照的生成与存储

**原则：快照永远是"真实跑过再捕获"的，不存在凭空合成。** 两条生产线，产物格式完全相同。

**① 模板快照（构建节点）**：分层构建（`base → user → 每个 recipe step 一层 → resize → finalize → optimize`），每层内容 hash 缓存；非缓存阶段跑在真实 Firecracker build VM 里，**这些阶段的 pause-diff 直接成为 layer**（重建只重跑变化过的步骤）；resize 在宿主机上扩大静态 rootfs；**optimize 阶段从快照做一次 fresh resume，记录恢复时实际触碰的内存页 → 生成 prefetch hints（热页清单），加速未来所有沙箱启动**。

**② 沙箱快照（用户节点，三种捕获方式）**：
- **pause**：pause VM → 内存用 KVM 脏页跟踪做 diff、rootfs 用进程内用户态 NBD 服务器的 COW cache 导出 dirty-blocks diff（均相对模板）→ 本地缓存 → 异步上传对象存储；
- **checkpoint**：原地 pause → 捕获完整内存+磁盘 → **恢复原 VM 继续运行**（"persist state while keeping the sandbox running"）；
- **fork**：同 checkpoint，随后从该快照一次起最多 100 个新沙箱；`memory:false` 变体 = filesystem-only checkpoint（只导 rootfs、不导内存，源沙箱继续跑）。

**存储布局**：
- 对象存储（GCS/S3/本地），按 buildID 键：`{buildID}/memfile`（内存页）、`{buildID}/snapfile`（vCPU/设备状态）、`{buildID}/rootfs.ext4`、`{buildID}/metadata.json` + `.header` 索引文件；build 输出"就是对象存储里的 VM 快照"（含 prefetch hints 与逐层 diff）；
- PostgreSQL：模板/构建/快照记录行；Redis：运行沙箱目录、路由、缓存、P2P chunk peer 注册表；节点本地缓存：resume 快路径；
- resume 与 create 同路径，placement 优先原节点——本地缓存命中则完全避开对象存储读。

**结构妙处**：用户暂停的沙箱与模板是**同一种产物形状**（"A paused sandbox has the same artifact shape as a template"）——所以 create / resume / fork 三种操作走完全相同的一条快路径，这是"创建沙箱 = 恢复快照"成立的根本原因。

### A.5 补充参考

- E2B 架构文档（本仓库 `docs/ARCHITECTURE.md`）：https://github.com/e2b-dev/infra/blob/main/docs/ARCHITECTURE.md
- 《E2B 源码解析》第 4 章 · 微 VM 实现（基于 Firecracker）：https://e2b-book.myhubs.dev/chapters/04-micro-vm.html

---

## 附录 B：Firecracker 生态中磁盘镜像的角色与典型应用

### B.1 关键认知：Firecracker 的快照不含磁盘

Firecracker 的 snapshot = **内存文件 + microVM 状态（vCPU/设备）**；磁盘是外部块设备（virtio-block），**从来不在快照里**。所以"内存快照"和"磁盘镜像"是两条独立的技术线：内存侧靠快照恢复解决"快"，磁盘侧的快、省、持久全由平台层自己实现。

### B.2 磁盘镜像的四种角色

| 角色 | 用途 | 典型实现 |
|---|---|---|
| **只读根盘** | 环境本体，跨实例共享一份（页缓存只占一份） | E2B `rootfs.ext4`；Lambda 函数代码只读挂载（`/var/task`）；firecracker-containerd 的 base squashfs |
| **可写覆盖层** | 每实例私有写，通常 COW | E2B `overlay.ext4` 或 `overlay_root=ram`（生产版：进程内用户态 **NBD 服务器** 按需导出 dirty blocks）；Lambda `/tmp`（512MB–10GB ephemeral）；firecracker-containerd 用 devmapper 把镜像层物化成 thin 块设备 |
| **持久数据卷** | 生命周期独立于 VM | Fly volumes（NVMe + 每日/按需快照，可恢复到新卷）；Fargate 的 EBS 数据卷；Daytona/E2B 的 volumes |
| **分发/懒加载** | 快启动 + 省空间 | E2B pause 导出 dirty-block diff（layer）；firecracker-containerd remote snapshotter + stargz 懒拉取（`rootfs-stargz.img`）；Modal ImageFS → 块设备 + 懒加载 |

### B.3 两派磁盘实现路线（都在绕"Firecracker 只吃块设备"这一约束）

K8s SIG Agent Sandbox 的 Firecracker Sandbox 文档明确：**Firecracker 不支持宿主侧 overlayfs / virtio-fs 作 rootfs**（默认 containerd overlayfs snapshotter 直接失败）。于是有两条路线：

1. **宿主侧 thin-provision**（firecracker-containerd）：devmapper snapshotter 把 OCI 镜像层物化成 thin-provisioned 块设备，guest 内 agent 再用 overlayfs 组合；
2. **guest 内 overlayfs**（E2B / 社区实践）：两块盘——只读 `rootfs.img` + 可写 `overlay.ext4`——内核参数 `init=/sbin/overlay-init overlay_root=/vdb|ram`，把联合文件系统搬进 guest 里做。

E2B 生产版更进一步：可写层不是磁盘文件，而是**宿主上一个进程内 NBD 服务器提供的 COW cache**，pause 时直接从 cache 导出 dirty-block diff，天然就是"增量层"。

### B.4 内存快照 × 磁盘镜像的组合矩阵（主流玩家）

| 玩家 | 磁盘镜像 | 内存快照 | 组合语义 |
|---|---|---|---|
| **AWS Lambda** | 只读函数镜像 + ephemeral `/tmp` | **SnapStart**：初始化完成的环境打快照，后续请求直接恢复（Java/Python/.NET） | 执行环境复用 |
| **AWS Fargate** | firecracker-containerd：镜像层 → thin 块设备；EBS 数据卷 | 尚未对用户暴露（containers-roadmap #2373 请求中） | 容器语义 |
| **Fly.io** | volumes（NVMe 快照/恢复）；rootfs 随镜像 | Machine Suspend/Resume 用 Firecracker snapshot，"启动挂起的机器=从快照恢复而非冷启动" | VM 语义 |
| **E2B** | rootfs 只读共享 + NBD COW dirty diff | memfile + UFFD 惰性恢复 | 沙箱语义（pause/fork） |
| **firecracker-containerd / Kata** | base squashfs + 镜像层组合 + stargz 懒拉取 | — | K8s/容器生态 |
| **K8s SIG Agent Sandbox** | Firecracker Sandbox 参考实现（devmapper 方案） | — | K8s 上的 agent 沙箱参考架构 |

### B.5 最典型的应用总结

- **最大规模**：AWS Lambda（Firecracker 的"老家"）——只读根盘 + ephemeral `/tmp` + SnapStart 内存快照，是磁盘与内存两条线的最经典组合；
- **容器生态标配**：Fargate / firecracker-containerd——把 OCI 镜像层物化成 thin 块设备喂给 Firecracker；
- **Agent 沙箱**：E2B 的"只读共享 rootfs + NBD COW + dirty-block diff layer"是目前公开实现里磁盘侧最精细的一套；
- **通用配方**：`只读共享 base + COW/thin 可写层 + 卷做持久化 + diff 做快照`——磁盘侧没有"内存快照"式的银弹，各家都是这四件事的排列组合。

### B.6 参考来源

- AWS Lambda ephemeral storage：https://docs.aws.amazon.com/lambda/latest/dg/configuration-ephemeral-storage.html
- Lambda 执行环境 / SnapStart 内部机制（第三方分析）：https://hidekazu-konishi.com/entry/how_aws_lambda_execution_environments_work.html
- AWS Fargate data plane（Firecracker + firecracker-containerd）：https://aws.amazon.com/blogs/containers/under-the-hood-fargate-data-plane/
- Fargate 暴露 Firecracker 快照的 roadmap 请求：https://github.com/aws/containers-roadmap/issues/2373
- firecracker-containerd snapshotter 文档：https://github.com/firecracker-microvm/firecracker-containerd/blob/main/docs/snapshotter.md
- Fly Machine Suspend/Resume：https://docs.fly.io/reference/suspend-resume ；Fly 卷快照：https://docs.fly.io/volumes/snapshots
- K8s SIG Agent Sandbox · Firecracker Sandbox：https://agent-sandbox.sigs.k8s.io/docs/use-cases/examples/firecracker-sandbox/
- One rootfs, many microVMs（guest 内 overlayfs 路线）：https://arani.dev/writing/firecracker-part-two-overlayfs/

---

## 附录 C：Firecracker 快照与 COW 的工作机理（机制深潜）

> 依据：Firecracker 官方 docs/snapshotting/*（snapshot-support、handling-page-faults-on-snapshot-resume、versioning、network-for-clones、random-for-clones、snapshot-editor）；E2B 开源实现（`packages/orchestrator` 的 uffd / nbd / block / rootfs 包）；Linux 内核文档（userfaultfd、overlayfs、dm-thin）；AWS Lambda 执行环境分析。

### C.1 快照的解剖：两份文件，磁盘自理

CreateSnapshot 产出（官方定义）：
- **memfile**：guest 全部内存页的原始转储（按 guest 物理地址顺序）；diff 模式 = 自上次快照以来的脏页 + 脏位图（基于 KVM dirty page tracking；官方提醒：开脏页跟踪会抵消大页的大部分收益）；
- **vmstate（snapfile）**：vCPU 状态（KVM 寄存器组 / MSR / FPU / LAPIC 等）+ Firecracker 设备仿真状态 + 中断控制器与时钟；JSON 可离线编辑（snapshot-editor 甚至支持按 KVM 寄存器 id 删除寄存器修复跨代兼容）；
- 磁盘文件：**明确"由用户管理"，不在快照内**。

兼容性硬约束：Intel 快照不能在 AMD 上恢复（反之亦然）；被 CPU template 掩蔽的特性 + 恢复 = 未定义行为；aarch64 GICv2/v3 不能交叉恢复；guest 内核启动早期拍的快照恢复可能崩溃（VMGenID 限制）。

### C.2 上游恢复的核心机关：一条 MAP_PRIVATE 映射

官方文档原话：恢复时**不把内存文件整读进 RAM**，而是建立 **MAP_PRIVATE 映射**，实现运行时按需加载：
- **读**：缺页从 page cache 拉——**同一 memfile 的所有恢复实例共享同一份物理页**；
- **写**：内核 COW 复制到私有匿名页；
- 代价：memfile 在 VM 整个生命周期内必须存在且不可变（外部修改 = guest 内存损坏）。

这是上游 Firecracker 自带的"内存 COW"——零组件、内核原生。但它是"哑"的：感知不了哪些页被写过、不能预取、不能做零页优化、不能与 balloon / 快照导出联动。**这正是 Uffd 后端存在的理由。**

### C.3 Uffd 后端与 E2B 的页面状态机

Uffd 模式下 Firecracker 把 guest 内存建成 memfd，通过 jail 内的 unix socket 与用户态 handler 通信。E2B 的 handler（orchestrator 内置）用 **MISSING + WP 双模式**把每个页变成一个状态机：

```
             MISSING fault（guest 首次访问）
                        │
      ┌─────────────────┼────────────────┐
   零页/Removed      NotPresent      竞态已存在
      │                 │                │
 UFFDIO_COPY 零填充   从模板层链读页      EEXIST → present
 记 Zero            UFFDIO_COPY+MODE_WP
 不产生 diff 字节    记 Clean（写保护布防）
                        │
                 guest 写该页（WP fault）
                        │
              记 Dirty → 解除写保护 → 放行
```

- 页面状态格：NotPresent → Installing → Clean / Zero / Dirty / Removed（roaring bitmap 压缩存储）；
- **Clean 页不进任何导出集合**——内容等于父层，diff 直接继承；`ExportPageStates()` 输出 dirty 与 empty（zero ∪ removed）两个位图；
- 关键技巧：`UFFDIO_COPY` 带 `MODE_WP`——装入的页立即被写保护，所以**每次 guest 写都必然穿过 handler**（serve loop intercepting guest writes），以此替代 KVM dirty log 作为 E2B 的脏页来源；
- Removed（balloon / `madvise(MADV_DONTNEED)` → `UFFD_EVENT_REMOVE`）页必须读回零——装源内容等于复活已丢弃数据；handler 用空页探测 + tripwire 保证一致性；
- E2B 还做了 tracker 与 /proc pagemap 的交叉遥测作为 burn-in 证据（WP_ASYNC 模式下内核内清除不产生事件，会发散）。

### C.4 CoW 窗口：checkpoint / fork 的"续捕"机制

checkpoint（fork 同用）= pause → 捕获 → **resume 源 VM 继续跑**。恢复后如何追踪下一区间的脏页？
- `BeginCoWExport`：暂停时刻对当前脏集布防写保护并安装 CoW 窗口；
- 恢复后 guest 首次写某布防页 → WP fault → handler 从 memfd 读出**暂停时刻内容**（pre-image）写入导出 sink → 重定基线 Dirty→Clean → 解保护放行（这次写算下一区间的 Dirty）；
- 一致性 tripwire：REMOVE 事件撞上未捕获的窗口页 → **干净取消导出**（宁可 checkpoint 失败重试，不静默腐蚀快照）；窗口生命周期内暂停 balloon 自由页上报，配合 E2B 的 virtio_balloon wait-on-ACK 内核补丁做暂停前同步回收；
- 当前限制（源码注释自陈）：原地 diff 以原模板为 parent，重复 checkpoint 需累计导出。

### C.5 预取器：把 optimize 清单变成 UFFDIO_COPY

- 两阶段并行：**fetch**（从对象存储的模板层链拉页进本地 cache）+ **copy**（`Prefault` 用 UFFDIO_COPY 装进 guest 内存）；
- 幂等与竞态：竞态输家收 EEXIST；Dirty/Zero 已驻留则跳过；**Removed 页绝不安装源内容**；
- 热页清单 = 模板构建 optimize 阶段记录的 `MemoryPrefetchMapping`（一次 fresh resume 实际触碰的页）；
- 指标按快照代数分桶——diff 链深度直接影响缺页延迟。

### C.6 磁盘侧 COW 的三种实现（同构思想、不同层级）

| 方案 | 层级 | 粒度 | 机理 |
|---|---|---|---|
| **overlayfs**（E2B 博客 guest 内路线） | guest 文件系统 | 文件 | lower 只读 + upper 可写；copy-up 按文件整份复制（metacopy 特性可先只复制元数据、真正写时才复制数据） |
| **dm-thin external origin**（firecracker-containerd） | 内核块层 | 数据块 | thin 卷未分配区域**读穿透只读 origin**（可被多 VM 共享），写触发新块分配；内核文档原话就是为"多 VM 共享 base image"设计的 |
| **E2B NBD 用户态 COW** | 用户态块服务器 | 块 | 进程内 NBD 服务器：读 miss → 读模板 rootfs（走 page cache，天然共享）；写 → per-sandbox 私有 cache；pause 时导出 dirty blocks 为 diff 层；内核侧用 nbd 驱动 ioctl 接口 attach（每设备一个 parked 线程跑 NBD_DO_IT，避开 netlink 的全节点串行） |

### C.7 快照克隆的两个正确性坑（官方文档）

- **网络**：Firecracker 恢复 TAP 设备沿用原配置（同名 TAP + 同 IP）→ 官方建议每个 clone 放独立 netns + iptables NAT；E2B 每沙箱独立 netns 天然满足；
- **随机性**：同一状态多次恢复 = 不安全。Firecracker 实现 **VMGenID**：恢复前写入新的 16 字节生成 ID 并注入通知，Linux 5.18+ 内核据此重播种 PRNG；用户侧还需删除 `/var/lib/systemd/random-seed`、注意 `boot_id` 会被复制、可加 virtio-rng 兜底。

### C.8 Lambda SnapStart：同机理的 AWS 规模化印证

Init 阶段只跑一次（发布版本时）→ 对初始化完成的执行环境打**内存 + 磁盘**快照（加密、低延迟缓存）→ invoke 时走 Restore 恢复。与 E2B 的"模板 = 预启动快照"完全同构。

### C.9 参考

- Firecracker docs/snapshotting 全套：https://github.com/firecracker-microvm/firecracker/tree/main/docs/snapshotting
- E2B uffd 实现：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/uffd
- E2B NBD 实现：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/nbd
- userfaultfd(2) 手册：https://man7.org/linux/man-pages/man2/userfaultfd.2.html
- overlayfs 内核文档：https://docs.kernel.org/filesystems/overlayfs.html
- dm-thin 内核文档（external origin）：https://docs.kernel.org/admin-guide/device-mapper/thin-provisioning.html
- Lambda 执行环境与 SnapStart 内部：https://hidekazu-konishi.com/entry/how_aws_lambda_execution_environments_work.html
