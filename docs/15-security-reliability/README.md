# 15-security-reliability 安全与可靠性

## 1. 知识体系定位

嵌入式系统的安全防护与长期稳定运行保障：从固件安全到运行时故障恢复。这里沉淀“如何防、如何检测、如何恢复”的通用机制，而非单次安全事件记录。

## 2. 知识范围

- 嵌入式安全（威胁模型、攻击面、安全边界）
- 安全启动（Secure Boot、信任根、链式验证）
- 固件安全（防篡改、加密存储、安全更新）
- 加密基础（对称/非对称、哈希、HMAC、随机数）
- 身份认证（设备认证、密钥管理、证书链）
- 权限控制（用户/组、 Capability、沙箱、最小权限）
- 故障恢复（看门狗、心跳、复位策略、降级模式）
- 看门狗（独立/窗口看门狗、喂狗策略、超时处理）
- 异常处理（Fault Handler、异常向量、寄存器保存）
- 系统可靠性（MTBF、失效模式、冗余设计）
- 数据完整性（CRC、校验和、日志校验、防掉电）
- 安全通信（TLS/DTLS、会话管理、证书 pinning）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| threat-modeling | 威胁模型与攻击面 |
| secure-boot | 信任根、链式验证 |
| firmware-security | 防篡改、加密存储 |
| cryptography | 对称/非对称、哈希 |
| authentication | 设备认证、证书 |
| access-control | 权限、Capability |
| fault-recovery | 看门狗、心跳、降级 |
| watchdog | 独立/窗口看门狗 |
| exception-handling | 异常向量、Handler |
| reliability | MTBF、冗余 |
| data-integrity | CRC、校验和 |
| secure-communication | TLS/DTLS |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/15-security-reliability/
├── threat-modeling/
├── secure-boot/
├── firmware-security/
├── cryptography/
├── authentication/
├── access-control/
├── fault-recovery/
├── watchdog/
├── exception-handling/
├── reliability/
├── data-integrity/
└── secure-communication/
```

## 5. 与其他知识体系的边界

- 安全启动流程与镜像校验 → 放 `11`；这里讲安全密码学与认证机制。
- 加密算法数学原理 → 放这里；具体实现库用法可放 `tools/`。
- 代码安全审查 → 放 `14`；这里讲运行时安全机制。
- 测试用例设计 → 放 `16`；这里讲安全与可靠性机制本身。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[02 编程语言](../02-programming-languages/README.md)
- 关联：[07 嵌入式 Linux](../07-embedded-linux/README.md)、[11 启动固件](../11-boot-firmware/README.md)、[14 软件工程](../14-software-engineering/README.md)、[16 测试验证](../16-testing-validation/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

威胁模型 → 安全启动 → 固件安全 → 加密基础 → 身份认证 → 权限控制 → 看门狗 → 异常处理 → 故障恢复 → 数据完整性 → 安全通信。建议配合 lab 做 Secure Boot 验证和看门狗复位实验。