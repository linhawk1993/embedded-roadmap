# 04-electronics 电子技术

## 1. 知识体系定位

面向嵌入式软件工程师的电子硬件基础。这里沉淀理解软硬件接口所需的电路与器件知识，帮助软件人员看懂原理图、判断电气问题，而非培养硬件设计专家。

## 2. 知识范围

- 模拟电路（运放、比较器、滤波、基准源）
- 数字电路（逻辑族、电平标准 TTL/CMOS、上拉下拉）
- 电源电路（DC-DC、LDO、去耦、电源域）
- 电池与充电管理（锂电特性、充电曲线、电源路径）
- MOSFET（开关、驱动、导通电阻）
- 电阻、电容、电感（选型、寄生、典型用途）
- 信号完整性基础（反射、串扰、传输线概念）
- 电气特性与接口电平（电压/电流阈值、I2C/SPI/UART 电平匹配）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| analog | 运放、滤波、基准 |
| digital-logic-levels | 逻辑族与电平标准 |
| power-supply | DC-DC / LDO / 去耦 |
| battery-pmic | 电池与充电管理 |
| devices | MOSFET、R/L/C 器件 |
| signal-integrity-basics | SI 入门概念 |
| interface-electrical | 接口电气特性与电平匹配 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/04-electronics/
├── analog/
├── power/
├── devices/
├── battery/
└── signal-integrity/
```

## 5. 与其他知识体系的边界

- 电路工程实现、PCB 落地、EMC 整改 → 放 `17`；这里讲软件工程师需懂的基础电气原理。
- MCU 外设寄存器与软件配置 → 放 `05`；这里讲这些引脚背后的电气特性。
- 数字逻辑抽象概念 → 放 `01`；这里讲器件级实现与电气参数。

## 6. 相关知识体系

- 关联：[01 基础知识](../01-fundamentals/README.md)、[05 微控制器](../05-microcontrollers/README.md)、[17 硬件设计](../17-hardware-design/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

数字电路电平 → 器件（R/L/C、MOSFET）→ 电源（LDO/DC-DC）→ 接口电气特性 → 模拟基础 → 信号完整性 → 电池与 PMIC。软件工程师建议优先掌握电平匹配与电源去耦。