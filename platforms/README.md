# Platforms 硬件平台

## 用途

存放具体芯片、开发板、SoC 和硬件平台的资料。平台特有的配置、引脚、寄存器和硬件限制放这里；通用技术原理仍放在 `docs/` 对应知识体系中。

## 哪些内容应该放进来

- 芯片引脚图和复用表
- 开发板原理图和布局
- SDK 和 BSP 使用说明
- 特定平台的寄存器手册摘要
- 平台特定的勘误和 workaround

## 哪些内容不应该放进来

- 通用技术原理（放 `docs/`）
- 项目代码（放 `projects/`）
- 实验记录（放 `labs/`）

## 推荐的文件组织方式

```text
platforms/<platform-name>/
├── README.md
├── pinout.md
├── errata.md
├── sdk-notes.md
└── refs/
```

## 与其他目录的关联

- 平台相关的通用原理沉淀到 `docs/`。
- 平台相关的实验放到 `labs/`。