# 第 4 章：记忆（Memory）

> **本章导读**：上下文（[第 3 章](./03-context.md)）是你主动提供给 Claude 的，记忆则是 Claude 在工作中**自己积累**、留给以后使用的。两个版本的项目都有"项目记忆"，但实现完全不同：经典版的记忆是账号记忆系统按项目隔离的一部分；新版的记忆是一组由 Claude 读写的文件。4.1 给出对比；4.2 讲经典版项目的记忆；4.3 讲新版项目的记忆；4.4 讲记忆与其他机制的边界；4.5 给出使用建议。
>
> 本文内容以 2026 年 12 月的官方文档为准，细节可能随版本变化。

## 4.1 总览对比

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 存储形式 | 账号记忆系统中按主题（topic）保存的条目，每个项目一个独立空间 | 项目内的一组记忆文件，索引为 `MEMORY.md` |
| 谁来写 | Claude 在对话中自动保存；你也可以说"记住这个" | Claude 在项目对话或任意云端线程中保存；你也可以让它记住 / 忘掉 |
| 何时读取 | 项目内的对话中使用 | 每个云端线程启动时读取 `MEMORY.md`，需要时再打开其他文件；协调者也依靠它工作 |
| 与其他记忆的关系 | 默认同时使用账号记忆（可关闭） | 与本机 Claude Code 的 auto memory、仓库 `CLAUDE.md` 相互独立；与账号记忆的关系官方未说明 |
| 在哪里查看 / 编辑 | Settings > Your Claude > Your memory 旁的 **Manage**；或在对话中让 Claude 修改 | **Project settings > Memory**（Auto memory 列表）；或让 Claude 修改 |
| 删除项目时 | 项目记忆随之删除 | 项目记忆随之删除 |
| 前提 | 账号开启记忆 | claude.ai 设置中开启记忆 |

## 4.2 经典版项目的记忆

### 项目记忆的隔离规则

- **每个项目有自己独立的记忆**，与其他项目互不相通。
- 在项目内，Claude 使用**本项目的记忆 + 非项目对话的账号记忆**，不使用其他项目的记忆。
- 项目中产生的新记忆保存到该项目；如果账号记忆是开启的，Claude 在非项目对话中也可以引用它们。
- 想让项目完全隔离：在项目页的 Memory 中关闭 **Use account memory**。

