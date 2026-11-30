# E2B UFFD 流程文档：microVM 拉起与增量内存快照生命周期

> 定位：专注回答三个问题的流程文档——① UFFD 拉起 microVM 的完整流程；② 每个 VM 是否产生自己的增量内存快照；③ 恢复时是否加载 base + 增量的合体。
> 配套：深度版 `e2b-overlayfs-uffd-mechanism.md`（源码细节）、白话版 `e2b-orchestrator-explained.md`（管家视角）、姊妹篇 `agent-sandbox-image-research.md`（行业全景）。

---

## 0. 三个问题，三个答案（先看这一页）

**Q1：用 UFFD 拉起一台 microVM 的流程是什么？**

八步（第 2 章逐步展开）。核心一句话：**Firecracker 只搭"骨架"（vCPU/设备状态来自 vmstate），内存一页都不加载——guest 执行到哪页，handler 才从层链取哪页递进去。** 启动成本从"搬几个 GB 内存"变成"预取几十张热页"。

**Q2：每个 VM 会产生自己的增量内存快照吗？**

会，但要三点精确化（这是最容易误解的地方）：

1. **运行期间不产生任何快照文件**。增量以两种内存态存在：私有页（在 guest 的 memfd 里）+ 账本（Tracker 位图，记"哪些页脏了"）；
2. **只在 pause / checkpoint 时刻"结晶"**：账本输出脏页清单 → 从 memfd 读出这些页的当前值 → 与 base 逐页去重 → 打包成该 VM 私有的 diff 层文件上传；
3. 增量是**相对 base 模板**计算的；当前实现里，原地重复 checkpoint 采用**累计导出**（源码注释自陈的已知限制）。

**Q3：VM 恢复（"重启"）时加载的是 base + 增量的合体吗？**

是"合体"，但**不是"合并"**：

- 物理上 base 与 diff 永远是**分开的文件**，base 全节点共享一份（page cache 一份）；
- "合体"发生在**虚拟层**：header 映射表把 `[base, …, vm-diff]` 叠成一台虚拟只读设备；
- 恢复后**缺哪页、才解析哪页**（最高层优先命中）；base 部分命中共享 page cache，diff 部分从该 VM 自己的层取；
- 层链越深，单次缺页的解析越贵（E2B 用"代数分桶"监控这个延迟）；
- 注意"重启"的语义：E2B 里 VM 的"重启"= **resume**（恢复到暂停时的状态）；真正的冷重启（`RebootSandbox`）是救援路径，走 filesystem-only 冷启动、**不加载内存**。

---

## 1. 名词速览（4 个角色）

| 名词 | 是什么 | 形态 | 归属 |
|---|---|---|---|
| **base（模板 memfile）** | 出厂内存快照：构建期预启动 VM 的完整内存导出 | 只读文件，对象存储 + 节点缓存 | **全节点共享**，每模板一份 |
| **私有内存（memfd）** | 这台 VM 的真实 RAM | Firecracker 创建的内存对象，交给 handler 共管 | **每 VM 独有**，只含被触碰过的页 |
| **账本（Tracker）** | 页面状态机：Clean / Zero / Dirty / Removed 位图 | 内存中的压缩位图（roaring） | **每 VM 独有** |
| **增量 diff 层** | 暂停时由"账本 + memfd"生产出的差异文件 | 文件：header 映射 + 差异页 | **每 VM 私有**，挂在 base 之上 |

关系一图：

```mermaid
flowchart LR
  BASE["base 模板 memfile<br/>（只读，全节点共享）"]
  MEMFD["memfd<br/>（VM 的真实 RAM）"]
  LEDGER["账本 Tracker<br/>（哪些页脏了）"]
  DIFF["diff 层<br/>（暂停时结晶）"]
  BASE -- "缺页时装入（记 Clean）" --> MEMFD
  MEMFD -- "写过 = 记 Dirty" --> LEDGER
  LEDGER -- "pause：输出脏页清单" --> DIFF
  MEMFD -- "pause：读出脏页现值" --> DIFF
  DIFF -- "resume：成为读取源之一" --> BASE
```

---

## 2. 阶段一：拉起（UFFD 恢复八步）

