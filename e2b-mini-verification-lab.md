# E2B 最小验证实验室：不用装 E2B，用几条 curl 模拟它的核心流程

> 目标：在你自己的机器上（尤其内网/私网环境）验证 E2B 的核心机制——快照恢复、内存 COW 共享、增量快照、UFFD 懒加载、磁盘 COW。
> 前提：已有能正常启动 VM 的 Firecracker（`./firecracker --api-sock /tmp/fc.sock`）。
> 结论先行：**E2B 的 orchestrator 不是独立 CLI，无法单独运行**（依赖 API/gRPC/Postgres/Redis/对象存储）。但 Firecracker 原生能力已覆盖 E2B 机制的 70%，下面按成本递增分四级路径。

---

## 0. 术语对照：你将验证的 E2B 机制 ↔ 原生等价物

| E2B 机制 | Firecracker 原生等价物 | 验证路径 |
|---|---|---|
| 创建沙箱 = 恢复快照 | `PUT /snapshot/load`（File 后端） | Level 0 |
| 内存 COW + 全节点共享 | memfile 的 `MAP_PRIVATE` 映射 + page cache | Level 0 |
| fork（多副本共享 base） | 同一份 memfile 恢复 N 个进程 | Level 0 |
| 增量内存快照（脏页） | **diff snapshot**（KVM dirty log 版；E2B 用 uffd WP 账本） | Level 0.5 |
| UFFD 用户态懒加载 | `mem_backend.backend_type=Uffd` + 官方示例 handler | Level U |
| 磁盘 COW（共享 base + 私有写） | 双盘 + guest 内 overlayfs（路线 A） | Level D |
| pause 的 diff 上传 / 100 路 fork 编排 | 无原生对应（E2B 编排层私货） | 需自写脚本，或上 Embed |

---

## 1. 准备清单（内网友好）

| 物料 | 来源 | 备注 |
|---|---|---|
| firecracker 二进制 | 已有 | 单文件，可直接 scp |
| vmlinux 内核 | Firecracker getting-started 资源或自编译 | 建议 6.1+；UFFD 缺页 4.10+ 即可，VMGenID 重播种需 5.18+ |
| rootfs（ext4） | 已有或自建 | 内置 /sbin/overlay-init 才能玩 Level D |
| curl | 已有 | 全部操作走 unix socket |

全程不需要 Docker、不需要 registry、不需要网络——这就是内网最简路径。

---

## 2. Level 0：快照恢复 + 多实例共享（验证"创建=恢复"与内存 COW）

### 2.1 启动并拍"出厂快照"

```bash
# 启动 VM（你已会）
sudo ./firecracker --api-sock /tmp/fc.sock

# 配置（另一终端；boot-source/drives/machine-config/start 按你的常规来）
# 建议：不开网络接口（克隆实验最简，见 §6 坑 3）；rootfs 可设 is_read_only: true

# ① 暂停（拍快照的前置条件）
curl --unix-socket /tmp/fc.sock -i -X PATCH 'http://localhost/vm' \
  -H 'Content-Type: application/json' -d '{"state": "Paused"}'

# ② 拍全量快照 —— 这就是 E2B"模板三件套"里的 memfile + vmstate
curl --unix-socket /tmp/fc.sock -i -X PUT 'http://localhost/snapshot/create' \
  -H 'Content-Type: application/json' \
  -d '{"snapshot_type":"Full","snapshot_path":"/tmp/snapfile","mem_file_path":"/tmp/memfile"}'
```

产物：`/tmp/snapfile`（vCPU/设备状态，小）+ `/tmp/memfile`（全部内存页，≈ VM 内存大小）。磁盘后端文件**不在快照里**（官方明确"由用户管理"）。

### 2.2 "创建沙箱"：恢复一个新实例

```bash
sudo ./firecracker --api-sock /tmp/fc1.sock

# LoadSnapshot 必须是新进程 boot 前的第一个配置调用（官方约束：
# load 只允许在 microVM 配置之前，之前仅 logger/metrics 可配）
curl --unix-socket /tmp/fc1.sock -i -X PUT 'http://localhost/snapshot/load' \
  -H 'Content-Type: application/json' -d '{
    "snapshot_path": "/tmp/snapfile",
    "mem_backend": {"backend_type": "File", "backend_path": "/tmp/memfile"},
    "resume_vm": true
  }'
```

`resume_vm: true` = 载入后立即恢复运行——guest 从快照时的执行位置继续，**跳过整个引导**。这就是 E2B "A sandbox is a resumed snapshot" 的原生版。

### 2.3 "fork"：同一份快照恢复 N 个副本

