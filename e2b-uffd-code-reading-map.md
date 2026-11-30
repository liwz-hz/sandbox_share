# E2B × Firecracker 代码走读地图：UFFD / memfd / COW 机制

> 用途：自己走读源码时的导航图。每站给出**文件路径 → 核心函数（真实名字，可直接搜索）→ 看什么**，以及"读完你应能回答的问题"。
> 两个仓库：
> - **E2B（Go）**：https://github.com/e2b-dev/infra —— 以下路径均省略前缀 `packages/orchestrator/pkg/sandbox/`
> - **Firecracker（Rust）**：https://github.com/firecracker-microvm/firecracker
> 概念背景见配套文档：`e2b-uffd-lifecycle.md`（流程）、`e2b-overlayfs-uffd-mechanism.md`（深度）、`e2b-orchestrator-explained.md`（白话）。

---

## 走读路线总览

```
第0站 官方示例(最小闭环) ──► 第1站 E2B握手 ──► 第2站 缺页服务循环(核心) ──► 第3站 ioctl绑定
                                                                    │
                                                    第4站 账本Tracker ◄─┘
                                                                    │
                                        第5站 预取 ──► 第6站 暂停/CoW窗口
                                                                    │
                                        第7站 磁盘侧(NBD/block栈) ──► 第8站 fc装配
                                                                    │
                                        第9站 Firecracker侧(Rust)
```

| 时间预算 | 路线 |
|---|---|
| 半天 | 第0 → 1 → 2 → 4 站（内存主线，机制核心） |
| 一天 | + 第3 → 5 → 6 站 |
| 完整 | + 第7 → 8 → 9 站 |

---

## 第 0 站：官方示例（先读这个，~600 行 = 整个协议的最小闭环）

**文件**：`src/firecracker/examples/uffd/`

| 文件 | 核心函数 | 看什么 |
|---|---|---|
| `on_demand_handler.rs` | `main` | bind/accept；事件循环里 `deferred_events` 的 remove 处理（整段注释讲 EAGAIN 阻塞与因果倒置——**必读注释**） |
| `uffd_utils.rs` | `UffdHandler::from_unix_stream` | **协议入口**：`recv_with_fd` → JSON 映射表 + uffd fd（SCM_RIGHTS） |
| | `Runtime::new` | 私有 mmap memfile（`MAP_PRIVATE\|MAP_POPULATE`） |
| | `serve_pf` → `populate_from_file` | **跨进程拷贝的证据**：`uffd.copy(src=自己的mmap, dst=FC的虚拟地址)`；EEXIST 处理 |
| | `Runtime::run` | `HashMap<i32, UffdHandler>`——**一个 handler 服务多台 VM**；poll stream + 所有 uffd fd |
| | `peer_process_credentials` + `install_panic_hook` | `SO_PEERCRED` 拿对端 pid，panic 时 `kill(FC, SIGKILL)`——fail-closed |
| `fault_all_handler.rs` | — | 变体：整区域加载策略（对照用） |
| `malicious_handler.rs` | — | 变体：测试 FC 对恶意 handler 的容错（安全视角） |

**读后自测**：handler 怎么拿到 uffd fd？数据怎么进到 FC 的地址空间？

## 第 1 站：E2B 握手与生命周期（生产版协议）

**文件**：`uffd/uffd.go`（21 个函数）

| 函数 | 看什么 |
|---|---|
| `New(memfile block.ReadonlyDevice, socketPath, ...)` | 模板内存 = 一个只读块设备（层链） |
| `Start` → `handle(fdExit)` | **核心握手**：`lis.Accept()` → 读消息 + 解析控制消息（源码原话 "expected one control message with one or two memory descriptors"）→ `json.Unmarshal` 内存区域 → 第二个 fd 经 `block.NewFromFdPrefix` 变 memfd → `u.memfd.Store` |
| `Memfd` / `PeekMemfd` | 所有权转移 vs 借看（CoW 窗口读 pre-image 用 Peek） |
| `SealMemfd` / `ExtendMemfd` / `SetMemfdUnusedTail` | memfd 生命周期管理 |
| `SetSyncWP` | 同步/异步写保护两种模式（对照 pagemap 遥测） |
| `BeginCoWExport` / `EndCoWExport` | CoW 窗口入口（转第 6 站） |
| `DiffMetadata(f *fc.Process, useTrackerDirty)` | 暂停元数据：tracker 账本 vs FC dirty API 两种来源对齐 |
| `Prefault` / `PrefetchData` / `ServeStats` / `SetBalloonMode` / `SetInstallDedup` | 面向其他组件的门面方法 |

