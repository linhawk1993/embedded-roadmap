# 13-debugging-performance 调试与性能分析

## 1. 知识体系定位

“系统不正常时如何定位”和“系统正常时如何更快”的通用方法论与工具链。这里沉淀可复现的调试思路与性能分析技术，而不是某一次具体问题的排查记录（那些放 `troubleshooting/`）。

## 2. 知识范围

- GDB（断点、观察点、条件断点、脚本、TUI）
- gdbserver（远程调试、交叉调试）
- Core Dump（生成条件、分析、backtrace、寄存器）
- addr2line / objdump / readelf（符号解析、反汇编、ELF 结构）
- strace / ltrace（系统调用/库调用跟踪）
- perf（事件采样、火焰图、热点分析）
- ftrace（内核函数跟踪、tracepoint）
- 内存泄漏（valgrind、asan、堆栈分析）
- 死锁（lockdep、互斥锁顺序、资源图）
- 崩溃分析（segfault、bus error、看门狗复位、寄存器快照）
- 性能优化（CPU 热点、缓存 miss、内存带宽、I/O 瓶颈）
- CPU 与内存分析（cache 分析、内存对齐、NUMA 影响）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| gdb-remote | GDB 与 gdbserver 远程调试 |
| core-dump | core 文件生成与分析 |
| binutils-analysis | addr2line/objdump/readelf |
| strace-ltrace | 系统/库调用跟踪 |
| perf | 性能采样与火焰图 |
| ftrace | 内核跟踪 |
| memory-leak | 泄漏检测与定位 |
| deadlock | 死锁检测 |
| crash-analysis | 崩溃现场还原 |
| performance-tuning | CPU/内存/I/O 优化 |
| flame-graph | 火焰图生成与分析 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/13-debugging-performance/
├── gdb/
├── core-dump/
├── tracing/             # strace/ltrace/ftrace
├── perf/
├── memory-leak/
├── crash-analysis/
└── optimization/
```

## 5. 与其他知识体系的边界

- 单次故障的现场记录与排查过程 → 放 `troubleshooting/`；这里沉淀通用方法。
- 工具链安装与配置 → 放 `tools/`；这里讲原理与用法。
- 编译优化 → 放 `12`；这里讲运行时发现与优化。
- 安全漏洞分析 → 放 `15`；这里讲调试与性能。

## 6. 相关知识体系

- 前置：[02 编程语言](../02-programming-languages/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)
- 关联：[03 体系结构](../03-computer-architecture/README.md)、[12 构建工具链](../12-build-toolchains/README.md)、[16 测试验证](../16-testing-validation/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

GDB 基础 → 远程调试 → Core Dump → addr2line/objdump → strace → perf → ftrace → 内存泄漏 → 死锁 → 崩溃分析 → 性能优化。建议每个工具配合一个 lab。