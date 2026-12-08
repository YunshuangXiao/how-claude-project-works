# 第 0 章：什么是项目（Projects）

> **本章导读**：Claude 目前有两种"项目"：**经典版项目（Classic projects）** 和 **新版项目（测试版）**。两者名字相同，但工作方式完全不同。0.1 先给出对比总览；0.2 介绍经典版项目；0.3 介绍新版项目；0.4 说明如何选择以及两者之间的迁移关系。新版项目的工作原理在 [第 2 章](./02-overview.md) 中详细展开。
>
> 本文内容以 2026 年 12 月的官方文档为准，新版项目仍处于测试阶段，细节可能变化。

## 0.1 两种项目一览

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 一句话定义 | 拥有独立聊天记录和知识库的自包含工作区 | 一段长期对话，Claude 把工作拆成并行线程来执行 |
| 工作单位 | 多个彼此独立的对话（chat） | 一个协调对话 + 多个线程（thread） |
| 谁来执行 | 你在每个对话里与 Claude 一问一答 | Claude 作为项目协调者（Project coordinator）派发线程，线程在云端或你的电脑上运行 |
| 共享上下文 | 项目知识（上传的文件）+ 项目指令 + 项目记忆 | 项目指令 + 项目记忆 + 仓库 / 文件 / 云环境 |
| 典型产出 | 对话中的回答 | 分支、拉取请求（PR）、文件 |
| 关掉电脑后 | Cowork 定时任务默认在云端运行，电脑睡眠时仍会运行；对话本身官方未说明 | 云端线程继续运行 |
| 共享 | Team / Enterprise 可共享给组织成员 | 仅属于创建者，不能共享 |
| 适用方案 | 所有用户，含免费版（免费版最多 5 个） | Pro、Max、Ultra、Team、Enterprise（测试版，逐步开放） |
| 入口 | claude.ai 聊天、Cowork | claude.ai/code、桌面应用 Code 标签页、Claude 移动端；聊天和 Cowork 中也可创建 |

## 0.2 经典版项目

### 它是什么

经典版项目是一个**自包含的工作区**：每个项目有自己的聊天记录和知识库。你可以在项目里上传文档、提供背景信息，并在其中与 Claude 进行专注的对话。

项目面向所有用户开放，免费用户最多可创建 5 个项目。

### 核心概念

| 概念 | 说明 |
|------|------|
| **项目知识（Project knowledge）** | 项目页右侧的知识库。可以上传文档、文本、代码片段，Claude 在项目内的所有对话中都会把它们当作上下文 |
| **项目指令（Project instructions）** | 对项目内所有对话生效的说明，例如"使用更正式的语气"或"从某个角色 / 行业的视角回答" |
| **项目记忆（Memory）** | 在支持的方案中默认开启。每个项目有自己独立的记忆，与其他项目隔离；Claude 也可以同时使用账号级记忆 |
| **对话（Chats）** | 项目内的各个对话之间**不共享上下文**，除非信息被放进了项目知识 |

如果想让项目完全隔离，可以在项目页的 Memory 中关闭 **Use account memory**；也可以在单个对话发出第一条消息前为它关闭记忆。

### 项目知识与 RAG

上传到项目知识的文件限制：

- 单个文件最大 30 MB。
- 文件数量不限，但总内容需要能放进 Claude 的上下文窗口（付费方案见下方 RAG）。
- 支持的文档类型：PDF、DOCX、CSV、TXT、HTML、ODT、RTF、EPUB、JSON、XLSX（XLSX 需要开启"代码执行与文件创建"）；图片：JPEG、PNG、GIF、WebP。
- 项目文件只提取文本（多模态 PDF 除外）。

**通过 RAG 扩展知识容量**（仅限付费方案：Pro、Max、Ultra、Team、Enterprise）：

- 当项目知识接近上下文上限时，Claude 会自动切换到检索增强生成（Retrieval Augmented Generation，RAG）模式，无需任何设置，界面上会有标识。
- RAG 模式下，Claude 通过项目知识搜索工具只检索与问题最相关的内容，而不是一次性加载全部文件，容量最高可扩展到原来的 10 倍。
- 知识量回落到阈值以下时，Claude 可以切回基于上下文的处理方式。
- 建议：上传完整的资料、使用清晰的文件名、把相关文档放在一起、提问时直接点名具体文档。

