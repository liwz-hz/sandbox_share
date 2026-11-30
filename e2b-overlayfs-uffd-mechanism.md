# E2B 沙箱镜像机制研究：OverlayFS × UFFD × Firecracker 完整技术内幕

> 研究日期：2026-11
> 定位：系统研究 E2B 场景下 OverlayFS 的作用机制、它与 Firecracker 的交互接口、以及它与 UFFD（userfaultfd）内存机制协同的端到端流程。
> 一手材料：E2B 开源运行时源码（github.com/e2b-dev/infra，orchestrator 的 `uffd` / `nbd` / `block` / `rootfs` / `fc` 包）、E2B 官方架构文档（docs/ARCHITECTURE.md）、E2B 官方工程博客（Scaling Firecracker using OverlayFS）、Firecracker 官方文档（docs/snapshotting 全套）、Linux 内核文档（overlayfs / userfaultfd / device-mapper thin-provisioning）、njapke/overlayfs-in-firecracker（博客引用的参考实现）。
> 阅读路线：第 1 章总览 → 第 2 章 Firecracker 接口（回答"交互接口是什么"）→ 第 3 章 OverlayFS 机制 → 第 4/5 章两条实现路线 → 第 6 章 UFFD → 第 7 章端到端流程 → 第 8/9 章速查表与坑 → 第 10 章路线主流性与厂家映射 → 第 11 章进程装配详解。

---

## 1. 全景：一台沙箱的三层 COW

### 1.1 一个沙箱在物理上由什么组成

E2B 的一条铁律：**"A sandbox is a resumed snapshot"（沙箱 = 一次快照恢复）**。落到物理资产上，一个运行中的沙箱由"三份共享只读 + 三份私有可写"构成：

```
共享只读资产（每模板一份，全节点共享）           私有可写副本（每沙箱一份）
┌──────────────────────────────┐        ┌──────────────────────────────┐
│ memfile    模板的内存快照      │        │ guest 私有内存页（按缺页产生）   │
│ rootfs     模板的根文件系统    │  COW→  │ NBD COW cache（脏块缓存）      │
│ header/    diff 层链映射表      │        │ diff 导出产物（暂停时生成）      │
└──────────────────────────────┘        └──────────────────────────────┘
        经 page cache 在所有沙箱间共享              只包含实际触碰过的数据
```

Mermaid 版结构图（GitHub / VS Code（Mermaid 插件）/ Typora 可直接渲染）：

```mermaid
flowchart LR
  subgraph SHARED["共享只读资产（每模板一份）"]
    MEM["memfile 内存快照"]
    ROOT["rootfs.ext4 磁盘镜像"]
    LAYERS["diff 层链 header/BuildMap"]
  end
  subgraph ORCH["Orchestrator（每节点）"]
    direction TB
    STACK["block 栈（Slicer/Cache/Chunker/Tracker）"]
    UFFD["UFFD handler（MISSING+WP）"]
    NBD["用户态 NBD 服务器（COW cache）"]
  end
  subgraph VM["Firecracker microVM（每沙箱一个）"]
    KERN["guest 内核"]
    VDA["vda 合并视图"]
  end
  OS[("对象存储<br/>模板/快照/diff")]
  PRIV["私有可写副本<br/>guest 页 + 脏块 + diff"]

  MEM --> UFFD
  ROOT --> NBD
  LAYERS --> STACK
  STACK --> UFFD
  STACK --> NBD
  UFFD -- "UFFDIO_COPY+MODE_WP 缺页装页" --> KERN
  NBD -- "virtio-blk 读" --> VDA
  VDA -- "写" --> NBD
  KERN -.-> PRIV
  VDA -.-> PRIV
  OS -. "模板/快照/diff" .-> SHARED
```

### 1.2 内存和磁盘是同一个模式

这份研究最重要的结论放在最前面：**在 E2B 的代码里，内存侧（uffd）和磁盘侧（block 栈）不是两套系统，而是同一个 COW 模式的两个实例**。证据在源码里随处可见：

- `block/device.go` 的 `Slicer` 接口注释原文："*Slicer provides plain block reads (no FrameTable). **Used by UFFD/NBD***"——同一个读取接口，同时服务于 uffd 缺页取页和 NBD 磁盘读块；
- uffd 的构造函数签名：`uffd.New(memfile block.ReadonlyDevice, ...)`——**模板内存文件本身就被建模为一个块设备**，走同一套 header 层链 / Cache / Chunker / read-ahead 机制；
- uffd 的页面账本用的就是 `block.Tracker`（状态格 NotPresent/Installing/Clean/Zero/Dirty/Removed，roaring bitmap 存储）——**内存页和磁盘块共用同一个状态机实现**；
- 内存 diff 同样会与 base 做逐页去重（`Cache.Dedup`："writes pages from c that differ from base, packed at PageSize"）。

因此本文的主线就是沿着这个统一模式，分别看它在内存（第 6 章）和磁盘（第 4/5 章）上的两次实例化。

---

## 2. Firecracker 的交互接口总表

E2B 的 orchestrator 通过 Firecracker 的 **Unix socket HTTP API**（jailed 进程，socket 与内存文件、UFFD socket 都必须在 jail 内）驱动一切。与"镜像/COW"相关的接口面如下：

### 2.1 磁盘接口：virtio-block 驱动配置

```json
PUT /drives
{
  "drive_id": "rootfs",
  "path_on_host": "rootfs.img",      // 宿主侧路径：文件、/dev/nbdX 均可
  "is_root_device": true,            // 是否根盘
  "is_read_only": true,              // 只读盘可跨 VM 共享
  "partuuid": null,
  "cache_type": "Unsafe",            // Unsafe/Writeback/Writethrough
  "rate_limiter": null
}
```

要点：

- **Firecracker 只认块设备**：宿主侧无论给文件还是 `/dev/nbdX`，guest 侧看到的就是一块 virtio-blk 盘；guest 内设备名（vda/vdb/vdc…）由盘的添加顺序决定——这是双盘 overlay 方案里 `overlay_root=/vdb` 的依据；
- `cache_type: Unsafe` 表示不做刷盘语义（性能优先，崩溃丢数据可接受——沙箱语义下通常正确，因为真相在模板和 diff 里）；
- **恢复（LoadSnapshot）时设备状态在 vmstate 里，宿主侧路径由平台重新提供**，按 `drive_id` 寻址；块设备拓扑（盘数量/顺序/只读性）必须与快照时一致，否则恢复失败；
- 快照的官方定义明确：**磁盘文件"由用户管理"、不在快照内**——这是 E2B 整个 block 栈存在的根本原因。

### 2.2 引导接口：内核命令行（boot_args）

生产 orchestrator（`fc/kernel_args.go`）保留并自设这些键（用户片段不可覆盖，防注入与"起不来的沙箱"）：

| 键 | 生产值 | 作用 |
|---|---|---|
| `init` | `options.InitScriptPath`（经典路线为 `/sbin/overlay-init`） | 第一个用户态进程——overlayfs 方案的挂载点 |
| `maxcpus` | `BootCpus` | vCPU 限额三层机制之一（配合 cgroup cpu.max） |
| `panic` | `1` | panic 后 1 秒退出，便于快速回收 |
| `random.trust_cpu` | `on` | 熵（配合 RDRAND，克隆安全性） |
| `clocksource` | `kvm-clock` | 快照克隆的时钟正确性 |
| `quiet` / `loglevel` | `1`（可选开 console=ttyS0, 5） | 生产关日志提速 |
| `i8042.nokbd` / `i8042.noaux` | — | 去掉无用输入设备驱动 |

经典 overlay 路线的全部引导参数（官方博客形态）：`init=/sbin/overlay-init overlay_root=/vdb`（或 `overlay_root=ram`）。

### 2.3 快照接口：snapshot/load

```json
PUT /snapshot/load
{
  "snapshot_path": "./vmstate",
  "mem_backend": {
    "backend_path": "./mem_file 或 uffd.sock",
    "backend_type": "File" 或 "Uffd"
  },
  "track_dirty_pages": false,
  "resume_vm": false
}
```