```bash
for i in 1 2 3; do
  sudo ./firecracker --api-sock /tmp/fc$i.sock &
  curl --unix-socket /tmp/fc$i.sock -i -X PUT 'http://localhost/snapshot/load' \
    -H 'Content-Type: application/json' -d '{
      "snapshot_path": "/tmp/snapfile",
      "mem_backend": {"backend_type": "File", "backend_path": "/tmp/memfile"},
      "resume_vm": true
    }'
done
```

### 2.4 验证清单（看到这些就算验证成功）

```bash
# ① "创建=恢复"的快：load+resume 的总耗时 vs 冷启动（对比 actions/start 到登录提示）
# ② 共享证据：三个进程的 PSS 不随实例数线性增长——热页在 page cache 只有一份
sudo smem -rk -P firecracker          # 看 PSS 列
grep -E 'Rss|Shared|Private' /proc/<pid>/smaps_rollup

# ③ 内核 COW：memfile 是 MAP_PRIVATE 私有映射——guest 写内存时内核复制到私有页
#    （memfile 保持只读：不要在宿主上修改它，官方警告改它=损坏 guest 内存）

# ④ 克隆正确性（内核 ≥5.18）：Firecracker 恢复前写新 VMGenID，guest 内核据此重播种
#    在三个 guest 的串口 console 各执行：cat /proc/sys/kernel/random/boot_id —— 应各不相同
```

---

## 3. Level 0.5：Diff 快照——验证"增量"概念

```bash
# 恢复时打开脏页跟踪（注意：此设置不随快照保存，每次 load 都要显式设置）
curl --unix-socket /tmp/fc1.sock -i -X PUT 'http://localhost/snapshot/load' \
  -H 'Content-Type: application/json' -d '{
    "snapshot_path": "/tmp/snapfile",
    "mem_backend": {"backend_type": "File", "backend_path": "/tmp/memfile"},
    "track_dirty_pages": true,
    "resume_vm": true
  }'

# 在 guest 里制造一点写活动（dd 一个文件、echo 之类）

# 再拍 Diff —— memfile 只有自上次快照以来的脏页 + 位图
curl --unix-socket /tmp/fc1.sock -i -X PATCH 'http://localhost/vm' \
  -H 'Content-Type: application/json' -d '{"state": "Paused"}'
curl --unix-socket /tmp/fc1.sock -i -X PUT 'http://localhost/snapshot/create' \
  -H 'Content-Type: application/json' \
  -d '{"snapshot_type":"Diff","snapshot_path":"/tmp/snapfile.d","mem_file_path":"/tmp/memfile.d"}

du -h /tmp/memfile /tmp/memfile.d   # Diff 远小于 Full —— "增量快照"实感
```

> 说明：这是 **KVM dirty log 版**的增量。E2B 生产用的是 **uffd WP 账本版**（`UFFDIO_COPY+MODE_WP` 拦截每次写）——概念相同，实现路径不同；对照着理解效果最好。

---

## 4. Level U：UFFD 后端——用户态懒加载（E2B 式恢复的核心体验）

**官方自带示例 handler**：Firecracker 源码树 `src/firecracker/examples/uffd/on_demand_handler.rs`（官方文档原话："An example of a handler process can be found here"）。

```bash
# ① 编译示例（在 firecracker 源码树；内网可在外网机器编译后 scp 二进制）
cargo build --release --example on_demand_handler
# 用法参数见该源码文件头注释（监听 UDS、指定 memfile 等）

# ② 先起 handler（监听一个 UDS，比如 /tmp/uffd.sock）

# ③ 恢复时指定 Uffd 后端——backend_path 换成 handler 的 UDS 路径
curl --unix-socket /tmp/fc2.sock -i -X PUT 'http://localhost/snapshot/load' \
  -H 'Content-Type: application/json' -d '{
    "snapshot_path": "/tmp/snapfile",
    "mem_backend": {"backend_type": "Uffd", "backend_path": "/tmp/uffd.sock"},
    "resume_vm": true
  }'
```

官方协议流程（来自 handling-page-faults-on-snapshot-resume.md）：

1. handler 绑定并监听 UDS；
2. `snapshot/load` 请求体里带 UDS 路径；
3. **Firecracker 自己创建 userfaultfd 对象**拿到 fd；
4. handler 私有 mmap guest 内存文件；
5. FC 与 handler 经 UDS 协作，缺页交给 handler 处理（示例的策略是"整区域加载"，E2B 的策略是"逐页+账本+预取"）。

注：`huge_pages: "2M"` 只能配 Uffd 后端（File 会报错）；使用官方 jailer 时 handler/UDS/内存文件须在 jail 内。

---

## 5. Level D：磁盘 COW——双盘 + guest 内 overlayfs（路线 A）

准备一个含 `/sbin/overlay-init` 的只读 rootfs（squashfs 最佳）+ 一块空 overlay 盘：

