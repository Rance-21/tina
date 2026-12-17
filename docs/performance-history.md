# Tina Server 运行机制与历史优化演进全录

这份文档只讲 **Tina 的 Server 端**，分上下两篇：

- **上篇**以 `remote_ide` 分支的最终提交 `48b257a`（2026-11-28）为准，按程序真正的运行顺序，从启动、`socket`/`bind`/`listen` 开始，一路讲到接收连接、收包解码、缓存查询、任务分发、Worker 干活、响应回投、编码 `writev` 发出去，最后到资源回收和优雅停机。中间经过的每一个服务端模块、每一条分支路径、每一个核心结构体的字节级内存布局，都会尽量讲透、讲白。
- **下篇**按时间顺序，把从 2026-09-26 第一次提交 `9b987aa` 到 2026-11-28 `48b257a` 的全部 123 次提交、36 份 Agent 历史对话和压测记录串起来：当初怎么写的、遇到了什么现象、怎么排查的、改完提了多少，以及哪些方案试完翻车回滚了、哪些直觉后来被证明是错的。

---

## 先认识一下跑在什么硬件上

Tina 后期的绑核、缓存行对齐、削减系统调用，都和宿主机 **Intel Core i9-14900HX** 的物理脾气直接挂钩：

- **24 颗物理核 = 8 颗大核（P-core）+ 16 颗小核（E-core）**，共 32 个逻辑核（`0–31`），单插槽单 NUMA 节点，15.7 GiB 内存，Fedora Linux（内核 `7.3.4-300.fc45`）。
- **大核 P-core（逻辑核 `0–15`，带超线程）**：配对是 `(0,1), (2,3), (4,5), (6,7), (8,9), (10,11), (12,13), (14,15)`。单核最高睿频 5.6–5.8 GHz，私有 **48 KB L1 数据缓存（L1d）**、**32 KB L1 指令缓存（L1i）**、**2 MB 私有 L2**，还有一块专门缓存译码结果的 **µop Cache（DSB）**。
  - *它的软肋*：L1 指令缓存只有 32 KB。只要频繁进出内核跑环回 TCP 协议栈（光内核网络代码就要占 15–25 KB），L1i 就会被冲掉一大半。
- **小核 E-core（逻辑核 `16–31`，没有超线程）**：最高 4.1 GHz，私有 **64 KB L1i**（比大核还大一倍），但**没有 µop Cache（没有 DSB）**；每 4 颗小核共用 **4 MB L2**（`16–19` 一簇，`20–23` 一簇，以此类推）。
  - *它的软肋*：因为没有 DSB，一旦高频系统调用把 64 KB L1i 洗掉，重新取指令就得走完整的 x86 译码流水线，非常吃亏。
- **共享 L3（36 MB，缓存行 64 字节）**：大核与小核之间、不同小核簇之间同步数据，都得走环形总线（Ring Bus）过共享 L3。如果两个核反复改写落在同一条 64 字节缓存行里的不同变量，就会触发缓存行来回踢飞（伪共享 / False Sharing）。
- **一个很要命的硬件安全补丁（RFDS / `VERW`）**：因为 14900HX 是大小核混合处理器，Linux 内核为了防 RFDS 漏洞，**每次系统调用从内核态返回用户态，都会执行一条 `VERW` 微码指令清空寄存器文件**——而且连大核也一并执行。所以多打一次没必要的系统调用，不只多一次进出内核，还会额外挨一记流水线清零的闷棍。
- **磁盘特征**：`/home` 在 **LUKS 加密 + Btrfs** 上面，`fsync` 延迟有两副面孔——磁盘清闲时 P50 约 `3.8–4.5 ms`，撞上 Btrfs 后台回收或 SSD 写缓存满时会跳到 `9.5–10.9 ms`。

**Tina 默认的核分配（4P + 8E）**：
- **4 个 I/O 线程**：钉在 4 颗大核的偶数逻辑核 **`{0, 2, 4, 8}`** 上（压测前可以把它们的超线程兄弟核 `{1, 3, 5, 9}` 下线，让每个 I/O 线程独享一整颗大核）；
- **8 个同构 Worker 线程**：钉在 8 颗物理小核 **`{16, 17, 18, 19, 20, 21, 22, 23}`** 上，刚好横跨两簇 L2；
- **Acceptor 主线程和异步日志线程**：共享 `{16..23}` 小核集合，不去打扰跑在 `{0, 2, 4, 8}` 上的 4 个 I/O 线程；
- 剩下的大核 `{6, 10, 12, 14}` 和小核 `{24..31}` 留给操作系统和压测客户端，互不打架。

---

## Server 端全链路总览图

```text
  ./tina server [port] [options]
       │
       ▼
  [第 1 章: 启动与监听] main() -> ServerConfig::validate() -> rpc::run_server()
       ├─ 1. StopSignals: 抢在所有子线程之前屏蔽 SIGINT/SIGTERM，创建 signalfd
       ├─ 2. 拓扑校验 + 主线程绑到小核 {16..23} -> 初始化 spdlog 异步日志（继承小核掩码）
       ├─ 3. 预打开 ~/projects 目录句柄 workspace_root_fd
       ├─ 4. Socket::listen_tcp(): 双栈 AF_INET6(IPV6_V6ONLY=0) + SOCK_CLOEXEC -> bind() -> listen(128)
       ├─ 5. 构造 KvState -> deque<IoSlotContext> -> EventLoopThreadPool(4P) -> WorkerPool(8E)
       └─ 6. run_on_io_threads() 同步屏障: 挂无锁完成栈回调 + 启动 4×DirWatcher + 0号核启动 16分片 FileWatcher
       │
       ▼
  [第 2 章: 连接建立] Acceptor 主线程 (E-core 16..23)
       accept_until_stop(): epoll_wait(listener, signalfd)
       ├─ 看到 signalfd -> 优先退出进入停机
       └─ 看到 listener 可读 -> 最多 32 次 accept4(NONBLOCK|CLOEXEC) + setsockopt(TCP_NODELAY=1)
          └─ 轮流 post_accepted_socket() (16B 闭包) -> 交给对应 P-core 的 IoConnections::register_conn()
       │
       ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                     4 个 P-core I/O 线程 ({0, 2, 4, 8})，每条连接终身归属一个线程                  │
│                                                                                                 │
│  [第 2 章: 事件循环] Epoll::wait(-1) (EpollEvent 与内核 epoll_event 布局完全一样，零拷贝)          │
│    ├─ wake_fd_ 可读 ─► drain_wakeup() (读一次就归零)                                             │
│    │                   ├─ 先跑 on_wake_(): drain_worker_responses() (XCHG 摘无锁栈 + 合批写回)    │
│    │                   └─ 若 has_tasks_ 为 true，才加锁 swap 执行控制面任务                       │
│    └─ 普通连接 fd ──► 把回调移到栈上执行 (running_slot_ 保护自注销) -> handle_connection_event()   │
│                                                                                                 │
│  [第 3 章: 收包解码]  ├─ 挂起 SubmitBatchGuard (合并本轮所有 Worker 唤醒)                         │
│                       ├─ Connection::read_requests() (最多 8 轮 recv 直写 net::Buffer)            │
│                       └─ decode_frame() 校验 17B 大端头 -> 返回零拷贝 FrameView                   │
│                                                                                                 │
│  [第 4 章: 内联与缓存] ├─ try_prepare_inline():                                                   │
│                       │    • ping / close_dir / terminal_input / 参数报错 -> 原地拼好响应         │
│                       │    • read_file / list_dir -> 先查 L1 WorkspaceHotCache (2路64B桶,         │
│                       │        Bit 0 标记零原子 borrow Pin，失效项进 deferred_)                   │
│                       │      -> L1 没中再查 L2 ShardedLruCache (32分片无锁桶链 + Bit 62 CLOCK)    │
│                       │    • 命中 -> enqueue_inline_response() + DirWatcher::watch/unwatch        │
│                                                                                                 │
│  [第 5 章: 慢路径分发] ├─ 未命中 / 慢方法:                                                        │
│                       │    reserve_worker_request(pending_<64) -> slot.acquire_task() (无锁池)    │
│                       │    -> Dispatcher::try_submit(): 错峰游标挑最轻核 -> fetch_add(1) 占坑     │
│                       │       -> 复查 stopping_ -> 8B 闭包 [ctx] 写入 SpscQueue[wid][io_id]       │
│                       │       -> 只在私有 waiting_wake_mask 里置 1 个 bit                         │
│                       ├─ ~SubmitBatchGuard(): 若 mask!=0，立 1 次 seq_cst 栅栏，只唤醒真睡着的核   │
│                                                                                                 │
│  [第 7 章: 编码发送]  ├─ flush_output(): FrameSendQueue::write() (iovec[64] 一次 writev 发多帧,   │
│                       │    47B头+短负载合体, 短写就早退) + promote_borrowed() (EAGAIN 升级借用)    │
│                       ├─ rearm_or_close(): 只有掩码真变了才 epoll_ctl (稳态 0 次!)                │
│                       └─ hot_cache.end_batch(): 安全释放本轮失效的 L1 Pin                         │
└─────────────────────────────────────────┬────────────────────────────────▲──────────────────────┘
                                          │ 8×4 = 32 条 SpscQueue          │ 侵入式无锁 MPSC 栈
                                          │ (每条 128 槽×64B = 8 KB)       │ (completed_head_)
                                          ▼                                │
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│                         8 个同构 E-core Worker 线程 ({16..23})                                   │
│                                                                                                 │
│  [第 6 章: 业务执行] worker_loop(): 用 lane_cursor 轮询 4 条 SPSC -> execute_task()              │
│    ├─ read_file 未命中 : Ghost 64槽二次准入 -> openat / fstat / pread(resize_and_overwrite)      │
│    │    ├─ 准入回填    : 16分片 FileWatcher(/proc/self/fd) + fstatat 复核 + put_file(两轮 CLOCK)  │
│    │    └─ 一次性冷扫  : 跳过缓存与 inotify，仅 fstat(fd) 复核直接回传 16B头+切片 (5次 syscall)    │
│    ├─ list_dir 未命中  : openat / fdopendir / readdir -> 排序单遍预编码成线缆字节流并缓存          │
│    ├─ write_file       : 64路路径锁 -> 双次 fstatat 版本检查 -> 临时文件 fsync + renameat -> 回填 │
│    ├─ list_projects    : 读 ~/projects 一级子目录排序编码                                         │
│    ├─ kv_set/get/del   : 加 KvState::mutex 读写 unordered_map                                    │
│    ├─ git_status/diff/log: 双 pipe2 + fork + poll，零分配 argv(跨分支原地左移补'\0') + 单遍直编   │
│    ├─ terminal_state/tab : forkpty 启停 Bash / ANSI 光标模拟器做 Tab 补全                         │
│    └─ 原地改成 Kind::response -> complete_from_worker(ctx) 无锁 CAS 压栈通知原 I/O 线程           │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

# 【上篇】最终版本（`remote_ide` `48b257a`）Server 端全链路与全模块详解

---

## 第 1 章：启动、配置、信号、绑核与 `socket`/`bind`/`listen`

这一章讲服务端从 `main()` 进来，一直到监听端口就绪、12 个工作线程（4 I/O + 8 Worker）全部跑起来为止，每一步按什么顺序做、为什么要这个顺序。

涉及模块：`src/main.cppm`、`src/runtime/config.cppm`、`src/runtime/cpu_affinity.cppm`、`src/runtime/log.cppm`、`src/service/file.cppm`、`src/net/socket.cppm`、`src/rpc/server.cppm`、`src/rpc/connection_context.cppm`。

### 1.1 `main()` 与参数检查（`src/main.cppm`、`src/runtime/config.cppm`）

运行 `./tina server ...` 时，`main()` 把整个执行体包在 `try/catch (const std::exception &)` 里，识别出 `"server"` 子命令后分三步走：

1. **解析参数（`parse_server_args()`）**：
   - 默认端口 `"3490"`，既可以位置参数传 `./tina server 3490`，也可以用 `--port 3490`（内部靠 `port_set` 防止传两次）；
   - `--queue-capacity <n>`：改 `config.queue_cap`（默认 `128`，即每条 SPSC 通道 128 个槽，8×4×128 = `4096` 个槽）；
   - `--io-cpus <list>`：改 I/O 线程核列表（默认 `{0, 2, 4, 8}`）；
   - `--worker-cpus <list>`：改 Worker 线程核列表（默认 `{16, 17, 18, 19, 20, 21, 22, 23}`）；
   - `--no-affinity`：关掉硬件拓扑检查和绑核（换一台普通机器或在受限容器里跑时用）。
2. **数值校验（`ServerConfig::validate()`）**：
   - `io_cpus` 和 `worker_cpus` 都不能为空；
   - `queue_cap` 必须 `>= 2` 且是 2 的幂（用 `(queue_cap & (queue_cap - 1)) == 0` 判定，这样后面环形队列取模全部能变成按位与 `& mask_`）；
   - 把 `io_cpus` 和 `worker_cpus` 拼成一个数组排序，用 `std::ranges::adjacent_find` 检查，只要出现任意重复 CPU 编号就抛异常报错。
3. **启动与收尾**：调用 `rpc::run_server(port, std::move(config))`；等服务端优雅退出返回后，调用 `runtime::log::shutdown()` 把异步日志队列里最后几条日志刷到磁盘再退出。

### 1.2 第一件大事：先于一切线程屏蔽退出信号（`StopSignals`，`src/rpc/server.cppm`）

`rpc::run_server()` 进来后，**抢在初始化日志和拉起任何线程之前**，先在栈上构造 `StopSignals signals`：
1. 把 `SIGINT`（Ctrl+C）和 `SIGTERM`（`kill`）加入信号集 `mask_`；
2. 调 `::pthread_sigmask(SIG_BLOCK, &mask_, &previous_mask_)` 把当前主线程的这两个信号屏蔽掉，并记住原来的掩码；
3. 调 `::signalfd(-1, &mask_, SFD_NONBLOCK | SFD_CLOEXEC)` 创建一个文件描述符 `fd_`。如果创建失败，先还原 `previous_mask_` 再抛异常。

**为什么要这么早做？**
- Linux 里新创建的线程会继承父线程的信号屏蔽掩码。只要在一切子线程之前屏蔽了 `SIGINT`/`SIGTERM`，后面 `spdlog` 后台线程、4 个 I/O 线程、8 个 Worker 线程都会自动继承屏蔽，收到退出信号时内核就不会随机挑一个子线程把进程干掉，而是稳稳把信号变成 `signalfd` 可读事件交给 Acceptor 处理。
- 同时彻底避开了传统信号回调的两大坑：在异步信号处理函数里调 `malloc`/加锁可能死锁；以及信号打断系统调用产生 `EINTR`（尤其多线程里 `close(fd)` 返回 `EINTR` 时绝对不能重试，因为 fd 可能已经被内核回收并分配给了另一个线程的新连接，重试会把别人的连接关掉）。

### 1.3 硬件拓扑校验、主线程绑核与异步日志初始化（`cpu_affinity.cppm`、`log.cppm`）

如果开启了 `enable_cpu_affinity`，在初始化日志之前紧接着做两件事：

1. **三步硬件拓扑校验（`validate_topology(io_cpus, worker_cpus)`）**：
   - **解析列表（`parse_cpu_list`）**：支持逗号和横杠区间（如 `"0,2,4-7"`），用 `std::from_chars` 严格解析纯数字（拒绝 `"16abc"`），排序去重。
   - **第一步（核是否真的可用）**：读 `/sys/devices/system/cpu/online` 拿到系统在线核，再调 `::sched_getaffinity(0, ...)` 拿到受 `taskset`/cgroup 限制的进程可用核。`io_cpus` 和 `worker_cpus` 里的每个核必须 `< CPU_SETSIZE`、必须在线、必须在进程允许范围内，否则直接抛异常拒绝启动。
   - **第二步（禁止两个线程挤同一颗物理核的超线程）**：把全部已分配核合并成 `assigned`，逐个读取 `/sys/devices/system/cpu/cpu<N>/topology/thread_siblings_list`（比如 P-core 0 写着 `"0-1"`，E-core 16 写着 `"16"`）。如果发现某核的兄弟核 `sib != cpu` 也在 `assigned` 里，直接抛异常拒绝启动。
   - **第三步（检查 I/O 核的兄弟核是否还在线）**：如果 `{0, 2, 4, 8}` 对应的兄弟核 `{1, 3, 5, 9}` 还在线，往 `warnings` 里记一条提醒，建议压测前跑 `sudo ./scripts/smt_ctl.sh offline`（这个脚本不要求 Tina 自己提权，下线前会先复核兄弟配对并把原状态写进 `/tmp/tina_smt_siblings.state`，恢复时严格按原值 `0/1` 写回）。
2. **把主线程绑到 E-core 集合 `{16..23}`，再启动 `spdlog`**：
   - 调用 `pin_thread_to_cpus(config.worker_cpus)`，执行 `::pthread_setaffinity_np` 后立刻调 `::pthread_getaffinity_np` 用 `CPU_EQUAL` 回读核验，确认绑定真的生效；
   - 然后才调 `runtime::log::init()`：经 `std::call_once` 启动 `spdlog` 异步线程池（8192 条队列 + 1 个后台写线程），挂上彩色控制台和 10 MB × 3 轮转文件双输出，满队策略 `block`，`error` 级别自动刷盘。
   - **顺带得到的好处**：`spdlog` 后台刷盘线程是从主线程生出来的，自然继承了 `{16..23}` 核掩码，写日志刷盘绝对不会跑到 `{0, 2, 4, 8}` 去打扰 P-core I/O 线程！

### 1.4 预打开工作区根目录与 `socket` → `bind` → `listen`（`file.cppm`、`socket.cppm`）

1. **预打开工作区根目录（`service::file::init_workspace_root()`）**：
   - 取环境变量 `HOME`，去掉末尾多余的 `'/'`，拼成 `$HOME/projects`（检查 `< PATH_MAX`），调 `::open(root, O_RDONLY | O_DIRECTORY | O_CLOEXEC)` 打开目录句柄，交给函数内 `static ScopedFd holder` 管着，并把 fd 存到 `detail::workspace_root_fd`。
   - `workspace_root_fd` 初始哨兵值为 `-2`，如果单独跑单元测试没调过 `init_workspace_root()`，首次调 `workspace_root_fd()` 会自动懒打开；服务端启动后已经打开了，热路径走 `if (detail::workspace_root_fd != -2) [[likely]]` 直接返回这个整数 fd。后面所有文件/目录/监听/Git 操作都以它为起点走 `openat`/`fstatat`/`renameat`/`unlinkat`，不用每次拼绝对路径，也不用让内核每次从 `/` 一路往下找。
2. **创建监听套接字（`net::Socket::listen_tcp(port)`）**：
   - 调 `::getaddrinfo(nullptr, port, {AF_UNSPEC, SOCK_STREAM, AI_PASSIVE}, &results)` 拿到本地可绑地址；
   - **先 IPv6、后 IPv4 的双层循环**：外层固定先试 `AF_INET6`，都不行才退回 `AF_INET`（不赌 `getaddrinfo` 的返回顺序，防止先绑了 IPv4 漏掉 IPv6 连接）：
     1. **`::socket(p->ai_family, p->ai_socktype | SOCK_CLOEXEC, p->ai_protocol)`**：必须带上 `SOCK_CLOEXEC`，这样后面 Worker `forkpty()` 拉起 Bash 或 `fork()` 跑 Git 时，子进程一 `exec` 内核就会自动关掉继承去的监听 fd，不会占着端口不放；
     2. **`::setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof(yes))`**：重启服务端时能立刻重用 `TIME_WAIT` 端口；
     3. **显式开启双栈（`AF_INET6` 时）**：设 `IPV6_V6ONLY = 0`，不管系统默认配置是什么，都让同一个 IPv6 监听口同时接 IPv6 和 IPv4（如 `127.0.0.1`）连接；如果内核不支持则关 fd 回退到外层下一轮 `AF_INET`；
     4. **`::bind(fd, p->ai_addr, p->ai_addrlen)`** 绑定端口；
     5. **`::listen(fd, 128)`** 开启监听队列（backlog = 128）；
   - 成功后调用 `listener->set_non_blocking()`（`F_GETFL` → `F_SETFL | O_NONBLOCK`）把监听 fd 设为非阻塞；
   - 建一个 `net::Epoll accept_epoll`，把 `listener` 和 `signals.fd()` 都以 `EpollInterest::read` 注册进去。
   - 另外，`src/net/socket.cppm` 文件加载时会一次性静默执行 `::signal(SIGPIPE, SIG_IGN)`，因为后面发的 `::writev()` 没有 `MSG_NOSIGNAL` 标志，如果不忽略 `SIGPIPE`，往对端已经 RST 的连接一写就会把整个进程打崩。

### 1.5 拉起线程池、先验绑核细节与 `IoSlotContext` 完整内存布局

监听准备好后，`run_server()` 在栈上按顺序声明了四个核心对象：
```cpp
detail::KvState kv;
std::deque<detail::IoSlotContext> slots;
net::EventLoopThreadPool io_pool(config.io_threads_cnt(), io_cpu_span);
runtime::WorkerPool workers(config);
for (std::size_t i = 0; i < config.io_threads_cnt(); ++i)
    slots.emplace_back(io_pool.loop_at(i), workers, kv, i);