- `File` 后端：Firecracker 对 memfile 建 **MAP_PRIVATE 映射**——读按需从 page cache 拉（**同 memfile 的所有恢复实例共享一份物理页**），写由内核 COW 到私有匿名页。哑但零成本，代价是 memfile 终身不可变、必须常驻；
- `Uffd` 后端：Firecracker 把 guest 内存建成 **memfd**，通过 `backend_path` 指向的 **Unix domain socket** 与用户态缺页处理器协作——这是 E2B 的选择（第 6 章）；
- `huge_pages`：Snapshot/None/Transparent/2M；2M hugetlbfs **必须**配 Uffd 后端。

### 2.4 其余相关接口

- `PUT /machine-config`：vcpu/mem/smt/cpu_template（快照恢复受 CPU 模板兼容性约束：Intel↔AMD 互不兼容）；
- `PUT /network-interfaces`：TAP 槽位（每沙箱独立 netns——同时解决克隆 TAP 同名问题）；
- **MMDS**：guest 元数据（sandbox ID、envd access token hash）注入通道；
- `CreateSnapshot`：产出 memfile（全量=全部页；diff=自上次以来的脏页+位图，基于 KVM dirty log）+ vmstate（vCPU 寄存器组/MSR/FPU/LAPIC + 设备状态，JSON，CRC 校验，可离线编辑）。

---

## 3. OverlayFS 机制基础（本研究的底座）

以下只覆盖本研究需要的机制面，全部出自内核文档（docs.kernel.org/filesystems/overlayfs.html）。

### 3.1 三层结构与合并视图

```
mount -t overlay overlay -o lowerdir=/lower,upperdir=/upper,workdir=/work /merged
```

- **lowerdir**：只读层（可以是 ext4/squashfs 等任意只读文件系统）；可多层叠加（`lowerdir=/l1:/l2:/l3`，越靠前越"上层"）；
- **upperdir**：可写层，所有写都落在这里；
- **workdir**：**必须与 upperdir 在同一文件系统**，为 rename 等操作提供原子性保障；
- 合并规则：同名非目录对象——upper 遮蔽 lower；同名目录——合并目录（只合并名字清单，元数据取 upper）；内核 v6.13 起支持以 fd 方式传入各层。

### 3.2 copy-up：文件粒度的写时复制

首次修改 lower 层文件时，overlayfs 把**整个文件**复制到 upper 再修改（"If you modify b.txt which comes from the lower directory, a copy of b.txt is made in the upper directory where the changes are made"）。两个关键细节：

- **原子性**：copy-up 完成前 overlayfs 会对 upper 文件 `fsync` 再以 `rename(2)`/`link(2)` 提交——崩溃后要么旧要么新，不会是零文件；
- **metacopy 优化**：`chown/chmod` 这类纯元数据修改可只复制元数据（upper 文件带 `trusted.overlay.metacopy` xattr），数据延迟到真正 WRITE 时才复制。

### 3.3 whiteout 与 opaque 目录

删除 lower 层对象时不能改 lower，于是在 upper 记录"删除标记"：

- **whiteout**：字符设备 0/0（或带 `trusted.overlay.whiteout` xattr 的零长度文件）——命中时 lower 同名对象被忽略；
- **opaque 目录**：upper 目录带 `trusted.overlay.opaque=y`——lower 层同名目录整个被忽略。

### 3.4 redirect_dir 与挂载独占

- 跨目录 rename 默认返回 EXDEV（应用回退为递归复制）；开 `redirect_dir` 则目录元数据带 `trusted.overlay.redirect` 指向原路径；
- **upper/work 路径不允许被两个 overlay 挂载共享或部分重叠**（EBUSY）——这意味着"每实例一个独立 overlay"是硬性要求，恰好匹配沙箱的私有写语义。

### 3.5 对本研究最重要的性质

**lower 层只读 ⇒ 可以被任意多个 overlay 实例同时共享，页缓存只占一份**。这就是"共享只读 base + 私有可写副本"模式在文件系统层的表达，也是它被 Firecracker 生态选中的根本原因。

---

## 4. 路线 A：guest 内 OverlayFS（E2B 官方博客路线，自建可复刻）

这是 E2B 工程博客《Scaling Firecracker Using OverlayFS to Save Disk Space》公开的方案，也是社区复刻的标准做法（参考实现 njapke/overlayfs-in-firecracker，脚本源自 firecracker-containerd）。**COW 发生在 guest 文件系统层**。

### 4.1 制备只读 rootfs（squashfs）

```
1. mount 现有 ext4 rootfs 到 /tmp/my-rootfs
2. 预置挂载点目录：
   mkdir -p /tmp/my-rootfs/overlay/root /tmp/my-rootfs/overlay/work \
            /tmp/my-rootfs/mnt /tmp/my-rootfs/rom
3. 安装 overlay-init 到 /tmp/my-rootfs/sbin/overlay-init
4. mksquashfs /tmp/my-rootfs rootfs.img -noappend     # 压缩 + 天然只读
```

选 squashfs 做 lower 的理由（官方原文）：压缩、占空间小、本身就是只读文件系统。

### 4.2 制备覆盖盘（可选持久化）

```
dd if=/dev/zero of=overlay.ext4 conv=sparse bs=1M count=1024   # 稀疏文件，实际占用从 0 开始
mkfs.ext4 overlay.ext4
```

不需要跨重启持久化时可跳过——用 tmpfs（内存盘）做 upper。

### 4.3 Firecracker 双盘配置

盘 1（根盘，只读共享）：

```json
{
  "drive_id": "rootfs",
  "path_on_host": "rootfs.img",
  "is_root_device": true,
  "is_read_only": true,
  "cache_type": "Unsafe"
}
```

盘 2（覆盖盘，每实例私有）：

```json
{
  "drive_id": "overlayfs",
  "path_on_host": "overlay.ext4",
  "is_root_device": false,
  "is_read_only": false,
  "cache_type": "Unsafe"
}
```

### 4.4 内核参数

```
init=/sbin/overlay-init overlay_root=/vdb     # 或 overlay_root=ram
```

`vdb` 是第二块盘的 guest 设备名（vda=根盘；更多盘依次 vdc/vdd…）。

### 4.5 overlay-init 脚本逐行解析（脚本全文见附录 A）

```sh
pivot() {
    /bin/mount -o noatime,lowerdir=/,upperdir=${rw_root},workdir=${work_dir} \
        -t overlay "overlayfs:${rw_root}" /mnt
    pivot_root /mnt /mnt/rom
}

do_overlay() {
    local overlay_dir="/overlay"
    if [ "$overlay_root" = "ram" ] || [ -z "$overlay_root" ]; then
        /bin/mount -t tmpfs -o noatime,mode=0755 tmpfs /overlay    # 内存 upper
    else
        /bin/mount -t ext4 "/dev/$overlay_root" /overlay           # 磁盘 upper
    fi
    mkdir -p /overlay/root /overlay/work
    pivot /overlay/root /overlay/work
}

do_overlay
exec /sbin/init $@      # 交接给真正的 init（systemd）
```

机制要点：

1. 此时根（`/`）就是只读盘 vda 上的 squashfs——**lowerdir=/ 即"旧根"**；
2. upper/work 放在 vdb（ext4）或 tmpfs 上，满足"upper 与 work 同文件系统"约束；
3. overlay 挂到 `/mnt` 后 `pivot_root`：旧根挪到 `/mnt/rom`（此后只读 squashfs 在 guest 内就是 `/rom`），新根是合并视图；
4. `exec /sbin/init` 进入正常 systemd 流程——**对 guest 用户空间完全透明**。

### 4.6 数据流与收益

```
guest 写 /etc/foo.conf ──► overlayfs copy-up ──► upper(vdb) 记录修改
guest 读 /usr/bin/python ──► lower(vda 只读) ──► 页缓存（全实例共享一份）
```

官方博客的结论：**不再为每个实例复制几百 MB 的 rootfs**——空间与时间都省，"especially useful for running a lot of small instances like E2B does"。

### 4.7 局限（引出路线 B）

guest 内 overlayfs 对平台是**黑盒**：

- 平台看不见"哪些数据被改了"——要做 diff 导出只能整盘比对（块粒度账本在 guest 里）；
- 覆盖盘是普通文件，生命周期/迁移/预热全要宿主自己管理；
- 写路径全走 guest 内核，宿主无法注入缓存策略、去重、按需拉取。

