# 14-software-engineering 软件工程

## 1. 知识体系定位

嵌入式软件的组织方式、设计模式与工程规范：让代码长期可维护、可扩展、可协作。这里沉淀“如何写、如何管、如何迭代”的方法论，而非单次项目经验（那些放 `projects/`）。

## 2. 知识范围

- 软件架构（分层、模块化、驱动抽象层 HAL、中间件）
- 模块化设计（接口隔离、依赖倒置、最小暴露）
- 接口设计（API 契约、版本、兼容性、ABI 稳定性）
- 设计模式（单例、工厂、观察者、策略、适配器、代理）
- 状态机（有限状态机、层次状态机、事件驱动）
- 多线程设计（并发模型、线程池、Actor、生产者-消费者）
- 代码规范（命名、格式、注释、头文件、Kconfig/Coding Style）
- 代码审查（checklist、评审流程、自动化检查）
- Git（分支模型、rebase/merge、子模块、large files、CI 集成）
- 版本管理（语义化版本、兼容性承诺、API/ABI 演化）
- 文档规范（README、API doc、变更日志、设计文档）
- 软件生命周期（需求、设计、实现、测试、维护、退役）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| architecture | 分层、HAL、中间件 |
| modularization | 接口隔离、依赖管理 |
| interface-design | API 契约、版本 |
| design-patterns | 常用设计模式 |
| state-machines | 状态机实现 |
| concurrency-design | 并发模型与线程池 |
| code-style | 命名、格式、注释 |
| code-review | 评审流程 |
| git-workflow | 分支模型、CI 集成 |
| versioning | 语义化版本、ABI |
| documentation | 文档规范 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/14-software-engineering/
├── architecture/
├── modularization/
├── interface-design/
├── design-patterns/
├── state-machines/
├── concurrency-design/
├── code-style/
├── code-review/
├── git-workflow/
├── versioning/
└── documentation/
```

## 5. 与其他知识体系的边界

- 具体实现细节（C 语法、内存模型）→ 放 `02`；这里讲设计层面的组织。
- 性能分析与优化 → 放 `13`；这里讲代码结构层面的可维护性。
- 安全加密、故障恢复 → 放 `15`；这里讲软件工程规范。
- 测试方法与 CI → 放 `16`；这里讲代码审查与版本管理。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[02 编程语言](../02-programming-languages/README.md)
- 关联：[06 RTOS](../06-rtos/README.md)、[12 构建工具链](../12-build-toolchains/README.md)、[13 调试性能](../13-debugging-performance/README.md)、[16 测试验证](../16-testing-validation/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

代码规范 → Git 工作流 → 模块化设计 → 接口设计 → 设计模式 → 状态机 → 并发设计 → 架构设计 → 版本管理 → 文档规范。建议配合实际项目实践。