# 12-build-toolchains 构建与工具链

## 1. 知识体系定位

从源代码到可运行固件/镜像的完整工具链知识：编译器、链接器、构建系统与 ELF/库管理。这里沉淀“构建过程发生了什么、如何控制构建结果”的通用原理。

## 2. 知识范围

- GCC（编译流程、前端/优化/后端、扩展属性）
- Clang / LLVM（架构、与 GCC 的差异、LTO）
- 交叉编译（工具链命名、sysroot、目标三元组）
- GNU Binutils（as、ld、objcopy、objdump、readelf、nm、strip）
- Make（规则、变量、模式、隐式规则、调试）
- CMake（语法、模块、交叉编译、install）
- Ninja（与 CMake 配合、构建速度）
- 链接器（链接脚本 SECTIONS、VMA/LMA、重定位）
- ELF 文件（段/节、符号表、动态段、加载视图）
- 静态库与动态库（ar、共享库、SONAME、rpath）
- 编译优化（O0/O1/O2/O3/Os、LTO、内联、向量化）
- 编译选项（-Wall/-Wextra、-fno-strict-aliasing、-ffunction-sections 等）
- ABI 与链接兼容性（调用约定、结构体布局、名称修饰）

## 3. 主要知识模块

| 模块 | 说明 |
|---|---|
| gcc-clang | 编译器流程、扩展差异 |
| cross-compilation | 工具链命名、sysroot |
| binutils | 汇编、链接、ELF 工具 |
| make-cmake-ninja | 构建系统 |
| linker-scripts | 链接脚本、重定位 |
| elf-format | ELF 结构与分析 |
| static-shared-libs | 静态库、共享库 |
| compilation-flags | 优化级别、警告选项 |
| abi-compatibility | ABI、结构体布局 |

## 4. 建议的三级目录规划（有内容时再建）

```text
docs/12-build-toolchains/
├── compilers/
├── binutils/
├── make-cmake-ninja/
├── linker/
├── elf/
├── libraries/
└── optimization/
```

## 5. 与其他知识体系的边界

- C 语言标准语法与实现定义行为 → 放 `02`；这里讲编译器如何生成代码。
- 性能分析 → 放 `13`；这里讲编译时优化。
- 操作系统内核构建 → 放 `07`/`08`；这里讲通用工具链。
- 工具使用经验（安装、配置）→ 可放 `tools/`；这里讲原理与机制。

## 6. 相关知识体系

- 前置：[01 基础知识](../01-fundamentals/README.md)、[02 编程语言](../02-programming-languages/README.md)
- 关联：[03 体系结构](../03-computer-architecture/README.md)、[07 嵌入式 Linux](../07-embedded-linux/README.md)、[13 调试性能](../13-debugging-performance/README.md)
- 索引：[知识地图](../00-index/knowledge-map.md)、[主题索引](../00-index/topic-index.md)

## 7. 推荐学习顺序

编译流程 → GCC/Clang → 交叉编译 → Binutils → Make/CMake/Ninja → 链接脚本 → ELF → 静态/动态库 → 编译优化 → ABI。建议配合 lab 写一个最小链接脚本并手动控制段布局。