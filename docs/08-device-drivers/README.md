# 08-device-drivers 设备驱动

## 1. 知识体系定位

Linux 内核态的设备驱动知识：驱动模型、子系统框架与各类总线驱动的实现。这里沉淀“内核如何管理设备、驱动如何编写”的可迁移原理，具体板子的引脚与 DTS 配置放 `platforms/`。

## 2. 知识范围

- Linux 驱动模型（bus/device/driver、kobject、sysfs）
- 字符设备（file_operations、cdev、主次设备号）
- 块设备（request queue、gendisk）
- 网络设备（net_device、NAPI、收发路径）
- Platform Driver（platform_device、匹配、probe）
- Device Tree（节点、compatible、phandle、绑定）
- GPIO 驱动（gpiolib、descriptor）
- I2C 驱动（adapter、client、i2c_algorithm）
- SPI 驱动（controller、device、消息）
- UART 驱动（tty 层、串口核心）
- USB 驱动（gadget/host、类驱动）
- 中断处理（硬中断/软中断、中断线程化、IRQ domain）
- DMA 驱动（dmaengine、描述符、一致性）
- 驱动调试（dmesg、dev_dbg、lockdep、sysfs）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| driver-model | bus/device/driver、probe、sysfs |
| char-device | file_operations、ioctl |
| block-device | 请求队列、gendisk |
| net-device | net_device、NAPI |
| platform-devicetree | platform bus、DTS 绑定 |
| gpio-i2c-spi-uart | 各总线/外设驱动框架 |
| usb | gadget/host |
| interrupt-dma | 中断与 DMA 驱动层 |
| driver-debug | 驱动调试手段 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/08-device-drivers/
├── driver-model/
├── char-block-net/
├── platform-devicetree/
├── bus-drivers/          # gpio/i2c/spi/uart/usb
├── interrupt-dma/
└── driver-debugging/
```

## 5. 与其他知识体系的边界

- 用户态文件/系统调用 → 放 `07`；这里在内核态实现这些接口。
- 中断/ DMA 的硬件机制 → 放 `03`；这里讲内核驱动如何管理。
- 具体 SoC 的 DTS 片段、引脚复用表 → 放 `platforms/`；这里讲设备树通用规则。
- 内核裁剪与构建 → 放 `12`；调试工具操作 → 放 `13`/`tools/`。

## 6. 相关知识体系

- 前置：[07 嵌入式 Linux](../07-embedded-linux/README.md)、[03 体系结构](../03-computer-architecture/README.md)
- 关联：[05 微控制器](../05-microcontrollers/README.md)、[09 通信](../09-communication/README.md)、[10 文件系统](../10-filesystems-storage/README.md)、[11 启动固件](../11-boot-firmware/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

驱动模型 → 字符设备 → platform 与设备树 → 中断处理 → GPIO/I2C/SPI/UART 驱动 → DMA 驱动 → 块/网络设备 → USB → 驱动调试。建议配合 lab 写一个最小字符驱动起步。