**平台需要"感知"，这就是把 COW 从 guest 文件系统层下移到宿主块层（路线 B）的动机。**

---

## 5. 路线 B：宿主侧 COW（E2B 生产实现，block + nbd 包）

当前开源运行时（ARCHITECTURE.md 与 `block/`、`nbd/`、`rootfs/` 包）的形态：**COW 发生在宿主的用户态块服务器里，guest 只看到一块"普通的"可写盘**。

### 5.1 block 包栈分层

```
┌────────────────────────────────────────────────────────┐
│  header / BuildMap：模板 rootfs = 多层 diff 的映射表      │
│  （{buildID}/rootfs.ext4 + 逐层 diff + .header 索引）    │
├────────────────────────────────────────────────────────┤
│  Cache：稀疏文件 + mmap（写缓存；SIGBUS 由 RunFaultSafe    │
│  转成错误；盘满检测 CacheBackingError）                    │
├────────────────────────────────────────────────────────┤
│  Chunker：fetch session（并发取块去重合流）+ read-ahead    │
│  （顺序读窗口/流数/节点级限额）+ streaming chunk           │
│  （对象存储 RangeOpener 后台灌入 mmap cache）              │
├────────────────────────────────────────────────────────┤
│  Overlay：读 = sealed cache → writable cache → base；     │
│  写 = cache + 脏账本；Fold（并入可写缓存）/Collapse（并入    │
│  base）；DiffSource 供导出层读取                          │
├────────────────────────────────────────────────────────┤
│  Tracker：状态格（roaring bitmap）——内存页与磁盘块共用     │
│  Dedup：diff 与 base 逐页比对，相同不导出（DedupBudget）    │
└────────────────────────────────────────────────────────┘
```

关键接口（`block/device.go`，原文注释）：

```go
// Slicer provides plain block reads (no FrameTable). Used by UFFD/NBD.
type Slicer interface {
    Slice(ctx context.Context, off, length int64) ([]byte, error)
    BlockSize() int64
}

type ReadonlyDevice interface {   // 模板 memfile 和 rootfs 都实现它
    ReadAt(...) (int, error); Size(...) (int64, error)
    Slicer; BlockSize() int64
    Header() *header.Header       // 层链映射（BuildMap{Offset,Length,BuildId}）
    SwapHeader(h *header.Header)  // 层链切换（resume 到不同层链时换头）
}

type Device interface { ReadonlyDevice; io.WriterAt; WriteZeroesAt(...) }

type CachePeeker interface {       // 只探测不触发远程拉取
    IsCached(ctx context.Context, off, length int64) bool
}
```

几个值得记录的机制细节：

- **读 miss 的处理是"内存缺页式"的**：`Chunker.getOrCreateSession` 对同一 chunk 的并发读合并到一个 fetch session；`runFetch` 在后台 goroutine 里从对象存储（`storage.RangeOpener`）把数据灌进 mmap cache；`startReadAheadLocked` 跟踪每个文件的顺序读流，按窗口预取，节点级并发限额兜底——**这就是磁盘版的"懒加载 + 预取"**；
- `Empty` 设备：全零设备，仅携带 header（层链的"空白基底"），读任何位置都返回零——对应"从零长出的构建层"；
- `RunFaultSafe`：mmap 上的坏扇区在内存访问路径上是 SIGBUS 而非 EIO，这个包装把 fault panic 转成 `*MemoryFaultError`（NBD dispatch 和 cache 写都靠它保活）。

### 5.2 NBD 层：把 merged view 交给 Firecracker

```
orchestrator ── NBD_SET_SOCK/NBD_DO_IT ──► 内核 nbd 驱动 ──► /dev/nbdX
                                                    │
Firecracker drive.path_on_host = /dev/nbdX ─────────┤（guest 见 vda，一块普通可写盘）
                                                    │
      dispatch（READ/WRITE/WRITE_ZEROES/TRIM）◄─────┘
        读：cache hit ? 直接回 : Overlay（writable → sealed → base 层链）
        写：mmap cache 写入 + 脏块账本（RunFaultSafe 包裹）
```

- **attach 二选一**：内核 nbd 驱动的 netlink 接口会**全节点串行化**每次 attach；ioctl 接口（`NBD_SET_SOCK`/`NBD_DO_IT`…，即 `include/uapi/linux/nbd.h`）每设备并行，代价是每个 attach 占一个 parked 线程——E2B 两者都实现，用 flag 切换（`nbd-attach-via-ioctl`）；
- dispatch 循环串行读请求、按操作分发到 Provider，故障隔离到单请求（响应错误字节），只有 NBD socket 死亡才升级 fatal。

### 5.3 rootfs.Provider：磁盘侧生命周期契约（源码全文注释）

```go
type Provider interface {
    Start(ctx) error
    Close(ctx) error
    Path() (string, error)
    // 暂停时同步导出 diff（破坏 overlay——传统 pause 用）
    ExportDiff(ctx, out *os.File, closeSandbox) (*header.DiffMetadata, error)
    // 弹出可写缓存并停沙箱，返回冻结缓存供后台封存（不加 reflink）——仅 NBD provider
    PrepareExportDiff(ctx, closeSandbox) (*block.Cache, error)
    // 不破坏 overlay 的原地导出——resume-in-place 的沙箱继续用同一缓存
    ExportDiffInPlace(ctx, out) (*header.DiffMetadata, error)
    // 刷设备、给活 overlay 换上全新可写缓存、返回旧（冻结）缓存——VM 不停
    SwapForBackgroundSeal(ctx) (*block.Cache, error)
    // 把封存中的缓存折叠进活的可写缓存（使可写缓存重新成为完整 diff）
    FoldSealed(ctx) (*block.Cache, error)
}
```

这套接口支撑了三个不同的暂停形态（见第 7 章）：**同步导出**、**后台封存（reflink，VM 不停）**、**原地导出（checkpoint 后继续跑）**。

### 5.4 两条路线对照

| 维度 | 路线 A：guest overlayfs | 路线 B：宿主 NBD COW |
|---|---|---|
| COW 粒度 | 文件（copy-up） | 块 |
| COW 位置 | guest 内核文件系统层 | 宿主用户态（block 栈） |
| Firecracker 视角 | 两块盘（只读根 + 可写覆盖） | 一块盘（merged view） |
| 平台感知 | 无（黑盒） | 全量（脏块账本、diff、封存、换头） |
| 按需拉取/预取 | 无（盘必须完整在宿主） | 有（Chunker/read-ahead/层链） |
| 去重导出 | 无 | 有（Dedup vs base） |
| 出处 | 官方博客（2023，经典/自建路线） | 当前开源运行时 ARCHITECTURE.md + block/nbd 包 |

两路线是**同一模式在不同层的实例化**：共享只读 base（A 的 squashfs / B 的 base 层链）+ 私有可写副本（A 的 overlay 盘 / B 的 COW cache）+ 差量（A 天然隔离在 upper / B 由账本导出）。

### 5.5 每个 VM 的"服务面"：一个 orchestrator 进程内的 per-sandbox 装配清单

既然 COW 都在宿主侧，那"每台 microVM 有没有专属服务"？有——但**它们不是独立的守护进程**。E2B 的形态是：**每节点一个 orchestrator 进程**，每台 microVM 的 COW 机器以"对象 + goroutine + fd"的形式实例化在它里面；**唯一的 per-VM OS 进程是 Firecracker 本身**。

| 层 | per-VM 专属（每沙箱一套） | node 级共享（所有 VM 共用） |
|---|---|---|
| OS 进程 | Firecracker（独立 cgroup/netns/mount ns、专属 api.sock、metrics FIFO） | — |
| 内核态 | 1×`/dev/nbdX`（DevicePool 取用；ioctl 模式下每个 attach 占一个 parked 线程跑 `NBD_DO_IT`） | nbd 驱动 |
| orchestrator 进程内 | UFFD handler（专属 UDS + serve loop + worker）、page/block Tracker（roaring bitmap）、NBD dispatch 读循环、COW cache（稀疏 mmap 文件）、prefetcher（fetch+copy 双相 worker）、CoWWindow、fetch session | 模板本地缓存 / page cache（热页热块一份）、Chunker 会话合流 + read-ahead（节点级限额）、DevicePool、orchestrator proxy(:5007)、快照上传 worker、对象存储层链 |

