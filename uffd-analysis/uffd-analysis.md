# userfaultfd：把缺页异常的处理权外包给用户态

> 基于 Linux 7.4-rc2 内核源码（mm/userfaultfd.c，4843 行）。
> 定位：userfaultfd（uffd）是 futex 的姊妹篇——futex 把"锁的睡/醒"外包给用户态，uffd 把"页的缺/填"外包给用户态。**内核负责检测缺页、挂起线程、投递消息、验证安装；用户态决定"这页从哪来、什么时候填"。**

---

## 开篇：userfaultfd 解决什么问题

传统缺页处理：CPU 访问未映射地址 → MMU 异常 → 内核分配物理页、填 PTE、恢复执行。**全程内核包办，用户态无感知也无控制权**。

但有一类场景需要用户态**接管**：

| 场景 | 缺页时用户态想做什么 | 为什么内核做不到 |
|---|---|---|
| **虚拟机实时迁移** | 从远端节点拉取该页 → 填入 | 内核不知道"这页该从网络来" |
| **数据库内存快照恢复** | 从快照文件读该页 → 解压 → 填入 | 恢复逻辑在应用层 |
| **分布式共享内存** | 向远端发请求拉页 → 填入 | 内核不知道远端协议 |
| **内存加密/压缩** | 解密/解压该页 → 填入 | 策略在应用层 |
| **写时快照 / COW** | 只填一次底层页（CONTINUE） | shmem/hugetlbfs 的 MINOR 模式 |
| **内存访问追踪** | 写操作先触发到用户态 → 检查 → 放行 | WP 模式 |

---

## 第一章 核心业务流：一次缺页的完整生命周期

![userfaultfd 生命周期](fig-uffd-lifecycle.svg)

上面这张图是 userfaultfd 的**全部精髓**。用文字串一遍：

**业务线程视角（左半）**：
1. 访问未映射地址 → CPU 异常进内核
2. 内核发现 VMA 带 `VM_UFFD_MISSING` 标志——**不能自己分配页，要通知用户态**
3. 在缺页线程的**内核栈上**构造 32 字节消息（地址+原因+flags），挂入等待队列
4. 唤醒 fd 的 poll → `schedule()` 睡眠（状态 KILLABLE）
5. ...（睡等）...
6. 被 manager 填页后唤醒 → 返回 `VM_FAULT_RETRY`
7. **重跑缺页**（不是续走！）：`goto retry` → 第二次 `handle_mm_fault` → PTE 已被 manager 填好 → 成功

**管理线程视角（右半）**：
1. `poll(uffd)` 返回 POLLIN → `read(uffd)` 拿到消息
2. 决定怎么填：
   - `UFFDIO_COPY`——从源地址拷贝到目标地址（填页+映射）
   - `UFFDIO_ZEROPAGE`——映射全局零页（零成本）
   - `UFFDIO_CONTINUE`——映射 page cache 已有的页（MINOR 模式）
   - `UFFDIO_WRITEPROTECT`——解除写保护（WP 模式）
3. ioctl → 内核 `mfill_atomic` 分配页、拷贝内容、装 PTE
4. `wake_userfault` 按地址范围唤醒等待者

**防丢唤醒的关键设计**：
- **先入队 → 后查页表**：如果另一线程已 COPY 完页，`must_wait=false` 立即不睡
- **唤醒侧 `smp_mb()`**：先写页表再查 waitqueue，两个屏障配对保证"不可能既错过值变化又错过唤醒"——与 futex 的 A/B 屏障配对是同一思想

---

## 第二章 初始化与注册

```
① userfaultfd(O_CLOEXEC|O_NONBLOCK|UFFD_USER_MODE_ONLY) → fd
   或 open("/dev/userfaultfd") + ioctl(USERFAULTFD_IOC_NEW)
② ioctl(fd, UFFDIO_API, &uffdio_api)   // 协商版本+feature
   └→ cmpxchg(&ctx->features, 0, features)  // 只许一次
③ ioctl(fd, UFFDIO_REGISTER, &uffdio_register)
   range = {start, len}, mode = MISSING | WP | MINOR | RWP
   └→ mmap_write_lock → 遍历 VMA → 置 VM_UFFD_* 标志 → 绑定 ctx
   └→ 返回 ioctls 位掩码（该范围可用哪些操作）
④ 启动 handler 线程：poll + read 循环
```

**三种注册模式（决定"什么时候通知用户态"）**：

