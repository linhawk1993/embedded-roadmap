# Labs 技术实验

## 用途

存放可以独立复现的技术实验。每个实验应当包含实验目的、环境、原理、代码、执行步骤、预期结果和实际结果。

## 哪些内容应该放进来

- C 语言内存实验
- GCC 编译实验
- GDB 调试实验
- Linux 多线程实验
- Socket 通信实验
- SPI 通信实验
- 任何可复现的技术验证

## 哪些内容不应该放进来

- 项目代码（放 `projects/`）
- 故障排查记录（放 `troubleshooting/`）
- 学习日志（放 `learning/journal/`）

## 推荐的文件组织方式

```text
labs/<lab-name>/
├── README.md          # 实验说明
├── src/               # 源代码
├── inc/               # 头文件
├── test/              # 测试用例
├── docs/              # 实验文档
└── Makefile           # 或 CMakeLists.txt
```

## 与其他目录的关联

- 实验得出的通用结论沉淀到 `docs/` 对应知识体系。
- 实验失败或异常记录可转 `troubleshooting/`。