```bash
# rootfs 制备（在能挂载的机器上）：
mkdir -p /tmp/my-rootfs/overlay/root /tmp/my-rootfs/overlay/work /tmp/my-rootfs/mnt /tmp/my-rootfs/rom
cp overlay-init /tmp/my-rootfs/sbin/           # 脚本取自 njapke/overlayfs-in-firecracker
mksquashfs /tmp/my-rootfs rootfs.img -noappend

# overlay 盘（稀疏 ext4，不需要持久化可用 tmpfs 即 overlay_root=ram）
dd if=/dev/zero of=overlay.ext4 conv=sparse bs=1M count=1024 && mkfs.ext4 overlay.ext4
```

Firecracker 双盘配置 + 内核参数：

```json
// drive 1（根盘，只读共享）
{"drive_id":"rootfs","path_on_host":"rootfs.img","is_root_device":true,"is_read_only":true,"cache_type":"Unsafe"}
// drive 2（覆盖盘，每实例私有）
{"drive_id":"overlayfs","path_on_host":"overlay.ext4","is_root_device":false,"is_read_only":false,"cache_type":"Unsafe"}
```

```
# boot_args 追加（guest 内 overlayfs 组装，见主文档 §4.5 逐行解析）
init=/sbin/overlay-init overlay_root=/vdb        # 无持久化需求用 overlay_root=ram
```

验证点：写文件落到 overlay 盘（`du -h overlay.ext4` 增长）、rootfs.img 全实例共享零增长、删文件产生 whiteout。

---

## 6. Level 3：E2B Embed——要"真的 E2B"时的最简安装

```bash
# 官方形态（仓库：github.com/e2b-dev/runtime）
mkdir e2b && cd e2b
curl -fsSL --remote-name-all \
  "https://raw.githubusercontent.com/e2b-dev/runtime/main/embed/compose/{compose.yaml,.env}"
docker compose up -d --wait
```

- **前提**：Linux + KVM + Docker；单节点跑全家（控制面 API + 数据面沙箱 + 存储 + 遥测），"Nothing leaves the node"。
- **内网安装路径**：在一台能出网的机器 `docker compose pull`（按 compose.yaml 的镜像清单）→ `docker save <镜像> | gzip > imgs.tgz` → 拷进内网 → `docker load` → `up -d --wait`。首次还需要构建基础模板（compose 内置脚本会做）。
- 也有 Terraform（GCP/AWS/Azure）与 Kubernetes 形态，内网场景选 Docker Compose。

---

## 7. 常见坑（都是官方文档明确过的）

1. **LoadSnapshot 只能在 boot 前**调用（之前仅 logger/metrics 可配）；`resume_vm: true` 让恢复一步到位；
2. **磁盘后端文件不进快照**：恢复时必须保证原路径可访问（相同相对路径）；换了位置要用 load 请求里的 override 能力（`network_overrides` 已验证存在，磁盘路径覆盖见官方"Overriding host resources"一节）；
3. **克隆最简做法**：拍快照前不配网络接口 → N 个副本无 TAP 冲突；要网络就每副本独立 netns + `network_overrides` 重绑 TAP（主文档 §11.3）；
4. **memfile 不可变**：宿主侧别改它，改了= guest 内存损坏；
5. **`track_dirty_pages` 不随快照保存**：每次 load 想要 diff 都要重新设置；
6. **内核版本**：UFFD MISSING 需 4.10+；WP 模式（E2B 账本路线）需 5.7+；VMGenID 重播种需 5.18+；用 6.1+ 最省心；
7. **快照跨 CPU 厂商不可恢复**（Intel↔AMD 互斥），CPU 模板特性掩蔽也会影响兼容。

---

## 8. 结论

- **只验证机制**（推荐）：Level 0 → 0.5 → U → D，全部 `curl` + 官方示例 handler 驱动，零安装、内网友好，覆盖 E2B 核心机制的 ~80%（缺的只是编排层：diff 上传、pause 调度、100 路 fork 的工程化）；
- **要完整产品**：E2B Embed（compose 单机全家桶），内网走 docker save/load 搬运；
- **orchestrator 不可单独运行**——它是节点侧数据面组件，天然依赖控制面。

## 9. 参考

- Firecracker 快照 API（curl 命令原文出处）：docs/snapshotting/snapshot-support.md
- UFFD 协议与官方示例 handler：docs/snapshotting/handling-page-faults-on-snapshot-resume.md（示例：src/firecracker/examples/uffd/on_demand_handler.rs）
- 克隆网络处理：docs/snapshotting/network-for-clones.md
- E2B Embed：https://github.com/e2b-dev/runtime（embed/README.md）
- overlayfs 路线参考实现：https://github.com/njapke/overlayfs-in-firecracker
- 主文档（机制细节）：本目录 `e2b-overlayfs-uffd-mechanism.md`、`e2b-uffd-lifecycle.md`
