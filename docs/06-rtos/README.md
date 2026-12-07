# 06-rtos 实时操作系统

## 1. 知识体系定位

实时系统软件层知识：任务模型、调度、并发与协作机制。以 FreeRTOS 为主要示例，但强调“可迁移的 RTOS 概念”，避免把某个 RTOS 的 API 当成普适规律。

## 2. 知识范围

- RTOS 基础（硬实时/软实时、确定性、响应时间）
- FreeRTOS（内核对象、配置、移植概念）
- 任务与线程（创建、栈、优先级、状态机）
- 调度机制（抢占、时间片、优先级反转与继承/天花）
- 任务间通信（消息传递、共享内存、通知）
- 队列（阻塞、长度、内存模型）
- 信号量（二值/计数、用途）
- 互斥锁（所有权、优先级继承）
- 事件组（位标志、与或等待）
- 软件定时器（一次性/周期、定时器任务）
- 中断与任务协作（中断安全 API、延迟处理）
- 实时性分析（最坏情况、抖动、栈使用、死锁）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| rtos-concepts | 实时性、确定性、内核组成 |
| tasks-scheduling | 任务、栈、优先级、调度 |
| ipc-queue | 队列与消息传递 |
| semaphore-mutex | 信号量、互斥、优先级反转 |
| event-timer | 事件组、软件定时器 |
| isr-integration | 中断与任务协作 |
| real-time-analysis | 抖动、栈、死锁分析 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/06-rtos/
├── concepts/
├── tasks-scheduling/
├── synchronization/
├── communication/
├── timers-events/
└── isr-collaboration/
```

## 5. 与其他知识体系的边界

- 具体 FreeRTOS 版本 API 差异 → 标注版本；跨 RTOS 通用概念放这里。
- MCU 中断底层（NVIC/向量）→ 放 `05`；这里讲 RTOS 如何安全使用中断。
- Linux 多线程与 POSIX → 放 `07`；这里是 RTOS 语境。
- 并发设计模式与线程安全设计 → 与 `14` 联动。
- 死锁/栈溢出排查记录 → 放 `troubleshooting/`，可复现实验放 `labs/`。

## 6. 相关知识体系

- 前置：[02 编程语言](../02-programming-languages/README.md)、[05 微控制器](../05-microcontrollers/README.md)
- 关联：[03 体系结构（中断）](../03-computer-architecture/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)、[16 测试验证](../16-testing-validation/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

RTOS 概念 → 任务与栈 → 调度与优先级 → 信号量 → 互斥锁与优先级反转 → 队列 → 事件组 → 软件定时器 → 中断协作 → 实时性分析。