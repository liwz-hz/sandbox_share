# Firecracker 仓库官方示例与测试：内存快照 + UFFD 完整场景指南

> 回答一个问题：**Firecracker 仓库自带的示例/测试代码，能不能测到"内存快照 + uffd"的完整场景？**
> 结论：**能，而且比预期完整**——官方集成测试 `test_uffd.py` 本身就是一条"创建快照 → 恢复 → uffd 懒加载 → 气球协作 → 验证 guest 存活"的全链路，另有 30+ 个快照功能测试覆盖克隆正确性、脏页跟踪、性能基准。
> 本文把资产盘点清楚、把完整场景串成一条线，并标出官方资产覆盖不到的部分（那正是 E2B 生产层的地盘）。

---

## 1. 资产盘点：仓库里有什么

| 类别 | 资产 | 作用 |
|---|---|---|
| **示例 handler** | `src/firecracker/examples/uffd/on_demand_handler.rs` | 缺页时按需加载整区域（懒加载参考实现） |
| | `.../uffd/fault_all_handler.rs` | 启动时全量装入（急切加载对照实现） |
| | `.../uffd/malicious_handler.rs` | 收到缺页就 panic（测试 FC 的容错语义） |
| | `.../uffd/uffd_utils.rs` | 共享库：UDS 协议、事件循环、UFFDIO_COPY |
| **uffd 集成测试** | `tests/integration_tests/functional/test_uffd.py`（5 用例） | **完整场景的主线**（下文 §3） |
| | `tests/framework/utils_uffd.py` | 测试 harness：编译 handler、放进 jail、等 socket |
| **快照功能测试** | `test_snapshot_basic.py`（23 用例） | 全量/diff/循环快照、资源覆盖、vmgenid、时钟… |
| | `test_snapshot_not_losing_dirty_pages.py` / `test_dirty_pages_in_full_snapshot.py` | KVM 脏页跟踪正确性 |
| | `test_snapshot_restore_cross_kernel.py` | 跨内核版本恢复 |
| | `test_snapshot_phase1.py` / `test_snapshot_editor.py` | 存产物 / 快照编辑器 |
| **性能基准** | `tests/integration_tests/performance/test_snapshot.py` | 恢复延迟 / populate 延迟 / 创建延迟 |
| **离线工具** | `src/snapshot-editor/` | 离线编辑 memfile / vmstate（修兼容、查内存） |

## 2. 先看主线：`test_uffd.py` 的完整场景（官方自己串好的）

```
① cargo_build.get_example("uffd_on_demand_handler")        # 编译示例 handler
② 起 base VM：2 vCPU / 256MB + 【加 balloon 设备】 + 启动
③ basevm.snapshot_full()                                   # 暂停 + CreateSnapshot(Full)
   → 产出 memfile + vmstate
④ basevm.kill()                                            # 基础 VM 退场（"模板"诞生）
⑤ 起新 VM（带 jailer chroot）
⑥ spawn_pf_handler（harness 关键动作）：
   - handler 二进制 + memfile 拷进 jail
   - Popen("/handler /firecracker-uffd.sock <memfile>")
   - 轮询等 socket 出现（UnixListener::bind 即监听）→ chown 给 jailer uid/gid
⑦ vm.restore_from_snapshot(snapshot, resume=True,
                            uffd_handler_name="on_demand")
   = PUT /snapshot/load{ mem_backend: Uffd + sock, resume_vm: true }
   FC 内部：connect UDS → 建内存 → 创建并注册 uffd → 交 fd → resume
⑧ balloon inflate 200MB                                    # ★ 最难的一步
   balloon → madvise(MADV_DONTNEED) → UFFD_EVENT_REMOVE → handler 注销区间
⑨ vm.ssh.check_output("true")                              # guest 还活着 = 懒加载真工作
⑩ balloon deflate 0 → 再 SSH 验证
```

**注意 ⑧ 的用意**：fixture 特意在拍快照**之前**给 base VM 加了 balloon 设备——恢复后充气 200MB 会触发 `UFFD_EVENT_REMOVE` 事件风暴，这正好考到了 uffd 处理中最难的部分（remove 事件会阻塞一切 ioctl 返回 EAGAIN、且可能与 pagefault 因果倒置——官方示例 `on_demand_handler.rs` 里那整段注释讲的就是这个）。**这条链路 = "快照 + uffd + 气球"的官方全场景验收**。

### 5 个 uffd 用例的覆盖矩阵

| 用例 | 场景 | 验证什么 |
|---|---|---|
| fixture（前 4 步） | 建快照 | full snapshot 产出可用 |
| `test_valid_handler` | 正常链路 | 懒加载恢复 + 气球 + guest 存活 |
| `test_bad_socket_path` | UDS 不存在 | 精确错误信息（connect 失败） |
| `test_unbinded_socket` | socket 文件在但没 bind | Connection refused |
| `test_malicious_handler` | handler 一遇缺页就 panic | **FC 设计语义：冻结而不是静默回退**（"so that it becomes obvious that something went wrong"）——注意与 E2B 的 panic-hook-杀-FC 是两种 fail-closed 风格 |

## 3. `test_snapshot_basic.py` 的 23 个用例（挑重点）