```

- **为什么按这个顺序声明？** C++ 局部对象按相反顺序析构：退出或抛异常时，一定先析构 `workers`（join 完 8 个 Worker）→ 再析构 `io_pool`（join 完 4 个 I/O 线程）→ 最后才析构 `slots` 和 `kv`。线程都退光了才会释放 `slots` 和 `kv`，所以 `IoSlotContext` 里可以放心地存裸引用 `loop`、`workers`、`kv`，完全不需要 `shared_ptr` 计数。而 `slots` 用 `std::deque` 而不是 `std::vector`，是因为 `deque` 尾插不会搬移已有元素的地址，构造时注册进去的 `&slot` 引用终身有效。
- **两类线程池如何先验绑核（`affinity::start_threads`）**：
  1. 主线程在栈上建好 `std::latch ready(count)` 和 `std::vector<Startup> startup`，**先 `startup.reserve(count)`**（因为要把每个元素的地址 `&args` 传给 `pthread_create`，不能扩容搬家）；
  2. 每拉起一个线程，先用 RAII 类 `ScopedThreadAttr` 调 `::pthread_attr_setaffinity_np` 把目标 CPU 写进线程属性，再 `::pthread_create`。这样线程从跑第一条指令起就在目标物理核上，不会先在别的核上跑两步再搬家弄脏缓存；
  3. 线程刚进入口函数 `enter()`：先把 `work` 闭包和编号 `index` 拷到自己栈上 → 调 `pin_thread_to_cpu()` 回读验证核掩码（有异常记进 `args.error`）→ `args.ready.count_down()` → 之后不再碰 `startup` 数组，安心跑自己的循环（I/O 线程跑 `loops_[i]->run()`，Worker 线程先记 `thread_local t_current_worker_id = id` 再跑 `worker_loop(id)`）；
  4. 如果中途某个 `pthread_create` 失败，`catch` 里会调 `ready.arrive_and_wait(count - threads.size())` 补齐没创建的份、等已经跑起来的线程拷完参数再向上抛异常，外层线程池构造函数 `catch` 会立刻 `shutdown()` 回收已建好的线程。

#### `IoSlotContext` 完整内存布局（`src/rpc/connection_context.cppm`）

4 个 I/O 线程各有一个 `IoSlotContext`，它故意把「启动后只读」「跨核写热点」「本线程私有」三类东西隔在三条不同的 64 字节缓存行边界上：

```text
IoSlotContext (alignas(64)):
┌────────────────────────────────────────────────────────────────────────────┐
│ Cache Line 0 (偏移 0..63B) —— 启动后只读，P-core 和 E-core 共享不失效        │
│   [ 0.. 7] net::EventLoop &loop            (8B)                            │
│   [ 8..15] runtime::WorkerPool &workers    (8B)                            │
│   [16..23] KvState &kv                     (8B)                            │
│   [24..31] const std::size_t io_id         (8B)                            │
│   [32..63] padding                         (32B)                           │
├────────────────────────────────────────────────────────────────────────────┤
│ Cache Line 1 (偏移 64..127B, alignas(64)) —— 跨核热点：Worker 回投完成栈顶   │
│   [64..71] std::atomic<RpcTaskContext *> completed_head_{nullptr} (8B)     │
│   [72..127] padding                        (56B)                           │
├────────────────────────────────────────────────────────────────────────────┤
│ Cache Line 2+ (偏移 128B 起, alignas(64)) —— 纯本 I/O 线程高频读写区        │
│   server::TerminalManager terminal_mgr     (按值内嵌，必须排在 connections前)│
│   rpc::IoConnections connections           (按值持有全部 Connection)         │
│   Frame inline_response                    (96B，跨请求复用不反复分配堆内存) │
│   service::WorkspaceHotCache hot_cache     (L1 热表: 128KB目录 + 16KB文件)   │
│   service::DirWatcher watcher              (按值内嵌，独占一个 inotify fd)   │
│   std::vector<unique_ptr<RpcTaskContext>> task_pool_ (预留1024，构造预热64个)│
└────────────────────────────────────────────────────────────────────────────┘
```

- 为什么 `terminal_mgr` 一定要写在 `connections` 前面？因为析构顺序反过来，`connections` 析构关连接时会调断连回调 `terminal_mgr.close_for_connection(fd)`，这样能保证当时 `terminal_mgr` 还活着。
- 为什么 `completed_head_` 要自己占一条 64B 缓存行？8 个 E-core 干完活会疯狂 CAS 改 `completed_head_`；如果不隔开，I/O 线程每次查连接表、借任务池、读 `hot_cache` 都会跟它互相把缓存行踢失效。

#### 最后一步启动屏障：`run_on_io_threads()`
4 个 `IoSlotContext` 建好后，主线程通过 `run_on_io_threads()` 给每个 I/O 线程各发一个 `packaged_task` 并 `future.get()` 等全部跑完（如果中途抛异常也会等完已经发出去的任务，防止栈上 lambda 引用悬空），在每个 I/O 线程自己内部完成挂接：
1. `slot.loop.set_wake_handler([&slot]() noexcept { detail::drain_worker_responses(slot); })`；
2. `slot.watcher.start()`：创建本线程自己的非阻塞 `inotify` fd 注册到本线程 `epoll`；
3. 仅 0 号 I/O 线程调 `service::global_file_watcher().start(slot.loop)`：创建 **16 个分片 `inotify` fd** 挂在 0 号 I/O 线程上，并往全局 `WorkspaceCache` 注册淘汰回调 `unwatch_if_uncached`。

打完启动日志，主线程正式进入 `accept_until_stop()`，开始接客！

---
## 第 2 章：连接建立、事件循环与连接管理

这一章讲一条新的 TCP 连接怎么被 Acceptor 接进来、怎么交到指定的 P-core `EventLoop` 手里、以及 `Epoll`、`EventLoop` 和 `IoConnections` 的内部结构和运行规则。

涉及模块：`src/rpc/server.cppm`、`src/net/socket.cppm`、`src/net/epoll.cppm`、`src/net/event_loop.cppm`、`src/net/event_loop_thread_pool.cppm`、`src/rpc/connection.cppm`、`src/rpc/connection_handler.cppm`。

### 2.1 Acceptor 接连接：`accept_until_stop()`

Acceptor 主线程死循环阻塞在 `accept_epoll.wait()` 上，只关心 `listener` 和 `signals.fd()` 两个 fd：
1. **停机信号永远优先**：遍历 `wait()` 返回的事件时，只要看到 `event.fd == signals.fd()`，马上调 `signals.consume()` 读走 `signalfd_siginfo` 并 `return` 退出循环；看到 `listener` 事件先记在局部变量 `listener_event` 里，等整批事件扫完再处理——这样就算内核把 `listener` 排在前面、把 `signalfd` 排在后面，停机信号也不会被新连接抢跑。
2. **最多连抽 32 条新连接**：如果 `listener` 出错或挂断直接抛异常；可读的话跑 `for (int i = 0; i < 32; ++i)` 调 `listener.try_accept()`：
   - 底层调 `::accept4(fd_, nullptr, nullptr, SOCK_NONBLOCK | SOCK_CLOEXEC)`，一步拿到非阻塞且带 `CLOEXEC` 的新 socket；
   - 只要 `client_fd >= 0`，马上执行 **`::setsockopt(client_fd, IPPROTO_TCP, TCP_NODELAY, &one, sizeof(one))`** 关掉 Nagle 算法（高频小包已经在用户态靠 `FrameSendQueue + writev` 合并发了，关 Nagle 可以防止小包或刚过 MSS 的小尾巴撞上 40 ms Delayed ACK）；
   - `EINTR` 自动重试；`EAGAIN` / `EWOULDBLOCK` 说明全连接队列抽空了，返回 `nullopt` 跳出本轮循环。
3. **轮流投递给 4 个 I/O 线程**：按 `next_io = (next_io + 1) % slots.size()` 轮流调用 `post_accepted_socket(std::move(*client), slots[next_io])`，把新 `Socket` 装进一个 16 字节闭包 `[socket = std::move(socket), &slot]`（能直接放进 `std::move_only_function` 的 24B 栈内小缓冲，不触发堆分配）发给目标 `EventLoop::post_task()`。Acceptor 自己绝不碰任何 I/O 线程的连接表和 `epoll`。

### 2.2 `Epoll` 与零拷贝 `EpollEvent` 内存布局（`src/net/epoll.cppm`）

`net::Epoll` 底层是 `::epoll_create1(EPOLL_CLOEXEC)`，默认预分配 `events_` 256 个槽。关注掩码 `EpollInterest` 只有 `read (EPOLLIN)`、`write (EPOLLOUT)`、`peer_closed (EPOLLRDHUP)` 三个水平触发（LT）标志（没有 `EPOLLONESHOT`，也没有 `EPOLLET`）。

为了既不把 `<sys/epoll.h>` 暴露给其他 C++23 模块，又省掉每次 `epoll_wait` 返回后把内核数组再拷贝翻译一遍的麻烦，`EpollEvent` 直接把内存布局对齐得跟 Linux 内核 `struct epoll_event` 一模一样：

```text
x86-64 下（内核 epoll_event 带 packed，共 12 字节）:
  偏移 [ 0.. 3] uint32_t events  (4B)  <-- 对应 epoll_event::events
  偏移 [ 4.. 7] int      fd      (4B)  <-- 对应 epoll_event::data.fd
  偏移 [ 8..11] uint32_t pad_    (4B)  <-- 对应 epoll_event::data.u64 高 32 位

非 x86-64 下（如 ARM64，按 8 字节对齐，共 16 字节）:
  偏移 [ 0.. 3] uint32_t events  (4B)
  偏移 [ 4.. 7] uint32_t pad0_   (4B)
  偏移 [ 8..11] int      fd      (4B)
  偏移 [12..15] uint32_t pad_    (4B)
```
代码用 4 条 `static_assert` 在编译期核对 `sizeof`、`alignof`、`offsetof(events)` 和 `offsetof(fd)`。`wait(-1)` 直接把 `events_.data()` 传给 `::epoll_wait()`，遇 `EINTR` 自动重试，返回 `std::span<const EpollEvent>` 给上层遍历。

### 2.3 `EventLoop` 内存布局与主循环规则（`src/net/event_loop.cppm`）

每个 P-core I/O 线程跑一个 `EventLoop`。构造时先创建 `wake_fd_ = ::eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC)` 并以 `read` 挂进 `epoll_`，给 `tasks_` 预留 64 个槽。它的内存结构把「本线程私有的」和「别的线程会来抢锁的」用 `alignas(64)` 劈成两半：

```text
net::EventLoop 内存布局:
┌────────────────────────────────────────────────────────────────────────────┐
│ 前半段 —— 只有本 I/O 线程自己读写的私有区                                   │
│   Epoll epoll_                                                             │
│   int wake_fd_                                                             │
│   bool stopping_{false}          <-- 普通 bool，不加锁也不用原子！           │
│   unordered_map<int, Handler> event_handlers_  <-- 直接按值存回调           │
│   Handler *running_slot_{nullptr} <-- 记录当前正在跑的回调槽位地址           │
│   WakeHandler on_wake_           <-- 绑定了无锁完成栈排空函数               │
├────────────────────────────────────────────────────────────────────────────┤
│ 后半段 (alignas(64) 独立缓存行起) —— 别的线程 post_task 会来写的控制面队列   │
│   std::atomic<bool> has_tasks_{false}  <-- 没控制任务时直接免锁跳过 mutex_  │
│   std::mutex mutex_                                                        │
│   std::vector<Task> tasks_       <-- 预留 64 槽，和栈上 pending 互换零分配  │
└────────────────────────────────────────────────────────────────────────────┘
```

主循环 `run()` 里先在栈上建一个 `std::vector<Task> pending`（同样 `reserve(64)`），只要 `!stopping_` 就反复 `epoll_.wait(-1)`，收到事件按两条路走：

1. **路一：`event.fd == wake_fd_`（跨线程唤醒）**：
   - **第一步：`drain_wakeup()` 只 `::read()` 一次就返回**。普通 `eventfd`（没开 `EFD_SEMAPHORE`）只要成功读出 8 字节，内核计数器就会自动归零，没必要像老代码那样循环读到 `EAGAIN` 白多打一次系统调用。
   - **第二步：先调 `on_wake_()` 排空无锁完成栈**（即 `drain_worker_responses(slot)`，第 7 章细讲）。稳态高吞吐下，99% 的唤醒都是 Worker 回包触发的，全程无锁。
   - **第三步：看 `if (has_tasks_.load(acquire))`**。只有其他线程真的调过 `post_task()`（比如 Acceptor 塞了新连接、DirWatcher 回调、或者停机），才进 `run_pending_tasks(pending)`；平时直接跳过，连 `mutex_` 都不碰。
   - **第四步（真有控制任务时）**：锁住 `mutex_` → `pending.swap(tasks_)` 把两个 `vector` 内部指针一换 → `has_tasks_.store(false, relaxed)` → **立刻解锁** → 在锁外逐个跑 `pending` 里的任务（单条 `try/catch` 隔离异常）→ `pending.clear()` 保留堆容量等下次复用。
   - 对应的发送端 `post_task(task)` 也很简单：锁内记 `empty = tasks_.empty()`，把任务 `push_back`，`has_tasks_.store(true, release)`；**解锁后只有 `empty == true`（从空变非空）才调 `wakeup()` 写 8 字节 `1` 进 `wake_fd_`**，这样连续塞多个控制任务只会唤醒一次。
   - **停机为什么不用原子变量？** `EventLoop::stop()` 直接调 `post_task([this] { stopping_ = true; })`，把改 `stopping_` 的活发回所属 I/O 线程自己干，所以主循环 `while (!stopping_)` 只需要读一个普通 `bool`。跳出循环后还会再排空一次 `on_wake_()` 和 `run_pending_tasks(pending)`，不丢退出前刚塞进来的任务。

2. **路二：普通 fd（TCP 连接、`inotify` fd、PTY `master_fd`）**：
   - 在单线程 `event_handlers_` 里查 `event.fd`，找不到（可能被同批前面某个回调关掉了）就跳过；
   - **怎么安全地支持回调在执行中途把 `event.fd` 自己注销掉（还不用 `shared_ptr`）？**
     利用 `std::unordered_map` 扩容（rehash）不会挪动节点地址的特点：执行前记下 `running_slot_ = &it->second`，把回调 `auto callback = std::move(*running_slot_)` 挪到栈上跑。
     - 正常跑完时 `running_slot_` 还指着原槽位，再把 `callback` 挪回去并清零 `running_slot_`；
     - 如果回调中途调了 `del_event(self_fd)`，`del_event()` 看到 `running_slot_ == &it->second`，会立刻把 `running_slot_` 清成 `nullptr`，先把节点 `extract` 出来保活到 `epoll_.remove(fd)` 返回再析构。这样回调返回时看到 `running_slot_` 是空的，就不会往已经删掉的节点写回，就算回调刚删完 fd 又马上注册了同号新 fd 也不会把新回调盖掉！
     - 如果回调抛了未捕获异常，记一条错误日志，如果它还没自注销就顺手 `del_event(event.fd)` 摘掉，防止这个坏 fd 在水平触发下死循环刷屏。

### 2.4 `IoConnections` 与 `Connection` 内存布局（`src/rpc/connection.cppm`）

I/O 线程收到 Acceptor 发来的 `post_accepted_socket` 任务后，调 `slot.connections.register_conn(std::move(socket), on_event)`：

1. 直接在 `std::unordered_map<int, Connection> active_` 里**按值原地构造** `Connection(std::move(socket), next_id_++)`（没有 `shared_ptr` 分配，没有引用计数原子操作；`next_id_` 是本 I/O 线程私有、单调递增的 64 位连接世代号，防 `close(fd)` 后内核马上把同一整数 fd 分配给新连接时，迟到的 Worker 回包或目录事件串包）；
2. 算初始监听掩码 `initial = conn.interests()`：只要还在接请求（`accepting_requests_ == true`），就监听 `EPOLLIN | EPOLLRDHUP`；只有发送队列非空（`wants_write()`）才加上 `EPOLLOUT`；
3. 调 `loop_.add_event(fd, initial, [&conn, on_event](EpollEvent ev) { on_event(conn, ev); })`（同样靠 `unordered_map` 节点地址稳定直接传 `Connection&` 引用），并把 `initial` 存进 `conn.registered_`；如果 `add_event` 抛异常，立刻 `active_.erase(it)` 回滚。

```text
rpc::Connection 内存布局（直接按值住在 IoConnections::active_ 的哈希表节点里）:
┌────────────────────────────────────────────────────────────────────────────┐
│ net::Socket        socket_               (4B: int fd_)                     │
│ uint64_t           id_                   (8B: 单线程单调世代号，构造后不变) │
│ size_t             pending_              (8B: 已发给 Worker 还没回来的个数) │
│ bool               accepting_requests_   (1B: EOF 或停机后变 false)         │
│ net::EpollInterest registered_           (4B: 上次 epoll_ctl 设的掩码缓存) │
│ net::Buffer        input_                (40B 对象头 + 8 KB 堆读缓冲)       │
│ net::FrameSendQueue output_              (约 8.2 KB: 控制头 + 64×128B 内联环)│
└────────────────────────────────────────────────────────────────────────────┘
```
注意看 `output_` 里直接内嵌了 64 个 128B 发送槽（共 8 KB），所以一个 `Connection` 本体就占 8 KB 多——因为按值放在 `unordered_map` 节点里且终生不动，既没有额外指针跳转，也完全不怕扩容搬家！

每轮事件收尾调 `IoConnections::rearm_or_close(conn)`：
- 如果 `!accepting_requests_ && pending_ == 0 && output_.empty()`（即 `conn.finished()`），立刻关连接；
- 否则算一遍 `next = conn.interests()`，**只有 `next != conn.registered_`（比如遇到 `EAGAIN` 要临时加 `EPOLLOUT`，或者发空了要去掉 `EPOLLOUT`，或者停读了）才调 `loop_.modify_event()` 并更新 `registered_`**——平时稳态读写 **0 次 `epoll_ctl`**！

---

## 第 3 章：收包、线性缓冲 `net::Buffer` 与零拷贝解码

socket 可读（或对端半关闭/挂断/出错）后，`EventLoop` 调入 `handle_connection_event(conn, slot, event)`。这一章讲字节流怎么从内核读进 `net::Buffer`，怎么零拷贝拆成 `FrameView`，以及 15 种 RPC 方法的精确字节格式。

涉及模块：`src/rpc/connection_handler.cppm`、`src/rpc/connection.cppm`、`src/net/storage.cppm`、`src/rpc/protocol.cppm`、`src/rpc/payload.cppm`、`src/ide/protocol.cppm`、`src/ide/server_protocol.cppm`。

### 3.1 收包循环：`Connection::read_requests()`

`handle_connection_event()` 先算 `read_ready = event.readable() || event.peer_closed() || event.hangup()`。如果 `event.error()` 为真，或者该读且还在接请求但 `dispatch_requests()` 返回了 `false`（协议错、EOF 留残包、或队列过载），直接 `slot.connections.close(fd)`。

在 `dispatch_requests()` 里，先挂上批量唤醒守卫 `SubmitBatchGuard`（第 5 章讲），再进 `conn.read_requests(on_request)`：
1. **最多循环 8 轮 `recv`**：防止某一条猛发的连接一直霸占这个 P-core，饿死同线程上的其他连接和 `inotify`/PTY；就算 8 轮没读完，因为是水平触发（LT），下次 `epoll_wait` 会立刻再通知接着读；
2. 每轮先调 `input_.ensure_writable(8192)` 保证尾部至少有 8 KB 空位，然后直接把 `input_.writable_data()` 传给 `socket_.try_recv()`，让内核把数据一步拷进 `net::Buffer` 尾部（没有中间栈数组）：
   - 返回 `nullopt`（`EAGAIN`）：内核读空了，返回 `true` 正常结束；
   - 返回 `0`（对端 FIN 关闭写端）：调 `stop_reading()` 把 `accepting_requests_` 设成 `false`，再检查 `return input_.empty()`——对端关连接时缓冲区里不能剩半截没凑齐的残帧，有残帧就直接判错关连；
   - 返回 `*n > 0`：调 `input_.commit_write(*n)` 推进写游标，立刻进内层拆帧循环：
     ```cpp
     while (auto request = decode_frame(input_)) {
         const std::size_t frame_bytes = request->wire_bytes();
         if (request->kind != Kind::request || !on_request(*request))
             return false;
         input_.retrieve(frame_bytes);
     }
     ```

### 3.2 `net::Buffer` 内存布局与游标规则（`src/net/storage.cppm`）

`net::Buffer` 就是一个 `std::vector<char> storage_`（默认开 8192 字节）加两个下标 `read_index_`、`write_index_`：

```text
net::Buffer (sizeof = 40B: vector 24B + read_index_ 8B + write_index_ 8B):

  storage_.data()
  ▼
  ┌──────────────────┬─────────────────────────┬────────────────────────┐
  │   已消费空白区    │      未消费可读区        │      尾部直接可写区     │
  │ [0, read_index_) │ [read_index_, write_idx)│ [write_idx, size)      │
  └──────────────────┴─────────────────────────┴────────────────────────┘
                     ▲                         ▲                        ▲
                read_index_               write_index_            storage_.size()
```

它的两条操作规则非常简单直接：
- **扩容（`ensure_writable(bytes)`）**：尾部够放就什么都不干；不够放且不溢出，直接 `resize(max(write_index_ + bytes, storage_.size() * 2))`。这里不做搬移紧缩，因为往尾部写不会让前面已消费区域变大，紧缩统一在消费时处理。
- **消费（`retrieve(bytes)`）**：`read_index_ += bytes` 后分两种情况：
  - **全读空了（`read_index_ == write_index_`）**：直接把两个下标都归零，**底层 `vector` 的内存既不释放也不清零**，下一次 `recv` 又从下标 0 开始写；
  - **还剩半包没读完**：只有**前面浪费了至少 4096 字节、并且已经占了 `write_index_` 一半以上**时，才用 `std::memmove` 把剩下的可读字节搬回下标 0，重置 `(0, readable)`。避免每解一小帧就搬一遍内存。

### 3.3 17 字节帧头线缆布局、`Frame` / `FrameView` 内存布局与解码规则

#### 1. 网络上的二进制线缆格式（`src/rpc/protocol.cppm`）
```text
线缆字节偏移:  [0..3]       [4]     [5..12]           [13..14]  [15..16]  [17 .. 4+Length-1]
字段名称    :  Length(u32)  Kind    Request ID(u64)   Method    Status    Payload
端序/含义   :  大端序       1=请求  大端序(请求/响应   大端位域  大端序     原样业务字节
               =13+负载长   2=响应  非0，事件必为0)   (u16)     0..12     长度 = Length-13
               范围[13,1MB] 3=事件                              请求必为0
```

`decode_frame(in)` 顺着五步解包：
1. 可读字节 `< 4` → 半包，返回 `nullopt`；
2. 读出 `length = read_be<uint32_t>(bytes)`，只要 `length < 13 || length > 1024 * 1024` 就直接抛异常断连（绝不给非法大包分配内存）；
3. 可读字节 `< 4 + length` → 半包，返回 `nullopt`；
4. 构造 **`FrameView`（32 字节纯视图）**：`payload` 是指向 `bytes + 17`、长为 `length - 13` 的 `std::string_view`，**零堆分配、零拷贝**；
5. 调 `valid_header()` 核对合法性：`request` 要求 `req_id != 0 && status == ok`；`response` 要求 `req_id != 0 && status <= timeout(12)`；`event` 要求 `req_id == 0 && status == ok`。不合法直接抛异常断连。
- **关键约定**：因为 `FrameView::payload` 借用的是 `input_` 里的内存，所以必须等 `on_request(*request)` 消费完毕（或慢路径拷进池节点里）之后，才调用 `input_.retrieve(frame_bytes)` 推进游标，期间不能改 `input_`。

#### 2. `Frame` 在内存中的精确布局（96 字节）与端序小工具
当请求走慢路径或组装响应时，用的是拥有所有权的 `Frame` 结构体（96 字节，正好装进 `RpcTaskContext`）：

```text
Frame 内存布局 (sizeof = 96B, alignof = 8):
  [ 0.. 3] uint32_t         length           (4B)
  [ 4]     Kind             kind             (1B) + [5..7] pad (3B)
  [ 8..15] uint64_t         request_id       (8B)
  [16..17] Method           method           (2B)
  [18..19] Status           status           (2B) + [20..23] pad (4B)
  [24..55] std::string      payload          (32B: libstdc++ ABI)
  [56..79] PayloadOwner     payload_owner    (24B: variant<shared_ptr(16B), PayloadPin(8B)> + tag/pad)
  [80..95] std::string_view external_payload (16B: 紧跟 payload 之后发送的外置只读切片)
