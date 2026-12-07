# 03-computer-architecture 计算机体系结构

## 1. 知识体系定位

从“程序如何被硬件执行”的视角沉淀知识：CPU 内部结构、指令执行、存储层次、异常与并发机制。强调架构规范（ARM ARM / AArch64）与具体实现（某颗 SoC）之间的区分。

## 2. 知识范围

- CPU 架构（流水线、乱序、超标量、哈佛 / 冯诺依曼）
- ARM 架构、ARM64 / AArch64（状态、异常模型、编程模型）
- 寄存器组与指令集（寻址模式、指令编码、汇编阅读）
- 中断机制（中断控制器、优先级、嵌套、ISR 模型）
- 内存层次结构（寄存器 / 紧耦合内存 / L1 / L2 / 主存）
- Cache（映射、替换、一致性、写策略、cache 操作指令）
- MMU（虚拟地址、页表、TLB、内存属性）
- DMA（通道、描述符、一致性、与 CPU 协作）
- 总线与互连（AXI/AHB/APB、带宽、延迟）
- ABI（调用约定、栈帧、寄存器保存规则、数据结构对齐）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| cpu-basics | 流水线、执行、时钟与周期 |
| arm | ARM 32 位与指令集概览 |
| arm64-aarch64 | AArch64 编程模型、异常级别 |
| instruction-set-assembly | 指令与反汇编阅读 |
| interrupts-exceptions | 中断 / 异常 / 优先级模型 |
| memory-hierarchy-cache | 存储层次、Cache、预取 |
| mmu-virtual-memory | 页表、TLB、内存属性 |
| dma | 传输模式、一致性 |
| busses-interconnect | AXI/AHB/APB、带宽 |
| abi-calling-convention | 调用约定、AAPCS/PCS |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/03-computer-architecture/
├── arm/
├── arm64/
├── memory-hierarchy/
├── interrupts/
├── mmu/
├── dma/
├── busses/
└── abi/
```

## 5. 与其他知识体系的边界

- ARM64 架构规定 ≠ Linux 内核实现：内核行为放 07/08，这里只讲架构规范。
- 具体芯片的内存映射、外设寄存器 → 放 platforms/；这里讲通用机制。
- 位运算、数字逻辑抽象 → 放 01；这里讲 CPU 与存储系统。
- DMA 驱动实现细节 → 放 08；这里讲 DMA 机制原理。
- 性能分析工具操作 → 放 13 或 tools/；这里讲体系结构基础。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[02 编程语言](../02-programming-languages/README.md)
- 关联：[05 微控制器](../05-microcontrollers/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)、[11 启动固件](../11-boot-firmware/README.md)、[13 调试性能](../13-debugging-performance/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

CPU 基础 → 指令集与汇编 → 中断机制 → 内存层次与 Cache → MMU → DMA → 总线 → ABI。ARM64 编程模型建议穿插在中断与内存层次之间学习。