# Docs 正式技术知识库

## 定位

`docs/` 是本知识库唯一存放**正式、通用、可沉淀技术知识**的区域。所有原理、机制、设计、算法和可复用结论，统一写在这里。实验过程、项目记录、故障排查、学习日志等不放在此。

## 18 个知识体系导航

| 编号 | 目录 | 名称 | 一句话定位 |
|---|---|---|---|
| 00 | [00-index](00-index/README.md) | 知识索引层 | 知识地图与主题索引 |
| 01 | [01-fundamentals](01-fundamentals/README.md) | 基础知识 | 数制、位运算、数字逻辑、嵌入式概念 |
| 02 | [02-programming-languages](02-programming-languages/README.md) | 编程语言 | C/C++/汇编/Python/Shell 与算法 |
| 03 | [03-computer-architecture](03-computer-architecture/README.md) | 体系结构 | CPU、ARM/ARM64、内存、Cache、MMU、DMA |
| 04 | [04-electronics](04-electronics/README.md) | 电子技术 | 模电/数电/电源/器件与接口电平 |
| 05 | [05-microcontrollers](05-microcontrollers/README.md) | 微控制器 | MCU 与外设 GPIO/UART/SPI/I2C/ADC/PWM 等 |
| 06 | [06-rtos](06-rtos/README.md) | 实时操作系统 | 任务、调度、IPC、FreeRTOS、实时性 |
| 07 | [07-embedded-linux](07-embedded-linux/README.md) | 嵌入式 Linux | 内核基础、进程、系统调用、用户态、systemd |
| 08 | [08-device-drivers](08-device-drivers/README.md) | 设备驱动 | Linux 驱动模型、设备树、各总线驱动 |
| 09 | [09-communication](09-communication/README.md) | 通信技术 | TCP/IP、MQTT、USB、蓝牙、Wi-Fi、蜂窝、协议设计 |
| 10 | [10-filesystems-storage](10-filesystems-storage/README.md) | 文件系统与存储 | FAT/ext4/Flash/NAND/eMMC/持久化 |
| 11 | [11-boot-firmware](11-boot-firmware/README.md) | 启动与固件 | Bootloader、U-Boot、启动流程、OTA、安全启动 |
| 12 | [12-build-toolchains](12-build-toolchains/README.md) | 构建与工具链 | GCC、交叉编译、Make/CMake、ELF、库 |
| 13 | [13-debugging-performance](13-debugging-performance/README.md) | 调试与性能 | GDB、core dump、perf/ftrace、崩溃与优化 |
| 14 | [14-software-engineering](14-software-engineering/README.md) | 软件工程 | 架构、模块化、设计模式、规范、Git |
| 15 | [15-security-reliability](15-security-reliability/README.md) | 安全与可靠 | 固件安全、加密、看门狗、故障恢复 |
| 16 | [16-testing-validation](16-testing-validation/README.md) | 测试与验证 | 单元/集成/压力、覆盖率、静态分析、CI |
| 17 | [17-hardware-design](17-hardware-design/README.md) | 硬件设计 | 原理图、PCB、SI/PI、EMC、DFM |
| 18 | [18-engineering-practice](18-engineering-practice/README.md) | 工程实践 | 项目流程、系统集成、量产、复盘 |

## 知识分类原则

1. 通用原理 vs 平台细节
   - 通用原理放 `docs/`。
   - 具体芯片/开发板的引脚、寄存器、勘误、SDK 用法放 `platforms/`。

2. 正式知识 vs 过程记录
   - 可沉淀的通用结论放 `docs/`。
   - 实验现场、项目过程、故障排查放 `labs/`、`projects/`、`troubleshooting/`。

3. 单一归属
   - 同一知识点只保留一个正式版本，其他位置用 Markdown 链接引用。

## 如何选择知识归属目录

- 先判断知识点是否“通用”：去掉具体芯片名后仍成立 → `docs/`；否则 → `platforms/`。
- 再判断层级：涉及语言标准 → `02`；涉及硬件电气 → `04`；涉及 OS 内核 → `07`/`08`。
- 不确定时，先写入最相关的体系，并在 `topic-index.md` 中登记。后续边界清晰后再迁移。

## 如何新增知识体系或子目录

1. 不要为单个小知识点新建一级或二级目录。
2. 当某个体系内容增长至 `10` 篇以上且可归类为 `3` 个以上不同主题时，才考虑增加三级目录。
3. 新增目录前，在 `00-index/knowledge-map.md` 中评估与其他体系的边界。
4. 目录名统一使用英文小写，多词用连字符 `-` 分隔。