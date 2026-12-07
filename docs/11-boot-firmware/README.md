# 11-boot-firmware 启动与固件

## 1. 知识体系定位

系统从上电到操作系统就绪的全过程：Boot ROM、Bootloader、Linux 启动链路与固件升级机制。这里沉淀“启动顺序与固件生命周期管理”的通用知识。

## 2. 知识范围

- Boot ROM（启动模式选择、安全启动入口、第一级引导）
- Bootloader（作用、常见实现、启动流程）
- U-Boot（编译、配置、命令行、环境变量、脚本）
- SPL（Secondary Program Loader、初始化阶段、DDR 初始化）
- Linux 启动流程（zImage/Image、DTB、bootargs、initrd）
- 固件升级（差分/全量、分区表管理、回滚策略）
- OTA（空中升级流程、下载、校验、刷写、重启策略）
- A/B 分区升级（无缝升级、槽位切换、验证与回滚）
- 固件校验（CRC、哈希、签名、信任链）
- 安全启动（Secure Boot、信任根、镜像签名验证）
- 启动异常分析（卡死定位、日志抓取、看门狗复位分析）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| boot-rom | 启动模式、ROM 代码 |
| bootloader | 通用 Bootloader 概念 |
| u-boot | U-Boot 配置与使用 |
| spl | 二级加载器、DDR 初始化 |
| linux-boot-flow | 内核启动链 |
| ota | 空中升级流程 |
| ab-update | A/B 分区、槽位 |
| firmware-security | 校验、签名、安全启动 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/11-boot-firmware/
├── boot-rom/
├── bootloader/
├── u-boot/
├── spl/
├── linux-boot/
├── ota/
├── ab-update/
└── firmware-security/
```

## 5. 与其他知识体系的边界

- 内核配置与构建 → 放 `12`；这里讲启动流程。
- 文件系统镜像制作 → 放 `10`；这里讲启动阶段加载。
- 设备树（DTS）语法与绑定 → 放 `08`；这里讲启动时 DTB 传递。
- 安全加密算法本身 → 放 `15`；这里讲安全启动流程与镜像校验。

## 6. 相关知识体系

- 前置：[03 体系结构](../03-computer-architecture/README.md)、[05 微控制器](../05-microcontrollers/README.md)
- 关联：[07 嵌入式 Linux](../07-embedded-linux/README.md)、[08 设备驱动](../08-device-drivers/README.md)、[10 文件系统](../10-filesystems-storage/README.md)、[12 构建工具链](../12-build-toolchains/README.md)、[15 安全可靠性](../15-security-reliability/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

Boot ROM → Bootloader → SPL → U-Boot → Linux 启动链 → 固件校验 → 安全启动 → OTA → A/B 升级 → 启动异常分析。建议配合 lab 做 U-Boot 移植和 OTA 升级验证。