设计动机与代价：

- **密度**：一个节点跑几百沙箱，per-VM 进程模型会爆炸；goroutine + fd 的边际成本接近零；
- **共享**：同一进程内所有 handler 读同一份模板文件 → page cache 天然一份；fetch 会话按 chunk 合流、read-ahead 节点级限额，防止 N 个沙箱同时放大取块风暴；
- **统一**：Slicer/block 栈同时服务 UFFD 与 NBD——单进程才好做这种代码级复用；
- **契约**：Firecracker 的 Uffd 后端只要求 handler 是"Firecracker 之外的进程"（官方文档措辞："two userspace processes interact"）——orchestrator 满足，一个 handler 进程服务多台 VM；
- **代价：爆炸半径 = 整节点**。对策三层：① 防御性编程（RunFaultSafe 捕 mmap SIGBUS、REMOVE tripwire、refuseReapedProcess 拒绝假就绪）；② 受控退出（fdexit / ErrorOnce 单次错误路径）；③ **快照架构兜底**——沙箱可从对象存储的快照恢复（resume 优先原节点缓存），"进程死了"被降级成"从快照重拉"，这是"沙箱 = 可恢复快照"红利的又一处兑现。

---

## 6. UFFD：内存侧的镜像机制

### 6.1 两种 mem_backend 的选择

上游 `File` 后端 = `MAP_PRIVATE` 映射：内核 COW + page cache 共享，**哑但零成本**。E2B 选 `Uffd` 后端，因为要拿到四样"感知"：**脏页账本（diff 导出）、预取（热页）、零页跟踪（不导零字节）、与 balloon/封存的一致性编排**。

### 6.2 页面状态机：MISSING + WP 双模式

Firecracker 把 guest 内存建成 memfd 交给 handler（jail 内 UDS 交接）。E2B 的 handler 对每个页维护状态格（`block.Tracker`，roaring bitmap）：

```
             MISSING fault（guest 首次访问，vCPU 线程 host 缺页）
                        │
      ┌─────────────────┼────────────────┐
   零页/Removed      NotPresent       竞态已存在（prefault 先到）
      │                 │                │
 UFFDIO_COPY 零填充   经 Slicer 从模板     EEXIST → present
 记 Zero            层链读页（可能触发
 不产生 diff 字节    Chunker 后台取块）
                  UFFDIO_COPY + MODE_WP
                  记 Clean（装入即写保护）
                        │
                 guest 写该页 → WP fault
                        │
              记 Dirty（格顶，不可降级）
              → 解除写保护 → 放行写入
```

源码级要点（`userfaultfd.go` / `tracker.go`）：

- **`UFFDIO_COPY` 带 `MODE_WP` 是整个设计的钥匙**：装入的页立即被写保护，于是"每次 guest 写都必然穿过 handler"（serve loop intercepts guest writes）——**E2B 的脏页跟踪不靠 KVM dirty log，靠 uffd 写保护**（KVM dirty log 留给了 Firecracker 原生 diff snapshot，且有抵消大页收益的官方警告）；
- 状态格：NotPresent → Installing → Clean / Zero / Dirty / Removed；**Dirty 是格顶**——"Write-side installs use SetRange(…, Dirty) directly — Dirty is the top of the lattice and cannot downgrade anything"；`MarkInstalled` 只升不降（防止竞态窗口里降级已被 WP fault 提升的页）；
- **Clean 页不进任何导出集合**：`ExportPageStates()` 输出 dirty 与 empty（zero ∪ removed）两个位图，Clean 页的内容等于父层，diff 直接继承；
- Removed（balloon / `madvise(MADV_DONTNEED)` → `UFFD_EVENT_REMOVE`）必须读回零——装源内容等于复活已丢弃数据；handler 对 hugetlbfs 场景用空页探测 + tripwire 保一致。

### 6.3 Prefetcher：把 optimize 清单变成 UFFDIO_COPY

- 热页清单 = 模板构建 optimize 阶段记录的 `MemoryPrefetchMapping`（一次 fresh resume 实际触碰的页）；
- 两阶段并行：**fetch**（Slicer 从模板层链拉页进本地 cache）+ **copy**（`Prefault` 用 UFFDIO_COPY 装进 guest）；
- 幂等：竞态输家 EEXIST；Dirty/Zero 已驻留跳过；Removed 绝不装源内容；
- 指标按快照代数分桶——diff 链深度直接影响缺页延迟（每层都要查一次 header 映射）。

### 6.4 CoWWindow：checkpoint / fork 的"续捕"

checkpoint（fork 同用）= pause → 捕获 → resume，**源 VM 继续跑**。恢复后如何追踪下一区间的脏页：

- `BeginCoWExport(dirty, sink)`：暂停时刻对当前脏集布防写保护并安装窗口；
- 恢复后 guest 首写布防页 → WP fault → handler 从 memfd 读出**暂停时刻内容**（pre-image）写入导出 sink → 重定基线 Dirty→Clean → 解保护放行（这次写算下一区间的 Dirty）；
- **fail-closed tripwire**：REMOVE 事件撞上未捕获窗口页 → 干净取消导出（"the checkpoint errors; the sandbox keeps running"——宁可失败重试，不静默腐蚀快照）；窗口生命周期内暂停 balloon 自由页上报；
- 已知限制（源码注释自陈）：原地 diff 以原模板为 parent，重复 checkpoint 需累计导出。

### 6.5 与磁盘栈的对称性（再次强调）

uffd 的 `New(memfile block.ReadonlyDevice, ...)` 说明**内存快照文件就是一个块设备**：缺页取页走的 Slice → Chunker → fetch session → read-ahead 全链路与 NBD 磁盘读完全同构。内存 diff 也会 `Cache.Dedup` 与 base 逐页比对后只导差异页。**一个 block 栈，两个消费者（UFFD/NBD）。**

---

## 7. 端到端全流程（OverlayFS/块栈 × UFFD 联动）

### 7.1 模板构建（一次性，产线）

```
pull 镜像 → 注入 envd → 抽成 ext4 rootfs
→ 分层构建：base → user → 每 recipe step 一层 → resize（宿主扩静态 rootfs）
   → finalize → optimize（从快照 fresh resume 一遍，UFFD 记录触碰页 = 热页清单）
→ 每个非缓存阶段跑在真实 Firecracker VM 里，阶段 pause-diff 成为 layer（层 hash 缓存）
→ 最终上传对象存储：{buildID}/memfile、rootfs.ext4、snapfile、metadata.json、.header
```

### 7.2 沙箱创建（快照路径）

```
SDK ──POST /sandboxes──► API（鉴权/解析模板/签 envd token/best-of-K 选节点）
API ──gRPC Create──► Orchestrator
  1. 取模板（本地缓存 → NFS → 对象存储）
  2. 装配 block 栈：base = 模板层链（header/BuildMap）
     writable cache = 新稀疏文件；NBD attach → /dev/nbdX
  3. 独立 cgroup + netns（nftables 出站防火墙 + SNI/Host 域名黑白名单）
  4. 起 jailed Firecracker：
       PUT /drives        path_on_host=/dev/nbdX（guest 的 vda）
       PUT /machine-config vcpu/mem/cpu_template
       PUT /network-interfaces TAP 槽位
       MMDS 注入 sandbox ID / token hash
       PUT /snapshot/load  vmstate + mem_backend{backend_path: uffd.sock, backend_type: Uffd}
  5. uffd handler：memfd 交接 → guest 内存注册 MISSING+WP → 预取器后台拷热页
  6. guest 恢复运行（跳过引导）；orchestrator POST /init 给 envd（阻塞至确认）
API ◀── Create OK ── Redis 记录 ── 201 {sandboxID, domain, token}──► SDK
```

关键：**磁盘与内存在同一时刻、以同一模式就位**——磁盘是"层链 + 私有 COW cache"，内存是"memfile + 私有缺页页"，预取器暖的是 optimize 记录的热页。

