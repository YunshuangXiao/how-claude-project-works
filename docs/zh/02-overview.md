# 第 2 章：Claude Projects 工作原理概述

> **本章导读**：本章从整体上说明新版 Claude Projects（项目）如何运转：2.1 讲它解决什么问题、与经典版项目的区别；2.2 拆解项目的组成部分；2.3 讲一条消息从输入到交付的完整数据流；2.4 讲跨线程共享的"常驻上下文"；2.5 讲线程的运行环境（云端 / 本机）；2.6 讲 GitHub 协作流程；2.7 讲状态追踪与人工介入；2.8 讲用量；2.9 讲与其他 Claude Code 功能的关系；2.10 列出限制。只想快速了解全貌，可以直接看 2.3。
>
> 新版项目目前处于测试阶段，本文内容以 2026 年 12 月的官方文档为准，细节可能随版本变化。

## 2.1 Projects 解决什么问题

### 从"一次会话"到"一条工作流"

一次普通的 Claude Code 会话适合"一件能在一个会话里做完的事"，例如修一个不稳定的测试。但很多工作有一个长期目标，并且会持续产生新任务：

- **一个目标横跨多个仓库**：例如"让所有服务都升级到新的 lint 配置"。
- **一个持续投喂的领域**：某个服务的 bug、报错栈、评审请求，来一个丢一个。
- **超过一次会话规模的构建或迁移**：例如"实现 `docs/spec.md` 描述的功能"。
- **非代码工作**：一批合同、一份工单导出，需要反复提出新问题。

新版项目就是为这类工作设计的：**一个项目是一段长期对话，Claude 在其中协调一连串相关工作**。你说要做什么，Claude 为每个任务开一个线程（thread），线程并行运行，完成后回报结果。云端线程在你合上电脑后仍会继续运行。

### 新版项目与经典版项目

| 维度 | 经典版项目（Classic projects） | 新版项目（测试版） |
|------|------------------------------|-------------------|
| 形态 | 一组对话 + 知识库 | 一段协调对话 + 多个并行线程 |
| 执行 | 单次对话内回答 | 线程作为独立会话执行任务（云端或本机） |
| 上下文 | 项目知识（文件）+ 项目指令，付费方案可用 RAG 扩展容量 | 项目指令 + 项目记忆 + 仓库 / 文件 / 云环境 |
| 产出 | 对话中的回答 | 分支、拉取请求、文件（进入 Context 标签页） |
| 共享 | Team / Enterprise 可共享给成员 | 归属单个用户，不能共享 |
| 入口 | claude.ai 聊天、Cowork | claude.ai/code、桌面应用 Code 标签页、移动端 |

经典版项目的说明见本仓库 [00-what-are-projects.md](./00-what-are-projects.md)。本文后续只讨论新版项目。

### 适用方案

新版项目在 Pro、Max、Ultra、Team、Enterprise 方案中处于公开测试阶段：

- **Pro / Max / Ultra**：逐步推出，侧边栏看不到 **Projects** 时可以加入候补名单。
- **Team / Enterprise**：需要所有者（Owner）依次开启 **Cloud sessions**、**Chat and Cowork unified**、**Project coordinator** 三个组织设置。开启了 HIPAA、零数据保留（ZDR）、客户管理密钥（CMEK）或部分自定义数据保留期的组织无法使用。Enterprise 的 Lite 席位不可用。

## 2.2 项目的组成部分