**读后自测**：E2B 的握手比官方示例多收了什么？（答：第二个 fd = guest memfd）

## 第 2 站：缺页服务循环（核心中的核心，47KB 大文件）

**文件**：`uffd/userfaultfd/userfaultfd.go`（19 个函数）

| 函数 | 看什么 |
|---|---|
| `NewUserfaultfdFromFd(fd, src PageReader, m *memory.Mapping, generation, ...)` | 从收到的 fd 构造；src = 层链读取器 |
| `Serve` | **主循环**：事件分派 |
| `readEvents` | 返回 `([]*UffdRemove, []*UffdPagefault)`——把 remove 预取出来避免 EAGAIN 阻塞（对照第 0 站官方注释） |
| `faultPage` | **MISSING fault 处理**：Zero/Removed 分支 vs NotPresent（从层链取页）→ `UFFDIO_COPY + MODE_WP` → 记 Clean |
| `resolveWriteProtect(addr, offset, onFailure)` | **WP fault 处理**：`MarkWritten` → 解除保护放行；CoW 窗口激活时先捕获 pre-image |
| `ExportPageStates` | 账本导出：drain 在途请求后返回 dirty/empty 位图（**Clean 页不进任何集合**） |
| `WPFaultsResolved` / `SetInstallDedup` / `signalWakeup` / `drainWakeupPipe` | 观测与唤醒机制 |

**读后自测**：一次 guest 读和一次 guest 写分别经过哪些函数、账本怎么变？

## 第 3 站：ioctl 绑定层（接口与手册一一对照）

**文件**：`uffd/userfaultfd/fd.go`（15 个函数）

| 函数 | 对照 man2/ioctl_userfaultfd |
|---|---|
| `newUffdioAPI` / `newUffdioRange` / `newUffdioRegister` | UFFDIO_API / UFFDIO_REGISTER |
| `newUffdioCopy` / `Fd.copy(addr, pagesize, data, mode)` | UFFDIO_COPY（**找 MODE_WP 在哪传进来**） |
| `newUffdioZero` / `Fd.zero` | UFFDIO_ZEROPAGE（零页） |
| `newUffdioWriteProtect` / `Fd.writeProtectRange` | UFFDIO_WRITEPROTECT（布防/解除） |
| `Fd.wake` / `Fd.close` | 唤醒 / 关闭 |
| `classifyCopyResult` | **EEXIST 归类**（竞态输家的正常路径） |
| `getMsgEvent` / `getMsgArg` / `getPagefaultAddress` | uffd_msg 解析 |

## 第 4 站：账本（状态格）

**文件**：`block/tracker.go`（19 个函数）

| 函数 | 看什么 |
|---|---|
| `stateOf` / `Get` | **唯一权威分类器**（dirty > zero > removed > clean > installing 的优先级） |
| `BeginInstall` / `AbortInstall` / `SetRange` | 安装期占位（Installing） |
| `MarkInstalled(start, end, state)` | **只升不降**——注释解释为什么不能降级已提升为 Dirty 的页 |
| `MarkWritten` / `MarkWrittenPresent` | WP fault 时记脏（Dirty 是格顶） |
| `MarkExported` | CoW 窗口捕获后的重定基线（Dirty→Clean） |
| `Export` / `ExportStates` / `Counts` | 位图输出 |
| `bitmapFor` | 每个状态一个 roaring bitmap |

## 第 5 站：预取

**文件**：`uffd/prefetch/prefetcher.go`（6 个函数）+ `uffd/userfaultfd/prefault.go`（2 个）

| 函数 | 看什么 |
|---|---|
| `New` / `Start` / `startCopyWorkers` | 两阶段：fetch worker + copy worker 并行、互不阻塞 |
| `fetchWorker` / `copyWorker` | fetch 从层链拉页进缓存；copy 走 `Prefault` 装入 |
| `coalesceIndices` | 请求合批 |
| `Prefault`（prefault.go） | **幂等分类**：skip（已驻留）/ present（竞态已存在）/ deferred（EAGAIN）——注释完整，**必读** |

## 第 6 站：暂停与 CoW 窗口

**文件**：`uffd/userfaultfd/cow_export.go`（7）+ `cow_window.go`（16）+ `block/cache.go`（44，只看导出相关）

