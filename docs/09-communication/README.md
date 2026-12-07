# 09-communication 通信技术

## 1. 知识体系定位

嵌入式系统中的通信知识：有线与无线通信协议、网络栈与接口。这里聚焦“协议语义和嵌入式编程接口”，芯片外设寄存器细节放 `05`，特定平台射频校准放 `platforms/`。

## 2. 知识范围

- 计算机网络基础（OSI、TCP/IP 模型、MTU、分包重组）
- TCP/IP（寻址、路由、NAT、子网）
- TCP（连接、重传、拥塞控制、状态机）
- UDP（无连接、校验、适用场景）
- HTTP/HTTPS（请求/响应、TLS 握手、嵌入式适配）
- MQTT（主题、QoS、KeepAlive、嵌入式代理）
- WebSocket（握手、帧格式、嵌入式场景）
- UART 通信（帧、流控、波特率误差）
- SPI / I2C 通信协议（时序、地址、时钟模式）
- USB（描述符、枚举、HID/CDC/MSC、电源管理）
- 蓝牙（BLE 广播、GATT、配对）
- Wi-Fi（STA/AP、漫游、功耗模式）
- 4G/5G 蜂窝通信（基带、APN、附着）
- GNSS（定位原理、NMEA、辅助定位）
- AT 命令（命令集、响应解析、错误码）
- PPP（链路建立、认证）
- Modem（拨号、数据/命令模式切换）
- SIM 卡与网络注册（APN、IMSI、附着流程）
- 通信协议设计（帧格式、校验、心跳、重传、状态机）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| network-tcp-ip | TCP/IP 栈基础、路由 |
| tcp-udp | TCP/UDP 协议细节 |
| mqtt-websocket | 消息协议与长连接 |
| uart-spi-i2c | 嵌入式串行通信 |
| usb-bluetooth | USB 枚举、BLE GATT |
| wifi-cellular | Wi-Fi/蜂窝/AT 命令 |
| gnss | 定位与 NMEA |
| protocol-design | 帧格式、心跳、重传 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/09-communication/
├── network-tcp-ip/
├── application-protocols/  # mqtt/websocket/http
├── wired-serial/         # uart/spi/i2c/usb
├── wireless/             # wifi/bluetooth/cellular/gnss
└── protocol-design/
```

## 5. 与其他知识体系的边界

- 芯片外设（USART/SPI/I2C 寄存器）→ 放 `05`；这里讲协议语义与上层驱动。
- Linux 网络编程 API → 放 `07`；这里讲协议本身。
- 射频硬件与天线 → 放 `04`/`17`/`platforms/`；这里讲协议栈与软件接口。
- 安全通信（TLS/加密）→ 协议层面放这里，密码学与安全启动放 `15`。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[02 编程语言](../02-programming-languages/README.md)
- 关联：[05 微控制器](../05-microcontrollers/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)、[08 设备驱动](../08-device-drivers/README.md)、[15 安全可靠性](../15-security-reliability/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

网络基础 → TCP/UDP → MQTT → UART → SPI/I2C → USB → Wi-Fi → 蓝牙 → 蜂窝/AT → 协议设计。MQTT 和 UART 可作为入门重点，因为嵌入式场景最常用。