```
- `read_be<T>` / `write_be<T>` / `append_be<T>`（`src/rpc/payload.cppm`）：不用逐字节移位循环，也不做危险的指针强转，统一用 `std::memcpy` + C++23 `std::byteswap`，编译器在 x86-64 上直接生成单条 `movbe`（或 `bswap`）指令。
- `PayloadReader`：包着一个 `string_view` 和下标 `pos_`，按顺序切出大端整数（`read_int<T>`）和零拷贝子切片（`read_bytes`），末尾检查 `finished()` 防止多余尾随垃圾字节。

#### 3. 16 位 `Method` 位域编码与全部 15 个方法的载荷格式
16 位 `Method` 分成三截：
- **高 8 位 `[15:8]`（`0xFF00`，右移 8 位得 `0..4`）**：模块分组（`0x00=system`, `0x01=kv`, `0x02=workspace`, `0x03=terminal`, `0x04=git`），`switch` 编译成紧凑跳转表；
- **第 7 位 `[7]`（`0x0080`）**：纯服务端推送事件标志，单条位与 `is_event_only_method()` 就能拦住客户端乱调；
- **低 7 位 `[6:0]`（`0x007F`）**：模块内从 1 开始连续编号的操作号。
另外 5 个可重试瞬态错误（`conflict(6)`、`resource_exhausted(7)`、`internal(10)`、`unavailable(11)`、`timeout(12)`）被压进一个 32 位位掩码 `transient_status_mask`，移位一次就能判断。

| Method（编码） | 请求 Payload 格式（服务端全走零拷贝 `*_view`） | 响应 / 事件 Payload 格式 |
|---|---|---|
| `system_ping` (`0x0001`) | 必须为空 | `"PONG"`（4B） |
| `kv_set` (`0x0101`) | `<key>\n<value>`（首个 `'\n'` 分隔，值可含换行） | `"OK"` |
| `kv_get` (`0x0102`) | `<key>` | `<value>` 或 `not_found` `"NOT_FOUND"` |
| `kv_del` (`0x0103`) | `<key>` | `"OK"` 或 `not_found` `"NOT_FOUND"` |
| `workspace_list_projects` (`0x0201`) | 必须为空 | 连续 `[u16 nameLen][name]...`（按名升序） |
| `workspace_list_dir` (`0x0202`) | `[u16 pathLen(>0)][path(无'\0')]` | `[u16 dirLen][dir]` + 升序 `[u8 type][u16 nameLen][name]...`（0文件/1目录/2软链） |
| `workspace_read_file` (`0x0203`) | `[u16 pathLen][path][u64 offset][u32 maxBytes]`（`0 < maxBytes <= 256 KB`） | `[u64 fileSize][u64 revision][content bytes...]` |
| `workspace_write_file` (`0x0204`) | `[u16 pathLen][path][u64 expectedRev][剩余全为正文]` | 成功：`[u64 newRev]`；版本冲突：`conflict` + `[u64 currentRev]` |
| `workspace_close_dir` (`0x0205`) | `[u16 pathLen][path]`（若前 2B 为 `0` 且剩余 `>=2B`，兼容把后 2B 当 4B 大端长度读） | `[u16 pathLen][path]` |
| `terminal_input` (`0x0301`) | `[u32 len][u32 terminal_id(>0)][命令文本(len)]` | `[u32 len][u32 terminal_id]["OK"]` |
| `terminal_on_tab` (`0x0302`) | `[u32 len][u32 terminal_id(>0)][输入文本(len)]` | `[u32 len][u32 terminal_id][补全结果]` |
| `terminal_state` (`0x0303`) | `[u32 len][data]`（空/`"start"`/4B `0` = 启动；4B 非零 = 关闭） | `[u32 4][u32 terminal_id]`（响应与结束/退出事件同格式） |
| `terminal_output` (`0x0381`) | **Bit 7 = 1，纯推送事件，客户端调用直接返 `unsupported`** | `[u32 len][u32 terminal_id][输出块(最大 64 KB)]` |
| `git_status` (`0x0401`) | `[rel_path]`（`<=65535B` 无 `'\0'`，空表示默认仓库） | 连续 `[u8 X][u8 Y][u16 pathLen][path]...` |
| `git_diff` (`0x0402`) | `[u16 pathLen][path][u16 baseLen(>0)][base][target(剩余非空)]` | 原始 Unified Diff 字节流 |
| `git_log` (`0x0403`) | `[rel_path]` | 最多 100 条 `[u8 hLen][hash][u8 pCnt]([u8 pLen][p])*[u16 rLen][refs][u16 aLen][author][u64 ts][u16 sLen][subj]` |

---

## 第 4 章：内联快路径、L1/L2 双层缓存与目录订阅

收到并解出一个合法 `FrameView` 之后，I/O 线程并不急着把它塞给 Worker。因为一次跨核投递加上回投，至少要付出 250~350 ns 的缓存行迁移与唤醒开销；如果这个请求在 I/O 线程手头花几十纳秒就能搞定（比如 `ping`、缓存命中的读文件/列目录、关目录订阅、终端敲字符、或者明显非法的参数错误），直接在当前 P-core 原地算完进发送队列，连一个字节的跨核数据都不用搬。

涉及模块：`src/rpc/connection_handler.cppm`、`src/rpc/payload.cppm`、`src/service/workspace_cache.cppm`、`src/service/workspace_cache_lru.cppm`、`src/service/dir_watcher_types.cppm`、`src/service/dir_watcher.cppm`。

### 4.1 `try_prepare_inline()`：哪些请求走快路径，顺序有什么讲究？

每解出一帧，先调 `try_prepare_inline(request, slot, conn.fd(), dir_path)`。如果它返回 `true`，说明响应已经直接写进本线程常驻复用的 `slot.inline_response`（避免每次构造新 `Frame`）：
- 紧接着调 `conn.enqueue_inline_response(slot.inline_response)` 把响应放进发送环；如果发送队列超上限失败，立刻调 `slot.inline_response.clear_external_payload()` 放掉手上的外置指针，返回 `false` 关连接；
- 如果 `dir_path` 被填上了非空路径，顺手对 `slot.watcher` 调 `watch(dir_path, conn)`（对应 `list_dir` 命中）或 `unwatch(dir_path, conn.fd())`（对应 `close_dir`）。

`try_prepare_inline()` 里的判断顺序很有讲究：

1. **先拦纯推送事件**：只要 `is_event_only_method(request.method)`（Bit 7 为 1，即 `terminal_output`）直接回 `unsupported`；
2. **`system_ping`**：载荷为空就填 `"PONG"`，不空回 `invalid_argument`，全程 0 分配、0 锁；
3. **`workspace_read_file`**：
   - 先零拷贝解出 `(path, offset, max_bytes)`，格式错了立刻回 `invalid_argument`；
   - **只要 `workspace_root_fd() >= 0`，先查缓存，再校验路径合法性！** 这是专门抠出来的小细节：合法路径才能进缓存，只要缓存命中了，`req->path` 就肯定已经过关，不用每次命中都把路径从头到尾扫一遍找 `..` 或 `//`；
   - 缓存命中（先查本线程 L1 `slot.hot_cache`，未命中自动落查全局 L2 `global_workspace_cache()`）后，调 `slice_file_content(*file, offset, max_bytes)` 切出 `[offset, min(size, offset+max_bytes))` 视图，把 16 字节头 `[fileSize][revision]` 写进 `response.payload`，把文件正文切片挂到 `response.external_payload`、把缓存句柄移进 `response.payload_owner`，零拷贝返回 `true`；
   - 缓存未命中时，才调 `is_valid_workspace_rel_path(req->path)` 验路径（拦截绝对路径、空段、`..`、`.`、超 4096B），以及检查 `workspace_root_fd() < 0`（没配工作区直接回 `not_found`），都不满足才返回 `false` 走慢路径去 Worker 读盘；
4. **`workspace_list_dir`**：套路一模一样——先解路径、先查 L1→L2 缓存，命中就直接把缓存里预先编好码的整个响应字节串挂到 `external_payload`，顺手记下 `dir_path = *path` 让外层挂 `DirWatcher`，返回 `true`；未命中再验路径、检 `root_fd`，最后返回 `false` 交 Worker 扫目录；
5. **`workspace_close_dir`**：纯内存操作——零拷贝解路径、验路径和 `root_fd`，设 `dir_path = *path`，把 `[u16 len][path]` 写进 `response.payload`，返回 `true`（外层紧跟着调 `slot.watcher.unwatch(dir_path, conn.fd())`）；
6. **`terminal_input`**：直接原地调 `slot.terminal_mgr.handle_terminal_input()`——把键盘字符追加到本线程私有 `Session::write_buffer`，必要时往 `EventLoop` 给 `master_fd` 挂上 `EPOLLOUT`，回 `"OK"`，全程不碰 Worker 和锁；
7. **其余 10 个方法**（`kv_*`、`workspace_list_projects`、`workspace_write_file`、`terminal_on_tab`、`terminal_state`、`git_*`）：统一返回 `false` 走慢路径；未知方法号直接回 `unsupported`。

### 4.2 `PayloadPin` 与 `PayloadOwner`：零拷贝传递和「无原子借用」的秘密

缓存里的文件正文和目录列表要一路穿过 `Frame` 和发送队列直到 `::writev()` 发完，同时又允许后台随时淘汰缓存而不悬空指针。传统做法是到处拷 `std::shared_ptr`，但 4 个 P-core 狂读同一个热点文件时，`shared_ptr` 的全局控制块引用计数会在 4 颗核之间来回抢缓存行（MESI 乒乓）。

Tina 的解法是自定义了 8 字节的 `PayloadPin` 和 24 字节的 `PayloadOwner`（`src/rpc/payload.cppm`）：

```text
PayloadPin (sizeof = 8B):
  uintptr_t raw_:
  ┌──────────────────────────────────────────────────────────┬────┐
  │ Bits [63..1]: 指向缓存槽位 PayloadPin::Slot 的 64B 对齐地址│Bit0│
  └──────────────────────────────────────────────────────────┴────┘
                                                               │
      Bit 0 == 0: 正式持有（构造时已 state + 1，析构时要 fetch_sub(1)）
      Bit 0 == 1: 同线程临时借用（borrow() 生成，0 次原子加，0 次原子减！）

PayloadOwner (sizeof = 24B):
  std::variant<std::shared_ptr<const void>, PayloadPin> owner_;
  ├── index 0: std::shared_ptr<const void> (16B)  <-- 未进缓存的冷读结果、多连接广播正文
  ├── index 1: PayloadPin                  ( 8B)  <-- 缓存命中的零拷贝句柄
  └── variant tag (1B) + pad (7B)                 <-- 总计 24 字节
```

为什么 Bit 0 可以安全拿来当标记位？因为底层缓存槽位 `Slot` 是 `alignas(64)` 对齐的，真实地址的低 6 位永远是 `000000`。

这套借用机制配合同一 I/O 线程的同步发送非常巧妙：
- `borrow()` 只是把地址做个 `raw_ | 1` 返回——**零原子指令**；
- 析构 `~PayloadPin()` 时先看 `if (raw_ && !(raw_ & 1))`，发现 Bit 0 是 1 直接什么都不干；
- **万一这帧发不出去（内核缓冲区满遇到 `EAGAIN`）要留在发送队列里等下次 `EPOLLOUT` 怎么办？** 发送队列会把还没发完的条目的 `PayloadOwner` 调一遍 `promote_borrowed()`：清掉 Bit 0，并补做一次 `state.fetch_add(1, relaxed)`，把它转正为正式引用（此时 L1 里的原件还活着，所以绝对安全，第 7 章有完整时序图）；
- `clone()`（多连接广播）走正常 `fetch_add(1, relaxed)`；只有正式句柄析构且遇到最后一人时才触发 `reclaim(*s)` 回收槽位。

### 4.3 L1 每 I/O 线程私有热表 `WorkspaceHotCache`（`src/service/workspace_cache.cppm`）

每个 `IoSlotContext` 里都私有一张 `WorkspaceHotCache`，**完全单线程访问、不加锁**，用来挡住绝大部分热点请求的原子操作：

```text
WorkspaceHotCache 内存布局（每个 I/O 线程独享一份）:
├── dirs_  : Table<std::string, 2048>      --> 2048 桶 × 64B = 128 KiB（共 4096 槽）
├── files_ : Table<ReadFileResponse, 256>  -->  256 桶 × 64B =  16 KiB（共  512 槽）
└── deferred_: std::vector<PayloadPin>     --> 预留 32 槽，延后释放本批里失效的旧 Pin

单个 Bucket 精确布局（static_assert(sizeof(Bucket) == 64)，恰好 1 条缓存行）:
  CL0 [ 0..63]:
  ├── ways[0] (Entry, 32B):
  │     [ 0.. 7] size_t          hash  (8B: 路径 64 位哈希)
  │     [ 8..23] string_view     key   (16B: 直接指向 L2 Slot::key，零拷贝！)
  │     [24..31] CacheHandle<T>  pin   (8B: 正式持有的 L2 PayloadPin，保活 key 与正文)
  └── ways[1] (Entry, 32B):
        [32..39] size_t          hash  (8B)
        [40..55] string_view     key   (16B)
        [56..63] CacheHandle<T>  pin   (8B)
```

查表 `Table::get()` 的规则非常利落：
1. 算一次 `h = TransparentStringHash{}(path)`，定位桶 `buckets[h & (Buckets - 1)]`（因为一个桶正好是一条 64B 缓存行，CPU 读 `ways[0]` 时 `ways[1]` 已经在同一个 L1d 缓存行里了，二路组相联几乎白嫖）；
2. 遍历 2 路 `ways[0..1]`：
   - 如果 `e.hash == h && e.pin`：先调 `e.pin.active()` 看对应的 L2 `Slot` 有没有被打上 `retired` 标记（单次 `load(acquire)`，不写缓存行，多核读共享 `Shared` 态零乒乓！）；
   - 如果还活着且 `e.key == path` → **L1 命中！直接返回 `e.pin.borrow()`，全程 0 锁、0 原子写、0 堆分配**；
   - 如果已经退休（文件被改过或被淘汰了）：**不能马上析构 `e.pin`！** 因为本批前面某条已入队的响应可能正 `borrow()` 着它。所以把它 `move` 进 `deferred_` 暂存，把槽清空（等本轮 `handle_connection_event()` 最后的 `end_batch()` 统一清掉 `deferred_`）。
3. L1 未命中，落查 L2：`cache.get_hashed(path, h, nullptr, &pinned_key, &was_hot)`（直接复用刚算好的 `h`，不重复算哈希）；
4. **三条件准入才插进 L1**：
   - L2 必须命中（`pin` 非空）；
   - 必须是「二次命中的真热点」（`was_hot == true`，即这次访问之前 L2 槽位的 `CLOCK used` 位就已经是 1 了，防止冷扫描把热表冲烂）；
   - 数据大小 `<= 64 KiB`（别让 2 MiB 的大文件在 4 个 I/O 线程的 L1 里各死占着一根长期 `Pin` 不放，导致 L2 淘汰不掉内存）。
5. **不踢老住户**：往 `ways[0..1]` 找空位或已失效槽位放入（如果撞到失效老条目，同样丢进 `deferred_` 再替换），放进去后返回 `e.pin.borrow()`；如果两路都住着活生生的老热点，就不硬踢，直接把 L2 给的正式 `pin` 返回出去用完即放。

### 4.4 L2 全局分片无锁读缓存 `ShardedLruCache`（`src/service/workspace_cache_lru.cppm`）

全局 `WorkspaceCache`（`global_workspace_cache()`）里包着两张 `ShardedLruCache`：
- **目录缓存 `dirs_`**（存已编码好的 `std::string` 响应体）：上限 `4096` 条 / `32 MiB`，切成 **32 个分片**（每片 `128` 槽、`256` 桶、`1 MiB`）；
- **文件缓存 `files_`**（存 `ReadFileResponse`）：上限 `8192` 条 / `128 MiB`，单文件上限 `2 MiB`，同样切成 **32 个分片**（每片 `256` 槽、`512` 桶、`4 MiB`）。

#### 1. 精确内存布局：`Slot`（128B 双缓存行）与 `Shard`

每个分片在启动时一次性 `vector` 分配好所有固定 `Slot` 和哈希桶，运行期不再 `new`/`delete` 节点，靠数组索引 + 原子链表串起来：

```text
ShardedLruCache::Slot 内存布局（static_assert(sizeof(Slot) == 128)，两行物理隔离）:
┌────────────────────────────────────────────────────────────────────────────┐
│ CL0 [ 0.. 63] —— 热读/写会改动的引用计数、退休标记与数据指针区                │
│   [ 0.. 7] atomic<uint64_t>       state     (8B: Pin计数 + CLOCK used + retired)
│   [ 8..23] shared_ptr<const void> value     (16B: 指向文件正文或编码目录体)  │
│   [24..31] void(*reclaim)(Slot&)  reclaim   (8B: 最后一人归还时的回收函数)   │
│   [32..39] Slot *                 free_next (8B: 仅在空闲/待回收链表时用)    │
│   [40..63] padding                          (24B: 强行推到下一条缓存行)      │
├────────────────────────────────────────────────────────────────────────────┤
│ CL1 [64..127] —— 槽位发布后只读的哈希查找元数据区                            │
│   [64..71] atomic<size_t>         hash      (8B: 路径哈希值)                 │
│   [72..79] atomic<Slot *>         chain     (8B: 同桶拉链下一节点)           │
│   [80..87] Shard *                shard     (8B: 所属分片指针，构造后永不变)  │
│   [88..95] size_t                 bytes     (8B: 本条目估算字节数)           │
│   [96..127] std::string           key       (32B: 路径名，L1 key 借用此处)   │
└────────────────────────────────────────────────────────────────────────────┘
```

为什么要把 `Slot` 劈成两行？因为核 A 在哈希链里扫过这个槽位比对 `hash` / `chain` / `key`（CL1）时，核 B 可能正在对它加减引用计数改 `state`（CL0）。分开后，核 A 扫描冲突链时不会因为核 B 改 `state` 而不断吃缓存行失效。

`state` 64 位的位图更是把「退休标记 + CLOCK 二次机会位 + 引用计数」全压进了一条原子变量：

```text
Slot::state (uint64_t) 位布局:
  Bit 63        Bit 62        Bits [61..0]
 ┌───────────┬─────────────┬───────────────────────────────────────────────┐
 │  retired  │    used     │              pin_count (62 位)                 │
 │ 1=已退役   │ 1=最近被读过 │  当前有多少正式 Pin 正在使用这个槽位            │
 └───────────┴─────────────┴───────────────────────────────────────────────┘
```

而每个 `Shard` 自己也用 `alignas(64)` 把只读指针、Ghost 过滤数组和写入锁三段隔开：

```text
ShardedLruCache::Shard 内存布局（alignas(64)）:
├── 只读数组头区:
│     vector<Slot>   slots      (启动定长，地址永不搬家)
│     vector<Bucket> buckets    (长度 = bit_ceil(n * 2)，每个 Bucket = 16B:
│                                 atomic<Slot*> first + atomic<uint64_t> epoch)
├── alignas(64) Ghost 准入过滤区:
│     atomic<uint32_t> ghost[64]  (64 × 4B = 256B = 4 条缓存行，单次冷扫挡箭牌)
└── alignas(64) 写入/淘汰管理区（全由 mutex 保护）:
      std::mutex       mutex
      atomic<size_t>   bytes      (本分片当前总估算字节数)
      size_t           clock_hand (CLOCK 扫描指针)
      atomic<Slot*>    free       (当前空闲槽位单链表头)
      shared_ptr<Shard> orphan    (正常为空；仅当缓存析构时还有外借 Pin 才自引用保活)
```

为了避免分片索引、桶索引、Ghost 槽号、Ghost 指纹互相撞出关联冲突，同一个 64 位哈希 `h` 被切成了四段互不重叠的比特位：

```text
64 位哈希 h 的四段独立切片:
  Bits [63..32]           Bits [17..12]       Bits [k+5..6]        Bits [4..0]
 ┌───────────────────────┬───────────────────┬────────────────────┬────────────┐
 │ Ghost 32 位指纹 tag   │ Ghost 槽号 (0..63) │ 桶下标 bucket_idx  │ 分片号 0..31│
 │ (uint32_t)(h>>32) | 1 │ (h >> 12) & 63    │ (h >> 6) & (B - 1) │ h & 31     │
 └───────────────────────┴───────────────────┴────────────────────┴────────────┘
  注: | 1 保证合法指纹永不为 0，所以 0 可以放心表示“空 Ghost 槽”。
```

#### 2. 无锁读路径 `get_hashed()` 与防 ABA 规则

读路径绝大部分时候**完全不碰 `shard.mutex`**：
1. 定位 `shard` 和 `bucket`，先读一次桶级版本号 `ep = b.epoch.load(acquire)`；
2. 沿着原子链表 `b.first → s->chain`（均为 `acquire`）一路往后走，对每个节点调 `try_pin(*s, key, h, ...)`：
   - 先用 `relaxed` 速判 `s.hash != h`，不等直接跳过（不碰 `state`）；
   - 读 `st = s.state.load(relaxed)`，只要 `!(st & retired)`，就循环 CAS：`compare_exchange_weak(st, (st | used) + 1, acquire, relaxed)`——**一条指令同时完成了「引用计数 +1」和「打上 CLOCK `used` 访问位」**；
   - **为什么 CAS 成功之后还要再复核一次 `s.hash != h || s.key != key`？** 防止 ABA：就在你读完 `s.hash == h` 还没来得及 CAS 的瞬间，另一个线程把 `s` 淘汰、回收、又立刻复用来存了另一个完全不同的 key，再把 `state` 设成了 `1`。现在我们手里已经稳稳拿到了 `Pin`（别人绝不可能再改 `s` 的 `hash`/`key`），这时候再验一遍 `s.hash == h && s.key == key`（并且 `acquire` 保证能看到写入者放进去的新 `key` 和 `value`），不符就顺手析构 `handle` 返回空，绝不会串数据！
   - 复核通过后，顺手记下 `*pinned_key = s.key` 和 `*was_hot = (st & Slot::used) != 0`（看 CAS **之前** `used` 是不是已经是 1），返回 `handle`。
3. 没找到时，如果中途发现 `b.epoch.load(acquire) != ep`（说明并发发生了淘汰或写入，链表结构变了），就退一步加 `shard.mutex` 在锁内 `find_locked()` 兜底查一次；
4. 彻底未命中时，把桶号填进 `*miss_epoch`（给 Worker 读盘回来做并发防覆盖校验），如果调用方要问准入资格（`admit != nullptr`），就顺手调一次无锁 `shard.should_admit(h, limit_)`。

#### 3. 64 槽无锁 Ghost 准入过滤（`should_admit`）

这是为「冷文件扫描把热工作集洗掉」专门加的一道门卫，规则极其简单：
- **未满水线时全放行**：只要还有空闲槽位（`free != nullptr`）且分片已用字节 `< 87.5%`（`limit - limit / 8`），直接返回 `true`（预热阶段不挡任何文件）；
- **已满进入淘汰态后，只放行二次命中的路径**：算出 `tag = (h >> 32) | 1` 和 `g = ghost[(h >> 12) & 63]`：
  - 如果 `g == tag`：说明这个路径不久前刚来过一次！清零 `g = 0`，返回 `true` 允许进缓存（同时才去注册 `FileWatcher`）；
  - 否则：把 `tag` 写进 `g`，返回 `false`——这次读盘结果直接发完就扔，不占缓存槽、不注册 `inotify` watch、也不触发淘汰踢掉老热点！

#### 4. 两轮 CLOCK 写入与发布顺序（`put`）

Worker 读盘完毕带回 `expected_epoch`，调 `put(key, value, bytes, expected)`：
1. **在锁外先拷贝好 `std::string name(key)`**：这样如果 `bad_alloc` 直接返回，锁内全程 `noexcept`；
2. 锁住 `shard.mutex`，先核对 `expected != b.epoch`：如果读盘期间这个桶有人失效过（文件被改了或目录变了），直接放弃回填返回空，绝不把旧快照盖回缓存；
3. 如果同 key 老槽还在，先 `retire(*s)` 从桶链摘下并 `b.epoch++` + `state.fetch_or(retired)`；若老槽当时已经没人引用（`count == 0`），直接把老槽拿过来原地复用（`old`）；
4. 检查空间够不够（先估算所有「未退休且当前没人 Pin 着」的槽位加起来够不够腾出 `bytes`，不够就干脆放弃写入，不瞎淘汰）；
5. 空间够时，用 **`clock_hand` 最多扫 `2 * n` 步**：
   - 跳过已退休或正被人 Pin 着（`st & ~used != 0`）的槽位；
   - 第一轮（`step < n`）遇到 `used == 1` 的热槽，给一次免死金牌：用 `compare_exchange_strong(st, 0)` 把 `used` 清 0 后放过（用 CAS 而不是直接 store，防止刚好有读者并发加了 Pin 被覆盖丢掉）；
   - 遇到 `used == 0`（或第二轮实在没得选）的空闲零读者槽，调 `retire(s)` 摘链、记入待回收队列 `evicted`；
6. 拿到目标槽 `dest`（优先复用 `old` → `free` 链表 → 刚腾出的 `evicted` 头）后，严格按以下顺序发布：
   - 填好 `dest->value`、`dest->key`、`dest->bytes`、`dest->hash`、`dest->chain = b.first`；
   - **`dest->state.store(1, release)`**：把状态设为「未退休、未设 `used`、引用计数 = 1（归返回给调用方的 `Handle`）」；
   - **`b.first.store(dest, release)`**：挂上桶链头，让并发无锁读者可见；
   - 因为两步都是 `release` 且 `state` 在 `b.first` 之前，任何通过 `b.first.load(acquire)` 看到 `dest` 的无锁读者，一定能看到完整的 `key`/`value`/`hash` 和合法的 `state`；
7. **解锁之后**，再调淘汰回调 `on_evict_`（用来通知 `FileWatcher` 删掉被踢文件的 `inotify` watch，彻底避开「持有 `shard.mutex` 去拿 `FileWatcher` 锁」的死锁环），并走 `release_list` 释放 `evicted`/`old` 里的旧对象。

#### 5. 失效家族接口

- `invalidate(key)`：锁内摘链 + `b.epoch++`（即使 key 不在表里也要 `b.epoch++`，用来撤销正在路上的并发冷读回填！）；
- `invalidate_if_absent(key)`：由 `FileWatcher` 在自己锁内调用——缓存里还在就返回 `false` 保留 watch；不在就 `b.epoch++` 返回 `true`，保证旧读盘不能在 `inotify_rm_watch` 之后溜进缓存；
- `invalidate_dir_and_files(dir)` / `invalidate_subtree(dir)`：遍历所有 32 个分片，把所有桶的 `epoch++` 并逐一退休匹配的路径，确保正在读盘的同目录文件也全部作废。

### 4.5 每 I/O 线程无锁目录订阅器 `DirWatcher`（`src/service/dir_watcher*.cppm`）

每个 P-core I/O 线程各有一个私有的 `DirWatcher` 和一根自己的 `inotify_fd_`（启动时通过 `::inotify_init1(IN_NONBLOCK | IN_CLOEXEC)` 挂进自己的 `EventLoop`）。因为它只在本 I/O 线程内读写，**全程零锁**。

