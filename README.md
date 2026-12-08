<div align="center">

# How Claude Project Works

**Claude 项目（Projects）使用与原理说明 — 经典版与新版对照**

[![在线阅读](https://img.shields.io/badge/在线阅读-GitHub_Pages-0969da?style=flat-square&logo=github)](https://yunshuangxiao.github.io/how-claude-project-works/)
[![GitHub stars](https://img.shields.io/github/stars/YunshuangXiao/how-claude-project-works?style=flat-square&logo=github)](https://github.com/YunshuangXiao/how-claude-project-works)
[![GitHub forks](https://img.shields.io/github/forks/YunshuangXiao/how-claude-project-works?style=flat-square&logo=github)](https://github.com/YunshuangXiao/how-claude-project-works/fork)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Docs](https://img.shields.io/badge/Docs-12_chapters-orange?style=flat-square)](#-文档目录)
[![Languages](https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87_%7C_English-blue?style=flat-square)](./README_EN.md)
[![Updated](https://img.shields.io/badge/Updated-2026--12-lightgrey?style=flat-square)](#-文档目录)

</div>

---

Claude 里的"项目"现在有两种：

- **经典版项目（Classic projects）**：一个拥有独立聊天记录、知识库和指令的工作区，你在其中的多个对话里与 Claude 协作。
- **新版项目（测试版）**：一段长期对话，Claude 作为**项目协调者**把工作拆成并行的**线程**，线程在云端（或你的电脑上）运行，交付分支、拉取请求和文件。

两者名字相同，但工作方式差别很大。本仓库按主题逐章说明它们的工作原理，并在每章中把两个版本放在一起对照。

## 🏗️ 经典版项目结构一览

```mermaid
graph TB
    Team["#nbsp;#nbsp;组织成员#nbsp;#nbsp;"] -->|"#nbsp;共享#nbsp;"| Shared
    User["#nbsp;#nbsp;你#nbsp;#nbsp;"] -->|"#nbsp;新建对话#nbsp;"| Chats
    AccMem["#nbsp;#nbsp;账号记忆#nbsp;#nbsp;"] -.->|"#nbsp;可关闭#nbsp;"| Chats

    subgraph Shared["#nbsp;#nbsp;项目共享上下文#nbsp;#nbsp;"]
        direction LR
        Inst["#nbsp;#nbsp;项目指令#nbsp;#nbsp;"]
        KB["#nbsp;#nbsp;项目知识#nbsp;#nbsp;"]
        Mem["#nbsp;#nbsp;项目记忆#nbsp;#nbsp;"]
    end

    subgraph Chats["#nbsp;#nbsp;项目内的对话#nbsp;#nbsp;"]
        direction LR
        C1["#nbsp;#nbsp;对话 A#nbsp;#nbsp;"]
        C2["#nbsp;#nbsp;对话 B#nbsp;#nbsp;"]
    end

    Shared --> Chats
    KB -->|"#nbsp;容量不足时#nbsp;"| RAG["#nbsp;#nbsp;RAG 检索#nbsp;#nbsp;"]

    style Chats fill:none,stroke:#57606a,stroke-dasharray:4 3
    style Shared fill:none,stroke:#57606a,stroke-dasharray:4 3
    style Team fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style User fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style AccMem fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Inst fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style KB fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Mem fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style C1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style C2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style RAG fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

| 组成 | 说明 |
|------|------|
| 项目知识 | 上传的文档、文本、代码，项目内所有对话共用 |
| 项目指令 | 作用于项目内所有对话 |
| 项目记忆 | 每个项目独立，与其他项目隔离 |
| 账号记忆 | 默认也可使用，可以在项目中关闭 |
| 对话 | 彼此不共享上下文，除非信息放进了项目知识 |
| RAG 检索 | 项目知识接近上下文上限时，付费方案自动切换 |
| 共享 | Team / Enterprise 可共享项目和知识，不含对话；权限分 Can view 和 Can edit |

## 🏗️ 新版项目结构一览

```mermaid
graph TB
    User["#nbsp;#nbsp;你#nbsp;#nbsp;"] -->|"#nbsp;任务或提问#nbsp;"| Conv["#nbsp;#nbsp;项目对话#nbsp;#nbsp;"]
    Conv -->|"#nbsp;快速问题#nbsp;"| Answer["#nbsp;#nbsp;直接回答#nbsp;#nbsp;"]
    Conv -->|"#nbsp;新工作#nbsp;"| Threads
    Sched["#nbsp;#nbsp;定时任务#nbsp;#nbsp;"] -->|"#nbsp;按计划#nbsp;"| Threads
    Standing -->|"#nbsp;启动时带上#nbsp;"| Threads

    subgraph Standing["#nbsp;#nbsp;常驻上下文#nbsp;#nbsp;"]
        direction LR
        Inst["#nbsp;#nbsp;项目指令#nbsp;#nbsp;"]
        Mem["#nbsp;#nbsp;项目记忆#nbsp;#nbsp;"]
        Repo["#nbsp;#nbsp;仓库和文件#nbsp;#nbsp;"]
        Env["#nbsp;#nbsp;云环境#nbsp;#nbsp;"]
    end

    subgraph Threads["#nbsp;#nbsp;并行线程#nbsp;#nbsp;"]
        direction LR
        T1["#nbsp;#nbsp;线程 A#nbsp;#nbsp;"]
        T2["#nbsp;#nbsp;线程 B#nbsp;#nbsp;"]
    end

    T1 -->|"#nbsp;交付#nbsp;"| GH["#nbsp;#nbsp;分支和 PR#nbsp;#nbsp;"]
    T2 -->|"#nbsp;交付#nbsp;"| Ctx["#nbsp;#nbsp;文件#nbsp;#nbsp;"]

    style Standing fill:none,stroke:#57606a,stroke-dasharray:4 3
    style Threads fill:none,stroke:#57606a,stroke-dasharray:4 3
    style User fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Conv fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Answer fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Sched fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Inst fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Mem fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Repo fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Env fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style GH fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Ctx fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

| 组成 | 说明 |
|------|------|
| 项目对话 | 由项目协调者（Project coordinator）负责：快速问题直接回答，新工作拆给线程，线程完成后向它回报 |
| 线程 | 在云端或你的电脑上并行运行 |
| 常驻上下文 | 每个线程都从项目指令开始；云端线程还会带上项目的文件、代码仓库和记忆 |
| 定时任务 | 每次运行都是项目中的一个线程 |
| 交付 | 分支和 PR 推送到 GitHub；文件汇总在 Context 标签页 |

## 📚 文档目录

| 部分 | 章节 | 内容 | 中文 | English |
|------|------|------|------|---------|
| 入门 | 第 0 章 什么是项目 | 两种项目的对比、各自的功能、适用方案、迁移与升级、如何选择 | [00-what-are-projects](./docs/zh/00-what-are-projects.md) | [00-what-are-projects](./docs/en/00-what-are-projects.md) |
| 入门 | 第 1 章 项目工作区 | 界面组成、项目设置、线程的云端沙箱、文件流向、暂停 / 归档 / 删除 | [01-workspace](./docs/zh/01-workspace.md) | [01-workspace](./docs/en/01-workspace.md) |
| 入门 | 第 2 章 工作原理概述 | 新版项目的组成、消息数据流、常驻上下文、线程运行环境、PR 流程、Overview 面板、用量、限制 | [02-overview](./docs/zh/02-overview.md) | [02-overview](./docs/en/02-overview.md) |
| 核心概念 | 第 3 章 上下文 | 项目知识、RAG、项目指令、仓库、文件、云环境、连接器；如何写好项目指令 | [03-context](./docs/zh/03-context.md) | [03-context](./docs/en/03-context.md) |
| 核心概念 | 第 4 章 记忆 | 经典版的项目记忆与账号记忆、聊天搜索；新版的记忆文件与 `MEMORY.md`；与指令和 `CLAUDE.md` 的边界 | [04-memory](./docs/zh/04-memory.md) | [04-memory](./docs/en/04-memory.md) |
| 核心概念 | 第 5 章 线程与协调者 | 协调者如何路由工作、线程生命周期、状态与通知、如何调整协调方式 | [05-threads-and-coordinator](./docs/zh/05-threads-and-coordinator.md) | [05-threads-and-coordinator](./docs/en/05-threads-and-coordinator.md) |
| 进阶 | 第 6 章 连接器与工具 | 连接器规则、skills、插件、云环境工具、Artifact、项目文件 | [06-connectors-and-tools](./docs/zh/06-connectors-and-tools.md) | [06-connectors-and-tools](./docs/en/06-connectors-and-tools.md) |
| 进阶 | 第 7 章 仓库与 PR 流程 | 经典版 GitHub 集成；新版连接 GitHub、分支与 PR、auto-fix、多仓库、常见错误 | [07-repos-and-prs](./docs/zh/07-repos-and-prs.md) | [07-repos-and-prs](./docs/en/07-repos-and-prs.md) |
| 进阶 | 第 8 章 定时任务 | Cowork 定时任务；新版项目中的云端定时任务、触发器、限额与用量 | [08-scheduled-tasks](./docs/zh/08-scheduled-tasks.md) | [08-scheduled-tasks](./docs/en/08-scheduled-tasks.md) |
| 进阶 | 第 9 章 本机设备 | Cowork 本地文件夹；通过 Remote Control 在本机运行线程、授权与排障 | [09-local-devices](./docs/zh/09-local-devices.md) | [09-local-devices](./docs/en/09-local-devices.md) |
| 协作与实践 | 第 10 章 共享与协作 | 经典版的可见性、成员与权限、管理员控制；新版的协作途径 | [10-sharing-and-collaboration](./docs/zh/10-sharing-and-collaboration.md) | [10-sharing-and-collaboration](./docs/en/10-sharing-and-collaboration.md) |
| 协作与实践 | 第 11 章 最佳实践与 FAQ | 两个版本的最佳实践、常见问题、官方未说明的问题、限制汇总 | [11-best-practices-and-faq](./docs/zh/11-best-practices-and-faq.md) | [11-best-practices-and-faq](./docs/en/11-best-practices-and-faq.md) |

## 🧭 推荐阅读路径

章节按难度从浅到深排列，第一次阅读建议按顺序读完"入门"和"核心概念"两部分（第 0 至 5 章），再按需阅读后面的章节。

- **第一次接触项目**：第 0 章 → 第 1 章 → 第 2 章
- **在两个版本之间犹豫**：第 0 章 0.4（如何选择）
- **准备开始使用新版项目**：第 2 章 → 第 3 章 3.4（写好项目指令）→ 第 11 章 11.2（首批任务）
- **理解新版项目怎么分派和跟踪工作**：第 5 章
- **想让 Claude 记住决策和偏好**：第 4 章
- **用新版项目改代码**：第 7 章
- **想让 Claude 按计划自动工作**：第 8 章
- **任务需要本机环境**：第 9 章
- **和团队一起用**：第 10 章
- **遇到问题**：第 11 章

## 🔍 一张表看懂两个版本

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 工作单位 | 多个独立对话 | 一个协调对话 + 多个线程 |
| 上下文 | 项目知识 + 项目指令（付费方案可用 RAG） | 项目指令 + 仓库 + 文件 + 云环境 |
| 记忆 | 账号记忆系统中按项目隔离的空间 | 项目内的记忆文件，索引为 `MEMORY.md` |
| 定时任务 | Cowork 定时任务，每次运行是一个 Cowork 会话 | 云端定时任务，每次运行是项目中的一个线程 |
| 工作区 | 项目页：对话 + 右侧项目知识；Cowork 项目以本地文件夹为中心 | 项目对话 + Overview 面板；每个线程一个云端沙箱 |
| 代码 | 把 GitHub 仓库中选定的文件读进项目知识 | 线程克隆仓库、在分支上修改、开 PR 并处理 CI 和评审 |
| 本机 | Cowork 项目使用本地文件夹 | 通过 Remote Control 让单个线程在你电脑上运行 |
| 产出 | 对话中的回答 | 分支、PR、文件 |
| 关掉电脑后 | Cowork 定时任务默认在云端运行；其他官方未说明 | 云端线程继续运行 |
| 共享 | Team / Enterprise 可共享 | 仅属于创建者 |
| 适用方案 | 所有用户（免费版最多 5 个） | Pro、Max、Ultra、Team、Enterprise |

## 📁 目录结构

```
how-claude-project-works/
├── README.md            # 本文件（中文）
├── README_EN.md         # 英文版
├── LICENSE              # 许可证
├── index.html           # 文档站入口（docsify）
├── .nojekyll            # 关闭 Jekyll 处理
├── _coverpage.md        # 文档站封面
├── _navbar.md           # 文档站顶部导航
├── _sidebar.md          # 文档站侧边栏
├── docs/
│   ├── zh/              # 中文文档，00 至 11 章，含中文侧边栏
│   └── en/              # 英文文档，与中文同名，含英文侧边栏
└── .github/workflows/   # GitHub Pages 发布流程
```

## 🤝 协作说明

本仓库的文档由维护者与 AI 协作完成：

- **维护者**：提出主题、章节结构和写作要求，审阅并决定最终内容。
- **AI**：Claude（Anthropic，模型 Claude Opus 5.5），在 Claude 新版项目（Projects）中查阅官方文档、撰写中英文初稿，并按要求修改。
- **内容来源**：全部内容整理自 Claude 帮助中心、Claude Code 官方文档和 Anthropic 官方博客，每章末尾列出所用来源；官方文档未说明的地方，文中明确注明"官方未说明"，不做推测。
- **结构参考**：章节写法参考了 [how-claude-code-works](https://github.com/Windy3f3f3f3f/how-claude-code-works)。

如发现内容与官方文档不一致，请以官方文档为准。

## 📖 官方资料

- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)（Claude 帮助中心）
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)（Claude Code 官方文档）
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [Use the GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration)
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [Share session output as artifacts](https://code.claude.com/docs/en/artifacts)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)（Anthropic 官方博客）
- [Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Upload files to Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
- [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918)

## 📄 许可证

本仓库以 [MIT 许可证](./LICENSE) 发布。


## 📌 声明
>
> - **非官方项目**：本仓库是个人整理的学习笔记，与 Anthropic 无隶属、合作或背书关系，内容不代表 Anthropic 的官方立场或承诺。
> - **商标归属**：Claude、Anthropic 及相关名称、标识均为 Anthropic 的商标或注册商标，此处仅用于说明和指代。
> - **内容来源与时效**：内容整理自 Claude 官方帮助中心和 Claude Code 官方文档，以 2026 年 12 月的版本为准。新版项目目前处于测试阶段，功能、套餐范围、限制和界面都可能随时调整，本仓库不保证同步更新。
> - **不保证准确完整**：作者已尽力逐条核对原文，但仍可能存在理解偏差、翻译误差或遗漏。凡标注「官方未说明」的内容，均不应视为确定结论。与官方文档不一致时，一律以官方文档为准。
> - **不构成专业建议**：本仓库内容不构成法律、合规、安全、数据隐私或采购方面的建议。涉及组织管理、数据处理或付费决策时，请查阅官方文档、服务条款，或咨询 Anthropic 及相关专业人士。
> - **使用风险自担**：内容按「原样」提供，不附带任何明示或默示担保。因使用或依赖本仓库内容造成的任何直接或间接损失，作者不承担责任（另见 [MIT 许可证](LICENSE)）。
> - **外部链接**：文中链接指向第三方网站，其内容、可用性和变更不受本仓库控制。
> - **勘误**：发现错误或过时内容，欢迎提交 Issue 或 Pull Request。