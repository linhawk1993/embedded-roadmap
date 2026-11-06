# Labs

最小可复现实验索引。每个实验独立目录，含 README、源码、测试和验收标准。

| 实验 | 阶段 | 能力域 |
|---|---|---|
| c-object-layout | Phase 1 | 01 |
| c-undefined-behavior | Phase 1 | 01 |
| c-ring-buffer | Phase 2 | 02 |
| cpp-object-model | Phase 3 | 03 |
| cpp-raii | Phase 3 | 03 |
| stm32-uart-baremetal | Phase 5 | 05 |
| stm32-timer-adc-dma | Phase 5 | 06 |
| stm32-hardfault | Phase 5 | 08 |
| freertos-priority-inversion | Phase 7 | 07 |
| freertos-stack-overflow | Phase 7 | 07 |
| rpi4-char-driver | Phase 10 | 10 |
| rpi4-dt-sensor | Phase 10 | 10 |
| esp32-mqtt-ble | Phase 11 | 11 |
| iot-mqtt-ota | Phase 12 | 12 |

## 实验统一骨架

```text
labs/<lab>/
├── README.md
├── src/
├── inc/
├── test/
├── docs/
└── Makefile / CMakeLists.txt

---

## 5. 各 lab `README.md`

```bash
labs_meta=(
"c-object-layout|Phase 1|01|验证结构体大小、对齐、填充、offsetof、位域差异。"
"c-undefined-behavior|Phase 1|01|用 ASan/UBSan 抓越界、未初始化、有符号溢出、对齐违例。"
"c-ring-buffer|Phase 2|02|PC 上写可单测、边界完整、TSan 验证并发安全的环形缓冲区。"
"cpp-object-model|Phase 3|03|验证 vtable、继承、多继承、空基类优化、对齐。"
"cpp-raii|Phase 3|03|在 -fno-exceptions 下验证 RAII、智能指针、内存池配合。"
"stm32-uart-baremetal|Phase 5|05|不用 HAL，对着参考手册配 UART，波形验证。"
"stm32-timer-adc-dma|Phase 5|06|定时器触发 ADC + DMA 双缓冲，波形与数据一致性验证。"
"stm32-hardfault|Phase 5|08|故意制造 HardFault，用寄存器现场 + map 反查定位。"
"freertos-priority-inversion|Phase 7|07|构造优先级反转，用互斥量优先级继承修复，留 Trace。"
"freertos-stack-overflow|Phase 7|07|故意栈溢出，用水位和检测机制定位。"
"rpi4-char-driver|Phase 10|10|misc 字符设备，逐步加 ioctl、阻塞/非阻塞 I/O、poll。"
"rpi4-dt-sensor|Phase 10|10|设备树匹配 I2C 传感器，走通 probe，波形验证。"
"esp32-mqtt-ble|Phase 11|11|MQTT 上报 + BLE 配置双通道，含重连状态机。"
"iot-mqtt-ota|Phase 12|12|MQTT + 双分区 OTA + 断电恢复闭环。"
)
for item in "${labs_meta[@]}"; do
  IFS='|' read -r name phase domain goal <<< "$item"
  cat > "labs/$name/README.md" << EOF
# $name

## 目标

$goal

## 环境

- 工具链/版本：
- 调试器/仪器：
- 依赖：

## 复现步骤

1. …
2. …
3. …

## 验证方法

- 观察什么现象；
- 用什么工具；
- 预期输出/波形/日志。

## 验收标准

- 能解释……
- 能量化……
- 能定位……

## 已知限制

这个实验不覆盖什么、哪些结论不可移植。

## 踩坑记录

（实验过程中补充：现象、证据、根因、修复、回归验证）

## 关联

- docs/$domain-*/
