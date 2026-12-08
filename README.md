# cpp-interview-handbook

> 一份系统梳理、勘误精修后的 **C++ 通用基础面试八股手册**，提供 **Markdown（分章版 / 完整版）** 与 **排版精美的 PDF 电子书**。
>
> **适用范围（C++ 通用核心基础）**：本手册聚焦**所有 C++ 相关开发岗位共同考察的底层通用知识**——无论目标方向是**服务端/后端开发、客户端/音视频、游戏开发、嵌入式/系统软件，还是算法工程/自动驾驶**，其中涵盖的 C++ 语言特性、现代 C++（11/14/17/20）、STL、计算机网络、操作系统与设计模式均为各方向面试的必考基础。
>
> **持续更新**：本仓库会结合后续实际面试与复盘过程**持续更新**，不断补充高频真题、修订细节、完善代码与解析，欢迎 Star 关注，也欢迎通过 Issue / PR 交流指正。

---

## 仓库结构与在线阅读

```text
cpp-interview-handbook/
├── README.md                  # 仓库说明与导航
├── C++面试八股.pdf            # 完整排版 PDF（164 页，含可点击大目录与 351 条书签）
└── docs/                      # 全部 Markdown 源文件
    ├── C++面试八股.md         # 单文件完整版
    ├── 01_cpp_basics.md       # 第一章 C++ 基础
    ├── 02_cpp11_14_17_20.md   # 第二–五章 C++11 / 14 / 17 / 20
    ├── 03_stl_containers.md   # 第六章 STL 容器基础
    ├── 04_computer_network.md # 第七章 计算机网络
    ├── 05_operating_system.md # 第八章 操作系统
    └── 06_design_patterns.md  # 第九章 设计模式
```

### 内容一览

| 章节 | 入口 | 核心内容 |
| :--- | :--- | :--- |
| **完整合集（PDF）** | [C++面试八股.pdf](./C++面试八股.pdf) | 164 页 · 可点击大目录 + 351 条精准侧边栏书签 + `Consolas` / VS Code Light+ 高亮 |
| **完整合集（MD）** | [docs/C++面试八股.md](./docs/C++面试八股.md) | 完整单文件 Markdown，支持 GitHub / Typora / VS Code 直接阅读 |
| **第一章 C++ 基础** | [docs/01_cpp_basics.md](./docs/01_cpp_basics.md) | 63 题：面向对象、内存模型、智能指针、虚函数表、RAII、四种强制类型转换等 |
| **第二–五章 Modern C++** | [docs/02_cpp11_14_17_20.md](./docs/02_cpp11_14_17_20.md) | C++11（22 题）· C++14（5 题）· C++17（8 题）· C++20（8 题）+ 现代 C++ 速查表 |
| **第六章 STL 容器** | [docs/03_stl_containers.md](./docs/03_stl_containers.md) | 31 题：序列式/关联式/无序容器底层原理、迭代器失效、哈希表与红黑树等 |
| **第七章 计算机网络** | [docs/04_computer_network.md](./docs/04_computer_network.md) | 69 题：TCP/UDP、HTTP/HTTPS、TLS、I/O 多路复用（`select`/`poll`/`epoll`）、Reactor/Proactor 等 |
| **第八章 操作系统** | [docs/05_operating_system.md](./docs/05_operating_system.md) | 80 题：进程/线程/协程、虚拟内存、页面置换、同步与死锁、文件系统、中断与系统调用等 |
| **第九章 设计模式** | [docs/06_design_patterns.md](./docs/06_design_patterns.md) | GoF 23 种设计模式 + 简单工厂（均附现代 C++ 可编译示例代码） |

---

## 本手册特点

- **纠错与重构**：系统排查并修正了常见网传八股中的概念错误（如移动语义、万能引用、`shared_ptr` 线程安全性、内存区域划分、磁盘 I/O 流程、TCP 状态机等）与无法编译的代码片段。
- **补齐现代 C++ 体系**：在 C++11 基础上完整补全 **C++14 / C++17 / C++20** 高频考点（`std::optional`/`variant`/`string_view`/`if constexpr`/结构化绑定/`Concepts`/`Ranges`/`Coroutines`/`std::span`/`jthread` 等）。
- **高质量 PDF 排版**：极简 GitHub 视觉风格，支持大目录跳转与完整侧边栏书签，`Consolas` 等宽字体配 **VS Code Light+** 语义代码高亮，适合电子阅读与纸质打印。

---

## 阅读提示

- **推荐阅读方式**：直接下载根目录的 [C++面试八股.pdf](./C++面试八股.pdf)，配合左侧书签按章节快速检索。
- **Obsidian 本地阅读**：直接将仓库（或 `docs/` 目录）作为本地 Vault 打开即可开箱即用，原生支持行内公式、表格与语法高亮；推荐开启右侧 **大纲（Outline）** 面板快速定位题目，并用全局搜索（`Ctrl + Shift + F`）按关键词刷题复盘。
- **Typora 本地打开 `.md`**：如需正确渲染行内复杂度公式（如 `$O(\log n)$`），请在 Typora 中开启 `文件 -> 偏好设置 -> Markdown -> 内联公式（Inline Math）` 并重启。

---

## 更新计划

- 持续记录后续面试中遇到的**真实高频追问与新考点**；
- 逐步补充典型手撕代码题解与易错细节对比；
- 同步维护 `docs/` 下的 Markdown 源文件与根目录的最新版 `C++面试八股.pdf`。