| 模式 | VM 标志 | 触发时机 | 解决 ioctl | 典型场景 |
|---|---|---|---|---|
| MISSING | VM_UFFD_MISSING | PTE 为空（页不存在） | COPY / ZEROPAGE / MOVE | QEMU postcopy |
| MINOR | VM_UFFD_MINOR | 页在 page cache 但未映射 PTE | CONTINUE | shmem 共享库按需映射 |
| WP | VM_UFFD_WP | PTE present + !write + 带 uffd 位 | WRITEPROTECT（去 WP） | 写追踪/沙箱 |
| RWP | VM_UFFD_RWP | PTE protnone + uffd 位（任何访问） | RWPROTECT | 工作集追踪（新） |

**`ioctls` 位掩码为什么重要**：告知用户态该范围保证可用哪些操作（hugetlb 无 ZEROPAGE；CONTINUE 只对 MINOR），避免试错。

---

## 第三章 页填充操作详解（内核侧怎么帮用户填）

`mfill_atomic` 是 COPY/ZEROPAGE/CONTINUE/POISON 的公共底座，本质是**内核替用户态执行一次"带数据的缺页处理"**：

| ioctl | 页级操作 | 语义 |
|---|---|---|
| COPY | `alloc_folio → copy_from_user → set_pte_at` | 分配物理页、从用户态源地址拷数据、安装 PTE |
| ZEROPAGE | `set_pte_at(全局共享零页)` | 不分配——映射一个所有进程共享的零页 |
| CONTINUE | `get_folio_noalloc(page cache) → set_pte_at` | 不分配——映射 page cache 中已有的页 |
| POISON | `set_pte_at(PTE_MARKER_POISONED)` | 不填——标记该页"内存中毒"，后续访问收 SIGBUS |
| WRITEPROTECT | `change_protection(设/清 uffd 位)` | 不填——修改 PTE 的写保护位 |
| MOVE | 整体搬移 PTE | 不填——把已映射的页搬到新地址 |

**COPY 的一个关键语义**：MAP_PRIVATE 文件洞直接生成匿名页（不做文件 COW），这是 `do_anonymous_page` 行为的对等【mm/userfaultfd.c:600-617】。

**`-EEXIST` 语义**：目标 PTE 已被并发 fault-in → 用户态应转 `UFFDIO_WAKE` 唤醒等待者（selftest 的标准 retry 模式）。

---

##第四章 与 fork / exec / mremap 的交互（非协作模式）

| 事件 | 触发时机 | 用户态收到什么 | 做什么 |
|---|---|---|---|
| EVENT_FORK | fork 复制 VMA | `uffd_msg.fork.ufd` = 子进程新 uffd 的 fd | 换用新 fd 继续管理子进程的缺页 |
| EVENT_REMAP | mremap 移动 VMA | `uffd_msg.remap.{from,to,len}` | 更新本地地址表，继续服务新位置 |
| EVENT_REMOVE | madvise MADV_REMOVE/DONTNEED | `uffd_msg.remove.{start,end}` | ZEROPAGE 解决后续 fault（VMA 还在） |
| EVENT_UNMAP | munmap 拆除 VMA | `uffd_msg.remove.{start,end}` | 停止对该区域的 COPY（VMA 已不在） |

**设计意图**：manager 监控一个不受控进程（如 JVM 做 GC）时，进程自己 fork/mremap/munmap 会改变地址布局——uffd 通过事件让 manager **同步感知**，`mmap_changing` 计数器在此期间阻塞 COPY 操作（返回 `-EAGAIN`），避免对已变化的地址操作。

---

## 第五章 完整业务流示例：QEMU 实时迁移（postcopy）

![QEMU postcopy](fig-qemu-postcopy.svg)

这是 userfaultfd **最经典、最有说服力的应用**：

**没有 uffd（precopy 模式）**：
- 先把全部内存从源端拷到目标端（可能 TB 级）
- 拷贝期间 guest 在源端继续跑 → 内存持续变
- 反复迭代直到差异收敛 → 停机时间不可控

**有 uffd（postcopy 模式）**：
- 只传 CPU 状态 → guest 立即在目标端恢复运行（停机 ≈ 0）
- guest 第一次访存缺页 → uffd 暂停 vCPU → QEMU migration 线程从源端拉该页 → UFFDIO_COPY → vCPU 醒来继续
- 同时后台批量传页（与缺页响应并行）
- 传输量 = 实际使用的页，冷页永不被传
- **无需修改一行 KVM 内核代码**——纯用户态实现

---

## 第六章 与 futex 的对比