```mermaid
graph LR
    A["#nbsp;#nbsp;非项目对话#nbsp;#nbsp;<br/>#nbsp;#nbsp;账号记忆#nbsp;#nbsp;"] -->|"#nbsp;默认可被项目使用#nbsp;"| P1["#nbsp;#nbsp;项目 A 记忆#nbsp;#nbsp;"]
    A -->|"#nbsp;默认可被项目使用#nbsp;"| P2["#nbsp;#nbsp;项目 B 记忆#nbsp;#nbsp;"]
    P1 -.-|"#nbsp;不互通#nbsp;"| P2
    P1 -->|"#nbsp;账号记忆开启时可被引用#nbsp;"| A

    style A fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style P1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style P2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

Cowork 中的经典版项目遵循同样的规则：项目之间不互通，默认与项目外的对话共享，可以用 **Use account memory** 关闭。注意 Cowork 只有在**云端运行时**才使用记忆，本地 Cowork 会话不使用记忆。

### 记忆如何生成（当前机制）

- 记忆在对话过程中**按主题逐条保存**，而不是在对话结束后生成一份摘要。
- 你可以直接说"记住这个"。
- 后台整理（仅 Pro、Max、Ultra）：Claude 会关联相关条目、合并重复项，把过时的内容移到 History 标题下，**但不会新增事实**。
- 被移除的条目最多保留 30 天，期间可能被恢复；需要恢复时，在 14 天内联系支持团队。

### 查看与管理

| 操作 | 方式 |
|------|------|
| 查看 / 编辑 / 删除 | Settings > Your Claude > Your memory 旁的 **Manage**，在 Topics 下逐条处理 |
| 在对话中修改 | 让 Claude 记住、修改或忘掉某件事 |
| 暂停记忆 | 保留已有记忆，但停止使用和新增 |
| 重置记忆 | 永久删除全部记忆，**包括所有项目记忆** |
| 单个对话不使用记忆 | 发送第一条消息前点 **+** > **Memory** 关闭；发送后锁定，标题旁显示划线的记忆图标；对话仍保留在历史中、可被搜索。项目内同样适用 |
| 无痕对话 | 点击幽灵图标；不保存到聊天历史和记忆，也不会被搜索到 |

### 敏感信息

- 健康、政治、宗教等敏感话题默认**不存入**记忆，需要手动开启 **Include sensitive topics in memory**。
- 证件号、金融账号、移民身份等**永远不会**被保存。

### 聊天搜索与项目

聊天搜索（付费方案）是另一种"回忆"机制：Claude 可以检索过去的对话。

- 在项目外：搜索范围是"所有不在项目里的对话"。
- 在项目内：搜索范围**仅限本项目**；项目内的对话也不会出现在项目外的搜索结果中。
- 开关：Settings > Your Claude 中的 **Search and reference chats**。

### 方案与默认值

- Free、Pro、Max、Ultra：记忆默认开启。
- Team、Enterprise：所有者在组织层面控制是否可用，成员自行开关；所有者不能替个人开启，也看不到成员的记忆。2026 年 10 月 31 日及之后创建的组织默认开启，更早的组织默认关闭。
- 开启 HIPAA 的组织、政府平台和 Claude for Teachers 默认不开启。

### 旧版记忆（部分 Team / Enterprise 组织）

少数组织仍在使用旧机制：从非项目对话中**每 24 小时**合成一份记忆摘要，每个项目有自己的记忆空间和项目摘要。在对话中做的修改会立即作用于下一次对话，不必等每日合成；删除的对话会在 24 小时内从合成结果中移除。管理入口在 Settings > Your Claude 中 Your memory 旁的 **Manage**（旧版设置布局为 Settings > Capabilities 的 **View and manage memory**）。

## 4.3 新版项目的记忆

### 它是什么

新版项目的记忆是**一组文件**，由 Claude 在项目工作中自己写入，内容是项目的需求、决策、踩坑等笔记。

```
项目记忆
├── MEMORY.md          ← 索引：每个云端线程启动时都会读取
├── <主题 A>.md        ← 需要时才打开
├── <主题 B>.md
└── ...
```

### 读写时机

| 时机 | 行为 |
|------|------|
| 云端线程启动 | 读取 `MEMORY.md`，其他文件需要时再打开 |
| 项目对话中 | 协调者依靠最近的消息、最近的线程和项目记忆工作，而不是读完整历史 |
| 你让 Claude 记住 / 忘掉 | 在项目对话或任意云端线程中都可以，Claude 写入或删除对应内容 |
| 你给出协调偏好 | 例如"最多同时跑两个线程""只在完成或卡住时发消息"，Claude 会**自行**存进记忆，后续云端线程会遵守 |
| 本机线程（Remote Control） | 带上项目指令，但**不加载**项目记忆文件 |

### 查看与管理

- 在 **Project settings > Memory** 中，这些文件列在 **Auto memory** 下（因为是 Claude 自己写的）。
- 可以阅读所有文件，可以删除除 `MEMORY.md` 以外的任何文件。
- 也可以直接在对话中让 Claude 修改或删除某条记忆。

### 前提条件

如果 claude.ai 设置中关闭了记忆，Claude **无法读取或保存**项目记忆。开启后需要在 **Project settings > Advanced** 中重启 Claude（Restart Claude），并开一个新线程。

### 迁移与升级时的记忆

- Pro / Max / Ultra 的现有项目迁移到新版时，内容不会丢失。
- Team / Enterprise 升级经典版项目时，新项目会复制原项目的记忆；未能迁移的内容列在 `UPGRADE-NOTES.md` 中。

### 记忆是"约定"而不是"设置"

协调偏好存进记忆后，Claude 会遵守，但它**不是强制配置**。例如"最多同时跑两个线程"并不是硬上限。需要措辞精确、从第一个线程起就生效的规则，应写进项目指令。

## 4.4 记忆与其他机制的边界

| 机制 | 内容 | 谁维护 | 作用范围 |
|------|------|-------|---------|
| 项目指令 | 固定规则、任务简报 | 你（也可以让 Claude 改） | 经典版：项目内每个对话；新版：每个新线程和协调者 |
| 项目记忆 | 工作中积累的事实、决策、偏好 | Claude（你可以要求增删） | 本项目 |
| 账号记忆 | 关于你本人的偏好和背景 | Claude | 经典版项目默认可用；与新版项目的关系官方未说明 |
| 仓库 `CLAUDE.md` | 某个仓库的规则 | 你 / 团队，随仓库提交 | 新版：克隆该仓库的线程 |
| 本机 auto memory | 本机 Claude Code 的记忆，同样用 `MEMORY.md` 索引 | 本机 Claude Code | 只在你的电脑上，与新版项目记忆无关 |
| 项目知识 / Context 文件 | 参考资料 | 你上传 | 本项目 |

一个简单的判断方法：

- **规则**（从一开始就必须遵守）→ 项目指令或 `CLAUDE.md`
- **事实和经验**（做着做着才知道的）→ 项目记忆
- **资料**（需要查阅的原文）→ 项目知识 / Context 文件

## 4.5 使用建议

1. **纠正之后让它记住**：纠正某个线程或对话后，再补一句"记住这个"，之后的对话或线程就会带着这条纠正。
2. **重要的事不要只靠记忆**：记忆是 Claude 的笔记，可能被整理、合并；必须遵守的规则放进项目指令。
3. **定期查看记忆**：经典版在 Settings 的 Manage 中，新版在 Project settings > Memory 中，删掉过时或错误的条目。
4. **需要隔离时关闭账号记忆**（经典版）：例如为客户单独建的项目，关闭 **Use account memory**，避免与其他工作混用。
5. **确认记忆是开启的**（新版）：如果线程总是"不记得"之前的决定，先检查 claude.ai 设置中的记忆开关。
6. **本机线程不读记忆**（新版）：需要让本机线程知道的约定，写进项目指令。

## 参考资料

- [Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