```mermaid
graph TB
    User["#nbsp;#nbsp;你#nbsp;#nbsp;"] -->|"#nbsp;发送任务 / 提问#nbsp;"| Conv["#nbsp;#nbsp;项目对话#nbsp;#nbsp;<br/>#nbsp;#nbsp;协调者#nbsp;#nbsp;"]
    Conv -->|"#nbsp;快速问题#nbsp;"| Answer["#nbsp;#nbsp;直接回答#nbsp;#nbsp;"]
    Conv -->|"#nbsp;新工作#nbsp;"| T1["#nbsp;#nbsp;线程 A#nbsp;#nbsp;"]
    Conv -->|"#nbsp;新工作#nbsp;"| T2["#nbsp;#nbsp;线程 B#nbsp;#nbsp;"]
    Conv -->|"#nbsp;跟进#nbsp;"| T3["#nbsp;#nbsp;已有线程 C#nbsp;#nbsp;"]
    T1 -->|"#nbsp;分支 + PR#nbsp;"| GH["#nbsp;#nbsp;GitHub#nbsp;#nbsp;"]
    T2 -->|"#nbsp;文件#nbsp;"| Ctx["#nbsp;#nbsp;Context 标签页#nbsp;#nbsp;"]
    T1 & T2 & T3 -->|"#nbsp;完成后回报#nbsp;"| Conv
    Ov["#nbsp;#nbsp;Overview#nbsp;#nbsp;<br/>#nbsp;#nbsp;面板#nbsp;#nbsp;"] -.->|"#nbsp;按状态追踪#nbsp;"| T1 & T2 & T3

    subgraph Standing["#nbsp;#nbsp;常驻上下文#nbsp;#nbsp;"]
        Inst["#nbsp;#nbsp;项目指令#nbsp;#nbsp;"]
        Mem["#nbsp;#nbsp;项目记忆#nbsp;#nbsp;<br/>#nbsp;#nbsp;MEMORY.md#nbsp;#nbsp;"]
        Repo["#nbsp;#nbsp;仓库、文件#nbsp;#nbsp;<br/>#nbsp;#nbsp;云环境#nbsp;#nbsp;"]
    end
    Standing --> T1 & T2 & T3

    style Standing fill:none,stroke:#57606a,stroke-dasharray:4 3
    style User fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Conv fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Answer fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T3 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style GH fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Ctx fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Ov fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Inst fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Mem fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Repo fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

| 组成 | 作用 |
|------|------|
| **项目对话** | 一个长期运行的会话，Claude 在其中担任 **Project coordinator（项目协调者）**：接收你发来的内容，决定哪些变成线程，追踪自己启动的每个线程。它看到的是线程回报的结果，而不是线程的每一步。 |
| **线程（Thread）** | 干活的单元。每个线程是一个拥有独立上下文窗口的独立会话，只做一件事，完成后向项目对话回报。云端线程在自己的分支上工作，需要时开拉取请求（PR）。 |
| **常驻上下文** | 项目指令、项目记忆、仓库 / 文件 / 云环境，每个新线程启动时都会带上（详见 2.4）。 |
| **Overview 面板** | 一处看全所有线程的状态，以及哪些需要你处理（详见 2.7）。 |

### 关键术语速查

| 术语 | 含义 |
|------|------|
| Project coordinator | Claude 在项目对话中担任的协调角色 |
| Thread（线程） | 项目中的一个工作会话，云端或本机运行 |
| Project instructions（项目指令） | 发给每个新线程和协调者的固定说明，上限 16,000 字符 |
| Project memory（项目记忆） | Claude 自己维护的项目笔记文件，索引为 `MEMORY.md` |
| Context 标签页 | 你上传的文件 / 文件夹，以及线程产出的文件 |
| Cloud environment（云环境） | 决定云端线程的网络访问、环境变量、网络密钥和预装工具 |
| Remote Control | 让线程在你自己电脑上运行的连接方式 |

## 2.3 数据流全景：一条消息如何变成交付物

```
你在项目对话中发送消息
    ↓
协调者判断消息类型
    ├─ 快速问题          → 直接在对话中回答
    ├─ 新工作            → 新建线程（或交给同一领域已有的线程），并告诉你去向
    └─ 多个无关任务      → 拆成多个线程并行
    ↓
线程启动：加载项目指令、项目记忆索引、仓库 CLAUDE.md，克隆仓库，进入云环境
    ↓
