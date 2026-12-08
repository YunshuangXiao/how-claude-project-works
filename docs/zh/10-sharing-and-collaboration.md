# 第 10 章：共享与协作

> **本章导读**：共享是两个版本差别最明显的地方之一：经典版项目可以在 Team / Enterprise 组织内共享，设置成员和权限；新版项目只属于创建者，不能共享。10.1 给出对比；10.2 讲经典版的可见性；10.3 讲经典版的成员与权限；10.4 讲管理员控制；10.5 讲新版项目的协作方式；10.6 给出团队协作的选择建议。
>
> 本文内容以 2026 年 12 月的官方文档为准，细节可能随版本变化。官方文档未说明的地方，文中会注明。

## 10.1 总览对比

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 能否共享 | Team / Enterprise 可以 | **不能**，项目只属于创建者 |
| 可见性 | 公开（全组织）/ 私密（仅受邀成员） | 仅创建者 |
| 成员权限 | Can view / Can edit | 不适用 |
| 共享的内容 | 项目、知识库、指令；**不包括你的对话** | 不适用 |
| 团队协作途径 | 共享项目 | 通过 GitHub（分支、PR）、分享 Artifact；多人在 Slack 中协作可用 Claude Tag |
| 免费 / 个人方案 | 不能共享 | 不能共享 |

## 10.2 经典版：可见性

| 可见性 | 谁能看到 |
|-------|---------|
| 公开（Public） | 组织内所有人，可以在 Projects 的 **Organization** 标签页找到并在其中开始对话 |
| 私密（Private） | 只有被邀请的成员；对话、项目知识和 Artifact 对其他人隐藏 |

- 创建项目时（Team / Enterprise）可以选择私密或全组织可见；之后创建者可以随时在项目名旁的 **Share** 按钮中，通过 **General access** 切换。
- **对话始终是独立的**：即使项目是公开的，项目内的对话默认仍是私密的，除非有人手动分享。

## 10.3 经典版：成员与权限

### 添加成员

- 通过姓名或邮箱逐个添加，或在 **Add people or groups** 中粘贴邮箱列表批量添加。
- Enterprise 还可以添加**群组**（测试版），前提是群组的可见性设置允许项目共享。
- 被添加的成员会收到邮件通知（包含权限级别），并在 **Shared with you** 标签页中看到项目。
- 共享让成员访问项目和知识库，**但不能访问你的对话**。

### 权限级别

| 角色 | 能做什么 |
|------|---------|
| Can view | 查看项目内容、知识和指令，在项目中对话；不能编辑 |
| Can edit | 修改指令和知识、更改成员设置、添加项目标签（Enterprise 测试版）、积极参与贡献；可以打开 Share 菜单、更改角色、移除成员 |
| 创建者 / 所有者 | 修改可见性、添加成员、设置权限 |

注意：项目标签的名称和值对组织内所有人可见，不要放敏感信息。

被移除的成员会失去对项目及其内容的访问。

### 群组共享（Enterprise，测试版）

- 管理员需先在群组的可见性设置中开启 **Share resources with this group**。
- 访问权随群组成员变化：新成员自动获得，离开的成员自动失去。
- 只有同时属于项目所在组织的群组成员才能访问；即使群组横跨多个子组织，共享仍限于项目自己的组织。
- 变更最长需要 5 分钟生效；删除群组会移除它对已共享项目的访问。

### 对话分享（与项目共享分开）

- 每个对话默认私密。
- 分享对话会生成一个快照链接，包含此前的消息和 Artifact；之后的消息保持私密，除非你更新快照。
- 取消分享后对话恢复私密，链接失效。

### 归档时的共享

归档会保留共享权限、成员和知识；取消归档后一切恢复原样。要撤销某人的访问，需要在共享设置中移除他，归档前后都可以。

## 10.4 经典版：管理员控制

| 控制 | 说明 |
|------|------|
| 关闭公开项目 / 项目共享 | 所有者可以为整个组织关闭；关闭共享也会同时关闭公开项目 |
| 按角色关闭（Enterprise） | 所有者可以为特定角色关闭共享 |
| 关闭后用户能做什么 | 能打开 Share 菜单，但不能添加人或群组；仍可修改或移除已有访问 |
| 对已有项目的影响 | 已共享的项目保持共享，已有成员保留访问；公开项目变为私密，只靠公开设置获得访问的人会失去访问；重新开启共享后**不会**自动恢复公开 |
| 使用连接器的对话 | 组织关闭 **Share chats that use connectors** 时，不能分享使用了连接器的对话，包括项目中所有带同步内容的对话 |

## 10.5 新版项目的协作方式

### 不能共享

官方文档明确：**项目属于一个用户，不能与其他用户共享**；帮助中心也说明新版（测试版）项目对其创建者私密、不能共享。线程只属于一个项目，不能移动或复制到其他项目，两个项目也不能合并。

### 以你的身份行事

- 项目使用**你自己的** GitHub 访问权限和连接器。
- 线程和定时任务通过你的 GitHub 身份和连接器所做的事都**以你的名义**出现：提交和 PR 署你的 GitHub 用户，Slack 消息等使用你关联的账号。

### 和团队协作的途径（官方文档中提到的）

| 途径 | 说明 |
|------|------|
| GitHub | 线程在分支上工作、开 PR，团队成员在 GitHub 上评审 |
| 分享 Artifact | Claude Code 产出的 Artifact 默认私密，可以在页面头部分享给组织内的人、所有人，或（所有者开启后）公开链接；Team / Enterprise 可以把他人设为 Editor 或 Commenter |
| Claude Tag | 面向 Team / Enterprise 的 Slack 频道：频道中任何人都能给 Claude 派活，所有人都能看到和指挥，使用管理员为频道配置的连接 |

官方文档的对比：项目的工作只由你下达，使用你自己的 GitHub 访问和连接器；需要多人在 Slack 频道中一起给 Claude 派活和指挥时，用 Claude Tag。

### 组织层面的开关

- Team / Enterprise 中新版项目需要所有者开启（见 [第 0 章](./00-what-are-projects.md)）。
- 所有者关闭 **Project coordinator** 后，成员仍能打开、阅读、暂停、归档和删除项目，但不能发消息或启动线程；项目中的云端定时任务跳过运行。
- 开启新版后，成员保留经典版项目；成员可以升级自己创建的经典版项目，但**已共享的项目不能升级**。

## 10.6 团队协作怎么选

| 需求 | 官方资料支持的做法 |
|------|-------------------|
| 团队共用一份知识库和指令，各自与 Claude 对话 | 经典版项目，共享给成员（Team / Enterprise） |
| 一个人推动一条长期工作流，交付 PR 给团队评审 | 新版项目 |
| 把结果给团队看 | 分享 Artifact，或通过 PR |
| 多人在 Slack 频道中共同给 Claude 派活和指挥 | Claude Tag |

## 参考资料

- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- [Share session output as artifacts](https://code.claude.com/docs/en/artifacts)