```mermaid
sequenceDiagram
  autonumber
  participant API
  participant ORC as Orchestrator
  participant ST as 模板层链（base+构建层）
  participant FC as Firecracker
  participant UF as uffd handler
  participant VM as guest（vCPU）

  API->>ORC: Create（模板 X）
  ORC->>ST: 取模板（本地缓存优先，否则对象存储）
  ORC->>ORC: ① 组装"虚拟内存设备"（memfile 只读设备 + header 层链映射）
  ORC->>UF: ② 起 handler（uffd.New(memfile, uffd.sock)）
  ORC->>FC: ③ 起进程（unshare/netns/cgroup）+ snapshot/load{vmstate, mem_backend=Uffd}
  FC->>FC: ④ 按 vmstate 搭骨架：vCPU 寄存器/设备状态（内存不加载！）
  FC->>FC: ⑤ 建 guest 内存（MemfdBacking）→ 创建 userfaultfd 并 UFFDIO_REGISTER<br/>注册 guest 内存区间（MISSING+WP——绑定的正是 FC 自己的地址空间）
  FC->>UF: ⑥ 经 UDS 交接：JSON 映射表 + uffd fd（+memfd，use_memfd）——SCM_RIGHTS
  UF->>UF: ⑦ 起 serve 循环（读 fd 收事件）→ uffdReady
  ORC->>FC: ⑧ resume vCPU（从 vmstate 记录的位置继续执行）
  par 后台并行：prefetcher
    UF->>ST: fetch 相：按热页清单拉页
    UF->>VM: copy 相：UFFDIO_COPY(+MODE_WP) 预装
  end
  VM->>UF: 缺页（MISSING fault）
  UF->>ST: Slicer 按层链取该页
  UF->>VM: UFFDIO_COPY + MODE_WP 装入，账本记 Clean
  VM->>UF: 写页（WP fault）
  UF->>UF: 账本记 Dirty → 解除写保护放行
  ORC->>VM: POST /init（envd 应答）
  API-->>ORC: 201 可用
```

逐步一句话：

| 步 | 动作 | 要点 |
|---|---|---|
| ① | 组装虚拟内存设备 | memfile 被建模为只读块设备，header 决定"每页去哪层取" |
| ② | 起 handler | 每 VM 一个专属实例（goroutine + 专属 UDS），住在 orchestrator 进程里 |
| ③ | snapshot/load | `mem_backend.backend_type=Uffd`，只传 socket 路径 |
| ④ | 搭骨架 | **整份快照里唯一"立即生效"的部分**：vCPU 寄存器、设备状态 |
| ⑤ | 创建并注册 uffd（**FC 侧**） | FC 建 guest 内存（MemfdBacking）→ `userfaultfd()` 创建对象 → `UFFDIO_REGISTER` 注册区间（MISSING+WP）。**注册必须发生在 FC 进程**——绑定的就是 FC 的地址空间；从这一刻起，这段内存的缺页不再由内核默认处理，而是排队在 uffd 对象上的事件 |
| ⑥ | fd 交接 | 经 UDS 一次 `sendmsg`：JSON 映射表 + uffd fd（E2B 分支再加 memfd）——SCM_RIGHTS"过户" |
| ⑦ | handler 就绪 | 起 serve 循环（**读 fd 收事件——不需要再注册任何东西**）→ uffdReady；FC 等到这个信号才 resume |
| ⑧ | resume + prefetcher | guest 从存档位置继续执行；预取器按 optimize 热页清单后台预装 |

三个"注意"标注：

- **全程没有"整块内存拷贝"这个动作**——这就是百毫秒启动的秘密；
- **resume 完成时 guest RAM 几乎是空的**：只有 prefetch 装进的热页和 guest 最初几条指令触碰的页；
- **事件从注册那一刻（第 ⑤ 步，FC 侧）就开始排队，账本从 handler 服务第一个缺页起记账**——增量信息从第一秒就在积累（但在内存里，不是文件）。

（深度版对应：§7.2 创建时序、§6.2 页面状态机、§6.3 Prefetcher）

### 2.1 uffd 的底层接口：一个 fd、一次握手、一次注册、一个消息循环

userfaultfd 的全部接口面（C 风格速览）：

