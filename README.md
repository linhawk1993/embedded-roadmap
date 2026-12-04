# Embedded Knowledge Base

嵌入式知识点的长期存储库：知识文档、可复现实验、调试记录、平台资料、综合项目。

## 仓库目录

```
embedded-roadmap/
├── README.md       # 项目总览
├── .gitignore
├── docs/           # 知识文档
├── labs/           # 实验练习
├── platforms/      # 开发平台
├── projects/       # 项目实战
├── resources/      # 参考资料
├── shared/         # 共享资源
├── tools/          # 工具脚本
└── archive/        # 归档
```

## 仓库导航

| 目录 | 用途 |
|---|---|
| `docs/` | 知识文档，按能力域编号 |
| `labs/` | 最小可复现实验 |
| `platforms/` | 板级资料、工具链、工程模板 |
| `projects/` | 跨实验综合项目 |
| `shared/` | 跨平台复用库，有准入标准 |
| `resources/` | 书籍/课程/手册/文章索引 |
| `tools/` | 环境脚本、烧录/调试/格式化配置 |
| `archive/` | 阶段性归档 |

## 使用约定

1. 每个目录必须有 README，作为该目录的导航入口。
2. 每个 lab 必须有可观察的验收标准，验收不通过不算完成。
3. 原理和通用结论进 `docs/`，实验现场记录跟 `labs/` 走，可复用代码进 `shared/`。
4. `resources/` 只放链接、摘要、版权状态，不放 PDF/视频/安装包。
5. `shared/` 准入标准：至少被两个 lab/project 引用，且能在 PC 上单测。
6. 只提交"人写的"和"重新生成成本高的"文件。

学习路线与阶段目标见 `ROADMAP.md`。