#### 1. 双向零拷贝结构与任务池内存布局

```text
service::DirWatcher（每 I/O 线程独享，零锁）:
├── inotify_fd_  (int) / stopped_ (bool)
├── watches_     : unordered_map<int /*wd*/, WatchEntry>
│     WatchEntry:
│       ├── std::string            rel_path     <-- 唯一一份路径内存
│       ├── std::vector<Subscriber> subscribers <-- 紧凑数组，每项 16B: {int fd, uint64_t id}
│       ├── bool refreshing{false}              <-- 正在 Worker 扫目录？
│       └── bool dirty{false}                   <-- 扫目录期间又来新变动了？
├── by_path_     : unordered_map<string_view, watches_::value_type *>
│                  ▲ 键直接借用 WatchEntry::rel_path，值直接指 watches_ 节点（零拷贝！）
│                  （删除时严格先 erase by_path_ 再 erase watches_）
└── refresh_pool_: vector<unique_ptr<RefreshTaskContext>>（上限 64 个复用池）
      RefreshTaskContext: { DirWatcher &watcher, int wd, string rel_path, optional<Frame> event_frame }
```

#### 2. 订阅 `watch()`、取消 `unwatch()` 与监听事件处理 `on_event()`

- **订阅 `watch(rel_path, conn)`**：
  - 已在 `by_path_` 里 → 直接在紧凑数组 `subscribers` 里线性更新/追加 `{fd, conn.id()}`（每个目录订阅连接通常就几条，线性扫一条缓存行比哈希表快得多），不打任何系统调用；
  - 首次订阅该目录 → 先用 `openat(root_fd, c_rel_path, O_PATH | O_DIRECTORY | O_CLOEXEC)` 打开目录描述符，再拼出 `"/proc/self/fd/<dir_fd>"` 传给 `::inotify_add_watch(inotify_fd_, ..., IN_CREATE | IN_DELETE | IN_MOVED_FROM | IN_MOVED_TO | IN_DELETE_SELF | IN_MOVE_SELF | IN_ONLYDIR)`（靠 fd 避免路径遍历竞态）；
  - **关键小规则**：首次挂完 watch 后顺手调 `cache_->invalidate_dir(rel_path)`——因为第一次扫目录发生于加 watch 之前，清掉这一次能让下一次 `list_dir` 覆盖掉「扫完到挂上 watch 之间」的空窗变动（已订阅的热路径前面直接返回了，不受影响）。
- **取消 `unwatch(rel_path, conn_fd)`**：从 `subscribers` 移除该连接并顺手清理已断开的旧连接；如果没人订阅了，调 `remove_watch(wd, true)` 执行 `inotify_rm_watch` 并联手 `WorkspaceCache` 和 `FileWatcher` 淘汰该目录和直接子文件缓存。
- **收到目录变更 `on_event()`**：
  1. 在栈上开 4 KiB 对齐缓冲（`alignas(inotify_event)`）循环 `::read()` 读空所有待处理 `inotify_event`；
  2. **队列溢出 `IN_Q_OVERFLOW`**：说明内核事件队列满、可能丢了目录移动/增删事件——直接全量清空目录缓存、让 `FileWatcher` 全清文件缓存和 watch，并把所有已注册 `wd` 全部标成待重扫；
  3. **`IN_IGNORED` / `IN_DELETE_SELF` / `IN_MOVE_SELF`**：级联淘汰整棵子树缓存（`subtree = true`），移除本地记录（`IN_IGNORED` 是内核已自动撤销，不再调 `inotify_rm_watch`）；
  4. **过滤服务端自己原子写产生的 `.tmp.` 噪音**：`write_file` 原子替换会先建 `<name>.tmp.<suffix>` 再 `renameat` 覆盖原文件。代码遇到文件名带 `.tmp.` 就跳过；如果它是 `IN_MOVED_FROM` 还把它的 `ev->cookie` 记进 `tmp_move_cookies`，随后遇到配对的 `IN_MOVED_TO`（目标文件）一看 cookie 对上也直接跳过——避免每次写文件都莫名其妙推一次整目录列表刷新；
  5. 真正的子目录删除或移动（`IN_ISDIR` 且 `DELETE/MOVED_*`）触发该子树的级联缓存与 `FileWatcher` 清理；
  6. 把本轮变动的 `changed_wds` 合并放进一个 `SubmitBatchGuard` 批量提交到 Worker 重扫（只唤醒一次）。
- **防抖合并状态机（`refreshing` / `dirty`）**：
  - `schedule_refresh(wd)` 先剔除已断连的订阅者，全空就直接 `remove_watch`；
  - 如果这个目录正在 Worker 里重扫（`refreshing == true`），只把 `dirty = true` 直接返回，绝不堆一堆重复的目录扫描任务；
  - 否则从 `refresh_pool_` 拿一个 `RefreshTaskContext*`，把仅捕获单指针 `[ctx]`（8B，稳进 24B SBO）的 lambda 扔进 Worker 调 `build_workspace_list_dir_event(rel_path)` 扫盘编码，再通过 `loop_.post_task([ctx]{ complete_refresh(ctx); })` 回到原 I/O 线程；
  - `complete_refresh()` 回收 `ctx`、剔除断连订阅者，如果存活订阅者 `> 1` 就开启 `broadcast = true` 走 `Frame::share_payload()` 零拷贝推给所有人；最后设 `refreshing = false`，如果期间 `dirty == true` 再立刻补扫一次！

---

## 第 5 章：慢路径封装、无锁 SPSC 队列、Dispatcher 与批量唤醒

凡是 `try_prepare_inline()` 返回 `false` 的请求（磁盘冷读、目录冷扫、写盘、KV、Git 子进程、PTY 启停与 Tab 补全），都要走慢路径交给 E-core Worker 池处理。这一章讲请求怎么打包成 128 字节节点、怎么零堆分配塞进 `SpscQueue`、8×4 通道矩阵怎么选人、以及怎么做到既不丢唤醒又在忙时 0 次 `futex`。

涉及模块：`src/rpc/connection_handler.cppm`、`src/rpc/connection_context.cppm`、`src/runtime/spsc_queue.cppm`、`src/runtime/dispatcher.cppm`、`src/runtime/worker_pool.cppm`。

### 5.1 慢路径限流、`RpcTaskContext` 128B 内存布局与 24B SBO

I/O 线程决定走慢路径后，连续做三步：
1. **单连接在途上限检查**：调 `conn.reserve_worker_request()`——只要当前连接发往 Worker 还没回来的请求数 `pending_ >= 64`（`max_inflight = 64`），直接返回 `false` 断连，防止一条恶意的慢请求连接把整机池子和内存撑爆；否则 `++pending_`；
2. **从本线程复用池借节点**：调 `slot.acquire_task(conn, request)`。每个 `IoSlotContext` 启动时预分配了 64 个 `RpcTaskContext`（池子上限 1024），优先从 `task_pool_` 尾部弹出复用的老节点，只有全池在途时才 `make_unique` 新建；把 `conn_fd`、`conn_id`、`kind/request_id/method/status` 和 `request.payload` 填进去（`std::string::assign()` 复用旧容量，小请求几乎零堆分配）；
3. **提交单指针闭包**：调 `slot.workers.try_submit(slot.io_id, [ctx] { execute_worker_request(ctx); })`。
   - `PoolTask` 是 `std::move_only_function<void()>`，在 libstdc++ 里的栈内小对象缓冲（SBO）上限是 **24 字节**；
   - 这个 lambda 只捕获了一个 `ctx` 指针（**8 字节**），稳稳放进 24B SBO，**打包任务本身 0 次 `malloc`**；
   - 如果全池队列满或正在停机导致 `try_submit()` 返回 `false`，立刻 `slot.recycle_task(ctx)` 把节点还回池子，返回 `false` 关连接。

下面就是这颗在「I/O 线程 → Worker 线程 → 原 I/O 线程」三站之间流转的 `RpcTaskContext` 精确字节布局——从最初的 256B（4 条缓存行）瘦身到 192B（3 行），最终压进 **恰好 128 字节（2 条缓存行）**，跨核一次来回只搬 2 条缓存行：

```text
rpc::detail::RpcTaskContext 精确内存布局（static_assert(sizeof == 128), alignas(64)）:
┌────────────────────────────────────────────────────────────────────────────┐
│ CL0 [ 0.. 63] —— 路由句柄 + 帧头 + payload 头部指针                          │
│   [ 0.. 7] IoSlotContext &  slot          (8B: 回包归属哪个 I/O 线程)       │
│   [ 8..15] RpcTaskContext * next_complete (8B: 侵入式无锁回包单链表指针)     │
│   [16..19] int              conn_fd       (4B: 目标连接 fd)                 │
│   [20..23] padding                        (4B)                              │
│   [24..31] uint64_t         conn_id       (8B: 目标连接世代号，防 fd 复用)  │
│   [32..55] Frame 头部字段                  (24B: length/kind/req_id/method/ │
│                                                 status + 对齐填充)          │
│   [56..63] frame.payload._M_dataplus      (8B: string 指针，前 8 字节)      │
├────────────────────────────────────────────────────────────────────────────┤
│ CL1 [64..127] —— payload 剩余部分 + 零拷贝外置正文所有权与视图               │
│   [64..87] frame.payload 剩余部分          (24B: length + 16B SSO 缓冲)      │
│   [88..111] frame.payload_owner           (24B: variant<shared_ptr, Pin>)  │
│   [112..127] frame.external_payload       (16B: string_view 零拷贝切片)     │
└────────────────────────────────────────────────────────────────────────────┘
（历史演进：256B [含 Frame+prepared 双份帧+weak_ptr] → 192B [删 weak_ptr] → 128B [删 prepared]）
```

### 5.2 `Dispatcher` 内存布局、8×4 通道矩阵与调度规则（`src/runtime/dispatcher.cppm`）

传统线程池是「一把锁保护一个全局任务队列」，4 个 I/O 线程和 8 个 Worker 线程 12 颗核全去抢这一把锁。Tina 彻底去掉了共享队列，改用 **8 个 Worker × 4 个 I/O = 32 条点对点单生产者单消费者（SPSC）通道矩阵**：

```text
                      4 个 P-core I/O 线程（各独享 1 行 IoDispatchContext）
                      IO-0         IO-1         IO-2         IO-3
                   (rr=0)       (rr=2)       (rr=4)       (rr=6)
                      │            │            │            │
     ┌────────────────┼────────────┼────────────┼────────────┼───────┐
     ▼                ▼            ▼            ▼            ▼       │
  Worker 0 [CL:state][CL:wake][CL:lanes] ──► lane[0] lane[1] lane[2] lane[3]
  Worker 1 [CL:state][CL:wake][CL:lanes] ──► lane[0] lane[1] lane[2] lane[3]
    ...                                         (共 8 × 4 = 32 条 SpscQueue)
  Worker 7 [CL:state][CL:wake][CL:lanes] ──► lane[0] lane[1] lane[2] lane[3]
     ▲                                          每条 128 槽 × 64B = 8 KiB
     └── 8 个 E-core Worker（每个独享 3 行 WorkerControl）   总计 256 KiB，常驻 L2/L3
```

每个 Worker 控制块和每个 I/O 上下文的缓存行隔离布局如下：

```text
WorkerControl（每个 Worker 占 3 条独立 64B 缓存行，共 192B）:
  CL0 [  0.. 63]: atomic<uint64_t> state{0}       <-- 当前在途+排队任务数（I/O 加、Worker 减）
  CL1 [ 64..127]: atomic<uint64_t> wake_epoch{0}  <-- 睡眠标记 Bit 0 + 唤醒纪元 Bits 1..63
  CL2 [128..191]: vector<unique_ptr<SpscQueue>> lanes  <-- 启动后只读，指向本 Worker 的 4 条通道

IoDispatchContext（每个 I/O 线程占 1 条独立 64B 缓存行，纯单线程无原子）:
  CL0 [ 0..63]:
    [ 0.. 7] size_t   rr_cursor          <-- 初始 (io * worker_count / io_count) % worker_count
                                             默认 4×8 错峰为 {0, 2, 4, 6}，冷启动不扎堆打 0 号 Worker
    [ 8..15] uint64_t waiting_wake_mask  <-- 本批次塞了任务、待统一唤醒的 Worker 位图（最多 64 核）
    [16..19] uint32_t batch_depth        <-- SubmitBatchGuard 嵌套深度（>0 时攒着一起唤醒）
```

`Dispatcher::try_submit(io_id, task, stopping)` 严格按以下 7 步走：
1. 在最多 `worker_count_`（8）次尝试里，调用 `select_lightest(io.rr_cursor, excluded_mask)`：从本 I/O 线程私有游标 `rr_cursor` 出发绕全池扫一圈，跳过本次已碰壁的 `excluded_mask`，用 `relaxed` 读每个 Worker 的 `state`（在途数），挑最轻的那个——**一旦遇到 `state == 0` 的完全空闲 Worker 直接短路选中**，并把 `rr_cursor` 推进到它的下一个；
2. 对选中的 `slot` 执行 **wait-free 占坑**：`slot.state.fetch_add(1, seq_cst)`（没有 CAS 重试循环）。若返回值 `>= kMaxOutstanding`（`1 << 62`，防御性溢出保护），立刻回滚并拉黑该 Worker 换人；
3. **停机全序复查**：占完坑立刻查 `if (stopping.load(seq_cst))`——若正在停机，调用 `rollback_reservation(slot)` 撤销占坑并返回 `false`；
4. **往专属 SPSC 通道塞任务**：调用 `slot.lanes[io_id]->try_push(std::move(task))`；
   - **关键契约**：`try_push()` 失败（队列满）时**绝不移动 `task`**，所以可以无缝换下一个最轻 Worker 重试；
5. 入队成功：如果当前在 `SubmitBatchGuard` 批次内（`io.batch_depth > 0`），只需执行一句纯本地位运算 `io.waiting_wake_mask |= (1ULL << *wid)`，连栅栏和原子读都先省下；不在批次内才调 `wake_worker(slot)`；
6. 如果该通道满了：调 `rollback_reservation(slot)`，把 `*wid` 加进 `excluded_mask`，继续循环试别的 Worker；
7. 8 个 Worker 全满才返回 `false`。

#### 两个容易忽略但非常关键的并发细节

**细节一：为什么 `state.fetch_add(1)` 和 `stopping.load()` 必须用 `seq_cst`？**
停机时，如果这里只用 `acquire`/`release`，CPU 的 Store Buffer（写缓冲）可能会把「先写后读」重排掉，导致**任务卡死在队列里但 Worker 已经退出了**：

```text
没有 seq_cst 时的 Store Buffer 死锁/丢单交错：

  I/O 线程（提交者）                       Worker 线程（准备退出）
  ──────────────────                       ──────────────────────
  1. 写 state += 1   (滞留在 Store Buffer) 1. 读 stopping_ == true (主线程已设)
  2. 读 stopping_    (提前读到 false!)     2. 读 state == 0       (还没看到对面的 +1!)
  3. 往 SPSC 塞进任务                      3. Worker 以为没活了，直接 return 退出!
     └── 结果：任务永远没人执行！

加上 seq_cst 后（x86-64 上 fetch_add 本身就是 lock xadd，自带全屏障，停机检查也极轻）：
  两边的“写”和“读”有了全局先后顺序——不可能同时“I/O 看到 stopping==false”
  又“Worker 看到 state==0”。只要 I/O 没看见停机，Worker 退出前就必然看见 state > 0，
  就不会退出，一直等到队列里这个任务跑完！
```

**细节二：为什么 `rollback_reservation()` 减完 `state` 还要调 `wake_worker(slot)`？**
假设主线程刚设了 `stopping_ = true`，Worker 准备退出前扫了一圈队列发现空，一查 `state` 发现是 `1`（其实是某个 I/O 线程刚 `fetch_add(1)` 占坑，紧接着发现 `stopping_ == true` 准备撤销），于是 Worker 以为还有任务在路上，就去 `wake_epoch.wait()` 休眠等任务了。如果不在这时唤醒它，等 I/O 线程把 `state` 减回 `0` 后，Worker 就会永远睡在 `wait()` 里起不来！顺手 `wake_worker(slot)` 一下，保证它醒来看到 `stopping_ == true && state == 0` 干净退出。

### 5.3 `SpscQueue<PoolTask>` 内存布局与 64B 物理步长（`src/runtime/spsc_queue.cppm`）

每条通道都是单生产者（固定 1 个 I/O 线程）、单消费者（固定 1 个 Worker 线程），因此**全程不需要任何 CAS 或 RMW（`lock` 前缀）指令**，只需要普通读写加上 `acquire`/`release` 内存序。

为了把多核间的缓存行干扰压到最低，`SpscQueue` 把只读头、生产游标、消费游标和每个环形槽位全都按 64 字节切开：

```text
SpscQueue<PoolTask> 精确内存布局（控制头 3 条 CL + 128 个 64B 槽位 = 8.2 KiB/条）:
┌────────────────────────────────────────────────────────────────────────────┐
│ CL0 [  0.. 63] —— 构造后只读元数据（双核 L1d 长期 Shared 态零同步）          │
│   [ 0.. 7] const size_t            capacity_ (128，必为 >=2 的 2 的幂)      │
│   [ 8..15] const size_t            mask_     (127 = capacity_ - 1)         │
│   [16..23] unique_ptr<Slot[]>      slots_    (指向一次性分配的 128 槽数组)   │
├────────────────────────────────────────────────────────────────────────────┤
│ CL1 [ 64..127] —— 生产者（I/O 线程）独占写热点                               │
│   [64..71] atomic<uint64_t>        tail_{0}        (单调 64 位写序号)       │
│   [72..79] uint64_t                cached_head_{0} (本地缓存的消费者读序号)  │
├────────────────────────────────────────────────────────────────────────────┤
│ CL2 [128..191] —— 消费者（Worker 线程）独占写热点                            │
│   [128..135] atomic<uint64_t>      head_{0}        (单调 64 位读序号)       │
│   [136..143] uint64_t              cached_tail_{0} (本地缓存的生产者写序号)  │
└────────────────────────────────────────────────────────────────────────────┘

slots_[0..127] 数组布局（每个 Slot 强制 alignas(64)，物理步长 = 64B）:
  Slot[0]   [  0.. 63]: std::optional<PoolTask> (40B: 32B move_only_function + bool/pad) + 24B pad
  Slot[1]   [ 64..127]: std::optional<PoolTask> + 24B pad
  ...
  Slot[127] [8128..8191]: std::optional<PoolTask> + 24B pad
```

这里有三个很容易被忽略但效果很实在的小设计：
1. **双端本地缓存游标（`cached_head_` / `cached_tail_`）**：
   - 生产者 `try_push` 先拿本核 L1 里的 `t - cached_head_ >= capacity_` 判断满不满——只要本地视角没满，**连消费者的 `head_` 缓存行碰都不碰**！只有本地视角看似满了，才跨核 `head_.load(acquire)` 刷新一次 `cached_head_`；
   - 消费者 `try_pop` 对称：只要 `h != cached_tail_`，连续消费一整批任务完全不碰生产者的 `tail_` 缓存行；空了才跨核 `tail_.load(acquire)` 刷新一次；
   - 稳态高吞吐下，跨核同步游标的次数从「每次 1 次」骤降为「平均每 128 次才 1 次」。
2. **为什么要给每个 `Slot` 加上 `alignas(64)`（宁可把 40B 扩成 64B）？**
   RPC 正常运行时，队列深度经常只有 1~3 个任务。如果 `Slot` 紧挨着排（40B 一个），那么 I/O 线程写 `Slot[k+1]` 时，和 Worker 正在读/清空的 `Slot[k]` 就很可能落在同一条 64B 缓存行里，两颗核对着同一条缓存行疯狂抢所有权（伪共享乒乓）。把每个 `Slot` 拉开到 64B 独立缓存行后，`Slot[k]` 和 `Slot[k+1]` 井水不犯河水；而且 `128 × 64B × 32 条 = 256 KiB`，相对于 i9-14900HX 36 MiB 的 L3 缓存不到 0.7%，极其划算。
3. **取出立刻 `slot.item.reset()` 再推进 `head_`**（`try_pop` 第 86~87 行）：
   - 先把 `PoolTask` 移出，马上 `reset()` 析构槽内 `optional`（释放里面可能捕获的任何句柄），最后才 `head_.store(h + 1, release)`；
   - 这条 `release` 与生产者刷新时的 `head_.load(acquire)` 配对，确保生产者复用 `slots_[t & mask_]` 执行 `emplace()` 时，消费者对这个槽位的 `reset()` 早已完成。

### 5.4 `SubmitBatchGuard` 与基于 Dekker 协议的零冗余批量唤醒

在 `dispatch_requests()` 和 `DirWatcher::on_event()` 入口，都会在栈上构造一个 RAII 守卫 `SubmitBatchGuard`：
- 构造时 `batch_depth++`；单轮 `recv` 可能一次性解出十几条慢请求，每条 `try_submit()` 入队后只往本线程私有的 `waiting_wake_mask` 置 1 个 bit，**完全不打栅栏、不碰任何 Worker 的 `wake_epoch`**；
- 等一整轮收包结束，`SubmitBatchGuard` 析构调 `flush_submit_batch()`：
  1. 若 `waiting_wake_mask == 0`（全是快路径命中），直接返回，0 开销；
  2. 否则**整个批次只打 1 次 `std::atomic_thread_fence(seq_cst)`**；
  3. 用硬件指令 `std::countr_zero(mask)`（`tzcnt`）和 `mask &= (mask - 1)`（`blsr`）逐个挑出被置位的 Worker，调 `wake_worker_after_fence()`。

而唤醒本身靠的是 `wake_epoch` 的 64 位位图：

```text
WorkerControl::wake_epoch (uint64_t) 位布局:
  Bits [63..1]                                                   Bit 0
 ┌──────────────────────────────────────────────────────────────┬──────────────┐
 │                单调唤醒纪元 epoch（每次唤醒 +2）                │ kSleepingBit │
 │      防 wake_epoch.wait(parked_epoch) 遇到 ABA 虚假沉睡       │  1=准备/已睡  │
 └──────────────────────────────────────────────────────────────┴──────────────┘
```

生产者唤醒与 Worker 休眠构成标准的 **Dekker 双向全序协议**，直接看这张时序图就能秒懂它怎么做到「**忙时 0 次 `futex`，闲时绝不丢唤醒**」：

```text
  P-core I/O 线程（批量提交结束）                  E-core Worker 线程（队列扫空准备睡）
  ──────────────────────────────                  ──────────────────────────────────
  A1. SPSC try_push: tail_.store(t+1, release)    B1. wake_epoch.fetch_or(kSleepingBit)
      (把任务写进队列并推进 tail_)                      (宣告“我要睡了”, 得 parked_epoch)
  A2. atomic_thread_fence(seq_cst)                B2. atomic_thread_fence(seq_cst)
      ═══════ 全局内存全序栅栏 ═══════                 ═══════ 全局内存全序栅栏 ═══════
  A3. 读 wake_epoch:                              B3. 二次扫所有 4 条 SPSC lane:
      - 如果 Bit 0 == 0 (Worker 还醒着):               - 发现新任务 → 清 Bit 0 直接干活!
        直接跳过！0 次 CAS，0 次 futex 系统调用!         - 仍全空 → 复查 stopping && state==0
      - 如果 Bit 0 == 1 (Worker 准备/已经睡了):        B4. wake_epoch.wait(parked_epoch, acquire)
        CAS 把 wake_epoch 改为 (cur + 2) & ~1            (仅当值仍等于 parked_epoch 才进内核睡；
        成功后调 notify_one() (futex wake)                若 A3 已经把 epoch +2 了，wait 立刻返回！)
```

- **绝对不会丢唤醒**：由于 A2 和 B2 两条 `seq_cst` 栅栏的存在，不可能出现「A3 没看到 B1 置上的睡眠位」的同时「B3 又没看到 A1 推出的新任务」。至少有一方会看见对方的动作——要么 Worker 二次扫描直接捞起任务不睡，要么 I/O 看见 `kSleepingBit == 1` 把 `wake_epoch` 加 2 并调 `notify_one()`；就算 Worker 还没来得及走进 `futex wait`，等它走进 B4 一比对发现 `wake_epoch != parked_epoch`，也会直接醒来干活！
- **忙时零系统调用**：只要 E-core Worker 正在连续跑任务，`kSleepingBit` 一直是 `0`。I/O 线程在 A3 做一次普通的 `load(relaxed)` 看到 Bit 0 是 0 就直接走人，连原子写（CAS）都不用做，彻底消灭热路径上的 `futex` 唤醒抖动。

