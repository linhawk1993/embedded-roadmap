# Tools 开发工具

## 用途

存放开发工具的使用说明和经验。工具背后的通用原理应放入 `docs/` 对应知识体系。

## 哪些内容应该放进来

- VS Code 配置与插件
- Git 使用经验
- GDB 调试技巧
- GCC 编译选项
- CMake 配置
- OpenOCD 使用
- Wireshark 抓包
- 逻辑分析仪使用

## 哪些内容不应该放进来

- 工具通用原理（放 `docs/`）
- 项目特定配置（放 `projects/`）

## 推荐的文件组织方式

```text
tools/<tool-name>/
├── README.md
└── config/            # 配置文件
```

## 与其他目录的关联

- 工具原理沉淀到 `docs/`。