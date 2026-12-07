# 01-fundamentals 基础知识

## 1. 知识体系定位

嵌入式能力的地基层。沉淀与具体芯片、操作系统、编译器无关的通用计算与数字基础，为后续所有体系提供概念支撑。

## 2. 知识范围

- 计算机基础（冯诺依曼结构、二进制世界、存储程序思想）
- 数制与数据表示（原码/反码/补码、定点与 IEEE-754 浮点、大小端）
- 位运算（与或非异或、移位、掩码技巧、位域）
- 数字逻辑基础（门电路、组合/时序逻辑、触发器、状态概念）
- 数据编码（ASCII/UTF-8、BCD、校验码、CRC 思想）
- 基本算法思想（复杂度、枚举、贪心、分治、状态机雏形）
- 嵌入式系统基础概念（实时性、资源受限、软硬协同、软硬件边界）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| number-representation | 补码、浮点、大小端、位宽与溢出 |
| bitwise-operations | 位运算与掩码、寄存器配置套路 |
| digital-logic | 逻辑门、时序、触发器基础 |
| data-encoding | 字符编码、校验、CRC |
| algorithm-basics | 复杂度与基本算法思想 |
| embedded-concepts | 嵌入式特征、实时性、软硬协同 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/01-fundamentals/
├── number-representation/
├── bitwise-operations/
├── digital-logic/
├── data-encoding/
├── algorithm-basics/
└── embedded-concepts/
```

## 5. 与其他知识体系的边界

- 语言层面的类型/指针细节 → 放 `02`；这里只讲数据在机器中的通用表示。
- 具体 CPU 的寄存器/流水线/Cache → 放 `03`；这里讲一般数字与计算原理。
- 具体门器件、电路实现 → 放 `04` / `17`；这里讲逻辑抽象。
- 实际芯片外设操作 → 放 `05`。

## 6. 相关知识体系

- 下游：[02 编程语言](../02-programming-languages/README.md)、[03 体系结构](../03-computer-architecture/README.md)、[04 电子技术](../04-electronics/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

数制与数据表示 → 位运算 → 数字逻辑 → 数据编码 → 基本算法 → 嵌入式概念。位运算和数据表示是后续所有底层知识的直接前置，建议优先夯实。