---

## 第 6 章：Worker 全业务路径详解（文件、目录、写盘、KV、Git、终端）

任务从 `SpscQueue` 投递过来后，8 个跑在 E-core（CPU 16..23）上的 Worker 线程接手干活。这一章按执行顺序把 Worker 主循环和全部 4 大业务模块（Workspace、KV、Git、Terminal）的工作规则一次讲透。

涉及模块：`src/runtime/worker_pool.cppm`、`src/rpc/connection_handler.cppm`、`src/service/file.cppm`、`src/service/file_watcher.cppm`、`src/ide/server_file*.cppm`、`src/ide/server_directory.cppm`、`src/service/kv.cppm`、`src/service/git*.cppm`、`src/ide/server_git.cppm`、`src/service/terminal*.cppm`、`src/ide/server_terminal*.cppm`。

### 6.1 Worker 主循环与异常兜底

每个 Worker 跑 `WorkerPool::worker_loop(worker_id)`：
1. **公平轮询 4 条 SPSC 通道（`pop_from_lanes`）**：手里维护一个私有游标 `lane_cursor`（0..3），每次从 `lane_cursor` 出发扫一圈 4 个 I/O 线程的通道，只要从 `idx` 弹出一条任务，就把 `lane_cursor` 推进到 `(idx + 1) % 4`——避免 0 号 I/O 线程流量大时饿死 3 号 I/O 线程；
2. **执行任务（`execute_task`）**：
   - 先在栈上建一个 `CountGuard`，保证无论任务正常结束还是抛异常，析构时都执行 `slot.state.fetch_sub(1, acq_rel)` 扣减在途计数；
   - 执行 `task()` 之后马上 `task = {}` 释放闭包资源，再退出 `CountGuard` 扣计数——确保 `pending_cnt()` 归零时连闭包析构也已经彻底跑完；
3. **空载退出或休眠**：扫完一圈 4 条通道全空，如果 `stopping_ && slot.state == 0` 就直接退出线程；否则进入第 5 章讲过的 Dekker 休眠协议（置 `kSleepingBit` → `seq_cst` 栅栏 → 二次扫通道 → 复查停机 → `wake_epoch.wait()`）。

落到具体的 RPC 业务上，闭包调的是 `execute_worker_request(RpcTaskContext *ctx)`：
- 直接原地把 `ctx->frame.kind = Kind::response`（保留 `request_id` 和 `method`，不用再造一份新 `Frame`）；
- 按 `method_group(method)` 分发进 KV / Workspace / Terminal / Git 四个子模块；
- 外层兜住 `std::bad_alloc`（清外置载荷，回 `Status::resource_exhausted`）和其它一切异常（清外置载荷，回 `Status::internal`）；
- 最后调用 `ctx->slot.complete_from_worker(ctx)` 把节点无锁推回原 I/O 线程（第 7 章细讲）。

### 6.2 Workspace 冷读与 16 分片 `FileWatcher`（`ide.server:read`、`service.file_watcher`）

#### 1. 文件冷读 `handle_workspace_read_file()` 完整 7 步

I/O 线程快路径没命中缓存时，请求来到 Worker 执行冷读：
1. **零拷贝解码 + `thread_local` 路径缓冲**：解出 `(path, offset, max_bytes)`，调 `c_rel_path(req->path)` 把路径合法性校验并补 `'\0'` 拷进线程局部 `char buf[PATH_MAX]`（4 KiB）。之所以放进 `thread_local` 而不是栈上，一是不再每次进函数都给 4 KiB 栈帧压 Stack Canary，二是后面如果走非缓存读改写了 `frame.payload`，`rel_path` 依然有效；
2. **二查 L2 缓存 + 问 Ghost 准入资格**：调 `cache.get_file(rel_path, &epoch, &admit)`：
   - 如果刚才排队期间别的 Worker 已经把同一个文件读进缓存了，直接零拷贝切片返回，省一次磁盘读；
   - 如果还是没命中，同时拿到当前桶的 `epoch` 和 Ghost 过滤结果 `admit`（`true` 才值得回填缓存，`false` 说明是一次性冷扫）；
3. **相对根 fd 打开文件**：`::openat(root_fd, c_path, O_RDONLY | O_CLOEXEC)`——绕开每次拼绝对路径和从 `/` 逐级遍历，从已经打开的 `~/projects` 目录 fd 直接往下走；
4. **读前取快照与 64 位 FNV-1a 版本号（OCC 乐观并发控制）**：
   - `::fstat(fd, &st_before)` 确认是普通文件（`S_ISREG`）；
   - 算 `rev_before = file_revision(st_before)`：用 64 位 FNV-1a 哈希把 `st_dev`、`st_ino`、`st_size`、`st_mtim.{tv_sec, tv_nsec}`、`st_ctim.{tv_sec, tv_nsec}` 共 7 个字段（每个按小端 8 字节喂进去，不受结构体 padding 影响）混成一个 64 位指纹；
   - 判定本轮能不能进缓存：`cacheable = try_full_file && admit && file_size <= 2 MiB`。
5. **`resize_and_overwrite` 零清零读盘（含 OOM 降级）**：
   - 如果 `cacheable == true`：分配 `shared_ptr<ReadFileResponse>`，准备从 `offset = 0` 读整个文件；
   - 如果 `cacheable == false`（Ghost 拒收、超 2 MiB、或大内存分配失败）：直接借用 `frame.payload`，**在开头预留 16 字节头**（写好 `[u64 file_size][u64 rev_before]`），只从 `req->offset` 读最多 `max_bytes` 字节！
   - 使用 C++23 `std::string::resize_and_overwrite(header + length, ...)`：让 `::pread()` 直接写进刚分配的裸内存里，跳过传统 `resize()` 先把整段内存 `memset` 成 0 再立刻被 `pread` 覆盖的白工；
   - **OOM 降级**：如果给 2 MiB 整文件分配缓存缓冲区抛了 `std::bad_alloc`，绝不直接报错失败——置 `try_full_file = false` 回到循环头，只为当前客户端请求的那一小段切片重新分配内存重试一次！
6. **分支 A（`cacheable == true`）：挂 `FileWatcher` 并回填缓存（7 次系统调用路径）**：
   - 调 `file_watcher.cache_file_if_current(rel_path, root_fd, c_path, fd, complete, epoch)`：
     1. 拼出 `"/proc/self/fd/<fd>"`，调 `::inotify_add_watch(w.fd, inode_path, IN_MODIFY | IN_CLOSE_WRITE | IN_ATTRIB | IN_DELETE_SELF | IN_MOVE_SELF)` 精准监听刚刚读的这个 inode；
     2. 挂好 watch 后，立刻按路径调一次 `::fstatat(root_fd, c_path, &current, 0)`，核对 `file_revision(current) == rev_before`——这一步把「`openat` → `pread` → `add_watch`」整段窗口全部封死，确认文件在读的过程中既没被改写也没被 `rename` 换过 inode；
     3. 核对通过才调 `cache.put_file(rel_path, complete, epoch)`。一旦成功拿到 `Pin`，直接零拷贝切片响应返回；如果回填被拒绝（例如期间桶 `epoch` 变了），退回第 7 步走按 fd 校验返回，同时撤掉无用的 watch。
7. **分支 B（`cacheable == false`，含 Ghost 拒绝的一次性冷文件）：仅 5 次系统调用路径**：
   - 不碰 `FileWatcher`、不碰 `inotify_add_watch`/`inotify_rm_watch`、不碰缓存锁！
   - 只对刚才读完的 `fd` 调一次 `::fstat(fd, &st_after)`：只要这个 inode 在读的过程中 `rev_before == file_revision(st_after)`（没被并发改写），直接把已经写好 16B 头 + 正文的 `frame.payload` 返回给客户端；如果发现读半截被人改了，跳回第 4 步重新读一遍。

#### 2. 16 分片 `FileWatcher` 内存布局与防死锁锁序（`src/service/file_watcher.cppm`）

为什么 `FileWatcher` 要独立于 `DirWatcher`？因为客户端完全可能没调过 `list_dir` 就直接 `read_file`，缓存下来的文件同样需要 `inotify` 失效保护。而且 8 个 Worker 会并发对冷文件做 `add_watch`/`rm_watch`，全局一把锁加一根 `inotify` fd 会严重撞车，所以 `FileWatcher` 按路径哈希切成了 **16 个独立分片**（全部挂在 0 号 I/O 线程的 `EventLoop` 上收事件）：

```text
service::FileWatcher 内存布局:
├── std::array<Watches, 16> watches_  （按 TransparentStringHash(path) % 16 分片）
│     每个 Watches（alignas(64) 独立缓存行，避免 8 个 Worker 抢邻片伪共享）:
│       ├── std::mutex mutex
│       ├── int fd  (-1=unstarted 供单测裸用; -2=disabled 停机或失败; >=0 独立 inotify fd)
│       ├── unordered_map<string, int /*wd*/>           paths    (路径 → wd)
│       └── unordered_multimap<int /*wd*/, string_view> aliases  (wd → 硬链接别名，借用 paths 的 key)
├── net::EventLoop *loop_  (固定挂在 0 号 I/O 线程)
└── WorkspaceCache *cache_
```

因为 `WorkspaceCache` 淘汰缓存要通知 `FileWatcher` 删 watch，而 `FileWatcher` 收到文件修改又要通知 `WorkspaceCache` 失效缓存，两者互相调用最容易搞出 AB-BA 死锁。Tina 用一条非常清楚的规矩把它彻底防死：

```text
全链路锁顺序规则（永远单向：Watcher 锁 ──► Cache Shard 锁，绝不反向嵌套）：

  路径 1（Cache 容量淘汰 → 删 watch）：
    ShardedLruCache::put() ──► [持 shard.mutex 摘链] ──► [先释放 shard.mutex!]
        ──► 调 on_evict_ ──► FileWatcher::unwatch_if_uncached()
        ──► [拿 w.mutex] ──► cancel_file_fill_if_absent() ──► [拿 shard.mutex 推进 epoch]

  路径 2（文件被改 → 失效缓存）：
    FileWatcher::on_event() ──► [拿 w.mutex 摘下 paths 节点 & rm_watch] ──► [先释放 w.mutex!]
        ──► cache_->invalidate_file(path) [拿 shard.mutex]
        ──► unwatch_if_uncached(path)     [拿 w.mutex → 拿 shard.mutex 兜底清理并发新 watch]

  路径 3（冷读回填）：
    FileWatcher::cache_file_if_current():
        watch_inode() [拿 w.mutex → 放 w.mutex]
        ──► cache_->put_file() [拿 shard.mutex → 放 shard.mutex]
```

另外 `on_event()` 还有一个很贴心的设计：**一次变更直接撤 watch**。收到文件 `IN_MODIFY`/`IN_CLOSE_WRITE`/`IN_ATTRIB` 后，直接把内核 watch 摘掉并使缓存失效；如果后面没人再读这个文件，它就不再占一个内核 `inotify` 槽位；如果再有人读，重新走冷读自然会给最新 inode 重新挂上 watch。

### 6.3 目录冷扫与项目列表（`ide.server:dir`、`service.file`）

- **`workspace_list_dir` 冷扫**：
  1. 先二查 L2 `cache.get_dir(rel_path, &epoch)` 防止并发重复扫；
  2. 调 `read_directory_payload(root_fd, c_path, rel_path, *payload)`：
     - `::openat(root_fd, c_path, O_RDONLY | O_DIRECTORY | O_CLOEXEC)` + `::fdopendir()` 枚举全部项（跳过 `.` 和 `..`）；
     - 优先看 `dirent::d_type` 判别类型（文件 / 目录 / 软链），只有遇到 `DT_UNKNOWN`（比如某些不返回 `d_type` 的文件系统）才回退调 `::fstatat(dfd, name, &st, AT_SYMLINK_NOFOLLOW)`；
     - **紧致双数组避免小字符串分配**：不建 `vector<string>`，而是把所有文件名连续塞进一根 `std::string names`，用一个极小的 `struct EntrySpan { uint32_t offset; uint16_t len; DirEntryType type; }` 记下位置和类型；
     - 按名字字典序 `std::sort` 排好 `entries` 后，单遍直接把协议格式 `[u16 dirLen][dir][u8 type][u16 nameLen][name]...` 编码进 `std::string`；
  3. 放进 `cache.put_dir(rel_path, payload, epoch)`（缓存直接存**编好码的协议字节串**，以后所有命中都零编码直接发），最后把 `Pin` 挂进 `frame.payload_owner` / `frame.external_payload` 返回（回到原 I/O 线程时再由 `deliver_worker_response` 顺手挂 `DirWatcher::watch()`）。
- **`workspace_list_projects`**：`::openat(root_fd, ".", O_RDONLY | O_DIRECTORY | O_CLOEXEC)` + `::fdopendir()`，筛出非 `.` 开头的一级子目录（同样先看 `DT_DIR`，`DT_UNKNOWN` 才 `fstatat`），按名称升序编成 `[u16 len][name]...` 返回。

### 6.4 原子写盘 `handle_workspace_write_file()` 完整 9 步（`ide.server:write`）

写文件既要防止两个并发写入把文件写花，又要支持客户端传 `expected_revision` 做乐观锁冲突检测，还要保证崩溃断电时不会留下半截坏文件：

1. **解码 + 路径校验**：解出 `(path, expected_revision, content)`，用 `c_rel_path()` 校验并补 `'\0'`；
2. **64 路路径分片互斥锁**：`std::lock_guard lock(path_mutex_for(rel_path))`（静态 64 把 `std::mutex` 数组，按路径哈希取模），串行化进程内对同一文件的并发写操作，互不阻塞其他路径；
3. **第一次 `fstatat(..., AT_SYMLINK_NOFOLLOW)`**：确认目标是存在的普通文件（禁止覆盖符号链接防止越权逃逸），算 `current_rev`；如果 `current_rev != expected_revision`，直接回 `Status::conflict` 并附带 8 字节 `[u64 current_rev]` 告知客户端最新版本号；
4. **同目录独占建临时文件**：调 `create_temp_sibling()`——在独立的 `thread_local char tmp_path[PATH_MAX]` 里拼出 `<rel_path>.tmp.<base36(tid_tag)>_<base36(++seq)>`，以 `O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC` 权限 `0600` 调用 `::openat()`（撞名最多重试 16 次）；用 `::fchmod()` 复制原文件的 `0777` 权限位；
5. **写全并刷盘**：循环写完全部 `content`，然后调 `::fsync(tmp_fd)` 确保数据与元数据落盘；任意一步失败立刻关闭并 `::unlinkat()` 删掉临时文件；
6. **记录临时文件快照并关 fd**：如果 `content.size() <= 2 MiB`，在关 `tmp_fd` 前先 `::fstat(tmp_fd, &written)` 记下刚写好的 `dev/ino/size/mtim`；
7. **第二次 `fstatat` 复查外部修改**：在 `rename` 前再查一次目标文件，如果刚才写盘+`fsync` 这段时间被外部编辑器改过了（`recheck_rev != expected_revision`），立刻 `unlinkat` 临时文件并返回 `Status::conflict`；
8. **POSIX 原子替换 + 失效旧缓存**：执行 `::renameat(root_fd, tmp_path, root_fd, c_path)` 原子换掉目标文件（`DirWatcher` 会认出 `.tmp.` + `cookie` 自动过滤掉这次自产自销的目录噪音）；紧接着 `file_watcher.unwatch_file(rel_path)` 撤掉指向旧 inode 的监听，并调 `epoch = cache.invalidate_file(rel_path)` 作废旧缓存并拿到新桶代数；
9. **`O_PATH` 五字段核验回填缓存**：用 `openat(..., O_PATH | O_NOFOLLOW | O_CLOEXEC)` 打开替换后的目标，核对 `st_dev`、`st_ino`、`st_size`、`st_mtim.tv_sec`、`st_mtim.tv_nsec` 5 个字段是否全部等于第 6 步记下的 `written`——全对上说明还没被别人改过，顺手调用 `file_watcher.cache_file_if_current()` 把新内容直接热回填进缓存并挂上新 inode 的监听（`bad_alloc` 静默忽略，不影响写盘成功），最后回 `Status::ok` + `[u64 new_rev]`！

### 6.5 共享内存 KV 服务（`src/service/kv.cppm`）

8 个 Worker 共用一个 `KvState { std::mutex mutex; KvService service; }`（`KvService` 内部是 `std::unordered_map<std::string, std::string>`）：
- `kv_set`：找负载里第一个 `'\n'` 分隔 key 和 value（所以 value 里可以随便带换行，但必须有 `'\n'` 且 key 非空），插入/更新后回 `"OK"`；
- `kv_get`：查到回原 value，查不到回 `Status::not_found` + `"NOT_FOUND"`；
- `kv_del`：删掉回 `"OK"`，不存在回 `Status::not_found` + `"NOT_FOUND"`。

### 6.6 Git 子进程管理与零拷贝编码（`src/service/git*.cppm`、`src/ide/server_git.cppm`）

Git 模块支持 `git_status`、`git_diff`、`git_log` 三个命令，全在 E-core Worker 里跑，围绕安全性、防管道死锁和零冗余分配做了四处精细处理：

1. **4 级仓库目录定位（`open_git_repo_dir`）**：
   - 先用 `is_valid_workspace_rel_path()`（非空时）或 `workspace_root_fd()` 拦截越权路径；
   - 如果传了非空 `rel_path`，用 `openat(root_fd, c_path, O_RDONLY | O_DIRECTORY | O_CLOEXEC)` 打开，向上检查找 `.git`；
   - 如果传了空路径，按「`~/projects` 自身是仓库 → 其唯一子仓库 → 当前工作目录」的顺序回退查找。
