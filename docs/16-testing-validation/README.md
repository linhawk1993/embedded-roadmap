# 16-testing-validation 测试与验证

## 1. 知识体系定位

“如何证明系统正确且可靠”的方法论与流程。这里沉淀测试策略、自动化方法和质量度量，而非单次测试记录（那些放 `labs/` 或 `troubleshooting/`）。

## 2. 知识范围

- 单元测试（框架、桩、覆盖率、边界条件）
- 集成测试（模块间接口、数据流、依赖注入）
- 系统测试（端到端、场景、回归）
- 自动化测试（脚本、持续集成、 nightly build）
- 压力测试（负载、边界、长时间运行）
- 稳定性测试（老化、温度、掉电、 watchdog）
- 性能测试（吞吐量、延迟、功耗、内存占用）
- 故障注入（硬件/软件故障、时序异常、内存故障）
- Mock（桩函数、虚拟设备、仿真环境）
- 测试覆盖率（语句/分支/路径/MC/DC）
- 静态代码分析（Coverity/CPPCHECK/Sonar、 MISRA）
- CI（构建、测试、报告流水线）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| unit-testing | 单元测试框架与策略 |
| integration-testing | 模块间接口验证 |
| system-testing | 端到端与回归 |
| automation | 自动化脚本与 CI |
| stress-testing | 负载与边界 |
| stability-testing | 老化与环境 |
| performance-testing | 性能指标度量 |
| fault-injection | 故障注入方法 |
| mocking | 桩与虚拟设备 |
| coverage | 覆盖率类型与目标 |
| static-analysis | 静态检查工具 |
| ci-cd | 持续集成流水线 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/16-testing-validation/
├── unit-testing/
├── integration-testing/
├── system-testing/
├── automation/
├── stress-testing/
├── stability-testing/
├── performance-testing/
├── fault-injection/
├── mocking/
├── coverage/
├── static-analysis/
└── ci-cd/
```

## 5. 与其他知识体系的边界

- 具体调试技术（GDB、perf）→ 放 `13`；这里讲测试策略与验证流程。
- 代码审查 → 放 `14`；这里讲自动化测试。
- 安全漏洞扫描 → 放 `15`；这里讲功能与稳定性验证。

## 6. 相关知识体系

- 前置：[02 编程语言](../02-programming-languages/README.md)、[14 软件工程](../14-software-engineering/README.md)
- 关联：[06 RTOS](../06-rtos/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)、[13 调试性能](../13-debugging-performance/README.md)、[15 安全可靠性](../15-security-reliability/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

单元测试 → 覆盖率 → Mock → 集成测试 → 系统测试 → 自动化 → 压力测试 → 稳定性测试 → 故障注入 → 性能测试 → 静态分析 → CI。建议每个阶段配合 lab 和实际项目。