```c
// ① 创建：一个系统调用，得到一个 fd
//    注意"谁创建"很重要——注册的地址空间绑定在创建进程上
int uffd = syscall(SYS_userfaultfd, O_CLOEXEC | O_NONBLOCK);

// ② 握手：协商特性（版本 + features 位图）
struct uffdio_api api = { .api = UFFD_API, .features = UFFD_FEATURE_EVENT_REMOVE };
ioctl(uffd, UFFDIO_API, &api);

// ③ 注册：这段内存的缺页/写保护事件从此被拦截（不再由内核默认处理）
struct uffdio_range range = { .start = guest_mem_start, .len = guest_mem_len };
ioctl(uffd, UFFDIO_REGISTER, &range);   // mode: MISSING | WP | MINOR

// ④ 事件循环：read 这个 fd，每条读到一个事件
struct uffd_msg msg;
read(uffd, &msg, sizeof(msg));
//   msg.event == UFFD_EVENT_PAGEFAULT → msg.arg.pagefault.address（缺页地址）
//   msg.event == UFFD_EVENT_REMOVE    → {start, end}（balloon/madvise 回收）

// ⑤ 解决缺页：把一页数据拷进目标地址
struct uffdio_copy copy = {
    .dst  = fault_page_addr,                   // Firecracker 进程里的虚拟地址
    .src  = (unsigned long)page_data,          // handler 自己的缓冲
    .len  = page_size,
    .mode = UFFDIO_COPY_MODE_WP,               // E2B 记账关键：装入即写保护
};
ioctl(uffd, UFFDIO_COPY, &copy);                // 竞态输家收到 EEXIST

//  其它操作：UFFDIO_ZEROPAGE（零页）、UFFDIO_WRITEPROTECT（布防/解除）、
//            UFFDIO_UNREGISTER（注销区间）、UFFDIO_CONTINUE（MINOR 模式用）
```

三个语义要点（源码里反复出现的"坑"都源于它们）：

1. **跨进程有效**：ioctl 的目标区间绑定在"创建 uffd 的进程"（FC）的地址空间上，但**持有这个 fd 的任何进程都能发起**——这就是 handler 能把数据拷进 FC 地址空间的机制基础；
2. **EEXIST 是正常路径**：缺页服务与预取并发装同一页，输家收到 EEXIST——E2B 的 Prefault 把它计入 "present" 计数而不是错误；
3. **remove 事件会阻塞一切 ioctls（返回 EAGAIN）**，且 pagefault（vCPU 线程、来自 KVM 内部）可能先于 remove（VMM 线程的 madvise）到达——因果倒置。官方示例注释用了整段讲它；E2B 的 REMOVE tripwire（fail-closed）就是为这个竞争设计的。

### 2.2 UDS 交接的源码级实现（官方协议 + E2B 扩展）

交接是**一条消息**，协议时序：

```
handler:  bind + listen(UDS)  →  accept()          ← 等 Firecracker 来连
FC:       connect(UDS)
FC:       sendmsg( body = JSON 映射表, cmsg = SCM_RIGHTS[uffd_fd] )
handler:  recvmsg → 正文是 JSON，控制消息里是 fd
```

JSON 正文就是内存映射表（官方 `GuestRegionUffdMapping`，注释原话 "This is the same with the one used in src/vmm"——FC 侧有镜像结构）：

```json
[{ "base_host_virt_addr": 140735907864576,   // 该 guest 内存区域在 FC 进程里的宿主虚拟地址（填页目标）
   "size": 268435456,                         // 区域大小
   "offset": 0,                                // 区域内容在 memfile 中的偏移
   "page_size": 4096 }]
```

**SCM_RIGHTS 是 Unix 域套接字的 fd 传递机制**：`sendmsg` 的辅助控制消息里放 fd 编号，内核把该 fd 的表项复制进接收进程的 fd 表——两个进程从此指向**同一个内核对象**（这里是 userfaultfd 对象）。

E2B 侧的接收代码（`uffd.go` 的 handle，原文摘录）：

```go
conn, err := u.lis.Accept()      // "failed accepting firecracker connection"
// ...读消息与控制消息...
if len(controlMsgs) != 1 || len(fds) < 1 || len(fds) > 2 {
    return fmt.Errorf("expected one control message with one or two memory descriptors, ...")
}
// body 反序列化为 []memory.Region
if len(fds) > 1 {                 // 第二个 fd = guest 内存 memfd（E2B 的 FC 分支扩展）
    memfd, err := block.NewFromFdPrefix(fds[1], tail)
    u.memfd.Store(memfd)
}
```

