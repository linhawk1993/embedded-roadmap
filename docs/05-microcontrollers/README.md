# 05-microcontrollers 微控制器

## 1. 知识体系定位

MCU 裸机与外设编程的通用知识。聚焦“外设如何工作、软件如何驱动外设”的可迁移原理。某个具体芯片的引脚表、勘误、寄存器地址请放 `platforms/`，这里只放通用外设机制。

## 2. 知识范围

- MCU 基础（架构、存储映射、启动、时钟树、看门狗）
- ESP32 系列 / STM32 系列（家族级共性与差异，非逐寄存器手册）
- GPIO（模式、复用、上下拉、驱动能力）
- UART（帧格式、波特率、流控、FIFO）
- SPI（模式 CPOL/CPHA、片选、主从）
- I2C（地址、仲裁、时钟拉伸、从机）
- ADC / DAC（采样、分辨率、参考、触发）
- PWM（周期、占空、死区、多通道同步）
- 定时器（计数、比较、捕获、看门狗定时器）
- 中断（NVIC/中断优先级、中断向量、嵌套）
- DMA（外设触发、双缓冲、通道仲裁）
- 低功耗设计（睡眠模式、唤醒源、电流优化）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| mcu-basics | 时钟树、复位、存储映射、启动 |
| gpio | 模式与复用、上下拉 |
| uart | 帧、波特率、流控 |
| spi | 模式、片选、主从 |
| i2c | 地址、仲裁、拉伸 |
| adc-dac | 采样、参考、触发 |
| pwm | 周期、死区、同步 |
| timers | 计数、捕获、比较 |
| interrupts-nvic | 优先级、嵌套、向量 |
| dma | 外设触发、双缓冲 |
| low-power | 睡眠、唤醒、功耗 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/05-microcontrollers/
├── gpio/
├── communication-peripherals/   # uart/spi/i2c 通用部分
├── analog/                      # adc-dac
├── pwm-timers/
├── interrupts/
├── dma/
└── low-power/
```

## 5. 与其他知识体系的边界

- 具体开发板引脚、寄存器地址、勘误、SDK 用法 → 放 `platforms/`。
- SPI/I2C/UART 的“协议时序原理” 偏通信层 → 与 `09` 联动，这里偏外设驱动侧。
- 裸机 vs RTOS 下外设访问差异 → RTOS 并发放 `06`。
- 电平/电气特性 → 放 `04`。
- 中断体系结构的底层模型 → 放 `03`；这里讲 MCU 上的中断使用。

## 6. 相关知识体系

- 前置：[03 体系结构](../03-computer-architecture/README.md)、[04 电子技术](../04-electronics/README.md)
- 关联：[06 RTOS](../06-rtos/README.md)、[09 通信](../09-communication/README.md)、[platforms](../../platforms/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

MCU 基础（时钟/启动）→ GPIO → 串口 UART → I2C → SPI → 定时器/PWM → ADC → 中断/NVIC → DMA → 低功耗。建议每学一个外设配套一个 lab。