| 用例 | 覆盖 |
|---|---|
| `test_resume` / `test_cycled_snapshot_restore` | 恢复可用性 / **快照→恢复→再快照的循环** |
| `test_cmp_full_and_first_diff_mem` | **full 与首个 diff 的内存内容一致性**（增量正确性） |
| `test_create_large_diff_snapshot` / `test_diff_snapshot_overlay` | 大 diff / **diff 快照叠加** |
| `test_snapshot_huge_pages_override` | 恢复时覆盖大页配置（Snapshot/None/Transparent/2M） |
| `test_restore_mem_file_on_block_device` | **memfile 放在只读块设备上恢复**（正好呼应"memfile 不可变"） |
| `test_vmgenid` | **克隆唯一性**：恢复后 VMGenID 变化、guest 重播种 |
| `test_clocksource_snapshot_restore` | 恢复后 CLOCK_MONOTONIC 正确性（时间跳跃检测） |
| `test_snapshot_rename_interface` / `rename_vsock` / `override_drives` / `override_unknown_drive` | **宿主资源覆盖**（跨节点恢复时重绑 TAP/vsock/盘） |
| `test_negative_*`（3 个） | 权限/参数错误路径 |

另外三个专项：`test_snapshot_not_losing_dirty_pages`（出错后 diff 仍不丢脏页）、`test_dirty_pages_in_full_snapshot`（full 快照后脏页标记行为）、`test_snapshot_restore_cross_kernel`（用旧产物跨内核恢复——版本兼容验证）。

## 4. 性能基准：能测出什么数字

`performance/test_snapshot.py` 四项：`test_restore_latency`（恢复延迟）、`test_post_restore_latency`（恢复后性能）、`test_population_latency`（**页填充延迟**——即懒加载的代价）、`test_snapshot_create_latency`（创建延迟）。**这四项就是官方对"快照恢复值不值"的量化答案**。

## 5. 综合能力矩阵：用官方资产能完整演示什么

| 能力 | 演示方式 | 备注 |
|---|---|---|
| 快照创建（full/diff/叠加/循环） | `test_snapshot_basic` + 手动 curl | 官方覆盖 |
| 快照恢复（File / Uffd / 大页 / 块设备 memfile） | 同上 + `test_uffd` | 官方覆盖 |
| **uffd 懒加载全场景** | `test_uffd.py` | 官方覆盖（含最难的部分） |
| 气球 × uffd 协作（REMOVE 事件） | `test_uffd.py::test_valid_handler` | 官方覆盖 |
| 克隆正确性（vmgenid / 时钟 / 资源重绑） | `test_vmgenid` 等 | 官方覆盖 |
| 脏页跟踪正确性 | 两个 dirty-pages 测试 | 官方覆盖 |
| 快照编辑 | `snapshot-editor` + 其测试 | 官方覆盖 |
| 延迟/性能数字 | `performance/test_snapshot.py` | 官方覆盖 |
| **WP 账本 / 脏页 diff 的"生产级"使用** | — | **E2B 层**（`block.Tracker` + WP 模式） |
| 预取（热页清单） | — | **E2B 层**（`MemoryPrefetchMapping`） |
| 多级 diff 层链恢复 | 部分（overlay 创建有测，链式消费无） | **E2B 层**（header/BuildMap） |
| fork 扇出编排（一快照 N 恢复） | — | **E2B 层**（编排器） |
| 磁盘 COW（NBD/overlayfs） | — | 官方明确"磁盘由用户管理"，见本项目路线 A/B 文档 |

**分界线一句话：官方资产验证"机制正确"；E2B 生产层解决"工程放大"（账本、预取、层链、编排）。**

## 6. 怎么跑

```bash
# 集成测试（需要 Linux + KVM + Python 测试环境；FC 测试框架用 pytest）
cd firecracker
./tools/test.sh -- integration_tests/functional/test_uffd.py     # uffd 全场景
./tools/test.sh -- integration_tests/functional/test_snapshot_basic.py
# 或直接 pytest（具体入口见 tests/README 与 CI 配置）

# 性能基准
./tools/test.sh -- integration_tests/performance/test_snapshot.py
```

不想搭测试框架的话，`e2b-mini-verification-lab.md` 里有**手动 curl 版**的同款场景（Level 0 → Level U），两条路殊途同归。

## 7. 与本项目其他文档的关系

| 想了解 | 文档 |
|---|---|
| 手动复刻这套场景 | `e2b-mini-verification-lab.md` |
| uffd 协议与底层接口 | `e2b-uffd-lifecycle.md` §2 |
| E2B 在官方能力之上加了什么 | `e2b-uffd-code-reading-map.md`（对照第 0 站与第 2 站） |
| 快照/内存的机制细节 | `e2b-overlayfs-uffd-mechanism.md` |

## 8. 参考链接

- 示例 handler：https://github.com/firecracker-microvm/firecracker/tree/main/src/firecracker/examples/uffd
- uffd 集成测试：https://github.com/firecracker-microvm/firecracker/blob/main/tests/integration_tests/functional/test_uffd.py
- 测试 harness：https://github.com/firecracker-microvm/firecracker/blob/main/tests/framework/utils_uffd.py
- 快照功能测试：https://github.com/firecracker-microvm/firecracker/blob/main/tests/integration_tests/functional/test_snapshot_basic.py
- 快照文档：https://github.com/firecracker-microvm/firecracker/tree/main/docs/snapshotting
