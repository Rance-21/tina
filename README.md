# Tina

基于 Linux `epoll` 与 **C++23 Named Modules (`import std;`)** 构建的高性能远程 IDE 后端与二进制 RPC 引擎，配套轻量命令行工具、压测套件及 Qt/Android 远程客户端（[`android_app/`](android_app/)）。

---

## 核心性能

> 测试平台：Intel Core i9-14900HX（8P + 16E）、Fedora Linux、Clang `-O3 -march=native -flto=thin`，默认 **4 P-core I/O + 8 E-core Worker** 拓扑。

| 压测场景 | 实测吞吐 | 延迟 / 带宽亮点 | 说明 |
|---|---:|---|---|
| **`fs_mixed`** | **2,224,337 QPS** | 峰值 2.29M · **3.50 GiB/s** · P50 **31.9 µs** · P99 586 µs | Linux 内核源码树（2,048 目录 / 65,536 文件）混合读盘与列目录，较无缓存基线（~59.5k）提升 **37×** |
| **`ping`** | **3,100,000 QPS** | P50 **17.2 µs** | I/O 线程内联零拷贝快路径 |
| **`ide_mixed`** | **630,886 QPS** | RX **15.86 GiB/s** | 含 64 KiB 大文件读、写盘与目录扫描的真实混合负载 |
| **队列微基准** | **20.6M / 10.86M tasks/s** | 1×1 / 4×8 矩阵 | 较传统全局锁队列提升约 **10×** |

---

## 核心亮点

- **异构核绑核与 8×4 无锁矩阵**：4 个 P-core 运行 `EventLoop`（`{0,2,4,8}`），8 个 E-core 运行同构 Worker（`{16..23}`）；采用 32 条点对点无锁 `SpscQueue`（64B 槽步长防伪共享 + 双端缓存游标）配合 `SubmitBatchGuard` Dekker 批量唤醒，忙时 **0 次 `futex`**、闲时不丢唤醒。
- **L1/L2 双层零拷贝缓存**：
  - **L1（`WorkspaceHotCache`）**：每 I/O 线程私有 2 路 64B 组相联热表，命中时通过 `PayloadPin` Bit 0 标记做**零原子借用**（仅遇 `EAGAIN` 滞留时自动转正）；
  - **L2（`ShardedLruCache`）**：32 分片无锁读 + Bit 62 单原子 CLOCK 淘汰 + 64 槽无锁 Ghost 二次命中准入（挡住冷文件扫描，单次冷读系统调用由 7 次降为 5 次）。
- **热路径零分配、少拷贝、少系统调用**：`FrameView` 零拷贝解码、128B 池化 `RpcTaskContext`（8B 单指针闭包命中 24B SBO）、侵入式无锁 MPSC 回包栈（单条 `XCHG` 整批摘链）、内嵌 64 槽 `FrameSendQueue`（47B 零填充内联头 + `::writev()` 聚集写 + 短写早退）、基于掩码缓存的常驻水平触发（稳态 **0 次 `epoll_ctl`**）。
- **完整的远程 IDE 服务端能力**：
  - **Workspace**：`~/projects` 沙箱安全读写（64 位 FNV-1a 乐观锁读 + 64 路路径锁原子写盘）、16 分片 `FileWatcher` + 每 I/O 无锁 `DirWatcher` 实时 `inotify` 失效与事件推送；
  - **Terminal**：`forkpty` 交互式 Bash 会话、`PROMPT_COMMAND` 命令完成检测与 ANSI 单行光标模拟 Tab 补全；
  - **Git**：双 `pipe2 + poll` 防死锁执行器，支持 `status / diff / log` 零中间容器单遍直编；
  - **KV & System**：内存键值存储、`ping` 探活与 `signalfd` 驱动的五阶段优雅停机。

---

## 架构速览

```text
Acceptor (E-core, epoll: listener + signalfd)
  └─ accept4 + TCP_NODELAY ──► 4 × P-core EventLoop (各自独占连接表、L1 热表、DirWatcher、Terminal)
                                  ├─ [快路径] ping / L1·L2 缓存命中 / close_dir / terminal_input
                                  │     └─ 原地编码 ──► FrameSendQueue ──► ::writev()
                                  └─ [慢路径] 冷读 / 写盘 / 目录扫 / Git / PTY 启停与 Tab / KV
                                        ├─ 8×4 无锁 SpscQueue + 批量 Dekker 唤醒 ──► 8 × E-core Worker
                                        └─ 侵入式无锁 MPSC 完成栈 (XCHG 合批) ◄───── 执行完原地回投
```

---

## 快速开始

### 环境依赖

- Linux（内核支持 `epoll` / `signalfd` / `eventfd` / `inotify`）
- **Clang**（支持 C++23 Named Modules 与 `import std;`）+ `llvm-ar` / `llvm-ranlib`
- **CMake >= 4.3**、**Ninja**、**spdlog**、**Python 3**（用于集成测试）

### 构建

```bash
# Release 构建（-O3 -march=native -flto=thin，产物 ./tina 和 ./tina_bench 直接输出在项目根目录）
cmake --preset release && cmake --build --preset release

# Debug 构建（输出在 build/，同时供 clangd 使用）
cmake --preset default && cmake --build --preset default
```

### 运行服务端与客户端

```bash
# 启动服务端（默认端口 3490，默认 4P+8E 绑核；非 14900HX 机器可加 --no-affinity 或自定义核列表）
./tina server
./tina server --port 3490 --io-cpus 0,2 --worker-cpus 4-7
./tina server --no-affinity

# 命令行客户端快速验证
./tina ping
./tina set hello world
./tina get hello
./tina async-test
```

### 运行测试与压测

```bash
# 运行全部单元测试与集成测试
ctest --test-dir build-release --output-on-failure

# 运行基准压测（示例：4 连接 64 并发流水线压测 fs_mixed / ping / ide_mixed）
./tina_bench --workload fs_mixed --connections 4 --inflight 64 --warmup 5 --duration 30
./tina_bench --workload ping --connections 4 --inflight 64
./tina_bench --workload ide_mixed --connections 4 --inflight 64
```

---

## 目录结构与延伸文档

| 路径 | 说明 |
|---|---|
| `src/net/` | `Socket`、零拷贝 `Epoll`、`EventLoop`、`Buffer`、`FrameSendQueue` |
| `src/runtime/` | 配置校验、CPU 拓扑绑核、`SpscQueue`、`Dispatcher`、`WorkerPool`、异步日志 |
| `src/rpc/` | 17B 二进制协议、`PayloadPin`/`PayloadOwner`、连接管理、快慢路径分发与优雅停机 |
| `src/service/` | `WorkspaceCache`（L1/L2）、`FileWatcher`、`DirWatcher`、文件/Git/PTY/KV 服务 |
| `src/ide/` | 远程 IDE 协议编解码与各模块服务端处理器 |
| `benchmark/` | `tina_bench` 多场景流水线压测框架 |
| `test/` | 单元、队列微基准与端到端集成测试 |
| `android_app/` | Qt/QML 桌面与 Android 远程 IDE 客户端 |
| **[`docs/performance-history.md`](docs/performance-history.md)** | **Server 端全链路源码机制、核心结构体逐字节内存布局，以及从 59.5k 到 2.22M QPS 的完整优化演进与踩坑复盘** |
| [`docs/PROJECT_GUIDE.md`](docs/PROJECT_GUIDE.md) | 项目模块与开发指南 |
| [`docs/atomic.md`](docs/atomic.md) | 并发原子与内存序笔记 |