即：**官方协议交 1 个 fd（uffd）；E2B 的 FC 构建交 2 个（uffd + guest memfd，即 use_memfd，版本门控）**。handler 拿到 memfd 后 `mmap(memfd, MAP_SHARED)`——与 FC 的 guest RAM 共享同一份物理页，于是可以**直接读 guest 内存**（PeekMemfd：暂停导出读脏页现值、CoW 窗口读 pre-image），不需要经过 UFFDIO。

顺带补上"memfd 是强制的吗"的分场景答案：

| 场景 | guest 内存底座 | 用 memfd？ |
|---|---|---|
| 普通启动 | `GuestRegionMmap::anonymous`（`MAP_ANONYMOUS\|MAP_PRIVATE`[+hugetlb]） | 否 |
| File 后端恢复 | `MAP_PRIVATE` 直接映射 memfile（page cache） | 否 |
| Uffd 后端恢复 | `MemfdBacking`（单 memfd，布局 = 快照内存文件） | **是（底座）**；但"把 memfd 交接给 handler"是可选的（E2B 必选，拿不到则 CoW 导出降级） |

### 2.3 handler 是进程、线程还是对象？

三层分开看，这个问题就消失了：

| 层 | 是什么 | 证据 |
|---|---|---|
| **uffd fd** | 一个文件描述符——"事件通道 + 操作句柄"，既非进程也非线程 | syscall 产物；可经 SCM_RIGHTS 跨进程传递 |
| **handler（官方语义）** | **独立进程** | 官方文档 "two userspace processes interact"；示例是独立 Rust 二进制 |
| **handler（E2B 实现）** | orchestrator **进程内**的 per-sandbox 对象（`Userfaultfd` 结构体 + serve 循环 goroutine + worker 池 + Tracker 位图） | 深度版 §5.5 |

官方示例源码里的两个彩蛋，恰好回答"为什么可以这样设计"：

- **一个 handler 进程可以服务多台 VM**：`Runtime` 用 `HashMap<i32, UffdHandler>` 按 fd 管理多个 uffd，poll 同一个 UDS——FC 每建一台 VM 就连上来交一个新的 uffd。E2B"单 orchestrator 进程服务全节点"与官方示例**完全同构**；
- **panic hook 会杀死 FC**：示例用 `SO_PEERCRED` 取对端 pid，handler 崩溃时 `kill(FC_pid, SIGKILL)`——因为 handler 死了，FC 的 vCPU 线程会永远阻塞在缺页上；杀掉是唯一的干净失败。这是 fail-closed 哲学在进程边界的表达（E2B 的 fdexit/ErrorOnce 同思路）。

### 2.4 uffd 与 memfd/memfile 如何关联（总装图）

```
FC 进程                                        handler（进程 或 进程内对象）
┌─────────────────────────────────┐           ┌─────────────────────────────────┐
│ guest RAM（Uffd 后端）= MemfdBacking│           │ mmap(memfile, MAP_PRIVATE)       │
│   uffd = userfaultfd()            │           │   = 数据源（读快照页）              │
│   UFFDIO_REGISTER(guest RAM 区间)  │           │ （E2B）mmap(memfd, MAP_SHARED)    │
│        │                          │           │   = 直接读写 guest RAM            │
│        └── uffd_fd ─SCM_RIGHTS───►│ UDS ────► │ recvmsg → Uffd::from_raw_fd      │
│           + JSON 映射表             │           │           + JSON 映射表            │
│                                   │           │                                   │
│ vCPU 线程缺页（线程阻塞）            │ ◄──事件── │ read(uffd) 收到 PAGEFAULT          │
│                                   │           │ UFFDIO_COPY(dst = FC 虚拟地址,     │
│ 页装入 → 线程恢复执行               │ ◄──拷贝── │   src = 自己的 mmap + offset)      │
│                                   │           │ （E2B: +MODE_WP → 账本记 Clean）     │
└─────────────────────────────────┘           └─────────────────────────────────┘
```

一句话：**memfile/memfd 回答"数据在哪里"（共享底座），uffd 回答"怎么按需搬进 guest"（事件与操作通道）**；两者通过 UDS 上的一次 SCM_RIGHTS 交接，在两个进程间会师。FC 注册、handler 服务——所有权与使用权的分离正是这套设计可以在任意形态（独立进程 / 进程内对象）实现 handler 的原因。