```mermaid
sequenceDiagram
  autonumber
  participant SDK
  participant API
  participant ORC as Orchestrator
  participant BLK as block 栈
  participant FC as Firecracker
  participant UF as uffd handler
  participant E as envd(guest)

  SDK->>API: POST /sandboxes {templateID}
  API->>API: 鉴权/解析模板/签 envd token/best-of-K 选节点
  API->>ORC: gRPC SandboxService.Create
  ORC->>BLK: 取模板（本地缓存→NFS→对象存储）
  BLK->>BLK: 装配层链 + 新稀疏 COW cache
  ORC->>ORC: NBD attach → /dev/nbdX；cgroup(CLONE_INTO_CGROUP)+netns
  ORC->>FC: unshare -m 启动（startScript：make-rprivate/软链/ip netns exec）
  ORC->>FC: PATCH machine-config(acpi) → cpu-config → drives → network(TAP+限速) → entropy
  ORC->>UF: 起 handler（jail 内 UDS）
  ORC->>FC: snapshot/load{vmstate, mem_backend=Uffd, NetworkOverrides}
  FC->>FC: 创建 userfaultfd 并注册 guest 内存（MISSING+WP，绑定 FC 地址空间）
  FC-->>UF: 交接（JSON 映射表 + uffd fd [+ memfd]）
  UF->>UF: 起 serve 循环（读 fd 收事件）；prefetcher 预热 optimize 热页
  FC-->>E: vCPU 恢复执行（跳过引导）
  ORC->>E: POST /init（env vars、token）
  E-->>ORC: 204
  ORC-->>API: Create OK
  API-->>SDK: 201 {sandboxID, domain, token}
```

### 7.3 运行时：一次读 / 一次写分别走什么路

```
guest 读内存页（未触碰过）
  vCPU 执行 → EPT 翻译 → host 缺页 → uffd 消息
  → handler：Slice() 从模板层链取该页（cache miss 时 Chunker 后台取块 + read-ahead）
  → UFFDIO_COPY(+MODE_WP) 装入 memfd → 账本 Clean → 唤醒 vCPU

guest 写内存页
  WP fault → 账本 Dirty → 解除写保护 → 写入 memfd 私有页

guest 读磁盘块
  virtio-blk → NBD dispatch READ → cache hit ? 直接回 : Overlay(writable→sealed→base)
  （base 读走 page cache——同模板所有沙箱共享）

guest 写磁盘块
  NBD dispatch WRITE → mmap cache 写入（RunFaultSafe）→ 脏块账本
```

```mermaid
flowchart TB
  subgraph MEM["内存路径（uffd）"]
    GA["guest 访问未装载页"] --> FA["EPT → host 缺页 → uffd 消息"]
    FA --> HZ{"零页 / Removed?"}
    HZ -- "是" --> ZP["UFFDIO_COPY 零填充，记 Zero"]
    HZ -- "否" --> SL["Slicer 从层链取页<br/>（Chunker 按需取块 + read-ahead）"]
    SL --> CP["UFFDIO_COPY + MODE_WP，记 Clean"]
    ZP --> GW{"guest 写该页?"}
    CP --> GW
    GW -- "WP fault" --> DY["记 Dirty → 解保护 → 写入私有页"]
  end
  subgraph DISK["磁盘路径（NBD）"]
    GB["guest 块 IO"] --> ND["NBD dispatch"]
    ND --> HR{"读 / 写"}
    HR -- "读" --> HC{"cache 命中?"}
    HC -- "是" --> R1["直接回复"]
    HC -- "否" --> R2["Overlay：writable → sealed → base 层链"]
    HR -- "写" --> W2["mmap cache 写入（RunFaultSafe）+ 脏块账本"]
  end
```

### 7.4 pause（传统暂停）

```
API: Postgres 记 snapshot 行 ──gRPC Pause──► 节点
orchestrator：
  ① 内存：ExportPageStates() → dirty/empty 位图（drain 在途 serve 后）
     从 memfd 读 dirty 页现值 → Cache.Dedup 与 base 逐页比对 → 差异页打包
  ② 磁盘：SwapForBackgroundSeal —— 换上新可写 cache，旧 cache 冻结后台 reflink 封存
  ③ 本地缓存快照 + 异步上传对象存储（retry budget）；resume 优先原节点（缓存命中则零对象存储读）
```

```mermaid
sequenceDiagram
  autonumber
  participant API
  participant ORC as Orchestrator
  participant UF as uffd handler
  participant NBDS as NBD/COW cache
  participant OS as 对象存储
  API->>API: Postgres 记 snapshot 行
  API->>ORC: gRPC Pause
  ORC->>ORC: 暂停 VM
  ORC->>UF: ExportPageStates()（drain 在途 serve）
  UF-->>ORC: dirty / empty 位图（Clean 页不导出）
  ORC->>UF: 从 memfd 读 dirty 页现值
  ORC->>ORC: Cache.Dedup（与 base 逐页比对，仅差异页）
  ORC->>NBDS: SwapForBackgroundSeal（换新 cache，旧 cache 冻结）
  NBDS-->>ORC: 冻结 cache → 后台 reflink 封存
  ORC->>OS: 本地缓存 + 异步上传（retry budget）
```

### 7.5 fork / checkpoint（源 VM 不停）

```
pause → BeginCoWExport(脏集, sink) 布防 CoW 窗口 → 捕获（memfile+vmstate+脏块）
→ resume 原 VM（首写布防页时由窗口捕获 pre-image = 下一区间 diff 的起点）
→ 从该快照批量 restore 新沙箱（单次最多 100 个）
→ 每个 fork：同样的 uffd 装配 + NBD COW 装配 → 热页经 page cache 全局共享
```

```mermaid
sequenceDiagram
  autonumber
  participant SRC as 源沙箱（运行中）
  participant ORC as Orchestrator
  participant WIN as CoWWindow
  participant NEW as 新 fork × N（≤100）
  SRC->>ORC: fork 请求
  ORC->>SRC: pause（捕获内存+磁盘）
  ORC->>WIN: BeginCoWExport(脏集, sink) 安装续捕窗口
  ORC->>SRC: resume（源继续跑）
  Note over WIN: 恢复后首写布防页 → 捕获 pre-image（memfd）<br/>→ 重定基线 Dirty→Clean → 解保护放行
  ORC->>NEW: 从快照批量恢复（同 7.2 装配）
  Note over NEW: 热页经 page cache 全局共享<br/>REMOVE 撞未捕获窗口页 → 干净取消（fail-closed）
```

### 7.6 resume

与创建同一条代码路径；placement 优先原节点（本地 memfile/rootfs 层缓存命中即免对象存储读）；`SwapHeader` 支持把已恢复的设备切到新层链。

---

## 8. 接口速查表

### 8.1 Firecracker API 面（E2B 用到的）

| 接口 | 关键字段 | E2B 侧 |
|---|---|---|
| `PUT /drives` | path_on_host（可为 /dev/nbdX）、is_read_only、cache_type | fc/config.go 组装；NBD provider 提供路径 |
| `PUT /machine-config` | vcpu/mem/cpu_template | 快照元数据带 vcpu_count（build+每次 pause 盖章） |
| `PUT /network-interfaces` | TAP | 每沙箱独立 netns |
| MMDS | guest 元数据 | sandbox ID、envd token hash |
| `PUT /snapshot/load` | mem_backend{File\|Uffd}、resume_vm | Uffd + jail 内 uffd.sock |
| `CreateSnapshot` | full/diff、mem_file_path | 模板构建期使用 |
| boot_args | init=、overlay_root=、maxcpus、clocksource=kvm-clock… | fc/kernel_args.go（保留键白名单防注入） |

### 8.2 Linux 内核机制面

| 机制 | 关键调用 | 用在哪 |
|---|---|---|
| userfaultfd | `UFFDIO_API/REGISTER(MISSING\|WP)`、`UFFDIO_COPY(+MODE_WP)`、`UFFDIO_WRITEPROTECT`、`UFFD_EVENT_REMOVE` | 内存缺页服务 + 脏页账本 + CoW 窗口 |
| overlayfs | `lowerdir/upperdir/workdir`、whiteout、opaque、metacopy | 路线 A（guest 内 COW） |
| nbd 驱动 | `NBD_SET_SOCK/NBD_DO_IT`（ioctl）或 netlink attach | 路线 B（merged view 出口） |
| KVM | dirty log（diff snapshot）、vCPU 寄存器组（vmstate）、PML 加速 | Firecracker 快照 |
| mmap | `MAP_PRIVATE`（File 后端）、稀疏 cache + `madvise(MADV_DONTNEED)` | 共享只读 base / cache 回收 |
| memfd | guest 内存底座（Uffd 后端） | Firecracker ↔ handler 交接 |
| balloon | 自由页上报（MADV_DONTNEED + UFFD_EVENT_REMOVE） | 快照前内存回收（配 E2B 的 wait-on-ACK 内核补丁） |