### 创建与管理

1. **创建**：在左侧栏打开 **Projects**（或访问 claude.ai/projects），点击右上角 **+ New Project**，填写名称和描述（Claude 看不到名称和描述）。Team / Enterprise 可以选择私密或全组织可见；要求项目标签的 Enterprise 组织还需设置标签。
2. **添加知识**：在项目页右侧点击 **+** 上传文件或添加文本。
3. **设置指令**：点击 **Set project instructions**，写好后保存。
4. **置顶**：在 Projects 页的 **…** 菜单或项目内的图钉图标置顶，置顶项目显示在左侧栏。
5. **移入对话**：在对话名称旁的 **…** 菜单选择 **Add to project**；也可以在对话的下拉菜单里移动或移出。
6. **归档**：在项目的 **…** 菜单中归档。归档项目移到列表底部的归档标签页，对话仍可访问，共享和知识保持不变；可以随时取消归档。
7. **删除**：归档状态的项目不能删除，需要先取消归档，再通过 **…** 菜单删除并确认。

### 协作与共享（仅限 Team 和 Enterprise）

**可见性：**

- **公开（Public）**：组织内所有人都能在 Projects 的 **Organization** 标签页找到并使用该项目。
- **私密（Private）**：只有被邀请的成员可以查看和使用。
- 创建者可以随时通过项目名旁的 **Share** 按钮在 General access 中切换。
- 即使项目是公开的，**项目内的对话默认仍是私密的**，除非有人手动分享对话。

**共享方式：**

- 通过姓名或邮箱逐个添加，或粘贴邮箱列表批量添加；Enterprise 还可以共享给群组（测试版，需管理员先为群组开启共享）。
- 被添加的成员会收到邮件通知，并在 **Shared with you** 标签页看到项目。
- 共享的是项目及其知识库，**不包括你的对话**。

**权限级别：**

| 权限 | 能做什么 |
|------|---------|
| Can view | 查看项目内容、知识和指令，在项目内对话，不能编辑 |
| Can edit | 修改指令和知识、管理成员（添加、改权限、移除）、添加项目标签（Enterprise 测试版） |
| 创建者 | 修改可见性、添加成员、设置权限 |

**管理员控制：**

- 所有者可以为整个组织关闭"公开项目"和"项目共享"；Enterprise 还可以按角色关闭。关闭共享也会同时关闭公开项目。
- 关闭后，用户不能再添加新成员，但已有的共享保持不变；原本公开的项目变为私密，仅靠公开设置获得访问的人会失去访问权，重新开启共享后也不会自动恢复公开。

## 0.3 新版项目（测试版）

### 它是什么

在新版中，**一个项目就是一段对话**：你想到什么需求就随时提出，Claude 作为**项目协调者**把工作拆分为并行的**线程**。每个线程是一个独立会话，默认在云端运行，即使你合上笔记本电脑也会继续；需要本机资源的任务也可以让线程在你的电脑上运行。Claude 会告诉你哪些已完成、哪些在等你确认。

每个线程都从项目指令开始；云端线程还会带上项目的文件、代码仓库和记忆。项目的 **Context** 标签页汇总你添加的文件以及线程生成的文件。