---

## 3. 阶段二：运行 = 记账（不是产快照）

**关键澄清：运行期间没有任何"增量快照文件"在增长。** 增量的两个组成部分都在内存里：

```mermaid
flowchart TB
  subgraph RAM["memfd（VM 的真实 RAM）"]
    ABSENT["未触碰页<br/>（不存在——零成本）"]
    HOT["预取/已装载页<br/>（base 内容，可共享）"]
    PRIV["私有脏页<br/>（每 VM 独有）"]
  end
  LEDGER["账本（位图）<br/>Dirty / Zero / Clean / Removed"]

  R1["guest 读未装载页"] -->|"MISSING fault"| S1["从层链取页装入<br/>账本记 Clean（写保护布防）"]
  W1["guest 写已装载页"] -->|"WP fault"| M1["账本记 Dirty<br/>→ 解除保护 → 写入私有页"]
  S1 --> HOT
  M1 --> PRIV
  LEDGER -. "影子记录" .-> RAM
```

为什么"账本"能替代 KVM 脏页跟踪：装入页时带上写保护（`UFFDIO_COPY + MODE_WP`），所以**每次 guest 写都必然穿过 handler**——handler 顺手记账。Clean 页的内容等于 base，Dirty 页的内容在 memfd 里——这两个信息合起来，就是"增量的全部配方"。

（深度版对应：§6.2、§7.3）

---

## 4. 阶段三：暂停 = 增量"结晶"成文件

```mermaid
sequenceDiagram
  autonumber
  participant ORC as Orchestrator
  participant UF as uffd handler
  participant MEMFD as memfd（私有页）
  participant BASE as base 模板
  participant OS as 对象存储

  ORC->>UF: 暂停 VM + ExportPageStates()
  UF-->>ORC: ① dirty 位图 + empty 位图（Clean 页不出场）
  ORC->>MEMFD: ② 逐页读出 dirty 页的当前值
  ORC->>BASE: ③ Dedup：与 base 对应页逐页比对
  Note over ORC: 内容与 base 相同的页被剔除<br/>（"脏了又改回去了"的页白脏一场，不进增量）
  ORC->>ORC: ④ 打包 diff 层：header 映射 + 差异页
  ORC->>OS: ⑤ 上传该 VM 的私有 diff 层（异步，带重试预算）
  Note over OS: 层链从 [base] 变为 [base, vm-diff]<br/>——这就是下次 resume 的读取源
```

四点精确化（对应 Q2）：

1. **结晶时刻**：只有 pause（含空闲自动暂停）和 checkpoint（fork）会触发导出；一直跑着的 VM 永远不产快照文件；
2. **每 VM 一份私有 diff**：不存在"共享增量"——增量就是这台 VM 的私人差异（模板构建层是另一回事，那是构建期产物、按层 hash 缓存共享）；
3. **双重去重**：先按账本只导脏页，再按内容与 base 逐页比对（`Dedup`："writes pages that differ from base"）；零页也只记位图不传内容；
4. **原地 checkpoint 的续捕**：fork/原地导出后 VM 继续跑，CoW 窗口对脏集布防写保护，恢复后的**首次写入会被拦下来捕获"暂停时刻内容"**——这构成了下一个区间增量的起点（深度版 §6.4）。已知限制：重复原地 checkpoint 目前**累计导出**（以 base 为 parent），链式 parent 是源码注释里的 TODO。

（深度版对应：§7.4 暂停时序、§5.3 SwapForBackgroundSeal、§6.4 CoWWindow）

---

## 5. 阶段四：恢复 = 层链按页解析（"合体"但不"合并"）

这是 Q3 的核心。先看图，再看结论。

```mermaid
flowchart TB
  HDR["header / BuildMap<br/>页区间 → 层 的映射表（虚拟合体发生在这里）"]
  subgraph CHAIN["读取源：一台虚拟只读设备（不是合并出来的文件！）"]
    direction TB
    L2["vm-diff 层（该沙箱私有增量）"]
    L1["模板构建层（若干，构建期产物）"]
    L0["base 模板 memfile（全节点共享）"]
  end
  F["缺页：需要第 P 页"] --> Q1{"P 命中 vm-diff 层?"}
  Q1 -- "是" --> A2["从私有 diff 取"]
  Q1 -- "否" --> Q2{"P 命中构建层?"}
  Q2 -- "是" --> A1["从构建层取"]
  Q2 -- "否" --> A0["从 base 取（命中共享 page cache）"]
  A2 --> C["UFFDIO_COPY 装入 guest + 记账"]
  A1 --> C
  A0 --> C
  HDR -. "决定路由" .-> F
```

