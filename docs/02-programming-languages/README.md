# 02-programming-languages 编程语言

## 1. 知识体系定位

存放“语言本身的规则与用法”知识。重点且篇幅最大的是 C 语言；其余语言与数据结构算法作为支撑。这里讨论语言标准与通用特性，不绑定某块具体芯片或某个操作系统。

## 2. 知识范围

- C 语言（重点，可继续细分子模块）
- C++ 语言（嵌入式常用子集、RAII、零成本抽象）
- 汇编语言（读反汇编、启动代码、上下文切换）
- Python（脚本、上位机、自动化测试）
- Shell（构建脚本、环境、批处理）
- 数据结构与算法（面向嵌入式：环形缓冲、链表、位图、队列）
- 编程语言特性与标准（C89/C99/C11/C17/C23，语言演进）

## 3. 主要知识模块

C 语言作为重点，建议后续细分（有内容再建目录）：

| C 子模块 | 内容 |
|---|---|
| basic-types | 基本数据类型、stdint、整型提升 |
| pointers-arrays | 指针与数组、指针运算、多维数组 |
| strings | 字符串表示与 string.h 行为 |
| functions | 调用约定、函数指针、递归与栈 |
| structs-unions | 结构体、联合体、位域、对齐 |
| memory-model | 对象生命周期、动态分配、内存对齐、严格别名 |
| preprocessing | 宏、条件编译、包含、展开规则 |
| compile-link | 编译单元、外部链接、extern/static、const |
| advanced | volatile、原子、restrict、柔性数组、未定义行为 |
| standards-and-compilers | C 标准条款、GCC/Clang 扩展差异、实现定义行为 |

其他语言模块：cpp、assembly、python、shell、data-structures-algorithms、language-standards。

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/02-programming-languages/
├── c/
│   ├── basic-types/
│   ├── pointers-arrays/
│   ├── structs-unions/
│   ├── memory-model/
│   ├── preprocessing/
│   └── standards-vs-compiler/
├── cpp/
├── assembly/
├── python/
├── shell/
└── data-structures-algorithms/
```

初始化阶段不预建空目录；待 C 某子模块积累多篇笔记时再建。

## 5. 与其他知识体系的边界

- “标准规定的 C 行为” 与 “GCC 扩展/实现定义行为” 必须分开标注，不能混为一谈。
- 调用约定/ABI 的架构细节 → 放 03；这里讲语言层面函数与对象模型。
- 具体内存映射、链接脚本、ELF 布局 → 放 12；这里讲语言内存模型概念。
- 编译选项与工具链使用 → 放 12；工具具体操作经验可放 tools/。
- 算法在硬件上的实现优化 → 视主题放 01/03/13。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)
- 关联：[03 体系结构](../03-computer-architecture/README.md)、[12 构建工具链](../12-build-toolchains/README.md)、[14 软件工程](../14-software-engineering/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

C 基本类型 → 指针与数组 → 字符串 → 函数 → 结构体/联合体 → 内存模型 → 预处理 → 编译链接 → 进阶特性 → C 标准与编译器差异。数据结构与算法穿插其中。