```mermaid
graph LR
    You["#nbsp;#nbsp;你#nbsp;#nbsp;"] --> Coord["#nbsp;#nbsp;项目对话#nbsp;#nbsp;<br/>#nbsp;#nbsp;协调者#nbsp;#nbsp;"]
    Coord --> T1["#nbsp;#nbsp;线程 1#nbsp;#nbsp;"]
    Coord --> T2["#nbsp;#nbsp;线程 2#nbsp;#nbsp;"]
    Coord --> T3["#nbsp;#nbsp;线程 3#nbsp;#nbsp;"]
    T1 & T2 & T3 -->|"#nbsp;完成后回报#nbsp;"| Coord
    T1 -->|"#nbsp;分支 / PR#nbsp;"| GH["#nbsp;#nbsp;GitHub#nbsp;#nbsp;"]
    T2 -->|"#nbsp;文件#nbsp;"| Ctx["#nbsp;#nbsp;Context#nbsp;#nbsp;"]

    style You fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Coord fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T3 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style GH fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Ctx fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

### 适合做什么

新版项目适合"有一个长期目标、并且会不断产生新任务"的工作，例如：

- 一个目标横跨多个代码仓库（如"所有服务升级到新的 lint 配置"）。
- 一个持续投喂的领域（某个服务的 bug、报错、评审请求）。
- 超过一次会话规模的构建或迁移。
- 非代码工作（反复分析一批合同或工单）。

只有一个能在单次会话内完成的任务、所有任务都依赖本机环境、或只是一个定时重复的任务时，用普通会话、本地会话或定时任务更合适。

### 适用范围与开通

- **Pro、Max、Ultra**：在聊天、Cowork 和 Claude Code 中以测试版形式逐步推出。侧边栏没有 **Projects** 入口时，可以加入候补名单（claude.com/form/projects）。
- **Team、Enterprise**：由所有者控制是否开启（依次开启 Cloud sessions、Chat and Cowork unified、Project coordinator）。开启后，在聊天或 Cowork 中点击 **New project** 时会看到 **Project coordinator** 开关；关闭该开关创建的是经典版项目。开启了 HIPAA、零数据保留、客户管理密钥或部分自定义数据保留期的组织无法使用；Enterprise 的 Lite 席位不可用。
- **代码工作的前提**：代码在 github.com 上，GitHub 账号对仓库有推送权限，仓库已安装 Claude GitHub App。

### 创建方式

- **从零创建**：在 claude.ai/code 或桌面应用 Code 标签页的 **Projects** 中点击 **New project**，填写名称、可选的目标（What do you want to work on?）、可选的上下文（GitHub 仓库、文件、文件夹、Google Drive 文件夹），保持 **Project coordinator** 开启后创建。
- **从已有云端会话继续**（Pro / Max / Ultra）：在会话的侧边栏菜单中选择 **Continue in project**，可以新建项目或并入已有项目。
- **移入聊天或会话**：在聊天或云端会话的菜单中选择 **Move to project**，它会作为一个线程在项目中继续（在 Pro、Max 上逐步推出）。

### 现有项目的迁移与升级

- **Pro、Max、Ultra**：官方已开始把部分用户的现有项目迁移到新版。迁移不会丢失或删除任何内容，指令、文件、完整聊天记录和定时任务都会随之迁移。过去 30 天内使用过的项目，迁移前会收到邮件通知。其他项目暂时保留经典版，之后逐步迁移。
- **Team、Enterprise**：现有项目保留经典版，除非创建者自己升级。升级后会得到一个新项目（复制原项目的指令、文件和记忆，`UPGRADE-NOTES.md` 列出未迁移的内容），原项目被归档，可以恢复。已共享、已归档，以及部分带定时任务或本地文件夹的项目不能升级。

### 用量

新版项目与其他 Claude 使用方式一样消耗方案用量。同时运行多个线程、协调者阅读线程回报、监听 PR 的线程被 CI 或评审唤醒，都会消耗用量，因此比单个会话更快用完额度。

### 主要限制

- 只能在 claude.ai/code、桌面应用和 Claude 移动端使用，不支持终端 CLI 和 IDE 插件。
- 项目只属于创建者，**不能共享**给其他成员。
- 线程只属于一个项目，不能移动或复制到其他项目；两个项目不能合并。

更多工作原理（常驻上下文、线程运行环境、PR 流程、Overview 面板、用量控制等）见 [第 2 章：Claude Projects 工作原理概述](./02-overview.md)。

## 0.4 如何选择

| 你的需求 | 推荐 |
|---------|------|
| 围绕一批资料反复提问、写作，希望每次对话都带上同样的背景 | 经典版项目 |
| 需要与团队成员共享同一个知识库和指令 | 经典版项目（Team / Enterprise） |
| 免费账户 | 经典版项目 |
| 有一个长期目标，持续产生多个任务，希望 Claude 并行处理并交付 PR 或文件 | 新版项目 |
| 希望交代完任务就离开，回来时直接查看结果 | 新版项目 |
| 一个能在单次会话内完成的任务 | 普通对话或单个云端会话即可 |

两者可以并存：Team / Enterprise 开通新版后，原有经典版项目与新版项目显示在同一列表中，可以继续使用，创建者也可以逐个升级；Pro / Max / Ultra 的现有项目会随推出逐步迁移到新版（见 0.3）。

## 参考资料

- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)（Claude 帮助中心）
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [Upload files to Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)（Claude Code 官方文档）
- [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918)