2. **防命令行选项注入（`valid_git_ref`）**：
   - `git_diff` 的 `base_branch` / `target_branch` 严禁以 `'-'` 开头（防止客户端传 `--output=/etc/...` 变成 git 参数），禁止空白、控制字符、`..`、`@{`、`~`、`^`、`:`、`?`、`*`、`[`、`\` 等非法字符。
3. **双管道 `pipe2 + poll` 防死锁执行器（`run_git_command`）**：
   - 用 `::pipe2(..., O_CLOEXEC)` 分别建 `stdout` 和 `stderr` 两根独立管道；
   - `fork()` 子进程里：先 `::fchdir(repo_dir_fd)` 切到目标仓库目录，把 `stdin` 重定向到 `/dev/null`，把 `stdout`/`stderr` 重定向到管道写端，把其余环境变量和超时约束配好，最后 `::execvp("git", argv)`（注意 `git_status`/`git_log`/同分支 `git_diff` 的 `argv` 全是 **`static constexpr` 编译期常量数组**，零运行时分配！）；
   - 父进程把两根读端都设非阻塞，在一个 `::poll()` 循环里**同时**读 `stdout`（上限 = 最大帧长减 13B）和 `stderr`（上限 64 KiB）——避免子进程 `stderr` 写满 64 KiB 管道内核缓冲而父进程死等 `stdout` 的经典死锁；
   - 统一设 **15 秒**单调时钟超时；超时或输出超上限时向子进程发 `SIGKILL` 并 `waitpid` 干净回收，映射为 `Status::timeout` 或 `Status::resource_exhausted`。
4. **两处零堆分配巧思**：
   - **跨分支 `git_diff` 原地左移 1 字节补 `'\0'`**（`handle_git_diff`）：请求载荷格式是 `[u16 pathLen][path][u16 baseLen][base][target]`。`execvp` 需要 C 风格 `'\0'` 结尾字符串，`target` 刚好在 `std::string` 末尾自带 `'\0'`，但 `base` 后面紧贴着 `target` 没地方放 `'\0'`。而 `base` 前面那 2 字节 `baseLen` 我们已经读完了！代码直接用 `std::memmove` 把 `base` 往左挪 1 字节，腾出来的那个空位刚好写上 `'\0'`——连两个分支名都省掉了 `std::string` 拷贝！
     ```text
     frame.payload 原始字节:
       ... [baseLen 高字节][baseLen 低字节][ b ][ a ][ s ][ e ][ t ][ a ][ r ][ g ][ e ][ t ]['\0']
                                            ▲                   ▲
                                       base_offset         target_cstr (末尾天然带 '\0')

     左移 1 字节并补 '\0' 后（零堆分配直接喂给 execvp argv[]）:
       ... [baseLen 高字节][ b ][ a ][ s ][ e ]['\0'][ t ][ a ][ r ][ g ][ e ][ t ]['\0']
                           ▲                          ▲
                      base_cstr                  target_cstr
     ```
   - **`git_status -z` 与 `git_log -z` 单遍直编**：直接用 `git status --porcelain=v1 -z` 和 `git log --all --topo-order -n 100 -z --pretty=format:%h%x1f%p%x1f%D%x1f%an%x1f%ct%x1f%s`，从 `net::Buffer` 视图直接按 `'\0'` 和 `0x1F` 切片编码写进 `frame.payload`（遇到多 parent 时先在输出串占 1 字节 `0`，边解析边追加 parent，最后原位回填 `parent_count`），不建任何中间 `vector<Commit>` 对象。同时这些大函数故意不标 `inline`，免得把 E-core 的 64 KiB L1i 撑爆。

### 6.7 交互式终端 PTY 与 Tab 补全（`src/service/terminal*.cppm`、`src/ide/server_terminal*.cppm`）

每个 `IoSlotContext` 里都内嵌一个独立的 `TerminalManager`，负责该 I/O 线程上所有连接开启的伪终端（PTY）会话。

#### 1. `TerminalManager::Session` 内存布局与线程分工

```text
TerminalManager::Session 线程归属划分:
┌────────────────────────────────────────────────────────────────────────────┐
│ 启动后只读的基本身份:                                                       │
│   uint32_t terminal_id / int conn_fd / int master_fd / pid_t child_pid     │
├────────────────────────────────────────────────────────────────────────────┤
│ 仅所属 I/O 线程读写的无锁收发区（EventLoop 驱动 master_fd）:                │
│   net::Buffer write_buffer{1024}  <-- 待写入 master_fd 的键盘输入队列       │
│   std::string read_carry          <-- 跨 read() 识别完成标记的残留尾巴      │
│   bool        running_command     <-- 正在跑用户命令吗？(true 才触发完成事件)│
│   bool        closed              <-- 已关闭标记，防重复清理                │
├────────────────────────────────────────────────────────────────────────────┤
│ Worker 线程与 I/O 线程的 Tab 补全交接区:                                    │
│   atomic<bool> tab_completing     <-- true 时 I/O 线程暂时让出 master_fd 读权│
│   std::mutex   tab_mutex          <-- 串行化同一终端的并发 Tab 请求         │
└────────────────────────────────────────────────────────────────────────────┘
```

注意：**`master_fd` 不能复用 `net::Socket`**，因为它是 Linux 伪终端字符设备而不是网络套接字——对它调 `::recv()`/`::send()` 会报错 `ENOTSOCK`，而且子进程 Bash 退出时 `::read(master_fd)` 返回的不是 `0 (EOF)` 而是 `-1` 伴随 `errno == EIO`！

#### 2. 四种核心操作的运行规则

1. **启动 Shell（`terminal_state` `"start"`，Worker 线程）**：
   - `spawn_bash_pty()` 先用 `::pipe2(err_pipe, O_CLOEXEC)` 建一根侦测 `execvp` 成败的秘密管道（如果 `execvp("bash")` 成功，内核自动关闭写端，父进程 `read` 立刻返回 `0`；失败则子进程把 `errno` 写进管道再 `_exit(127)`）；
   - 调 `::forkpty(&master_fd, nullptr, nullptr, &ws)`（初始窗口 `24 × 80`）创建 PTY 主从设备并派生子进程；
   - 子进程里关掉 `ECHOCTL`（不把 `Ctrl+U` 打印成 `^U`）、切目录到 `~/projects`、清空 `PS1=""`，并设置核心的 `PROMPT_COMMAND`：
     ```bash
     bind 'set enable-bracketed-paste off' >/dev/null 2>&1; printf '\033]777;__TINA_DONE__\007'
     ```
     这样每次 Bash 执行完一条命令准备等下一次输入时，都会吐出这段不可见的私有 OSC 标记；然后执行 `bash --norc --noprofile -i`；
   - 父进程把 `master_fd` 设为 `O_NONBLOCK | FD_CLOEXEC`，调 `wait_initial_prompt()` 最多等 250 ms 排空 Bash 启动时吐的第一条标记；
   - 在 `sessions_` 注册 `shared_ptr<Session>`，然后用 `loop_.post_task()` 把 `master_fd` 挂回所属 I/O 线程的 `EventLoop`（回调里只捕获 `weak_ptr<Session>`，绝不延长生命周期）。
2. **输入命令（`terminal_input`，I/O 线程内联零跨核！）**：
   - 直接在 I/O 线程里把命令文本写进 `session->write_buffer`，若文本末尾没有 `\n`/`\r` 自动补 `\n`（或者控制字符原样发），把 `running_command = true`；
   - 尝试立刻 `::write(master_fd, ...)` 写出一波；如果写不完遇到 `EAGAIN`，调 `loop_.modify_event(master_fd, read | write)` 挂上 `EPOLLOUT`，等内核 PTY 缓冲腾出空间再续写；马上给客户端回 `"OK"`。
3. **PTY 输出流与半包防截断（`on_pty_event` → `process_pty_output`，I/O 线程）**：
   - `master_fd` 可读时（且 `tab_completing == false`），循环 `::read()` 到 4 KiB 栈缓冲，拼到 `read_carry` 后扫 `\033]777;__TINA_DONE__\007` 完成标记：
     - 找到了标记：把标记之前的真实命令输出按最大 **64 KiB** 分块封装为 `Method::terminal_output`（`Kind::event`）推送给客户端，如果 `running_command == true`，把 `running_command` 清 `false` 并补推一条 `Method::terminal_state` 事件告诉前端“命令跑完了”；
     - 没找到标记时，**不能一股脑全发出去**——万一这次 `read()` 刚好把 21 字节的 `\033]777;__TINA_DONE__\007` 切成了两半（比如前 5 字节留在尾巴），发出去就会在客户端屏幕上乱码且丢掉完成事件！所以用 `safe_output_prefix_len()` 专门留出可能是标记前缀的那截尾巴存在 `read_carry` 里，只把前面确认安全的部分推走；
   - 当 `::read()` 返回 `0` 或 `-1 && errno == EIO`（或者 `EPOLLHUP`/`EPOLLERR`），说明 Bash 已经退出了：把 `read_carry` 剩下的内容全刷出，推一条 `terminal_state` 退出事件，调 `cleanup_session()` 摘 epoll、关 `master_fd`、`kill(SIGHUP)` + `waitpid(WNOHANG)` + 必要时 `SIGKILL` 彻底回收子进程。
4. **Tab 补全（`terminal_on_tab`，Worker 线程）**：
   - 拿 `session->tab_mutex` 并把 `tab_completing.store(true, release)`（通知 I/O 线程先别抢读 `master_fd`）；
   - 通过 `write_all_timed()` 往 `master_fd` 依次发 `\x05\x15`（`Ctrl+E` 移到行尾 + `Ctrl+U` 清空当前行）→ 排空残余回显 → 发用户输入文本 + `'\t'`；
   - 用 `poll()` 收集 Readline 吐回来的补全字节流，再发一次 `\x05\x15` 清回干净命令行；
   - 把 Readline 返回的复杂控制流送进轻量级 **ANSI 单行光标模拟器** `parse_pty_tab_completion()`：逐字节模拟 `\r` 回行首、`\n` 换最终重绘行、`\b`/`0x7F` 退格、`\x1b[K` 清到行尾、`\x1b[nC`/`\x1b[nD` 左右移光标、跳过 `\x1b]...\x07` OSC 序列，最终还原出屏幕上干干净净的补全后命令行回给客户端；
   - 最后把 `tab_completing.store(false, release)` 归还读权。

---

## 第 7 章：无锁回投、编码、`::writev()` 发送、回收与优雅停机

从这里开始，无论响应是在 I/O 线程内联快路径原地准备好的，还是由 E-core Worker 跑完业务送回来的，最终都会汇入同一套编码与 `::writev()` 聚集发送管线，把字节流送出网卡并妥善回收所有资源。

涉及模块：`src/rpc/connection_context.cppm`、`src/rpc/connection_handler.cppm`、`src/net/frame_send_queue.cppm`、`src/rpc/connection.cppm`、`src/rpc/server.cppm`。

### 7.1 Worker 无锁回投：`completed_head_` 侵入式 MPSC 栈与合批排空

Worker 跑完 `execute_worker_request(ctx)` 后，不走需要抢 `EventLoop::mutex_` 的 `post_task()`，而是直接调 `ctx->slot.complete_from_worker(ctx)`：

```cpp
void complete_from_worker(RpcTaskContext *ctx) noexcept {
    auto *old = completed_head_.load(std::memory_order_relaxed);
    do {
        ctx->next_complete = old;
    } while (!completed_head_.compare_exchange_weak(
        old, ctx, std::memory_order_release, std::memory_order_relaxed));
    if (!old)
        loop.wakeup();
}
```

这里有三个非常顺滑的细节：
1. **零堆分配、零锁**：直接利用 `RpcTaskContext` CL0 里自带的 `next_complete` 指针，把节点用 CAS 压入 `IoSlotContext` 独占缓存行（CL1）的 `completed_head_` 单链表；
2. **仅空变非空才唤醒一次 `eventfd`**：8 个 Worker 并发回包时，只有把栈顶从 `nullptr` 变成非空的第一个人（`if (!old)`）去写 `eventfd`，其余 7 个人直接返回，省下大量冗余唤醒；
3. **单条 `XCHG` 整批摘链 + 反转恢复 FIFO + 同连接合批刷写**（`drain_worker_responses(slot)`）：
   - 原 I/O 线程醒来后，在 `EventLoop::on_wake_()` 里调一条 `completed_head_.exchange(nullptr, acquire)`（x86-64 编译成单条 `xchg`），一次性把所有已完成节点全部摘下来，**和后续 Worker 新压栈彻底解耦**；
   - 因为压栈是后进先出（LIFO），紧接着用一个 3 行指针循环原地反转单链表，恢复先完成先发送的 FIFO 顺序；
   - 遍历时把**相邻同 `(conn_fd, conn_id)` 的多个响应合并成一组**：
     - 先用 `slot.connections.find(fd, id)` 核对连接是否还活着（fd 复用但世代号 `id` 不对直接丢弃，绝不串包）；
     - 依次把这组里的每个响应调用 `deliver_worker_response()`：如果是成功的 `workspace_list_dir` 响应，从 `external_payload` 开头 2 字节直接读出路径长度，顺手挂上 `slot.watcher.watch()`；然后 `enqueue_worker_response()` 扣减 `conn.pending_` 并把响应塞进 `conn.output_`；顺手 `slot.recycle_task(ctx)` 回收节点；
     - 等这组连续同连接的所有响应全入队完毕，**只在末尾调一次 `slot.connections.flush_async(*conn)`**，让一条 `::writev()` 把同连接的多个回包一锅端发出去！

### 7.2 `FrameSendQueue` 内存布局、47B 内联头与 `::writev()` 聚集写（`src/net/frame_send_queue.cppm`）

不管快路径还是慢路径，所有响应和推送事件都要进连接自带的 `net::FrameSendQueue`（按值嵌在 `Connection` 里）。

#### 1. 整体 8.2 KiB 布局与 `Item` 精确 128B 双缓存行图

```text
net::FrameSendQueue 内存布局（直接按值内嵌在 Connection 中，常态 0 次堆分配）:
┌────────────────────────────────────────────────────────────────────────────┐
│ 控制头 (64B):                                                              │
│   head_(8B) | tail_(8B) | capacity_(8B, 初值64) | mask_(8B, 初值63)         │
│   front_offset_(8B, 队头已部分写走的字节数) | queued_bytes_(8B)              │
│   slots_(8B, 指向 inline_slots_ 或扩容后的堆数组) | heap_slots_(8B)          │
├────────────────────────────────────────────────────────────────────────────┤
│ 内联 64 槽环形数组 inline_slots_[64] (64 × 128B = 8192B = 8 KiB):           │
│   常态管道深度 <= 64 全驻留此处，无需任何堆分配；超过 64 时倍增 grow() 到堆   │
└────────────────────────────────────────────────────────────────────────────┘

单个 FrameSendQueue::Item 精确字节布局（static_assert(sizeof(Item) == 128)）:
┌────────────────────────────────────────────────────────────────────────────┐
│ CL0 [ 0.. 63] —— writev 拼装 iovec 必读区（满打满算 64 字节，零填充浪费！）   │
│   [ 0..46] char             header[47]       (47B: 17B RPC帧头 + 最多30B短负载)
│   [47]     uint8_t          header_len       ( 1B: 实际长度 17..47)         │
│   [48..63] std::string_view external_payload (16B: 指向缓存/外置只读正文)    │
├────────────────────────────────────────────────────────────────────────────┤
│ CL1 [64..127] —— 所有权与长负载区（发送完 reset() 时才主要写入）              │
│   [64..87] PayloadOwner     payload_owner    (24B: 保活 external_payload)   │
│   [88..119] std::string     payload          (32B: 仅超 30B 且非外置时使用)  │
│   [120..127] padding                         ( 8B)                          │
└────────────────────────────────────────────────────────────────────────────┘
```

为什么 `header` 偏偏是奇怪的 **47 字节**？因为 `47 + 1 (header_len) + 16 (string_view) = 64` 字节，刚好塞满 CL0 一丁点儿空隙都不留！同时把 `17B` RPC 帧头和最多 **`30B` 短负载**（比如 `ping` 的 `"PONG"` 4B、`kv_set/del` 的 `"OK"` 2B、`write_file` 的 8B 版本号、以及 **`workspace_read_file` 的 16B `[fileSize][revision]` 响应头**！）直接拼进同一块 `header` 缓冲区，立竿见影带来两大好处：
- `ping` / `kv_set` / `write_file` / `close_dir` / `list_dir` 命中：只需 **1 个 `iovec`**（或 `list_dir` 2 个），`slot.payload` 完全空着不碰堆；
- **`workspace_read_file` 命中**：17B RPC 帧头 + 16B `[fileSize][revision]` 合在一起是 `33B <= 47B`，全部拷进 `header[0..32]`，后面紧跟 `external_payload` 指向 L1/L2 缓存里的文件正文切片——**整帧从 3 段 `iovec` 压成 2 段 `iovec`，且 0 拷贝正文！**

#### 2. 入队、双水位限流与 `::writev()` 聚集发送规则

- **双水位防积压（`enqueue_inline_response`）**：
  1. 如果当前队列已经攒了 `>= 256 KiB`，先提前调一次 `output_.write(socket_)` 往内核推一波，别让发送环越攒越大拖慢尾延迟；
  2. 再尝试 `output_.enqueue(response, 4 MiB)`；如果 4 MiB 满装不下，再强刷一次 `write()` 后重试入队；还是装不下（典型慢消费客户端），直接关连接；
- **多连接广播零拷贝（`send_async_frame(..., broadcast = true)`）**：
  - 比如 `DirWatcher` 要给订阅同一目录的 5 条连接推同一份目录刷新事件时，先调 `frame.share_payload()`（把 `frame.payload` 包装成 `shared_ptr<string>` 挪进 `payload_owner`/`external_payload`），然后以 `const Frame&` 传给 `enqueue()`，各条连接只复制 8B `Pin`/`shared_ptr` 句柄，共享同一份正文内存；
- **`write()` 聚集发送与部分写恢复**：
  1. 在栈上准备 `struct iovec iov[64]`，从 `head_` 到 `tail_` 依次把每个 `Item` 的三段 `{header[0..header_len), payload, external_payload}` 拼进 `iov`（空段自动跳过；如果队头上次只发了一半，靠 `front_offset_` 精确跳过已发走的字节）：
     ```text
     例如队头是一帧 workspace_read_file (header_len=33B, payload=空, external=4096B)，
     上次 writev 只写走 1000B，此时 front_offset_ = 1000:
       段 1 (header 33B)      : skip=1000 >= 33  → 整段跳过，skip 变为 967
       段 2 (payload 0B)      : skip=967  >= 0   → 整段跳过，skip 仍为 967
       段 3 (external 4096B)  : 删去前缀 967B    → iov[0] = {external+967, 3129B}
     ```
  2. 调 `socket.try_writev(iov.data(), iov_count)`（底层 `::writev()`，依赖启动时全局忽略 `SIGPIPE`）：
     - 返回 `nullopt`（`EAGAIN`）或 `0` → 立刻退出循环；
     - 返回 `*n > 0` → 扣减 `queued_bytes_`，按字节推进队头：完整发完的槽位立刻调 `front.reset()`（释放 `payload_owner` 句柄，若 `payload.capacity() > 128 KiB` 释放大内存，否则 `.clear()` 保留小容量复用）并 `++head_`；半截的槽位累加 `front_offset_`；全部发空时把 `head_ = tail_ = 0`；
  3. **短写早退规则（`if (*n < batch_bytes) break;`）**：如果内核这回实际收走的字节数比我们递给它的 `batch_bytes` 少，说明内核 TCP 发送缓冲区已经满了，直接跳出循环等下次 `EPOLLOUT`，**绝不多打一次必返 `EAGAIN` 的无用 `::writev()`**！

### 7.3 完整生命周期时序图：零原子借用到 `EAGAIN` 转正

把第 4 章的 L1 热表无原子借用（Bit 0 = 1）、`deferred_` 延后释放和这一章的 `FrameSendQueue` 拼在一起，下面这张图完整展示了同一 I/O 线程内「顺风直发」和「遇 `EAGAIN` 兜底转正」的闭环，保证绝不会出现悬空指针：

```text
  同一 P-core I/O 线程内一次 handle_connection_event(conn, slot, event) 完整生命周期：
  ════════════════════════════════════════════════════════════════════════════════════
  1. dispatch_requests():
     ├── 帧 1 命中 L1 hot_cache ──► 返回 borrow() [Bit0=1, 0 原子写]
     │     └── enqueue_inline_response() 放入 conn.output_ (此时 L1 仍正式 Pin 着 Slot)
     ├── 帧 2 命中 L1 时发现某旧条目已被后台 retired:
     │     └── 旧条目 Pin 移入 hot_cache.deferred_ (暂不析构！保护帧 1 可能借用过它)
     └── 读完本轮所有帧，退出 dispatch_requests() (SubmitBatchGuard 析构统一唤醒 Worker)
  ════════════════════════════════════════════════════════════════════════════════════
  2. conn.flush_output():
     ├── output_.write(socket_) 执行 ::writev():
     │     ├── 【99% 顺风情况】：全发完！front.reset() 析构 borrow() 句柄:
     │     │     看见 Bit0==1 直接什么都不干 ──► 全程 0 次原子加、0 次原子减！
     │     └── 【1% 遇 EAGAIN 滞留】：还有几帧留在 output_ 里等下次 EPOLLOUT:
     └── output_.promote_borrowed():
           遍历 output_ 尚未发完的每个槽位，若 Bit0==1:
           清掉 Bit0 并补做一次 slot->state.fetch_add(1, relaxed) 转正为正式 Pin！
           (此时 L1 和 deferred_ 都还没清，Slot 必然 100% 活着，转正绝对安全！)
  ════════════════════════════════════════════════════════════════════════════════════
  3. slot.connections.rearm_or_close(conn):
     ├── 发空了且 registered_ 没有 EPOLLOUT ──► 0 次 epoll_ctl！
     └── 遇 EAGAIN 还有积压 ──► modify_event() 挂上 EPOLLOUT，更新 registered_
  ════════════════════════════════════════════════════════════════════════════════════
  4. slot.hot_cache.end_batch():
     └── 清空 deferred_，真正释放本批里失效的旧 Pin（所有滞留帧都已转正，万无一失！）
```

### 7.4 三级资源回收规则

1. **任务池节点回收（`IoSlotContext::recycle_task`）**：
   - `task_pool_` 已达上限 `1024` 直接 `delete ctx`；
   - 否则先 `clear_external_payload()` 放掉外置所有权，检查 `payload.capacity()`：**超过 `128 KiB` 就用 `std::string{}.swap()` 还给分配器**（防止某个大请求把这颗池节点永久撑成 1 MiB 吃光内存），`<= 128 KiB` 就只 `.clear()` 保留堆缓冲给下个请求零分配复用；
2. **缓存槽位延迟回收与 `Shard::orphan` 自保活（`PayloadPin::~PayloadPin`）**：
   - 正式 `PayloadPin` 析构时执行 `prev = s->state.fetch_sub(1, acq_rel)`；
   - 只有当 `(prev & ~Slot::used) == Slot::retired + 1`（意味着这个槽位已经被淘汰退休了，**而且我是最后一个离开的读者**，减完正好归零）时，才调 `s->reclaim(*s)` 把槽位清干净并还回 `shard.free` 空闲链表；
   - **进程退出防 UAF（`Shard::orphan`）**：如果 `ShardedLruCache` 自己先析构了，但外面还有未释放的 `PayloadPin`（比如还在发送队列里），`~ShardedLruCache()` 会给仍有存活字节的分片设上 `s->orphan = s`（分片自己拉住自己的 `shared_ptr`）；等最后一个读者归还槽位把 `shard.bytes` 减到 `0` 时，`release_list()` 再把 `shard.orphan` 移到锁外局部 `keep` 析构，分片才安全销毁；
3. **连接关闭严格四步（`IoConnections::close(fd)`）**：
   ```text
   1. on_close_(fd) ──► terminal_mgr.close_for_connection(fd)
      【必须排第一！】趁 fd 还没 close、内核还没把同一整数 fd 分配给新连接之前，
      先把绑定在这个 conn_fd 上的所有 PTY Bash 子进程杀掉并摘除！
   2. loop_.del_event(fd)       ──► 从 epoll 摘除监听（并安全清掉 EventLoop::running_slot_）
   3. active_.erase(fd)         ──► 原地析构 Connection、关闭 socket fd、释放读写缓冲和残留 Pin
   4. 若正处停机 drain 且 active_.empty() ──► drain_complete_->set_value() 唤醒主线程
   ```

### 7.5 五阶段优雅停机（`rpc::run_server()`）

收到 `SIGINT` 或 `SIGTERM` 后，`accept_until_stop()` 消费掉 `signalfd` 返回，主线程严格按 5 个阶段有序收尾：

1. **阶段 1（停监听）**：把 `listener` 从 `accept_epoll` 摘除并 `reset()` 关闭监听 socket，立刻挡住所有新连接；
2. **阶段 2（冻结所有 I/O 线程，带 FIFO 屏障）**：调用 `run_on_io_threads()` 让 4 个 I/O 线程各自执行：
   - 停掉 `slot.watcher`（以及 0 号线程停掉全局 `FileWatcher`）和 `slot.terminal_mgr`；
   - 调 `slot.connections.begin_drain()`：把所有存活连接 `stop_reading()`（停收新请求、停推主动事件，已经没有待发数据和在途请求的空闲连接立刻关闭），返回每条 I/O 线程专属的 `future<void>`；
   - **为什么这一步天然不会漏掉停监听前刚 `accept` 的连接？** 因为 Acceptor 之前发给各 `EventLoop` 的 `post_accepted_socket` 和这里 `run_on_io_threads` 投递的冻结任务都在同一条 FIFO `tasks_` 队列里，冻结任务跑完时，前面所有刚接进来的新连接必然已经完成注册并一并冻结了！
3. **阶段 3（排空 Worker 池）**：调 `workers.shutdown()`：
   - `stopping_.exchange(true, seq_cst)` + `seq_cst` 栅栏，把全部 8 个 Worker 的 `wake_epoch` 统一 `+2` 清睡眠位并 `notify_all()`；
   - 等待所有已接受/已预留任务全部跑完并把响应压进各 I/O 线程的无锁完成栈，再 `pthread_join` 回收全部 8 个 Worker 线程；
4. **阶段 4（共享 5 秒截止时间排空响应）**：
   - 计算一次全局 `deadline = steady_clock::now() + 5s`（**4 条 I/O 线程共享同一个 5 秒截止时刻**，避免逐个等变成 4 × 5 = 20 秒）；
   - 等待每个 I/O 线程把 Worker 刚回投的剩余响应全部通过 `::writev()` 发完并自动关连接；
   - 只要任意一个线程超时（遇到卡死不读的慢客户端），打印告警并通过 `run_on_io_threads` 调 `connections.close_all()` 强关所有残留连接；
5. **阶段 5（回收 I/O 线程与栈逆序析构）**：
   - 调 `io_pool.shutdown()` 给每个 `EventLoop` 投 `[this] { stopping_ = true; }` 并 `pthread_join` 回收全部 4 个 I/O 线程；
   - 函数返回，栈上对象按 `workers`(已停) → `io_pool`(已停) → `slots` → `kv` → `signals` 的逆序干净析构。

---

### 7.6 速查附录：热路径原子内存序与 64B 缓存行布局总表

#### 表 A：全项目热路径原子操作与内存序速查

| 位置与变量 | 写端（内存序） | 读端（内存序） | 为什么选这个序 |
|---|---|---|---|
| `SpscQueue::tail_` | 生产者 `store(t+1, release)` | 消费者刷新 `load(acquire)` | 确保 `emplace(task)` 写入的槽位内容对消费者完全可见 |
| `SpscQueue::head_` | 消费者 `reset()` 后 `store(h+1, release)` | 生产者刷新 `load(acquire)` | 确保旧槽位析构完毕后生产者才原地 `emplace` 覆盖 |
| `Dispatcher::state` vs `stopping_` | 占坑 `fetch_add(1, seq_cst)` / 停机 `exchange(true, seq_cst)` | 复查 `stopping_.load(seq_cst)` / 退出前 `state.load(seq_cst)` | 防止 Store Buffer 把先写后读重排导致停机丢单 |
| `Dispatcher` 批量唤醒栅栏 | 入队后批次末尾 `fence(seq_cst)` | Worker 置睡眠位后 `fence(seq_cst)` | Dekker 双向全序，保证忙时 0 `futex`、闲时 0 丢唤醒 |
| `WorkerControl::wake_epoch` | 睡眠 `fetch_or(1, acq_rel)`；唤醒 CAS `(cur+2)&~1 (release)` | `wait(parked, acquire)`；检查睡眠位 `load(relaxed)` | 唤醒带 `release` 与 `wait(acquire)` 配对；检查前已有 `seq_cst` 栅栏故可 `relaxed` |
| `IoSlotContext::completed_head_` | Worker CAS 压栈 `(release, relaxed)` | I/O `exchange(nullptr, acquire)` | 保证 Worker 原地改写的 `Frame` 字段在 I/O 摘链时全部可见 |
| `EventLoop::has_tasks_` | `post_task` 锁内 `store(true, release)`；取空 `store(false, relaxed)` | `EventLoop::run()` `load(acquire)` | 无控制任务时免锁跳过 `mutex_` |
| `ShardedLruCache::Slot::state` | 发布 `store(1, release)`；退休 `fetch_or(retired, acq_rel)`；归还 `fetch_sub(1, acq_rel)` | `try_pin` CAS `(acquire, relaxed)`；`active()` `load(acquire)` | `acquire` 看全发布数据；`fetch_sub(acq_rel)` 保证最后一人回收前所有读已完成 |
| `ShardedLruCache::Bucket::first` & `epoch` | 挂链 `store(dest, release)`；失效 `fetch_add(1, release)` | 无锁遍历 `load(acquire)` | 读到新节点即保证已看到 `state`/`hash`/`key`/`value` |
| `ShardedLruCache::ghost[64]` | 写指纹/清零 `store(..., relaxed)` | 查指纹 `load(relaxed)` | 启发式准入提示，偶发竞态只影响单次是否进缓存，不影响正确性 |

#### 表 B：全项目 64B 缓存行对齐与物理隔离总表

| 结构体 | 大小 / 行数 | 隔离设计目的 |
|---|---|---|
| `IoSlotContext` | 3+ 行（`alignas(64)` 分三区） | 隔离「只读句柄」/「跨核无锁 `completed_head_`」/「I/O 私有表与池」 |
| `RpcTaskContext` | **128B（2 行，有 `static_assert`）** | 跨核流转节点封顶 2 行，单次往返最小缓存行搬运 |
| `EventLoop` | 前半私有 + `alignas(64)` 后半锁队列 | 隔离主循环只读/单线程区与跨线程 `post_task` 的 `has_tasks_/mutex_` |
| `WorkerControl` | **192B（3 行，每字段独立 `alignas(64)`）** | 隔离 `state`、`wake_epoch` 和只读 `lanes` 指针 |
| `IoDispatchContext` | **64B（1 行）** | 隔离 4 个 I/O 线程的 `rr_cursor` / `waiting_wake_mask` / `batch_depth` |
| `SpscQueue` 控制头 | **192B（3 行）** | 隔离只读元数据、生产者 `(tail_, cached_head_)`、消费者 `(head_, cached_tail_)` |
| `SpscQueue::Slot` | **64B/槽（`alignas(64)`）** | 消除低队列深度下相邻 `tail`/`head` 槽位的跨核伪共享 |
| `WorkspaceHotCache::Bucket` | **64B（1 行，有 `static_assert`）** | 2 路 × 32B 恰好塞进 1 条缓存行，单次访存同时拿两路 |
| `ShardedLruCache::Slot` | **128B（2 行，有 `static_assert`）** | CL0 放频繁变动的 `state`/`value`，CL1 放只读查找元数据 `hash`/`chain`/`key` |
| `ShardedLruCache::Shard` | 3 段 `alignas(64)` 隔离 | 分隔只读向量头、`ghost[64]`（4 行）和写锁 `mutex`/`bytes`/`free` |
| `FileWatcher::Watches` | 16 分片各 `alignas(64)` | 隔离 8 个 Worker 并发注册/撤销不同分片 `inotify` 的锁热点 |
| `FrameSendQueue::Item` | **128B（2 行，有 `static_assert`）** | CL0 零填充塞满 `47B header + 1B len + 16B external_payload`，CL1 放 `owner`/`payload` |
| `EpollEvent` | x86-64 **12B packed** / 非 x86 **16B** | 与内核 `struct epoll_event` 二进制完全重合，零拷贝直传 `::epoll_wait` |

---

# 下篇：完整历史优化演进历程（2026-09-26 → 2026-11-28）

上篇看到的是最终打磨成型的 `48b257a` 版本。但它绝不是一开始就长这样的——Tina 是从最朴素的阻塞式 TCP Demo 开始，在两个月、123 次提交、36 轮深度调优对话里，踩过无数坑、回滚过好几个看起来很酷的方案、也亲手推翻过好几条“教科书式”错误猜想，才一点一点演化成今天这个样子。

下面严格按时间顺序，把六个阶段的演进过程讲清楚：当时遇到什么问题、怎么定位、怎么改、数字变了多少、以及哪些方案翻了车。

---

## 阶段 1：从阻塞 Demo 到第一代 `epoll`（2026-09-26 ~ 2026-09-30）

- **v0.1 阻塞式雏形（`9b987aa` → `68496fe`）**：最初的 Tina 只是单线程阻塞 socket，调 `read_all` / `write_all` 顺序收发，先跑通了基础 RPC 帧格式、`ping` 和内存 `KV` 服务。
- **第一代单线程 `epoll`（`3a73ec0`、`675c331`、`3f9b4cc`）**：引入了非阻塞 socket 和 `net::Epoll`。但这一版写法非常粗放：
  - 每次 `recv` 先读进一个 8 KiB 栈数组，再 `.append()` 拷进连接缓冲；
  - 每解完一帧直接调 `vector::erase(begin, begin + n)`，把后面所有未读字节整体往前搬；
  - 每次回调结束不管掩码变没变，都无条件调一次 `epoll.modify()`。
- **初代 `net::Buffer` 延迟搬移（`79382d9`）**：第一次给读缓冲加上了 `read_index_` 游标，消费数据时只挪下标，不再每帧触发整块 `memmove`，为后续零拷贝打下地基。

---

## 阶段 2：Multi-Reactor、初代 `WorkerPool` 与优雅停机（2026-10-10 ~ 2026-10-19）

- **多线程架构落地（`ce03b60`、`bb296da`、`45ccabe`）**：
  - 日志切到异步 `spdlog`，防止写日志卡住网络线程；
  - 写出第一代 `WorkerPool`：经典的一把 `pthread_mutex` + `pthread_cond` + 全局 `std::deque<Task>`；
  - 写出第一代 `EventLoop`（`eventfd` 跨线程唤醒 + `unordered_map<int, shared_ptr<Handler>>` + 锁保护的 `deque<Task>`）；
  - 搭出 Multi-Reactor 多 I/O 线程池：Acceptor 负责 `accept` 后轮询投给各 I/O 线程，连接用 `shared_ptr<Connection>` 托管、靠 `weak_ptr` 传给 Worker 防悬空，socket 用 `EPOLLONESHOT` 防多线程重入，并立下了单连接 `max_inflight = 64` 限流规矩。
- **`signalfd` 与 5 秒停机排空（`9b1ea22`）**：引入 `StopSignals`（先 `pthread_sigmask` 再 `signalfd`），把 `SIGINT`/`SIGTERM` 纳入 Acceptor 的 `epoll_wait`，并用原子 `ConnectionCounter` 等待最长 5 秒把在途响应发完再关进程。
- **模块解耦与持久化支线（`8e39e28` ~ `e54f7ca`）**：把连接分发与业务调度从 `server.cppm` 拆进 `connection_handler.cppm`；期间还在支线分支做了 `event-broker` 持久化事件日志实验（实践了 `flock`、`fdatasync`、`pread`/`pwrite` 和硬件 CRC32C 校验）。

这一阶段把服务端骨架搭完整了，但也埋下了后面几个最大的性能包袱：全局锁队列、`EPOLLONESHOT` 频繁 `epoll_ctl`、`shared_ptr`/`weak_ptr` 跨核引用计数乒乓。

---

## 阶段 3：远程 IDE 业务全量落地与第一轮底层打磨（2026-11-02 ~ 2026-11-11）

11 月初项目正式转向远程 IDE 后端，文件、目录、Git、终端四个重型业务模块先后上线，顺手做了第一轮细致的底层审查：

1. **抓出 `EPOLLOUT` 与发送循环的空转（Session 0001）**：
   审查发现两处白交系统调用费的代码：一是 `complete_response()` 不管发完后队列空没空都调 `epoll_ctl`；二是发送逻辑硬写了个 `for (int i = 0; i < 8)` 循环，遇到内核缓冲满产生短写后不退出，还要白打一次必返 `EAGAIN` 的 `send`。这两处观察直接为后面的状态缓存和短写早退埋下伏笔。
2. **文件乐观锁读与原子写盘落地（`5211149`、`59bf5f6`，Session 0031）**：
   实现 `workspace_read_file`（64 位 FNV-1a `file_revision` 读前读后对比重试）和 `workspace_write_file`（64 路 `path_mutex_for` 分片锁 + 同目录 `.tmp` + `fsync` + `renameat` 原子替换）。
3. **双栈监听（`65858cb`）**：把 `Socket::listen_tcp` 升级为 `{AF_INET6, AF_INET}` 顺序探测 + `IPV6_V6ONLY = 0`，一根监听 socket 同时接 IPv4/IPv6。
4. **每 I/O 无锁 `DirWatcher` 与 PTY 终端落地（`f06e2ca`，Sessions 0034 / 0035）**：
   - 每个 I/O 线程独享一根 `inotify_fd` 实现完全无锁的目录订阅；
   - PTY 终端接入时连踩并解决了四个硬坑：
     1. **为什么 `master_fd` 绝不能套用 `net::Socket`？** 因为 PTY 是字符设备不是套接字，调 `recv`/`send` 直接报 `ENOTSOCK`；且 Bash 子进程退出时 `read(master_fd)` 返的不是 `0 (EOF)` 而是 `-1` 加 `errno == EIO`；
     2. 把终端输入缓存从每次 `string::erase` 搬内存换成了 `net::Buffer`；
     3. 回调里捕获 `weak_ptr<Session>` 取代早期的 `weak_ptr<TerminalManager>`，彻底消灭会话销毁后的悬空风险；
     4. 用 `TerminalMessageView` 和 `safe_output_prefix_len()` 零拷贝切分输出并保护跨包 `PROMPT_COMMAND` 标记不被截断。
5. **协议层重构（`20f0df3`，Session 0013）**：
   把零散的方法编号改成了 16 位正交 `Method` 位域（高 8 位分组、Bit 7 事件位、低 7 位操作号），瞬态错误压进 32 位位掩码 `transient_status_mask`，大小端读写从手工循环移位换成 `std::memcpy + std::byteswap` 编译成单条 `movbe`。
6. **Git 执行器零分配重构与诚实自省（`eeae49f`，Session 0030）**：
   - 改用双 `pipe2 + poll` 同时抽干 `stdout`/`stderr`，防 64 KiB 管道写满死锁；
   - `git_status`/`git_log`/同分支 `git_diff` 改用 `static constexpr` 编译期 `argv`；
   - 跨分支 `git_diff` 用上「借 `baseLen` 末字节原地左移 1 字节补 `'\0'`」的技巧彻底消灭堆分配；
   - `-z` 格式单遍直编 + 原位回填 `parent_count`，同时故意去掉大处理函数的 `inline` 保住指令缓存；
   - 对话里也实事求是地指出了它的局限：虽然管道读用了 `poll`，但整个 `run_git_command()` 在 E-core Worker 线程里仍然是同步阻塞到 `waitpid` 结束的（属于“伪非阻塞”），只靠独立 Worker 线程池隔离不阻塞网络 I/O。

---

## 阶段 4：量化压测、零拷贝 `writev`、一代缓存与快路径突破（2026-11-12 ~ 2026-11-17）

从这一阶段起，项目不再凭感觉改代码，而是建了专门的压测工具 `tina_bench`，每次改动都拿真实数字和 `perf` 火焰图说话。

### 1. 建立基准与 `Buffer` 双游标直写（`7850eae` → `3d46c58`，Session 0010）

- `7850eae` 搭好 `tina_bench`（顺手修掉压测工具里把 `try_recv(0)` 误判的 bug），跑出第一个正式 `ping` 基线：**390,038 req/s**（P50 159.85 µs，P99 224.16 µs）。
- `3d46c58` 立刻打掉两块最显眼的开销：让 `recv` 直接写进 `net::Buffer` 尾部（消灭 8 KiB 栈数组二次拷贝），并靠 `had_write` 标志位跳过不必要的 `epoll_ctl` 重装。`ping` 一步跳到 **529,202 req/s（+35.7%）**，P99 掉到 **142.90 µs**。

### 2. 唤醒合并与推翻第一个误判（`4031b3e`，Sessions 0008 / 0019）

- `4031b3e` 给 `EventLoop::post_task()` 加上了“只有队列从空变非空时才写 `eventfd`”的合并优化。
- **有意思的反转**：刚改完跑 `perf`，发现火焰图里的 `epoll_ctl` 占比竟然纹丝不动！排查后才恍然大悟——`post_task` 合并省掉的是 **`write(eventfd)`**，而铺天盖地的 `epoll_ctl` 其实全来自连接上挂着的 `EPOLLONESHOT` 每轮都要重新 `EPOLL_CTL_MOD`！
- 同一轮还纠正了整个项目后续一直沿用的性能分析铁规：以前全系统跑 `perf stat` 把客户端压测进程的开销全混进了服务端，改成 `perf -p <server_pid>` + `taskset` 把客户端绑到独立核心后，才看清服务端真实画像（`analyse.txt`：当时用户态 IPC 仅 **1.6**、Retiring 只有 **29.2%**，说明大量周期全卡在锁、内存延迟和系统调用上）。

### 3. 真实 IDE 负载 `fs_mixed` 与一代 16 分片 LRU 缓存（`ffb0d12` ~ `25fd065`，Sessions 0014 / 0032 / 0033）

光测 `ping` 太脱离实际了。`ffb0d12` / `c96b8e9` 清理掉废弃的 `agent` 模块、补上 `workspace_close_dir`，并在 `tina_bench` 建起了以本地 `~/projects/linux` 内核源码树（2048 个目录、65,536 个真实小文件）为底库的 **`fs_mixed` 混合场景**。
- **裸奔无缓存基线**：每次读文件/列目录都直捅磁盘和 VFS，吞吐只有惨淡的 **~59.5k QPS**。
- **一代缓存上线（`4fe9b9b`、`25fd065`）**：
  - 搭出 16 分片带互斥锁的 `ShardedLruCache`（`list_dir` 存结构体、`read_file` 存整文件）；
  - 把文件 `inotify` 从 `DirWatcher` 里彻底拆出来，独立做成全局 `FileWatcher`；
  - `Frame` 第一次拥有了 `external_payload` 和 `payload_owner`，缓存命中时直接传只读视图不再拷贝文件内容；未进缓存的冷读直接预留 16 字节头用 `pread_range_at` 一步到位；
  - 顺手修掉把 `WatchEntry` 错误标成原子变量的冗余，并明确用“解锁后再调淘汰回调”取代复杂的死锁防范逻辑（实现零锁嵌套）；
  - **战果**：`fs_mixed` 一口气从 ~59.5k 飙到 **213,165 QPS（3.58× 提升）**，P50 1,158 µs，P99 1,764 µs；单测缓存命中 `file_read` 达到 **1.08M QPS**、`list_dir` 达到 **1.27M QPS**。

### 4. `::writev()` 聚集发送与一则调试二进制乌龙（`1c25303` ~ `07d6f2a`，Sessions 0022 / 0027）

缓存命中虽然不拷贝进 `Frame` 了，但老发送逻辑在发包前还是会把 17B 帧头 + 16B 文件头 + 几 KB 文件正文全部 `memcpy` 拼进一根 `net::Buffer` 再调 `send()`。
- `1c25303` 引入 `::writev()`（配合全局忽略 `SIGPIPE`）+ 短写早退，`fs_mixed` 直接从 `212k` 跳到 **266,475 QPS（+25.7%，P99 大降 41.5%）**！
- 之后为了砍掉设计过重的 `SendSegment` 和 `defer_task`，中间一度退化回 `252,563 QPS`，很快在 `9c92391` / `07d6f2a` 用极简三段 `{header, payload, external_payload}` 干净恢复了零拷贝聚集写。
- **小插曲**：`9c92391` 提交后曾测出一次 `161.6k` 的暴跌，差点以为重构写砸了，复盘才发现是不小心把未开优化的 Debug（`-O0`）可执行文件覆盖到了压测目录的 `./tina`，虚惊一场。

### 5. 【失败回滚】`mmap` 读盘翻车 & 否决 `MSG_ZEROCOPY`（Session 0020，11-16）

缓存与发送都零拷贝了，大家自然盯上了冷读时的 `pread()`（内核 Page Cache → 用户态缓冲区的那一次拷贝），于是做了两组零拷贝 I/O 调研和实测：
- **实测翻车并全量回滚：`mmap + MADV_POPULATE_READ + munmap`**
  - 设想很美好：把冷文件直接 `mmap` 进地址空间发完再 `munmap`，省掉 `pread` 拷贝；
  - **实测惨遭打脸**：`fs_mixed` 吞吐不升反降，从 **`252k` 掉到 `236,988 QPS`（-6.1%）**！
  - 算一笔账就彻底明白了：`fs_mixed` 里有 87.5% 的未命中全是平均 1.6 KiB 的小文件。换成 `mmap` 后，每秒狂打约 **10.4 万次** `mmap` + `madvise` + `munmap`（白白多出 ~31 万次系统调用/秒），8 个 Worker 并发修改进程虚拟内存映射表把内核的 `mm->mmap_lock` 写锁打爆，每次 `munmap` 还要向其他核发 **TLB Shootdown IPI 核间中断**，付出的代价远大于拷贝 1.6 KiB 内存（只需几百纳秒）。实验直接全量回滚，没进 Git。
- **量化否决：`MSG_ZEROCOPY` 发送零拷贝**
  - 同样算了一笔硬账：小包拷贝到内核 socket buffer 只要 300~600 ns，而 `MSG_ZEROCOPY` 要做多微秒的 `get_user_pages` 钉住物理页、还要走 `MSG_ERRQUEUE` 异步收回收通知；而且 IDE 经常走高延迟 Wi-Fi，对端 ACK 慢半拍就会把服务端缓存页钉死；更讽刺的是在本地 loopback 压测里内核还会直接退化成 `SO_EE_CODE_ZEROCOPY_COPIED` 照拷不误。因此直接放弃。

### 6. I/O 线程内联快路径（`8e6da97`，Session 0020）

既然 `pread` 省不了，那就省**跨核调度**！以前哪怕 `ping` 或者缓存命中的读文件，也要经历「I/O 线程加锁塞进全局 Worker 队列 → 唤醒 Worker 线程 → Worker 查缓存 → 再锁进 `EventLoop` 唤醒原 I/O 线程」两趟跨核旅行。
- `8e6da97` 在 I/O 线程收包回调里直接拦截 `ping` 和缓存命中，并做了一次 `4 KiB ~ 128 KiB` 内联响应大小阈值扫描：
  - `4 KiB` 文件吞吐狂飙 **+147.9%**（达 **2.43M QPS**）；
  - `32 KiB` 时内存带宽触顶 **17.29 GiB/s（+30%）**，超过 32 KiB 再放进 I/O 线程怕卡住同线程其他连接；
- 最终定下初代 `32 KiB` 内联阈值（后来在第 6 阶段彻底取消了这条阈值），**`fs_mixed` 冲上 280,757 QPS，`ping` 更是从 52.9 万一飞冲天到 3.10M QPS（P50 17.2 µs）**！

---

## 阶段 5：4P+8E 异构绑核、SPSC 矩阵、40 ms Nagle 事故与跨核死写 RFO（2026-11-18 ~ 2026-11-24）

内联快路径把缓存命中压进 I/O 线程后，慢路径（冷读、写盘、目录扫描）立刻暴露出下一层瓶颈：老版 `WorkerPool` 还是全局一把 `mutex + cond + deque`，再加上跨核抢锁、`weak_ptr` 计数和未绑核导致的跨 P/E 核迁移，一上并发就原地打架。

### 1. 异构绑核、SPMC 原型与推翻 3 条并发误区（`29750d2`，Session 0025）

根据 i9-14900HX 的硬件特性（8 颗高主频 P-core + 16 颗小 E-core），确立了 **4 P-core I/O（CPU 0,2,4,8，避开超线程兄弟核）+ 8 E-core Worker（CPU 16..23）** 的分工方案，并先做了无锁 `SpmcQueue` 原型（4×8 微基准跑出 **9.53M ~ 10.33M tasks/s**，比全局锁队列快 **8 ~ 10.7 倍**）。

更有价值的是，在评审这套无锁并发协议的对话里，团队当场推翻了三条极其隐蔽的“直觉误区”：
1. **误区一：“`WorkerControl::state` 只有一个写者？”** —— 错！4 个 I/O 线程都会往它 `fetch_add(1)`，加上所属 Worker 自己 `fetch_sub(1)`，总共有 **5 个并发写者**；
2. **误区二：“`try_submit` 停机检查用 `acquire`/`release` 就够了，用 `seq_cst` 太慢？”** —— 错！画出两线程交错就会发现，如果没有 `seq_cst`，CPU 的 Store Buffer 会把“写 `state` → 读 `stopping_`”重排，导致任务已经进队而 Worker 以为 `state == 0` 提前退出（第 5 章画了完整时序图）。而且在 x86-64 TSO 架构上，`fetch_add` 编译出来本来就是带全屏障的 `lock xadd`，`stopping_.load(seq_cst)` 也只是一条普通 `mov` 指令，热路径上几乎零额外成本！
3. **误区三：“MESI 缓存一致性协议能拦住 Store-Load 重排？”** —— 错！MESI 只保证各核 L1 缓存行之间的数据一致，**完全管不到每颗核心私有的 Store Buffer 写缓冲**；写进 Store Buffer 还没刷进 L1 的值，对其他核来说就是看不见的。

### 2. 纯无锁 `SpscQueue` 矩阵与批量 Dekker 唤醒（`cb0a2d5`）

紧接着发现既然每个 I/O 线程和每个 Worker 的关系是固定的，根本不需要多消费者争抢的 SPMC——直接展开成 **8 × 4 = 32 条点对点 `SpscQueue`**，全场 0 次 CAS！
- 给每条通道加上了 **双端本地缓存游标**（`cached_head_` / `cached_tail_`），稳态下平均每 128 次操作才跨核看一次对方游标；
- 权衡了类似 Folly 的索引跳跃步长方案后，选了最简单直接的 **`alignas(64)` 64 字节槽位步长**（32 条 × 8 KiB = 256 KiB，对 36 MiB L3 毛毛雨，彻底消除低队列深度下相邻槽位的伪共享）——微基准里 1×1 飙到 **20.6M tasks/s**，4×8 稳跑 **10.86M tasks/s**；
- 占坑从老版 `kIdleBit` CAS 循环简化成 wait-free `fetch_add(1)`，加上错峰初始游标 `{0,2,4,6}`、`SubmitBatchGuard` Dekker 批量唤醒、`cpu_affinity` 拓扑校验和 `scripts/smt_ctl.sh`。

### 3. 40 ms Nagle + Delayed ACK 破案与 Btrfs 写缓存悬崖（`14dc2d4`）

上线更贴近真实 IDE 的 `ide_mixed`（混合读、写、列目录、大文件）压测后，撞上了一桩经典网络事故：**吞吐莫名其妙死锁在 `632 ~ 637 QPS`，`Hot>32K` 文件读的 P99 延迟竟然高达 `42,101 µs（42 ms）`！**

把报文大小一算，真相精准到小数点：
- Linux 本地回环（loopback）的 TCP MSS 是 **`65,483 B`**；
- 一帧 `64 KiB (65,536 B)` 的文件读响应，加上 `17 B` RPC 头和 `16 B` 文件头，总长恰好是 **`65,569 B`**——**刚好比 MSS 多出 86 字节！**
- 服务端没设 `TCP_NODELAY` 时，内核把前 `65,483 B` 立刻发了出去，剩下最后 `86 B` 被 Nagle 算法扣在手里等对端 ACK；而客户端内核开着 40 ms Delayed ACK 也在等更多数据包，两头干瞪眼白等整整 **40 ms**！
- 套公式一算：4 条并发连接 ÷ 0.042 秒 ÷ 0.15（15% 的大文件读比例）= **`634.9 QPS`**，与实测 `632 ~ 637 QPS` 丝毫不差！（当时 `k=7` 反常跑出 `951 QPS`，纯粹是并发交错偶发把两帧拼在一起打破了 Nagle。）
- 在 `Socket::try_accept()` 里补上一行 `TCP_NODELAY = 1` 后，`Hot>32K` P99 瞬间**暴降 85 倍**（`42,101 µs → 485 ~ 650 µs`）！

同一提交还做了三件事：
- 扫描了 `k = 1..7`（把 8 个 E-core 拆成 Normal + Blocking 两池的配比），发现笔记本的 **LUKS 加密 + Btrfs 文件系统** 存在明显的 **SLC 写缓存悬崖**：短压前几秒写进 SSD SLC 缓存飞快，一旦写穿就陡降到真实盘速；在可控区间内暂定 `k = 2`（后来第 6 阶段彻底取消了拆分）；
- 修掉了监听 socket 漏设 `SOCK_CLOEXEC` 导致 `forkpty` 把监听 `fd = 5` 泄漏进 Bash 子进程的隐患；
- 修掉了 `ide_mixed` 客户端发包流水线没填满的 bug。

### 4. 24B SBO 任务池、客户端瓶颈破案与“一行死写 RFO”大逆转（`5c0ee4f`，Session 0028）

看火焰图发现慢路径提交任务本身太重了：lambda 捕获一大串值对象，体积高达 `272 B` / `176 B`，远远撑爆 `std::move_only_function` 的 24B SBO，每次请求要打两次 `malloc/free`。于是设计出 `IoSlotContext` + `RpcTaskContext`（初版 256B）对象池，lambda 只捕获 8B 单指针 `[ctx]` 完美命中 24B SBO。

但改完一压测，连着碰上两桩大悬案：
1. **悬案一：服务端改完怎么吞吐纹丝不动卡在 `257k QPS`？**
   一看监控，服务端 12 颗核总共才吃了 1.0 ~ 2.1 颗 CPU，闲得发慌；反倒是单线程的 `tina_bench` 压测端已经把一颗 P-core 跑满 100%，光内存拷贝就干到了 **19.2 GiB/s**！把压测端改成 **4 线程绑核并发** 后，瓶颈瞬间揭开，`ide_mixed` 一口飙到 **`430.7k QPS`**，P50 延迟从 `453.8 µs` 暴降到 **`53.3 µs`**！
2. **悬案二：4 线程一开，带池化的新版（`430.7k`）竟然比不带池化的老版（`460.4k`）还慢了 6%！**
   用 `perf` 顺着缓存未命中逐行摸，抓出了极其隐蔽的 **跨核死写 RFO（Read For Ownership）**：`RpcTaskContext` 里的 `prepared` 刚被 E-core Worker 写完（处于 E-core L1 独占 `Modified` 态），节点回到 P-core I/O 线程后，早就已经 `std::move` 消费完了，结果 `release_task_ctx` 回收时又画蛇添足多写了一句 `ctx->prepared.reset()`！就是这一句毫无意义的死写，硬生生把 CL3 缓存行从 E-core 抢回 P-core 触发一次昂贵的跨核 RFO 同步！**删掉这 1 行死写之后，性能瞬间反超，一路冲到 `485.8k QPS`（峰值 `509.6k`）！**

### 5. 消灭连接 `shared_ptr` / `weak_ptr` 与工程大瘦身（`1c4203e`、`5eb07a0`、`4ea214d`）

既然每条慢请求都在跟跨核缓存行较劲，连接生命周期上的 `shared_ptr<Connection>` / `weak_ptr<Connection>` 就成了头号刺客——每条慢请求往返要触发 **4 次跨核原子引用计数 RMW**！
- `1c4203e` / `5eb07a0`：给 `Connection` 加上本线程单调递增的 64 位世代号 `id_`，Worker 只拿 `(conn_fd, conn_id)` 两个纯整数；新建 `IoConnections` 在 `unordered_map` 里直接按值原地存 `Connection`，彻底砍掉 `shared_ptr`、`weak_ptr`、`inflight_writes_` 和全局原子 `ConnectionCounter`！`RpcTaskContext` 同步从 **256B 瘦到 192B**；
- `4ea214d` 顺手做了覆盖 49 个文件的工程大清理；
- **战果**：`ide_mixed` 从 `546k` 推高到 **`579k QPS`**，`fs_mixed` 冲上 **`882k QPS`**！

---

## 阶段 6：消灭 1600 万次堆分配、二代无锁缓存与 TMA 五轮冲刺破 222 万 QPS（2026-11-25 ~ 2026-11-28）

这是 Tina 性能蜕变最剧烈的四天：`fs_mixed` 从 **88.2 万 QPS** 一路狂飙到 **222.4 万 QPS**（2.52 倍），P50 延迟从 **120+ µs** 压进 **30 µs 级别**。

### 1. `EventLoop` 去锁瘦身与一次回滚（`5a531ca` → `ea662b7`，Sessions 0024 / 0026）

- `5a531ca`：把 `EventLoop` 里的回调改成按值存放（用 `running_slot_` 栈移出解决自注销，砍掉 `shared_ptr<Handler>`），`eventfd` 改为单次 `::read()` 排空，任务队列从 `deque` 换成双 `vector::swap` 零分配复用 → `ide_mixed` 达 **`591.9k QPS`**；
- **【未提交回滚】Session 0024**：曾试图把 `stopping_` 放进 `mutex_` 里顺手检查，结果加长了临界区反而导致吞吐回退，直接放弃；
- `ea662b7`（Session 0026）：换了最轻量的思路——`EventLoop::stop()` 直接给自己投一条 `post_task([this] { stopping_ = true; })`，主循环只读普通非原子 `bool`！同时给 `EventLoop::mutex_` 和缓存 `Shard` 补上 `alignas(64)`、删掉多余的 `evict_cb_mutex_` → `ide_mixed` 刷出峰值 **`630,886 req/s`（RX 带宽 `15.86 GiB/s`，P99 降 24.3%，ABBA 交替验证净提升 +6.70%）**！

### 2. 【回滚】Knuth Algorithm R 开放寻址缓存 → 二代池化缓存（Sessions 0017 / 0004 → `f94c220`）

- 团队一度实现过基于 **Knuth Algorithm R** 删除的开放寻址哈希表 + `_mm_pause()` 轻自旋缓存，虽然把 `ide_mixed` 又推高了 **+15.7%**，但开放寻址在并发删除与淘汰下的边界逻辑太晦涩、难以长期维护，最终理性决定**整套回滚**，不留高维护风险的黑魔法；
- 沉淀出清晰稳健的 `f94c220` 二代缓存：启动定长 `Slot` 池 + 桶级 `epoch`（单键失效不再误杀同分片其余 100 个文件的在途读盘）+ 8 字节 `PayloadPin` / 24 字节 `PayloadOwner`，Inline P50 压到 **`29.3 µs`**。

### 3. `heaptrack` 揪出 1599 万次堆分配，`fs_mixed` 暴涨 +81.2%（`095536a`、`7b0d346`，Session 0011）

此前大家一直盯着锁和缓存行，直到用 `heaptrack` 跑了一次全量堆分配采样，结果直接把人看呆了：短短一轮压测竟然发生了 **15,990,000 次 `malloc/free`**！
- 第 1 大头：`decode_frame()` 每收到一帧都要把负载拷进 `Frame::payload` —— 独占 **872 万次（54.5%）**；
- 第 2 大头：`try_encode_list_dir()` 每次目录缓存命中都要把 `vector<DirEntry>` 现拼成协议字节串 —— 独占 **301 万次（18.8%）**！

看清病根后两枪毙命：
- **`095536a` 四连击**：
  1. `decode_frame()` 改为零拷贝返回 **`FrameView`**（32B 纯视图，直指 `net::Buffer`）；
  2. 目录缓存 `dirs_` 直接存**预编码好的协议字节串 `std::string`**，命中零编码直接挂 `external_payload`；
  3. `FrameSendQueue` 内嵌 **64 槽环形数组**，常态管道深度 `<= 64` 零堆分配；
  4. 工作区常驻打开 `workspace_root_fd`，所有文件/目录操作全部改走 `openat` 相对路径；
  - **效果立竿见影**：`fs_mixed` 从 `882k` 一步暴涨 **+81.2%**，冲上 **`1,600,000 QPS`**！
- **`7b0d346` 顺手清场**：
  1. 发现每次读文件都在栈上开 4 KiB 字符数组，触发编译器强插 Stack Canary 保护指令 → 挪进 `thread_local c_rel_path`；
  2. 快路径常驻复用 `slot.inline_response`；
  3. 池化节点和发送槽释放时保留 `<= 128 KiB` 堆容量不还给分配器；
  4. 路径校验挪到缓存未命中之后（已进缓存的必然合法）；
  - **效果**：`fs_mixed` 再涨到 **`1.64M QPS`**；而且专门跑了一次 `GLIBC_TUNABLES=glibc.malloc.tcache_count=0`（强关 glibc 线程缓存），依然稳跑 **1.55M QPS**，用实锤证明热路径堆分配已经几乎彻底清零！

### 4. Top-Down（TMA）硬件剖析定音与五轮终极冲刺（Session 0015，`b719b5e` → `48b257a`）

跨过 164 万 QPS 后，单纯看普通火焰图已经很难找到下一块肥肉了。Session 0015 引入了 Intel Top-Down 微架构分析（`latency.txt`），把 P-core 和 E-core 的每一个停顿周期扒了个底朝天：
- **抓出两大真凶**：
  1. **内核往返与 RFDS 硬件缓解税**：i9-14900HX 每次进出内核态都会执行 `VERW` 清空内部缓冲来防范 RFDS 漏洞，导致 `ms_switches`（微码切换）高达 **7.0%**（单次压测高达 8.64 亿次）——每多打一次没必要的 `epoll_ctl` / `inotify` 系统调用，都在狠交这笔税；
  2. **多核原子争用（`SCOREBOARD` 18.6%，92 亿周期）**：虽然 `ShardedLruCache` 切了 16 分片，但 4 个 P-core 狂读热点时依然要抢分片锁、抢 `PayloadPin` 引用计数；
- **顺手否决 `std::shared_mutex`**：有人提议把缓存分片锁换成读写锁 `shared_mutex`，但 TMA 数据一锤定音——`shared_mutex` 加读锁照样要对同一个共享读者计数器执行原子加减，4 颗 P-core 一齐加读锁反而会把缓存行乒乓打得更惨。必须走**真正不写共享缓存行的无锁读 + L1 线程私有热表**！

接着顺着 TMA 指标，干净利落地打完了五轮收官冲刺：

- **第 1 轮（`b719b5e`）：无锁读缓存 + L1 借用 + 侵入式无锁回包栈**
  - L2 `ShardedLruCache` 扩成 32 分片 + 全无锁桶链读 + CLOCK 淘汰 + 双缓存行 128B `Slot`；
  - 新增每 I/O 线程私有 L1 `WorkspaceHotCache` + `PayloadPin` Bit 0 零原子借用（遇 `EAGAIN` 自动 `promote_borrowed()`）；
  - 彻底取消 `32 KiB` 内联响应大小上限（同时砍掉 `RpcTaskContext::prepared`，节点从 192B 压到最终 **128B**）；
  - Worker 回包彻底绕开 `EventLoop::mutex_`，改走侵入式无锁 MPSC `completed_head_` 栈 + `EventLoop::has_tasks_` 免锁跳过；
  - 全局 `FileWatcher` 拆成 **16 分片独立 `inotify_fd`**；
  - **战果**：`fs_mixed` 冲上 **`1.74M QPS`**，**P50 延迟从 `120.1 µs` 断崖暴跌 70% 至 `36.1 µs`**！

- **第 2 轮（合入 `6d04332`）：消灭 `EPOLLONESHOT` + ThinLTO 补齐模块内联 + 47B 零填充发送槽**
  - 把 CLOCK `used` 位塞进 `Slot::state` Bit 62，一次 CAS 同时加 Pin 和标热点；
  - 发现 C++23 Named Module 的跨模块普通函数默认不会隐式内联，导致热点代码碎成一堆跨模块调用；开启 ThinLTO 后 `.text` 从 **295 KB 缩到 241 KB**，iTLB 缺失从 **6.9% 降到 4.3%**；
  - **彻底回滚自阶段 2 沿用至今的 `EPOLLONESHOT`！** 改成常驻水平触发 + `Connection::registered_` 掩码缓存，稳态读写变成 **0 次 `epoll_ctl`**；
  - `EpollEvent` 对齐成内核原生 12B packed 布局消除 `epoll_wait` 二次拷贝；
  - `FrameSendQueue::Item` 压进 128B、塞满 47B `header` 合并 `read_file` 16B 头（L1 Bound 从 **12.1% 降到 10.1%**）；
  - **战果**：`fs_mixed` **`1.83M QPS`**，**P50 再降到 `30.2 µs`**（33.1% 的请求在 `20 µs` 内完成！）。

- **第 3 轮（`6d04332`）：砍掉伪优化（回滚 Normal/Blocking 拆分），2 路 L1 破 200 万大关！**
  - 算了一笔明白账：`close_dir`、`terminal_input`、快速参数校验在 I/O 线程原地跑只要 **30 ~ 80 ns**，扔给 Worker 池光跨核搬缓存行就要 **250 ~ 350 ns**！
  - 于是把它们全迁进 `try_prepare_inline()`；同时**果断回滚了阶段 5 辛苦写的 Normal/Blocking Worker 拆分和 `task_classifier`**，把 8 颗 E-core 回归成完全同构池——不仅**净删 675 行代码**，还让 8 颗 E-core 的负载偏差收紧到 **`< 0.3%`**！
  - 实测发现初代直接映射的 L1 热表在 2048 个目录上冲突率高达 75%，改成 **64B 单缓存行 2 路组相联**后一次访存同时查两路，冲突瞬间大幅下降；同时把 `DirWatcher::subscribers` 从哈希表换成紧凑 `vector<Subscriber>`；
  - **战果**：`fs_mixed` 一举突破 200 万大关，达到 **`2,092,587 QPS`（峰值 `2.16M`，P99 再降 17.8%）**！

- **第 4 轮（`4ffc7ac`）：释放原生指令集（`-O3 -march=native -flto=thin`）**
  - 零业务逻辑改动，放开本机 14 代酷睿原生指令集与链接期优化。反汇编核验：256 位 `%ymm` SIMD 指令从 `0 → 812` 条，VEX 编码从 `0 → 1,768` 条，硬件 `movbe`/`tzcnt` 从 `0 → 44` 条；
  - **战果**：`fs_mixed` 推至 **`2,168,006 QPS`（+3.6%，峰值 `2.20M`）**！

- **第 5 轮（`48b257a`，HEAD）：推翻 E-core 用户 iCache 假说 + 64 槽 Ghost 准入定格 222 万**
  - 当时 E-core 前端 `Fetch Latency` 偏高，大家一度怀疑是 Worker 的用户态代码写大了撑爆了 E-core 的 64 KiB L1i；
  - 用 `nm -S` 把 Worker 热路径函数大小一加，当场推翻了这个猜想——全部用户态热点机器码加起来才区区 **~11.5 KiB**，连 E-core 64 KiB L1i 的 **18%** 都不到！
  - 那到底是谁把 E-core 的指令缓存冲爆了？算完系统调用就破案了：每处理一次冷读文件，都要打 **7 次系统调用**（`openat` + `fstat` + `pread` + `inotify_add_watch` + `fstatat` + 淘汰时的 `inotify_rm_watch` + `close`），折合每颗 E-core 每秒进出内核约 **83 万次**！E-core 没有微操作缓存（DSB），海量内核 VFS/`inotify` 代码把 64 KiB L1i 反复洗刷了一遍又一遍！
  - 对症下药：给每个缓存分片加上 **64 槽无锁 Ghost 二次命中准入过滤**。一次性冷扫的文件直接被挡在门外，跳过 `inotify_add_watch`、`fstatat` 和后续的 `inotify_rm_watch`，单次冷读从 **7 次系统调用直接砍到 5 次**，还保住了缓存里的真热点不被洗掉！
  - **最终战果**：`fs_mixed` 冲上 **`2,224,337 QPS`**（峰值 **`2,288,505`**，最低单秒 **`2,106,252`**，总吞吐带宽 **`3.50 GiB/s`**，P50 **`31.94 µs`**，P99 **`586.39 µs` [-14%]**，进程常驻内存 RSS 反而还少了 **`12.9 MiB`**）！

> **关于 60 秒长跑日志（`benchmark/result.txt`）的实测说明**：同一版 `48b257a` 跑 60 秒长压时，全程均值为 `1.59M`（单独）和 `1.47M`（叠加 `perf sched` 采样）。拆开每秒吞吐曲线可见：`t = 6..16s` 同样稳定输出 `2.09M ~ 2.15M QPS`，从第 16 秒和第 45 秒起才因笔记本电脑 PL2 睿频功耗墙回落至 PL1 长时限频（外加并发采样开销）而降速。这是测试机散热功耗约束，并非服务端本身存在内存泄漏或性能衰减。

---

## 演进总表与经验复盘

### 附表 1：`fs_mixed`（真实 Linux 源码树 2048 目录 / 65,536 文件）全历程演进

| 时间 / 里程碑 | 核心改动 | `fs_mixed` QPS | 延迟 / 备注 |
|---|---|---:|---|
| 11-14 (`c96b8e9`) | 无缓存直读裸奔基线 | ~59,500 | 全走磁盘/VFS |
| 11-15 (`4fe9b9b`/`25fd065`) | 一代 16 分片 LRU 缓存 + 独立 `FileWatcher` + `external_payload` | 213,165 | 3.58×；P50 1,158 µs / P99 1,764 µs |
| 11-15 (`1c25303`) | `::writev()` 聚集写 + 忽略 `SIGPIPE` + 短写早退 | 266,475 | +25.7%，P99 -41.5%（简化版 252.6k） |
| 11-16 (未提交回滚) | `mmap + MADV_POPULATE_READ` 替换 `pread` | **236,988 (↓)** | -6.1%，`mmap_lock` + TLB IPI 翻车回滚 |
| 11-16 (`8e6da97`) | I/O 线程内联快路径（32 KiB 阈值） | 280,757 | 同期 `ping` 冲上 3.10M（P50 17.2 µs） |
| 11-24 (`5eb07a0`) | 4P+8E 绑核 + 8×4 SPSC + 24B SBO + `(fd,id)` 去 `shared_ptr` | 882,000 | 叠加 4 线程绑核压测端解除客户端瓶颈 |
| 11-26 (`095536a`) | `FrameView` + 预编码目录缓存 + 64 槽内联发送环 + `openat` | 1,600,000 | **+81.2%**，砍掉 `heaptrack` 1599 万次分配大头 |
| 11-26 (`7b0d346`) | `thread_local c_rel_path` + 复用 `inline_response` + 延迟验路径 | 1,640,000 | 强关 `tcache=0` 仍稳跑 1.55M |
| 11-27 (`b719b5e`) | TMA 第 1 轮：32 片无锁 CLOCK + L1 借用 + 128B 节点 + 无锁回包栈 | 1,740,000 | **P50 120.1 → 36.1 µs（-70%）** |
| 11-27 (`6d04332` 中段) | TMA 第 2 轮：回滚 `EPOLLONESHOT` + ThinLTO + 47B 内联头 | 1,830,000 | P50 **30.2 µs**（33.1% 请求 `<20 µs`） |
| 11-27 (`6d04332`) | TMA 第 3 轮：回滚 Worker 拆分(-675 行) + 2 路 64B L1 + 内联小请求 | 2,092,587 | 峰值 2.16M，P99 -17.8%，8 核差 `<0.3%` |
| 11-28 (`4ffc7ac`) | TMA 第 4 轮：`-O3 -march=native -flto=thin` 原生指令集 | 2,168,006 | +3.6%，峰值 2.20M，`%ymm` 0→812 |
| **11-28 (`48b257a`)** | **TMA 第 5 轮：64 槽无锁 Ghost 二次准入（冷读 7→5 次系统调用）** | **2,224,337** | **峰值 2.29M / 3.50 GiB/s / P50 31.9 µs / P99 586 µs (-14%) / RSS -12.9 MiB** |

### 附表 2：`ping`、`ide_mixed` 与队列微基准关键拐点

| 场景 | 演进轨迹与关键数据 |
|---|---|
| **`ping` 吞吐** | `7850eae` 基线 **390,038**（P99 224 µs） → `3d46c58` 双游标直写 **529,202（+35.7%）** → `8e6da97` I/O 内联快路径 **3,100,000 req/s（P50 17.2 µs）** |
| **`ide_mixed` 吞吐** | `14dc2d4` Nagle 故障 **632~637**（P99 42.1 ms） → 补 `TCP_NODELAY` P99 降 **85×** → 单线程客户端卡死 **257k** → 4 线程客户端 **430.7k** → 删 1 行死写 RFO **485.8k（峰 509.6k）** → 去 `shared_ptr` **579k** → `EventLoop` 去锁对齐 `ea662b7` **峰值 630,886（RX 15.86 GiB/s）** |
| **队列微基准** | 老全局锁队列 ~1M/s → `SpmcQueue` 原型（4×8）**9.53M ~ 10.33M/s** → `SpscQueue` 64B 步长+缓存游标（1×1 **20.6M/s**，4×8 **10.86M/s**） |

### 附表 3：TMA 硬件微架构剖析关键指标对比（`latency.txt`）

| 观测维度 | 优化前痛点诊断 | 收官阶段实测改善 |
|---|---|---|
| 跨模块内联与前端取指 | C++23 Named Module 非隐式内联；`.text` 295 KB，iTLB 缺失 **6.9%** | ThinLTO 后 `.text` 降至 **241 KB**，iTLB 缺失降至 **4.3%** |
| L1 数据缓存压力 | `Item` 跨行散落、3 段 `iovec` 访存分散；L1 Bound **12.1%** | 47B 零填充内联头 + 128B 双行布局后 L1 Bound 降至 **10.1%** |
| 锁与原子乒乓 | `SCOREBOARD` 停顿 **18.6%（92 亿周期）**，P50 达 120.1 µs | 32 分片无锁读 + 2 路 L1 Bit 0 借用 + 无锁完成栈，P50 降至 **30~32 µs** |
| 系统调用与 RFDS `VERW` | `ms_switches` 达 **7.0%（8.64 亿次）**；每次冷读 7 次系统调用 + 每轮 `EPOLLONESHOT` `epoll_ctl` | 稳态 `epoll_ctl` 归 **0**；冷扫 Ghost 准入将单次冷读系统调用从 **7 次降到 5 次** |

### 附表 4：全部踩坑、回滚方案与被推翻的错误猜想总复盘

| 类型 | 事项 | 当时的直觉 / 预期 | 实测真相与最终处理 |
|---|---|---|---|
| **失败回滚** | `mmap + MADV_POPULATE_READ`（11-16） | 省掉 `pread` 内核到用户态拷贝 | 小文件高未命中下狂打 ~10.4 万次/秒 `mmap/munmap`，打爆 `mm->mmap_lock` + TLB IPI，`fs_mixed` 反降 **-6.1%** → **全量回滚** |
| **失败回滚** | `MSG_ZEROCOPY` 调研（11-16） | 省掉内核 socket 发送拷贝 | 小包拷内存仅 300~600 ns，远低于钉页 + `MSG_ERRQUEUE` 代价，且 loopback 退化为 `COPIED` → **直接放弃** |
| **失败回滚** | 锁内检查 `stopping_`（11-25） | 省掉一个原子或独立机制 | 拉长锁临界区导致吞吐回退 → **回滚，改为 `post_task` 自改普通 `bool`** |
| **失败回滚** | Knuth Algorithm R 开放寻址缓存（11-25） | 消除哈希链指针跳转（确实涨了 +15.7%） | 并发删除与淘汰状态机过于晦涩，维护风险过高 → **主动放弃，改用简洁的固定槽位原子拉链** |
| **失败回滚** | `EPOLLONESHOT`（10-18 → 11-27） | 多线程防重入的“标准范式” | Tina 一条连接终生归属单一 I/O 线程根本不会跨线程重入，白交了满屏 `epoll_ctl` + `VERW` 税 → **全量回滚，改 `registered_` 掩码缓存** |
| **失败回滚** | Normal / Blocking Worker 拆分（11-19 → 11-27） | 隔离快慢任务防互相阻塞 | 快请求全已内联到 I/O 线程，留给 Worker 的都是慢活，拆分反而导致两池冷热不均 → **全量回滚（净删 675 行），8 核偏差 `<0.3%`** |
| **惊险破案** | 40 ms Nagle + Delayed ACK（`14dc2d4`） | 以为是 Worker 调度或磁盘卡死 | `65,569 B` 比 loopback MSS 多出 86B，触发 40 ms 死等锁死 635 QPS → **补 `TCP_NODELAY = 1`，P99 降 85 倍** |
| **惊险破案** | 压测端单线程瓶颈（`5c0ee4f`） | 以为服务端遇到天花板（257k） | 压测端单核拷 19.2 GiB/s 跑满，服务端只用了 1~2 核 → **改 4 线程绑核压测端，直冲 430.7k** |
| **惊险破案** | 1 行 `prepared.reset()` 跨核死写（`5c0ee4f`） | 回收池节点顺手清零是个好习惯 | 偷取 E-core `Modified` 缓存行引发 RFO，让池化版反慢于旧版 → **删掉 1 行死写，瞬间反超到 485.8k（峰 509.6k）** |
| **证伪猜想** | “`post_task` 合并唤醒能降 `epoll_ctl`”（`4031b3e`） | 唤醒少了系统调用就该全降 | 省的是 `write(eventfd)`，`epoll_ctl` 元凶其实是 `EPOLLONESHOT` |
| **证伪猜想** | “`seq_cst` 很贵 / MESI 能管 Store-Load”（Session 0025） | 认为用 `acq_rel` 就安全且更快 | MESI 管不到 Store Buffer，不用 `seq_cst` 停机必丢单；x86 TSO 下 `lock xadd` + `mov` 几乎 0 额外开销 |
| **证伪猜想** | “用 `std::shared_mutex` 优化读多写少缓存”（Session 0015） | 读写锁允许多核并行读应该很快 | 读锁照样原子写共享计数器引发多核乒乓，必须走真正的无锁读 + L1 借用 |
| **证伪猜想** | “E-core 用户代码太大撑爆 L1i”（`48b257a`） | `Fetch Latency` 高一定是用户代码膨胀 | `nm -S` 实测用户热代码仅 ~11.5 KiB（`<18%`），真凶是冷读 7 次系统调用让内核代码反复冲刷无 DSB 的 E-core L1i |
| **乌龙记录** | `9c92391` 实测骤降 `161.6k` | 怀疑三段 `writev` 重构引入性能回退 | 排查发现是 `-O0` 未优化调试程序误覆盖了 `./tina` 二进制 |