| 维度 | futex | userfaultfd |
|---|---|---|
| 外包什么 | "锁的睡与醒" | "页的缺与填" |
| 快路径（无竞争） | 用户态一条原子指令（CAS） | 无——缺页必进内核 |
| 慢路径 | futex(WAIT/WAKE) 进内核排队 | read 消息 + ioctl 填页 |
| 通信界面 | futex 字 = 用户内存中的 32 位值 | uffd fd + 32 字节消息 |
| 内核做什么 | 哈希桶排队 + schedule 睡眠 + wake_q 唤醒 | 构造消息 + 挂等待队列 + mfill_atomic 填 PTE |
| 安全模型 | 无（普通权限即可用） | 三层：syscall flag / CAP_SYS_PTRACE / sysctl |
| 信号语义 | SIGSEGV + si_code=SEGV_PKUERR | SIGBUS（coredump/内核态 fault 场景） |
| 跨进程 | PROCESS_SHARED（key 用 inode/mm） | 创建时绑定 mm；fork 事件传递新 fd |
| 关联性 | **共同设计哲学**：内核负责检测事件，用户态负责处理策略 | ← 同左 |

---

## 第七章 安全模型

三层门控：

1. **syscall 层**：`UFFD_USER_MODE_ONLY` 标志 → 只拦用户态 fault（始终允许）；拦内核态 fault 需 `CAP_SYS_PTRACE` 或 sysctl 开启
2. **feature 层**：EVENT_FORK 也需 `CAP_SYS_PTRACE`（fork 事件等效 ptrace）
3. **/dev/userfaultfd**：文件权限门控（有权限者不受 sysctl 限制）

**为什么限制**：能拦内核态 fault 的 uffd 历史上是内核利用利器（与 FOLL_COPY 类路径交互制造 UAF），故默认只许拦用户态 fault。

---

## 第八章 用户态用法速查

```c
// ① 打开
int uffd = syscall(__NR_userfaultfd, O_CLOEXEC|O_NONBLOCK|UFFD_USER_MODE_ONLY);
// 或 int uffd = open("/dev/userfaultfd", O_RDWR);

// ② API 协商
struct uffdio_api api = { .api = UFFD_API, .features = UFFD_FEATURE_EVENT_FORK };
ioctl(uffd, UFFDIO_API, &api);  // 返回实际支持的 features

// ③ 注册
struct uffdio_register reg = { .range = {addr, len}, .mode = UFFDIO_REGISTER_MODE_MISSING };
ioctl(uffd, UFFDIO_REGISTER, &reg);
uint64_t available_ioctls = reg.ioctls;  // 该范围保证可用的操作集

// ④ handler 循环
struct pollfd pfd = { .fd = uffd, .events = POLLIN };
for (;;) {
    poll(&pfd, 1, -1);
    struct uffd_msg msg;
    read(uffd, &msg, sizeof(msg));
    if (msg.event == UFFD_EVENT_PAGEFAULT) {
        // ⑤ 解决
        struct uffdio_copy copy = {
            .dst = msg.arg.pagefault.address & ~(page_size-1),
            .src = src_addr + offset,
            .len = page_size, .mode = 0
        };
        ioctl(uffd, UFFDIO_COPY, &copy);
        // -EEXIST → 并发已解决，转 UFFDIO_WAKE
    }
}
```

---

## 三句话总结

1. **userfaultfd = 把 `do_fault` 的"分配并映射页"这半程外包给用户态**，内核只保留"检测缺页、挂起线程、投递消息、验证安装"的仲裁权
2. **数据面全走 waitqueue 复用**（四个队列 + 栈上等待节点），零额外分配；缺页线程与 manager 以 `smp_mb + seqcount` 防丢唤醒——与 futex 的屏障配对是同一思想
3. **原子性靠页表锁内互斥**（安装 PTE 与缺页重检都在 PT 锁下），安全性靠三层门控，演进性靠 feature/ioctls 位掩码协商而非版本号

---

## 附录：源码证据索引

| 主题 | 文件:行号 |
|---|---|
| syscall 入口 | mm/userfaultfd.c:4796 |
| /dev/userfaultfd | mm/userfaultfd.c:4804 |
| UAPI 全量 | include/uapi/linux/userfaultfd.h |
| ctx 数据结构 | include/linux/userfaultfd_k.h:39-82 |
| handle_userfault | mm/userfaultfd.c:2781-2958 |
| arm64 缺页入口 | arch/arm64/mm/fault.c:611 |
| VM_FAULT_RETRY 重跑 | arch/arm64/mm/fault.c:776-779 |
| mfill_atomic（COPY/CONTINUE/POISON 底座） | mm/userfaultfd.c:934-1006 |
| PTE 安装 | mm/userfaultfd.c:329-400 |
| 唤醒机制 | mm/userfaultfd.c:2466-2504, 3590-3643 |
| fork 事件 | mm/userfaultfd.c:3035-3110 |
| 官方文档 | Documentation/admin-guide/mm/userfaultfd.rst（687 行） |
| selftests | tools/testing/selftests/mm/uffd-common.c |