线程执行：读写代码 / 运行命令 / 调用连接器，默认在 auto mode 下运行
    ↓
线程交付：分支 + PR，或文件写入 Context 标签页
    ↓
线程向项目对话回报；Overview 面板更新线程状态
```

几个要点：

1. **路由由协调者决定**。如果分配方式不合你意，直接告诉它，例如"后续都复用已有线程"或"这个问题直接回答，不要开线程"。
2. **有时会先提议**。协调者可能给出 **Suggested threads（建议线程）** 列表，由你点击启动。
3. **完整结果留在线程里**。协调者只转述要点，要看细节就打开线程；线程产出的文件也在 Context 标签页。
4. **协调者不读全量历史**。项目对话依靠最近的消息、最近的线程和项目记忆工作；线程会自动压缩上下文。需要长期记住的内容要写进项目记忆。

## 2.4 常驻上下文：设置一次，所有线程共享

| 上下文 | 承载内容 | 如何设置 |
|--------|---------|---------|
| **项目记忆** | Claude 记录的需求、决策、踩坑等笔记，以文件保存。每个云端线程启动时读取索引 `MEMORY.md`，需要时再打开其他文件 | 在项目对话或任意云端线程中让 Claude"记住 / 忘掉"某件事；在 **Project settings > Memory** 查看或删除（`MEMORY.md` 除外） |
| **项目指令** | 发给每个新线程和协调者的文本，上限 16,000 字符 | **Project settings > Memory > Project instructions**，或让 Claude 修改 |
| **仓库、文件、环境** | 每个云端线程克隆的仓库、可在 `/mnt/project-files` 下读取的文件，以及运行所在的云环境 | 仓库和环境在 **Project settings > Environment**；文件通过 Context 标签页的 **Add context** 上传 |

### 三者如何分工

- **项目指令**：每个线程的"任务简报"，写项目目的、在哪工作（仓库、基线分支、PR 命名）、线程如何自检、缺东西时怎么办、哪些事要先征得你同意。
- **项目记忆**：工作过程中积累的事实和偏好。你纠正某个线程后，再让 Claude 记住这次纠正，之后的云端线程就会带着它启动。你在对话里给的协调偏好（如"最多同时跑两个线程"），Claude 也会自行存进记忆——但这是它遵守的约定，不是强制设置。
- **仓库的 `CLAUDE.md`**：只与某个仓库相关的规则（如构建命令）放这里。项目记忆与 `CLAUDE.md`、以及本机 Claude Code 的 auto memory 都是相互独立的。

> 对项目指令、仓库和环境的修改只影响**新**线程，不影响已在运行的线程。

### 线程从仓库中继承什么

| 仓库中的内容 | 云端线程中的表现 |
|-------------|----------------|
| `CLAUDE.md`、`.claude/CLAUDE.md`、`.claude/rules/` | 启动时加载（路径限定规则不在启动时加载） |
| `.claude/` 下的 skills、agents、commands | 加载 |
| `.mcp.json` 中的 MCP 服务器 | **不加载**，改用 claude.ai 账号上的连接器（connectors） |
| `.claude/settings.json` 中的权限规则 | **不生效**，在线程内审批，或改为本机运行 |
| `.claude/settings.json` 中的 hooks | **不运行**，需要时改为本机运行 |
| `.claude/settings.json` 中的 `env` | **不生效**，在云环境中设置环境变量 |

云端线程没有只装在你本机上的 skills、MCP 服务器、插件和工具。要让它们用上 skills、插件、MCP 和命令行工具：skills 和插件在 claude.ai 账号中启用；MCP 通过 claude.ai 连接器接入；命令行工具写进云环境的 setup script。

### 仓库怎么加

- **加到项目里**：之后每个云端线程都会克隆它并加载其 `CLAUDE.md`，不管任务是否用到。
- **不加，按需添加**：线程在任务需要时可以把仓库加给自己（仅对该线程有效，且启动时不会加载其 `CLAUDE.md`）。

建议只把几乎每个任务都会用到的一两个仓库加进项目，其余在项目指令里写明位置。项目也可以完全不关联仓库：线程照样能调研、写文档、在沙箱里写和运行代码，产出放进 Context 标签页。

### 文件上传限制

- 一次最多 1,000 个文件、2 GB，单文件最大 480 MB。
- 上传文件夹时不包含隐藏文件和 `node_modules`；文件夹与 Google Drive 文件夹合计最多 10 个，单个文件不计入。
- 上传的是副本，本地修改后需要重新上传并选择 **Replace**。

## 2.5 线程在哪里运行

### 云端线程（默认）

每个线程默认是一个**云端会话（cloud session）**：

- 在项目的**云环境**中运行，云环境决定可访问的域名、环境变量、网络密钥以及 setup script 预装的工具。默认环境已能访问常见包仓库。
- 每个线程把仓库克隆到自己的沙箱，在自己的分支上工作，因此不需要 worktree。
- 沙箱在两轮之间会暂停、继续时恢复；如果无法恢复，线程会从全新克隆继续，未提交的改动可能丢失。长任务建议让 Claude 及时提交并推送。
- 有 auto mode 时线程以 auto mode 运行，大部分工具调用无需逐一确认。

### 本机线程（Remote Control）

当任务需要只有你电脑上才有的东西（本地数据库、设备模拟器、VPN 后的 API），可以让这个线程在你电脑上运行。它是你电脑某个文件夹里的一个 Claude Code 会话，通过 Remote Control 连接。与云端线程相比：

| 维度 | 云端线程 | 本机线程 |
|------|---------|---------|
| 工具与配置 | 云环境 + claude.ai 账号的连接器 / skills / 插件 | 本机的文件、工具、MCP 服务器和 Claude Code 设置（含 hooks、权限规则） |
| 启动上下文 | 项目指令 + 项目记忆 | 项目指令，**不**加载项目记忆文件 |
| 运行条件 | 关机后继续 | 电脑唤醒且 Remote Control 开启时才运行 |

启用方式：在桌面应用 **Settings > Code**（或 **Settings > Claude Code**）中开启 **Let your phone and claude.ai start sessions here** 并添加文件夹，或在文件夹中运行 `claude remote-control`（git 仓库可加 `--spawn worktree`）。两者都需要 Claude Code v2.1.302 或更高版本。

## 2.6 代码协作：分支与拉取请求

如果项目处理代码，前提是：代码在 github.com 上，你的 GitHub 账号对仓库有推送权限，并且仓库安装了 Claude GitHub App（启用 SAML SSO 的组织还需授权）。

云端线程修改代码时的默认行为：

1. **分支**：从仓库默认分支新建分支。
2. **拉取请求**：你要求时开 PR；修 bug 等具体改动也可能主动开。
3. **开 PR 之后**：开启 auto-fix 监听该 PR——CI 失败时推送修复、处理评审意见，检查通过、可以评审时在线程中告诉你。

以上行为都可以在任务或项目指令中修改，例如"只在我要求时开 PR"或"从 develop 分支开始"。

## 2.7 状态追踪与人工介入

### Overview 面板

Overview 面板的 **Threads** 标签页按状态对线程分组：

| 分组 | 含义 |
|------|------|
| Ready for review | PR 已开，等待评审 |
| Waiting on you | 需要你回复或审批，或执行失败 |
| Working | 仍在运行 |
| Landing | PR 已进入合并队列，或已批准并开启自动合并 |
| Idle | 已完成，没有在等任何事 |
| Resolved | 已标记完成：你手动标记、Claude 在你完成最后一步（如合并 PR）后标记，或一周无活动后自动标记；可以重新打开 |

面板中还有 **Context**（文件）和 **Scheduled tasks**（项目中创建的云端定时任务）。

### 打开线程直接控制

打开线程后可以：查看线程当前在做什么；在线程自己的输入框里直接指挥它；回答它等待中的权限请求；用 **Stop** 中断。

注意：**审批必须在线程内完成**。在项目对话中说"继续"，等待审批的线程不会收到。

### 调整协调方式

直接用自然语言告诉协调者即可，例如：

- "先提议线程，等我确认再启动" / "直接开始，不用确认"
- "最多同时跑两个线程" / "同一领域的后续工作复用已有线程"
- "只在完成或卡住时发消息"
- "看过方案之前不要开 PR"

### 首批任务建议

1. 先写好项目指令。
2. 先发一个小任务，完成后打开线程检查它的回报方式和分支上的改动。
3. 在 **Project settings > General** 确认新线程的模型和 effort 级别，以及协调者的模型。
4. 先让 Claude"先提议再启动、一次只跑几个"，几个线程结果符合预期后再放开。

## 2.8 用量与成本

项目比单个会话更快消耗方案用量，以下都会计入：

- **运行中的线程**：每个都是完整会话，且可以并行多个。
- **项目对话**：协调者阅读线程回报、决定下一步也消耗 token。
- **监听 PR 的线程**：空闲线程在 CI 失败或收到评审意见时会被唤醒，再次消耗用量。

空闲的项目只有在被唤醒时（定时任务、被监听的 PR、等待额度重置的线程）才消耗用量。线程触达用量上限后，默认在额度重置时自动继续（可在 **Project settings > General** 关闭）。

降低用量的办法：在 **Project settings > Usage** 查看各线程用量；线程空闲超过缓存有效期后，让 Claude 为新工作开新线程（旧线程收到跟进时会重读整段对话）；不需要最大模型的工作选更小的模型或更低的 effort；让协调者少开并行线程、小问题直接回答。

## 2.9 与其他 Claude Code 功能的关系

很多功能都能并行运行多个会话，"并行"本身不是项目的意义。项目的区别在于：**由 Claude 代你启动并追踪会话，且每个会话从同一份指令出发**。

| 功能 | 与项目的关系 |
|------|-------------|
| 云端会话 | 每个线程就是一个云端会话（除非改为本机运行）；已有的云端会话可以通过 **Continue in project** 转入项目 |
| 云端定时任务 | 在项目中要求定时工作时，Claude 会创建以项目线程形式运行的定时任务 |
| Remote Control | 项目借助它在你电脑上运行线程 |
| 本地会话 / Agent view | 你自己启动的本地会话不属于任何项目，但可以把它的工作带进项目 |
| Worktree | 云端线程各自克隆仓库，不需要 worktree |
| Agent teams | 一个终端会话为单个任务启动队友会话 |
| Subagents | 在单个会话内部执行支线任务并返回摘要；线程内部仍可使用 subagent |
| Claude Tag | 面向 Slack 频道、多人共同指挥；项目只由你一人下达任务 |

## 2.10 限制

- 只能在 claude.ai/code、桌面应用和 Claude 移动端使用，不支持终端 CLI、VS Code / JetBrains 插件，也不支持 Amazon Bedrock、Google Cloud、Microsoft Foundry。
- 项目归属单个用户，不能共享。
- 线程只属于一个项目，不能移动、复制到其他项目或独立出去；两个项目不能合并。
- 你在本机自己启动的会话不能直接加入项目，只能把它的工作带进来。
- 云端线程的沙箱无法恢复时，未提交的改动可能丢失。
- 项目的暂停（Pause）会中断对话和所有云端线程；归档（Archive）会隐藏项目并归档线程；删除（Delete）会永久移除线程、记忆和文件，但已推送到 GitHub 的分支和 PR 不受影响。暂停或归档后，本机线程仍会继续运行，需要手动断开。

## 参考资料

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)（Claude Code 官方文档）
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)（Claude 帮助中心）
- [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918)
- 本仓库 [00-what-are-projects.md](./00-what-are-projects.md)
