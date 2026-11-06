# Shared

跨平台复用库。准入标准（硬性）：

1. 至少被两个 lab 或 project 实际引用；
2. 能在 PC 上单测；
3. 接口稳定，有头文件文档；
4. 不依赖具体硬件，硬件相关通过回调/接口注入。

| 库 | 被谁引用 | 测试 |
|---|---|---|
| ring-buffer | c-ring-buffer, iot-terminal | PC 单测+TSan |
| mem-pool | c-ring-buffer, freertos-* | PC 单测 |

不满足准入标准的代码留在对应 lab，不进这里。