| 函数 | 看什么 |
|---|---|
| `ArmWriteProtect(pages)` | 对页集布防写保护 |
| `BeginCoWExport(pages, src io.ReaderAt, sink)` | 安装窗口；src = memfd（Peek 语义） |
| `coalesceWPRuns` / `PackedPageSink` | 布防合批与差异页打包 |
| `CoWWindow.EnsureCopied` / `copyPage` / `finishCopy` | 恢复后首写 → 捕获 pre-image → 重定基线 → 放行 |
| `CoWWindow.Sweep` / `Wait` / `Cancel` / `Overlaps` | **Overlaps = REMOVE tripwire**（fail-closed 的实现处） |
| `Cache.Dedup` / `DedupOrRaw` | 与 base 逐页比对，只写差异页（"memfile dedup failed, keeping the raw diff" 的降级） |
| `Cache.ExportToDiff` / `drainDirtyPages` | 差异导出主体 |

## 第 7 站：磁盘侧（NBD 与 block 栈）

**文件**：`rootfs/nbd.go`（12）+ `nbd/attach_ioctl.go`（20）+ `nbd/dispatch.go`（13）+ `block/overlay.go`（17）+ `block/streaming_chunk.go`（16）+ `block/read_ahead.go`（19）+ `block/fetch_session.go`（11）

| 文件.函数 | 看什么 |
|---|---|
| `rootfs/nbd.go`: `NewNBDProvider` / `Start` / `Path` | Provider 的 NBD 实现；`Path()` 给 Firecracker 的盘路径 |
| `SwapForBackgroundSeal` / `FoldSealed` / `ExportDiff*` / `ejectAndStopSandbox` | 磁盘侧三种暂停形态（对照 `rootfs/rootfs.go` 的 Provider 接口） |
| `nbd/attach_ioctl.go`: `attachIoctl` → `ioctlSession.run` → `configureIoctlDevice` → `nbdIoctl` | `NBD_SET_SOCK` / `NBD_DO_IT` ioctl 序列；`ensureThreadLimit`（每设备 parked 线程上限） |
| `nbd/dispatch.go`: `Dispatch.Handle` | NBD 协议读循环 |
| `cmdRead` / `cmdWrite` / `cmdWriteZeroes` | 读→Provider；写→mmap cache + 脏块账本（`RunFaultSafe` 包裹） |
| `block/overlay.go`: `ReadAt` | **读合并路径**：sealed cache → writable cache → base（注释讲 fold/collapse 两种语义） |
| `SwapCache` / `EjectCache` / `ReleaseSealing` / `FoldSealing` | cache 的换/弹/折叠（暂停状态机） |
| `block/streaming_chunk.go`: `Chunker.ReadAt` → `getOrCreateSession` → `fetch`/`runFetch`/`progressiveFetch` | 读 miss 时从对象存储按 chunk 拉取、会话合流 |
| `block/read_ahead.go`: `readAheadOnColdRead` / `startReadAheadLocked` | 顺序读预取（窗口/流数/节点限额） |
| `block/fetch_session.go`: `registerAndWait` | 多个读者并入同一 fetch |
| `block/fault.go`: `RunFaultSafe` | mmap SIGBUS → 错误（保活 orchestrator） |
| `block/empty.go`: `NewEmpty` | 全零设备 + header（构建层的空白基底） |

**读后自测**：为什么 `block.Slicer` 接口注释说 "Used by UFFD/NBD"？（答：第 2 站的 src 和这里的 NBD 读共用同一层链栈）

## 第 8 站：fc 包——Firecracker 装配与 API 调用链

**文件**：`fc/process.go`（48）+ `fc/client.go`（44）+ `fc/kernel_args.go`（7）+ `fc/script_builder.go` + `fc/fph_gates.go`（2）