三种场景的层链形态：

| 场景 | 层链 | 说明 |
|---|---|---|
| **全新创建**（从模板） | `[base, 模板构建层…]` | 全新沙箱，干净状态 |
| **pause 后 resume** | `[base, …, 该沙箱 vm-diff]` | **Q3 说的"base + 增量合体"就是它** |
| **fork 出的新沙箱** | `[base, …, checkpoint-diff]` | 从运行中机器的存档孵化 |

五点结论（对应 Q3）：

1. **"合体"发生在虚拟层**（header 映射），**物理上永远不合并**：base 还是那一份共享文件，diff 独立存在；
2. **合并的粒度是"单页"且发生在缺页时刻**：恢复完的 VM 想要某页，才查 header 决定从哪层取——大部分页命中 base 的共享 page cache，等于免费；
3. **所以"重启"很便宜**：不需要下载/拼接大文件，只需要 header（小）+ prefetch 热页；
4. **层链深度的代价**：每多一层，缺页解析多查一次映射——E2B 用"快照代数"（genBucket）给缺页延迟分桶监控，就是盯这个（深度版 §6.3）；
5. **区分两种"重启"**：E2B 语义下的"重启"= resume（恢复原状态，走上述流程）；**冷重启**（`RebootSandbox`，`memory:false`）是救援路径——丢弃内存状态、从 rootfs 冷启动（filesystem-only 快照的场景）。

---

## 6. 全生命周期总图

```mermaid
stateDiagram-v2
  [*] --> 模板构建: 冷启动跑一遍 + 优化
  模板构建 --> base快照: 拍快照（memfile+rootfs+热页清单）
  base快照 --> 运行中: create = 恢复（UFFD 懒加载）
  运行中 --> 暂停: pause（增量结晶为私有 diff 层）
  暂停 --> 运行中: resume（层链 = base+diff 按页解析）
  运行中 --> 运行中: fork（原地 checkpoint，CoW 窗口续捕）
  暂停 --> [*]: kill
  note right of 运行中
    运行期间不产快照文件：
    增量 = memfd 私有页 + 账本位图
  end note
  note right of 暂停
    diff 只存与 base 不同的页
    （账本 + 逐页去重）
  end note
```

---

## 7. 为什么这套设计便宜（三个"数字感"）

| 环节 | 传统做法 | 这套做法 |
|---|---|---|
| 启动 | 整块内存镜像读入 | 预取热页 + 按缺页取页（base 热页还是共享的） |
| 100 个 fork | 内存 ×100 | base 热页 1 份 + 每副本只为自己触碰的页付费 |
| 暂停/上传 | 全量内存（GB 级） | 差异页（常为个位数百分比；脏了又改回去的还被去重掉） |
| 恢复 | 下载拼接大文件 | 读 header + 预取 + 按需取页（base 部分免费） |

---

## 8. 与其他文档的映射

| 本文档章节 | 深度版 `e2b-overlayfs-uffd-mechanism.md` |
|---|---|
| §2 拉起八步 | §7.2 创建时序、§11 进程装配 |
| §3 记账（不是产快照） | §6.2 页面状态机 |
| §4 结晶 + 去重 + CoW 窗口 | §7.4 暂停时序、§5.3 Provider 生命周期、§6.4 CoWWindow |
| §5 层链按页解析 | §5.1 block 栈（header/BuildMap）、§6.3 Prefetcher（genBucket） |
| §6 生命周期 | §7 全章 |

## 9. 参考资料

- 源码：`packages/orchestrator/pkg/sandbox/uffd/`（uffd.go、userfaultfd.go、memory_backend.go、prefetch/prefetcher.go、userfaultfd/cow_window.go）——https://github.com/e2b-dev/infra
- 架构文档（pause/resume/fork 序列图）：https://github.com/e2b-dev/infra/blob/main/docs/ARCHITECTURE.md
- Firecracker 快照文档（Uffd 后端 / handling page faults）：https://github.com/firecracker-microvm/firecracker/tree/main/docs/snapshotting
