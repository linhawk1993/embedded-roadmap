# 10-filesystems-storage 文件系统与存储

## 1. 知识体系定位

嵌入式设备的数据持久化知识：文件系统原理、存储介质特性与软件管理。这里沉淀“如何在资源受限设备上可靠地读写和保存数据”的通用知识。

## 2. 知识范围

- 文件系统基础（VFS、inode、超级块、挂载）
- FAT / FAT32（结构、长文件名、簇链、磨损）
- exFAT（大容量扩展、嵌入式的适用性）
- ext4（extent、日志、性能特点）
- Flash（SLC/MLC/TLC、擦写次数、块/页结构）
- NAND / NOR（差异、坏块、ECC、FTL）
- eMMC（分区、擦除组、RPMB、寿命）
- SD 卡（协议、容量等级、SPI 模式）
- SPI Flash（命令集、页编程、扇区擦除）
- 块设备（block layer、IO 调度、对齐）
- 存储管理（磨损均衡、坏块管理、保留块）
- 文件读写（缓冲、同步、掉电安全）
- 日志系统（JFFS2/YAFFS2/log-structured）
- 数据持久化（配置/校准参数、OTA 升级镜像存储）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| filesystem-basics | 结构、VFS、inode、挂载 |
| fat-fat32 | FAT 结构、簇链 |
| ext4 | extent、日志 |
| flash-nand-nor | 原理、坏块、ECC |
| emmc-sdcard | eMMC 分区、SD 协议 |
| spi-flash | 命令、页编程、擦除 |
| block-io | 块层、对齐 |
| wear-leveling | 磨损均衡策略 |
| log-filesystems | JFFS2/YAFFS2 |
| data-persistence | 掉电安全、参数存储 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/10-filesystems-storage/
├── filesystem-basics/
├── fat-family/
├── ext4/
├── flash/
├── emmc-sdcard/
├── spi-flash/
├── block-io/
├── wear-leveling/
└── log-filesystems/
```

## 5. 与其他知识体系的边界

- 文件系统底层驱动（MMC/SD/NAND 驱动实现）→ 放 `08`；这里讲文件系统与存储管理。
- OTA 升级流程与镜像管理 → 放 `11`；这里讲存储介质上的数据存放。
- 数据库索引与查询 → 放 `09-database`（如存在）；嵌入式 KV 存储放这里或 `projects/`。
- 安全存储与加密分区 → 密码学层面放 `15`；存储介质层面放这里。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[03 体系结构](../03-computer-architecture/README.md)
- 关联：[05 微控制器](../05-microcontrollers/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)、[08 设备驱动](../08-device-drivers/README.md)、[11 启动固件](../11-boot-firmware/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

文件系统基础 → FAT → Flash 原理 → NAND/NOR → SPI Flash → eMMC/SD → ext4 → 磨损均衡 → 日志文件系统 → 掉电安全。建议配合 lab 做 SPI Flash 读写与掉电测试。