---

## 9. 研究检查点：坑与设计哲学

1. **memfile 不可变**：官方原话——memfile 经 page cache 支撑 guest 读，外部修改 = guest 内存损坏。所有 diff 都向新对象写，绝不改模板。
2. **`cache_type: Unsafe`**：正确选择，因为真相（template + diff 链）在别处；崩溃丢的只是私有写。
3. **dirty page tracking vs 大页**：Firecracker 官方警告开脏页跟踪抵消大页收益——这是 E2B 用 uffd WP 而非 KVM dirty log 做账本的隐性收益之一。
4. **快照克隆的两坑**：网络（TAP 名/IP 复用 → 每沙箱独立 netns + NAT）与熵（VMGenID：恢复前写新 16 字节 ID + 注入通知，Linux 5.18+ 重播种内核 PRNG；用户侧删 systemd random-seed、`random.trust_cpu=on`）。
5. **fail-closed 哲学**：REMOVE tripwire（宁可 checkpoint 失败）、seal 失败永久 fail-fast、MarkInstalled 只升不降——所有一致性竞争都往"干净失败"而不是"静默腐蚀"解。
6. **统一设计模式**：内存（uffd/memfile）与磁盘（NBD/rootfs）都是 `block.ReadonlyDevice`；共享只读 base + 私有 COW 副本 + 状态账本 + 差量导出。理解了这一点，整个 orchestrator 的代码结构（block 包同时被 uffd 和 nbd 引用）就不再奇怪。
7. **兼容性红线**：快照恢复要求 CPU 模板/厂商一致（Intel↔AMD 互斥）、块设备拓扑一致、vmstate 版本兼容（CRC 部分校验）。

---

## 10. 路线 A vs 路线 B：主流性分析与厂家映射

### 10.1 先给结论（分三个层面）

"哪个主流"取决于站在哪一层看：

| 视角 | 主流 | 一句话理由 |
|---|---|---|
| **容器生态**（把 Firecracker 当"硬隔离的容器 runtime"用） | **路线 A** | firecracker-containerd 的默认路径就是"层进 guest、guest 内 overlay 组装"——OCI 生态兼容、实现简单 |
| **agent 沙箱 / 沙箱即服务平台**（要 pause/fork/diff 产品语义） | **路线 B** | 写感知、diff 导出、脏账本只有宿主侧才有——E2B 生产是公开样本，dm-thin 是内核态变体 |
| **绝对部署规模**（Firecracker 的真正大头） | **路线 B 的闭源极致** | Lambda/Fargate 的内部机制不对齐路线 A，思想与 B 同源：平台全感知 + 快照恢复 |

### 10.2 路线 A 的代表与场景

1. **firecracker-containerd（默认 overlay snapshotter 路线）**
   - 机制：shim 用 base squashfs rootfs 启动 VM → OCI 镜像层物化为快照存储/设备挂入 guest → **guest 内 agent（vsock 监听）用 overlayfs 把层组装成容器 rootfs**；
   - 官方 snapshotter 文档原话："combining the overlay filesystem **inside the microVM** with device-based storage attached"——层怎么进来可以多样（设备、远程懒拉取），但组装发生在 guest 内；
   - 场景：K8s/容器团队想要"容器 API + microVM 隔离"，这是**容器生态上 Firecracker 的事实标准路径**。
2. **Kata Containers（混合变体，记 A′）**
   - 镜像层留在宿主（只读共享），经共享文件系统进 guest、guest 内组装——主流 runtime（QEMU/CLH）用 **virtio-fs**；
   - 注意约束：**Firecracker 本身没有 virtio-fs 设备**（K8s SIG Agent Sandbox 文档明确"Firecracker does not support overlayfs / virtio-fs for the rootfs"）——所以 Firecracker 上的 Kata/类 Kata 方案最终也要落到块路径，这正是下面路线 B 的入口之一。
3. **DIY / 自建 / 教学**
   - njapke/overlayfs-in-firecracker（E2B 博客引用的参考实现）、arani.dev《one rootfs, many microVMs》（快照式 mini-FaaS）、E2B 官方博客教程本身；
   - 场景：单机沙箱、研究复刻、原型——squashfs + overlay.ext4 + overlay-init 三步一个下午能跑通；E2B Embed（单机自托管形态）也是从这个简单形态出发的。

**路线 A 共性**：实现成本低、对平台零感知——适合"跑起来就行"，不适合"要暂停/分叉/增量"。

### 10.3 路线 B 的代表与场景

1. **E2B 生产（本文主角）**：用户态 NBD COW + header 层链 + 脏账本 + diff 导出 + reflink 后台封存——公开实现里最精细的一套；
2. **dm-thin external origin（内核态块级 COW）**
   - firecracker-containerd 的 **devmapper snapshotter**：OCI 层物化为 thin-provisioned 块设备（"A VM cannot mount your [host snapshot dirs]"——块是唯一通用语言）；
   - 内核文档原话点名场景："VM hosts that want to run guests on thinly-provisioned volumes but have the base image on another device (possibly **shared between many VMs**)"——读穿透共享只读 origin，写分配新块，与 E2B NBD 同构思想；
   - **AWS Fargate 数据面 = firecracker-containerd 系**（AWS 官方博客《Under the hood: AWS Fargate data plane》）——路线 B 在超大规模生产的最强代表；
   - **K8s SIG Agent Sandbox 的 Firecracker Sandbox 参考实现**也走 devmapper——K8s 集成的正解。
3. 场景共性：高密度多租户、平台需要 diff/暂停/分叉/计量、"快照即服务"。

### 10.4 与 A/B 并列的其他模式（补全景）

1. **Warm pool 预建**（Daytona）：不做 COW，直接提前建好待领取（每 snapshot 关联预热池）——把延迟问题转化为成本问题；可与快照恢复叠加。
2. **内容寻址懒加载**（Modal ImageFS：元数据先行 + 按需取内容，本地内存→区域 CDN→全局 blob；fc-containerd remote snapshotter + stargz chunk 级懒拉取）：解决"镜像大"而非"写隔离"，可与 A/B 叠加。
3. **AWS 内部形态**（闭源）：Lambda（只读函数镜像 /var/task + ephemeral /tmp 512MB–10GB + SnapStart 内存+磁盘快照）；Fargate（firecracker-containerd 系 + EBS 任务卷，快照对用户暴露仍在 roadmap #2373）——都是 B 思想但不开源。
4. Firecracker 世界之外还有纯容器沙箱（Docker Sandboxes、Cloudflare、Daytona 容器类），见姊妹篇《Agent 沙箱镜像技术调研》。

### 10.5 厂家总映射表

| 厂家/项目 | 磁盘 COW 实现 | 路线 | 核心场景 |
|---|---|---|---|
| E2B（生产） | 用户态 NBD COW + 层链 diff | B | agent 沙箱即服务（pause/fork/秒级恢复） |
| E2B（博客/Embed/自建） | guest overlayfs 双盘 + overlay-init | A | 教学/自建/单机 |
| firecracker-containerd（默认） | 层挂入 guest + guest agent 组装 overlayfs | A | 容器生态标准路径 |
| firecracker-containerd（devmapper） | dm-thin external origin | B（内核态） | 块级、K8s 集成 |
| AWS Fargate | firecracker-containerd 系 + EBS | B 系 | 托管容器，超大规模 |
| Kata Containers | 宿主层只读共享 + guest 组装（virtio-fs 于 QEMU/CLH；Firecracker 无 virtio-fs 需块路径） | A′ | K8s 标准生态 |
| AWS Lambda | 只读根 + ephemeral /tmp + 内存/磁盘快照（闭源） | B 思想 | 函数计算，规模之王 |
| Modal | ImageFS 懒加载（FUSE→块）+ 目录快照 | 懒加载（可叠加） | 大镜像亚秒启动 |
| Daytona | 容器/VM + warm pool 预建 | 预建 | 交互式 agent 低延迟 |
| Azure ACA Sandboxes | microVM + suspend/resume（内部机制） | B 思想 | Copilot/Foundry 底座 |
| Vercel Sandbox | Firecracker + durable FS（resume-by-id） | B 思想 | 云开发环境 |
| K8s SIG Agent Sandbox | Firecracker Sandbox 参考（devmapper） | B（内核态） | K8s 上的 agent 沙箱参考架构 |
| OpenHands / 本地 Docker | 标准 overlayfs 容器 | A 的容器原生版 | 开发者本地 |

