# 17-hardware-design 硬件设计

## 1. 知识体系定位

面向嵌入式软件工程师的硬件设计边界知识。帮助软件人员理解原理图、PCB 和信号完整性对软件的影响，而不是替代硬件工程师。

## 2. 知识范围

- 原理图设计（符号、连线、网络标号、层次设计）
- PCB 设计（叠层、规则、布局、布线、过孔）
- PCB 布局布线（高速信号、差分对、等长、阻抗控制）
- 电源完整性（去耦、平面、PDN、电压跌落）
- 信号完整性（反射、串扰、传输线、端接）
- EMI / EMC（辐射、传导、屏蔽、滤波、接地）
- ESD 防护（静电路径、TVS、布局）
- 阻抗匹配（特征阻抗、端接方式、眼图）
- 天线设计基础（天线类型、增益、效率、匹配）
- 接插件与接口设计（连接器选型、防呆、机械应力）
- 硬件调试（示波器、逻辑分析仪、万用表、探头）
- DFM / DFT（可制造性、可测试性、ICT、JTAG）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| schematic | 原理图符号与层次 |
| pcb-layout | 叠层、规则、布局 |
| high-speed-routing | 高速布线、等长 |
| power-integrity | 去耦、PDN |
| signal-integrity | 反射、串扰、端接 |
| emi-emc | 辐射、屏蔽、接地 |
| esd | 静电防护 |
| antenna | 天线基础 |
| connectors | 连接器选型 |
| hardware-debug | 调试仪器使用 |
| dfm-dft | 可制造性与可测试性 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/17-hardware-design/
├── schematic/
├── pcb-layout/
├── high-speed-routing/
├── power-integrity/
├── signal-integrity/
├── emi-emc/
├── esd/
├── antenna/
├── connectors/
├── hardware-debug/
└── dfm-dft/
```

## 5. 与其他知识体系的边界

- 电路原理与器件 → 放 `04`；这里讲工程实现。
- 芯片外设与软件配置 → 放 `05`；这里讲硬件层面的设计。
- 射频协议栈 → 放 `09`；这里讲天线与射频硬件。
- 制造与测试流程 → 放 `18`；这里讲设计阶段知识。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[04 电子技术](../04-electronics/README.md)
- 关联：[05 微控制器](../05-microcontrollers/README.md)、[09 通信](../09-communication/README.md)、[18 工程实践](../18-engineering-practice/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

原理图 → PCB 布局 → 高速布线 → 电源完整性 → 信号完整性 → EMI/EMC → ESD → 天线 → 接插件 → 硬件调试 → DFM/DFT。建议配合实际硬件项目实践。