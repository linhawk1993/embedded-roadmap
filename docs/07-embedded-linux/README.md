# 07-embedded-linux 嵌入式 Linux

## 1. 知识体系定位

Linux 作为嵌入式操作系统的系统软件层知识：内核机制、系统编程接口、用户态开发与服务管理。区分 Linux 具体实现与 POSIX 标准、架构规范。

## 2. 知识范围

- Linux 系统架构（内核态/用户态、子系统划分）
- Linux 内核基础（启动、内存管理、进程调度概览）
- 进程与线程（fork/exec、线程模型、pthread）
- 进程间通信（管道、信号、共享内存、消息队列、socket）
- 信号（可靠信号、异步信号安全）
- 内存管理（虚拟内存、mmap、页、CMA）
- 文件描述符（打开表、dup、重定向）
- 系统调用（ABI、syscall 接口、errno）
- Linux 网络编程（socket、epoll、选项）
- Linux 系统服务（init、service 概念）
- systemd（unit、target、依赖）
- 用户空间开发（库、调试、交叉部署）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| linux-architecture | 内核态/用户态、子系统 |
| process-thread | 进程、线程、pthread |
| ipc | 管道/信号/共享内存/socket |
| signal | 信号处理与安全性 |
| memory-management | 虚拟内存、mmap、页 |
| fd-syscall | 文件描述符、系统调用 |
| network-programming | socket、epoll |
| system-services | init、systemd |
| userspace-dev | 用户态开发与部署 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/07-embedded-linux/
├── kernel-basics/
├── process-thread/
├── ipc-signal/
├── memory/
├── syscall-fd/
├── network-programming/
└── systemd-services/
```

## 5. 与其他知识体系的边界

- 驱动侧（kernel driver、设备树、子系统）→ 放 `08`；这里偏内核机制与用户态。
- 网络协议本身（TCP/IP 语义）→ 放 `09`；Linux 上的 socket 编程 API 放这里。
- 文件系统实现（VFS、ext4 原理）→ 放 `10`；这里讲挂载与用户态文件操作。
- 内核构建/裁剪 → 放 `12`；调试内核 → 放 `13`。
- 具体板子内核配置 → 放 `platforms/`。

## 6. 相关知识体系

- 前置：[02 编程语言](../02-programming-languages/README.md)、[03 体系结构](../03-computer-architecture/README.md)
- 关联：[08 设备驱动](../08-device-drivers/README.md)、[09 通信](../09-communication/README.md)、[10 文件系统](../10-filesystems-storage/README.md)、[13 调试性能](../13-debugging-performance/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

系统架构 → 进程与线程 → 文件描述符与系统调用 → IPC 与信号 → 内存管理 → 网络编程 → 系统服务与 systemd → 用户空间部署。