### 10.6 选型建议

- **要 pause/fork/diff/预热**（agent 沙箱即服务）→ 路线 B：参考 E2B 开源（用户态、最精细、可直接跑 Embed）或从 dm-thin 起步（内核态、K8s 友好）；
- **只要"硬隔离地跑容器"** → 路线 A：fc-containerd / Kata，半天上线；
- **镜像大、启动要快但不需要 fork** → 叠加懒加载：stargz/remote snapshotter 或 Modal 式方案；
- **交互延迟极致** → warm pool 与快照恢复叠加（Daytona 预热池、E2B 的 resume 优先原节点缓存同属此类）。

---

## 11. 进程装配：unshare / cgroup / netns 与 Firecracker 调用链（fc/process.go + client.go）

### 11.1 Firecracker 进程是怎么被"组装"出来的

E2B **不用 Firecracker 自带的 jailer 二进制**，而是自己组装隔离层（`fc/process.go` + `fc/script_builder.go`）：

```go
cmd := exec.CommandContext(execCtx, "unshare", "-m", "--", "bash", "-c", startScript)
cmd.SysProcAttr = &syscall.SysProcAttr{ Setsid: true }
// 有 cgroup FD 时（原子落组）：
p.cmd.SysProcAttr.UseCgroupFD = true     // CLONE_INTO_CGROUP
p.cmd.SysProcAttr.CgroupFD = cgroupFD    // "cgroup 由 Sandbox 创建持有，Process 只在 clone 时用 FD"
```

start script 模板（V2）全文：

```bash
mount --make-rprivate / &&                                  # 隔离挂载传播
mount -t tmpfs tmpfs {{SandboxDir}} -o X-mount.mkdir &&     # 沙箱私有目录（tmpfs）
ln -s {{HostRootfsPath}} {{SandboxDir}}/{{RootfsFile}} &&     # rootfs 符号链接（指向 COW/NBD）
mkdir -p {{SandboxDir}}/{{KernelDir}} &&
ln -s {{HostKernelPath}} {{SandboxDir}}/{{KernelDir}}/{{KernelFile}} &&
ip netns exec {{NamespaceID}} {{FirecrackerPath}} --api-sock {{Socket}} [--enable-pci] [--level ...]
```

四层隔离各就各位：

| 层 | 手段 | 要点 |
|---|---|---|
| mount ns | `unshare -m` + `mount --make-rprivate /` | FC 只看到自己的 tmpfs 目录与软链（内核/rootfs 软链进来） |
| network ns | `ip netns exec`（startScript 内） | 进入 sandbox slot 的 netns，TAP 就在里面 |
| cgroup | `CLONE_INTO_CGROUP`（clone 时原子落组） | 不落组后迁移，杜绝竞态窗口 |
| session | `Setsid: true` | 脱离控制终端 |

其余装配细节：

- `--enable-pci` 由 guest profile 决定——"PCI 总线上拍的快照恢复时无论 flag 与否都落回 PCI 总线"（设备拓扑粘性）；
- metrics FIFO 先于 FC 启动创建（`PUT /metrics` 时 FC 打开写端）；
- 就绪判定：`socket.WaitAccepting` + `refuseReapedProcess`——"进程可能在 socket 可连后立刻死"，拒绝假就绪；
- 版本门禁：`validateFirecrackerBinary`/`requireAcceptedVersion`（快照兼容性第一道闸）；`fph_gates.go` 按 FC 版本探测 free-page-hinting 与 `use_memfd` 能力——"an old FC won't reject the request even if the flag is on"（新字段对老版本优雅降级）；
- 模板版本 v1/v2 双脚本，向后兼容旧 rootfs 目录布局。

### 11.2 vCPU 限额的三层机制（boot 与 resume 完整时序）

三层限额：`machine-config` 的 vCPU 数（VM 视角）＞ 内核 `maxcpus=`（guest 在线数）＞ cgroup `cpu.max`（宿主硬限，**只套 fc_vcpu 线程组**）。

- **boot**：先限整个 cgroup（此刻 vCPU 线程尚不存在——"Limit the whole cgroup until its vCPU threads exist"）→ 线程出现后 `moveLimitToVcpuThreads`：confine `fc_vcpu` 线程组、解除 cgroup 级限额；失败则保持 cgroup 级——"VMM 自己的线程跟着受限"（正确但保守）；
- **resume**：`limitVcpusBeforeResume`——confine 暂停中的 vCPU 线程 → 失败回退整组 → 再失败**中止恢复**；上限依据是快照元数据里的 `vcpu_count`（build 时与每次 pause 盖章）；
- **线程识别**：读 `/proc` 任务列表按 comm 前缀 `fc_vcpu` 找——读 `cgroup.threads` 要拿 css_set_lock（全节点全局锁），读 /proc 不用——大节点上的锁纪律；
- legacy 快照无 vcpu 记录时：只允许原尺寸恢复，拒绝猜测。

### 11.3 网络装配与限速语义

- `PUT /network-interfaces/{id}`：tapName / tapMac / txRateLimiter；
- **限速覆盖语义**（client.go 原话）："RateLimiter is sent to reset any limit persisted in a snapshot. This always sends a **PATCH** so snapshot-persisted limits are overwritten"——快照会记住旧限速，PATCH 永远覆盖；
- LoadSnapshot 携带 **NetworkOverrides**："A snapshot baked with another host's tap name reopens the slot's tap"——跨节点恢复时把旧宿主的 TAP 名重绑到本节点 slot；
- 磁盘侧同样有 `driveRateLimit`（见 Resume 签名）。

### 11.4 client.go：E2B 实际调用的 Firecracker API 全清单（按生命周期排序）

| 时机 | API | 要点 |
|---|---|---|
| boot 前 | `PUT /machine-config` | vCPU / memMB / hugePages(2M) / acpiPoweroff；guest profile 可附加字段 |
| load 前 | `PATCH /machine-config` | `AcpiPoweroff=true`——"快照不记录 ACPI 关机设备" |
| load 前 | `PUT /cpu-config` | 新式 CPU 模板 API（与 machine-config 的 cpu_template 有顺序/互斥约束） |
| boot | `PUT /boot-source` | 内核路径 + boot_args（fc/kernel_args.go 生成，保留键白名单防注入） |
| boot/load | `PUT /drives/{id}` | rootfs 路径 = 沙箱 tmpfs 里的符号链接（最终指向 NBD/COW） |
| boot/load | `PUT` + `PATCH` `/network-interfaces/{id}` | TAP 槽位 + 限速覆盖 |
| load | `PUT /entropy` | 熵设备（克隆安全性，配合 VMGenID） |
| load | `PUT /snapshot/load` | SnapshotLoadParams{SnapshotPath, mem_backend=Uffd(uffd.sock), NetworkOverrides, **use_memfd**（版本门控）, EnableDiffSnapshots:false}；失败走 `classifySnapshotLoadFailure` 分类 |
| load 后 | `PUT /mmds` + `PUT /mmds-config`(V2) | 沙箱 ID / envd token 注入；快照无 MMDS store（外部镜像）时优雅降级 |
| 运行 | `PUT /metrics` | 指标 FIFO |
| 运行 | `GET /memory-hotplug` | virtio-mem 热插内存状态（配 `fc/memory_hotplug.go` 与内核 `MemoryHotplugOnlinePolicy`） |
| 构建期 | `PUT /snapshot/create` | SnapshotTypeFull——模板三件套的来源 |