| 文件.函数 | 看什么 |
|---|---|
| `process.go`: `NewProcess` | `unshare -m` + bash 启动脚本 + `Setsid`；metrics FIFO |
| `configure`（`UseCgroupFD`/`CgroupFD`） | CLONE_INTO_CGROUP 原子落组 |
| `Create` / `Resume` / `ResumeInPlace` / `RestorePaused` | 恢复主入口（签名即全部装配面：uffdSocketPath/uffdReady/useMemfd/useSyncWP/cpuTemplate/双限速） |
| `limitVcpusBeforeResume` / `moveLimitToVcpuThreads` / `vcpuThreadCount` | vCPU 三层限额；`/proc` comm 前缀找 `fc_vcpu` 线程 |
| `kernel_args.go`: `buildKernelArgsFor` + `ValidateCmdlineArgs` | 保留键白名单（防注入） |
| `script_builder.go`: `startScriptV2` | bash 模板：make-rprivate / tmpfs / 软链 / `ip netns exec` |
| `client.go`: `loadSnapshot` | `NetworkOverrides`（"A snapshot baked with another host's tap name reopens the slot's tap"） |
| `setACPIPowerOff` / `setMachineConfig` / `setCPUConfig` / `setBootSource` / `setRootfsDrive` / `setNetworkInterface` / `setEntropyDevice` | **按调用顺序读**——FC API 的生产用法 |
| `installBalloon` / `startBalloonHinting` / `pauseFreePageReporting` | 气球协作（对照 CoW 窗口的暂停自由页上报） |
| `memoryMapping` / `dirtyMemory` / `memoryInfo` | 从 FC 侧拿内存映射/脏页（`DiffMetadata` 的另一来源） |
| `fph_gates.go`: `FCSupportsMemfd` / `FCSupportsFreePageHinting` | FC 版本门控 |

## 第 9 站：Firecracker 侧（Rust）

| 文件 | 看什么 |
|---|---|
| `src/vmm/src/builder.rs` | **接线处**：搜 `set_uffd`、`memfd_backing`（189 行附近 guest_memory + memfd_backing；522 行 `uffd: Option<Uffd>`；542 行 `vm.set_uffd(uffd)`） |
| `src/vmm/src/vstate/memory.rs` | `GuestRegionMmap`（`anonymous` 构造 = 普通启动的内存底座）；`MemfdBacking`（搜注释 "laid out like a guest memory snapshot file"）；780 行注释 = balloon→`UFFD_EVENT_REMOVE` 的宿主侧行为 |
| `src/vmm/src/vstate/memory_slice.rs` | `DirtyPages` / `GuestMemorySlice`——KVM 脏页跟踪的 FC 封装 |
| `src/vmm/src/persist.rs` | 快照状态序列化 |
| `src/firecracker/src/api_server/` | `PUT /snapshot/load` 路由入口 |
| 全局搜索 | **`GuestRegionUffdMapping`**（两侧镜像结构，一搜定位交接双方）；**`send_with_fd` / `ScmSocket`**（SCM_RIGHTS 发送） |

**读后自测**：FC 创建 uffd 后，"JSON + fd" 从哪个函数发出？普通 boot 和 Uffd 恢复的内存底座分别走哪条构造路径？

---

## 走读时的观察点（验证理解的小实验）

1. **看真实握手**：在第 1 站 `handle` 的 `json.Unmarshal` 前打印消息体——你会看到 FC 发来的真实 JSON 映射表和 fd 数量（1 或 2）；
2. **找 MODE_WP**：第 2 站 `faultPage` → 第 3 站 `newUffdioCopy` 的 mode 参数——装入即布防是整个账本的钥匙；
3. **数差异页**：在第 6 站 `Cache.Dedup` 加计数——guest 跑一段后 pause，看"脏页数 vs 实际写入 diff 的页数"（去重效果）；
4. **触发 tripwire**：读 `CoWWindow.Overlaps` 的调用点，理解 REMOVE 怎么干净取消导出；
5. **对照官方示例**：把第 0 站的 `populate_from_file` 与第 2 站的 `faultPage` 并排读——同一协议的"教学版 vs 生产版"。

## 概念检查点（每站一个问题）

| 站 | 问题 | 答案在 |
|---|---|---|
| 0 | fd 怎么跨进程？ | `UffdHandler::from_unix_stream` |
| 1 | E2B 握手多收了什么？ | `handle` 的双 fd 分支 |
| 2 | 读/写两条路径？ | `faultPage` / `resolveWriteProtect` |
| 3 | EEXIST 是谁的错？ | `classifyCopyResult` |
| 4 | 为什么 Dirty 不能被降级？ | `MarkInstalled` 注释 |
| 5 | 预取怎么不打架？ | `Prefault` 的幂等分类 |
| 6 | pre-image 从哪读？ | `BeginCoWExport` 的 src（PeekMemfd） |
| 7 | 读 miss 走哪？ | `Overlay.ReadAt` → `Chunker.getOrCreateSession` |
| 8 | 恢复一台 VM 要哪些输入？ | `Process.Resume` 签名 |
| 9 | FC 侧 uffd 在哪接线？ | `builder.rs` 搜 `set_uffd` |
