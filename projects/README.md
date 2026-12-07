# Projects 工程项目

## 用途

存放完整的工程项目。每个项目包含需求、架构设计、接口设计、代码、测试和版本记录。

## 哪些内容应该放进来

- ESP32-S3 桌面助手
- Linux 通信管理程序
- 嵌入式网络诊断系统
- 任何完整的、可交付的工程项目

## 哪些内容不应该放进来

- 单次实验（放 `labs/`）
- 故障记录（放 `troubleshooting/`）
- 学习笔记（放 `learning/`）

## 推荐的文件组织方式

```text
projects/<project-name>/
├── README.md          # 项目说明
├── docs/              # 设计文档
├── src/               # 源代码
├── tests/             # 测试
└── CHANGELOG.md       # 版本记录
```

## 与其他目录的关联

- 项目中的通用技术结论沉淀到 `docs/`。
- 项目遇到的故障记录到 `troubleshooting/`。