### 11.5 Resume 的完整装配面（源码签名直读）

```go
func (p *Process) Resume(ctx, sbxMetadata, uffdSocketPath, snapfile, uffdReady chan,
    accessToken, cgroupHandle, useMemfd, useSyncWP, guest GuestOptions,
    cpuTemplate, txRateLimit, driveRateLimit, vcpus ResumeVcpus) error
```

一个签名 = 一台 VM 的全部装配输入：uffd socket 与就绪信号、`useMemfd`、`useSyncWP`（同步/异步写保护两种模式，对应 pagemap 遥测的收敛预期）、CPU 模板、双向限速、vCPU 决策。文档注释："Resume restores the snapshot with RestorePaused, runs its vCPUs and then sets the MMDS metadata. A failure stops the process."

### 11.6 宿主侧工具 jail：systemd-run 全量属性（rootfs/jail_linux.go）

危险面：`debugfs`（envd 离线替换）与 `e2fsck`（pre-boot 恢复）要**在宿主上解析租户控制的文件系统字节**。`jail_linux.go` 用一个函数统一两个工具的安全姿态——"single source of the jail's security posture so the two callers cannot drift"：

- `systemd-run --wait --pipe --collect --unit=…`；`RuntimeMaxSec` + `KillSignal=SIGKILL` + `TimeoutStopSec=10s`（限时自杀）；
- `DynamicUser=yes` + `SupplementaryGroups=disk`；`ProtectProc=invisible` + `ProcSubset=pid`；
- `PrivateNetwork=yes` + `IPAddressDeny=any` + `RestrictAddressFamilies=AF_UNIX`（连网络都不要）；
- `NoNewPrivileges=yes`；`CapabilityBoundingSet=`（空）；`SystemCallFilter=@system-service` 再减 `@privileged @resources`（"工具经 libext2fs 改镜像内部结构，不需要宿主 chown/setuid/资源类调用"）；
- `MemoryDenyWriteExecute=yes`（禁 JIT）；`LockPersonality`；`Protect{Clock,KernelTunables,KernelModules,KernelLogs,ControlGroups,Hostname}`；`RestrictRealtime`；
- `TemporaryFileSystem=/`（空根）+ 只读绑定 `/usr` `/lib` `/bin` `/sbin` + `MountAPIVFS`；
- `PrivateDevices=yes` + **`DeviceAllow=<nbd 设备> rw`**（全节点只放行这一个设备）+ `BindPaths` 同设备；
- `extraBinds`：工具特定读写绑定（如 envd swap 的暂存目录）。

### 11.7 装配时序图

```mermaid
sequenceDiagram
  autonumber
  participant SBX as Sandbox（调用方）
  participant CG as cgroup.Handle
  participant P as fc.Process
  participant FC as Firecracker 进程
  participant UF as uffd handler
  SBX->>CG: 创建沙箱 cgroup（持有 FD）
  SBX->>P: NewProcess(startScript, slot, files…)
  P->>P: mkfifo(metrics)（先于 FC 启动）
  P->>FC: unshare -m + Setsid + CLONE_INTO_CGROUP(FD)<br/>→ bash: make-rprivate / tmpfs / 软链 / ip netns exec FC --api-sock
  P->>P: WaitAccepting(socket) + refuseReapedProcess
  P->>FC: PATCH machine-config(acpi) → cpu-config → drives（软链）→ network（TAP+限速）→ entropy
  P->>UF: 起 handler（jail 内 UDS）
  P->>FC: snapshot/load（vmstate + Uffd sock + use_memfd + NetworkOverrides）
  FC-->>UF: memfd 交接
  UF-->>P: uffdReady
  P->>FC: 恢复运行 vCPUs（confine fc_vcpu 线程限额）
  P->>FC: mmds + mmds-config(V2)
  Note over P,FC: 之后：POST /init 给 envd → 201 可用
```

---

## 12. 参考资料

**E2B（一手）**
- 开源运行时仓库：https://github.com/e2b-dev/infra
- 架构文档（创建/暂停/模板构建序列图）：https://github.com/e2b-dev/infra/blob/main/docs/ARCHITECTURE.md
- uffd 包：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/uffd
- nbd 包：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/nbd
- block 包（Cache/Chunker/Tracker/Dedup）：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/block
- rootfs 包（Provider 生命周期）：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/rootfs
- fc 包（Firecracker 配置/内核参数）：https://github.com/e2b-dev/infra/tree/main/packages/orchestrator/pkg/sandbox/fc
- 工程博客 · Scaling Firecracker using OverlayFS：https://e2b.dev/resources/scaling-firecracker-using-overlayfs-to-save-disk-space
- 工程博客 · Build System 2.0：https://e2b.dev/resources/introducing-build-system-2-0

**Firecracker（官方）**
- docs/snapshotting 全套：https://github.com/firecracker-microvm/firecracker/tree/main/docs/snapshotting
  - snapshot-support.md（MAP_PRIVATE、File/Uffd 后端、diff snapshot）
  - handling-page-faults-on-snapshot-resume.md（UFFD 协议、balloon/RM 交互）
  - versioning.md / network-for-clones.md / random-for-clones.md / snapshot-editor.md
- rootfs-and-kernel-setup：https://github.com/firecracker-microvm/firecracker/blob/main/docs/rootfs-and-kernel-setup.md

**Linux 内核**
- overlayfs：https://docs.kernel.org/filesystems/overlayfs.html
- userfaultfd(2)：https://man7.org/linux/man-pages/man2/userfaultfd.2.html
- device-mapper thin-provisioning（external origin 对照）：https://docs.kernel.org/admin-guide/device-mapper/thin-provisioning.html

**社区参考实现**
- njapke/overlayfs-in-firecracker（博客引用，含 overlay-init）：https://github.com/njapke/overlayfs-in-firecracker
- firecracker-containerd（overlay-init 的上游来源 / dm-thin 路线）：https://github.com/firecracker-microvm/firecracker-containerd
- One rootfs, many microVMs：https://arani.dev/writing/firecracker-part-two-overlayfs/

**配套研究**
- 本项目姊妹篇《Agent 沙箱镜像技术调研》：`agent-sandbox-image-research.md`（全景对比、E2B 拉起流程、快照生成与存储、Firecracker 生态磁盘角色）

---

## 附录 A：overlay-init 脚本全文

```sh
#!/bin/sh
# Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
# （Apache License 2.0；源自 firecracker-containerd image-builder，
#   E2B 博客引用的 njapke/overlayfs-in-firecracker 为其微调版）

# Parameters:
# 1. rw_root -- path where the read/write root is mounted
# 2. work_dir -- path to the overlay workdir (must be on same filesystem as rw_root)
# Overlay will be set up on /mnt, original root on /mnt/rom
pivot() {
    local rw_root work_dir
    rw_root="$1"
    work_dir="$2"
    /bin/mount \
        -o noatime,lowerdir=/,upperdir=${rw_root},workdir=${work_dir} \
        -t overlay "overlayfs:${rw_root}" /mnt
    pivot_root /mnt /mnt/rom
}

# Global variable $overlay_root is expected to be set to either:
# "ram", which configures a tmpfs as the rw overlay layer (this is
# the default, if the variable is unset)
# - or -
# A block device name, relative to /dev, in which case it is assumed
# to contain an ext4 filesystem suitable for use as a rw overlay
# layer. e.g. "vdb"
do_overlay() {
    local overlay_dir="/overlay"
    if [ "$overlay_root" = ram ] ||
           [ -z "$overlay_root" ]; then
        /bin/mount -t tmpfs -o noatime,mode=0755 tmpfs /overlay
    else
        /bin/mount -t ext4 "/dev/$overlay_root" /overlay
    fi
    mkdir -p /overlay/root /overlay/work
    pivot /overlay/root /overlay/work
}

# If we're given an overlay, ensure that it really exists. Panic if not.
if [ -n "$overlay_root" ] &&
       [ "$overlay_root" != ram ] &&
       [ ! -b "/dev/$overlay_root" ]; then
    echo -n "FATAL: "
    echo "Overlay root given as $overlay_root but /dev/$overlay_root does not exist"
    exit 1
fi

do_overlay

# invoke the actual system init program and procede with the boot
# process.
exec /sbin/init $@
```
