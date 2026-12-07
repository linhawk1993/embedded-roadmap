# 18-engineering-practice 工程实践

## 1. 知识体系定位

嵌入式工程师在实际工作中沉淀的项目管理、问题解决与经验总结。这里不是“知识原理”，而是“如何把事情做成”的方法论与复盘。

## 2. 知识范围

- 嵌入式项目开发流程（立项、计划、迭代、交付）
- 需求分析（用户故事、用例、非功能需求、约束条件）
- 技术方案设计（架构选型、技术栈评估、POC）
- 系统集成（模块集成、接口联调、环境对齐）
- 量产问题处理（试产、良率、来料、工艺）
- 现场问题定位（远程诊断、日志收集、复现、根因）
- 代码维护（重构、技术债、文档同步）
- 项目复盘（目标达成度、偏差、改进措施）
- 技术选型（芯片、RTOS、协议、工具链评估）
- 工程经验总结（踩坑记录、最佳实践、教训）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| project-lifecycle | 立项到交付全流程 |
| requirements | 需求分析与优先级 |
| architecture-selection | 技术方案与选型 |
| system-integration | 集成与联调 |
| mass-production | 量产与试产 |
| field-debugging | 现场问题定位 |
| maintenance | 代码维护与技术债 |
| retrospective | 项目复盘 |
| tech-selection | 芯片/工具链选型方法论 |
| lessons-learned | 踩坑与最佳实践 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/18-engineering-practice/
├── project-lifecycle/
├── requirements/
├── architecture-selection/
├── system-integration/
├── mass-production/
├── field-debugging/
├── maintenance/
├── retrospective/
├── tech-selection/
└── lessons-learned/
```

## 5. 与其他知识体系的边界

- 具体技术原理 → 放 `01` ~ `17`；这里讲项目层面的决策与经验。
- 单次故障记录 → 放 `troubleshooting/`；这里沉淀可复用的方法论。
- 实验过程 → 放 `labs/`；这里讲项目级实践。

## 6. 相关知识体系

- 前置：[14 软件工程](../14-software-engineering/README.md)
- 关联：所有 `01` ~ `17` 知识体系、`projects/`、`troubleshooting/`
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

项目流程 → 需求分析 → 技术选型 → 方案设计 → 系统集成 → 量产 → 现场问题 → 维护 → 复盘。建议每个项目结束后写一篇复盘。