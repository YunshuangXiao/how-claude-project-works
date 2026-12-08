# 第 8 章：定时任务（Scheduled tasks）

> **本章导读**：定时任务让 Claude 在你不在场时按计划自动工作。经典版项目（主要在 Cowork 中）和新版项目都能挂定时任务，但运行方式不同：经典版的每次运行是一个 Cowork 会话；新版的每次运行是项目中的一个线程，底层是 Claude Code 的云端定时任务。8.1 给出对比；8.2 讲经典版项目的定时任务；8.3 讲新版项目的定时任务；8.4 讲触发方式、限额与用量；8.5 给出使用建议。
>
> 本文内容以 2026 年 12 月的官方文档为准。Claude Code 的云端定时任务仍处于研究预览阶段（原名 routines），细节可能变化。

## 8.1 总览对比

| 维度 | 经典版项目（Cowork） | 新版项目（测试版） |
|------|---------------------|-------------------|
| 底层机制 | Cowork 定时任务 | Claude Code 云端定时任务（原 routines） |
| 每次运行是什么 | 一个独立的 Cowork 会话 | 项目中的一个线程（新线程，或继续已有线程） |
| 如何创建 | 在项目中描述任务和频率；或在 Scheduled 中新建 | 在项目对话中让 Claude 安排；第一个项目的 Setup recommendations 也可能推荐 |
| 在哪里查看 | 侧边栏 **Scheduled** 或 claude.ai/scheduled-task | 项目 Overview 面板的 **Scheduled tasks** 视图 |
| 运行位置 | 默认云端；选了本地文件夹则需要电脑开机 | 云端（Anthropic 托管或组织自托管环境） |
| 可用能力 | Cowork 中配置的连接器、skills、插件 | 项目的仓库、云环境、连接器，以及线程的常驻上下文 |
| 触发方式 | 按频率（每小时 / 每天 / 每周 / 工作日 / 手动） | 定时、一次性、API、GitHub 事件 |
| 适用方案 | 所有付费方案 | Pro、Max、Ultra、Team、Enterprise |

## 8.2 经典版项目的定时任务

### 它是什么

Claude 把你的提示保存为任务说明，按你选的频率运行。**每次运行都是一个独立的 Cowork 会话**，结果准备好后由你查看。Cowork 中的经典版项目可以拥有**项目专属的定时任务**。定时任务运行时如何使用项目的指令和上下文，官方文档没有单独说明。

任务可以使用你在 Cowork 中设置的连接器、skills 和插件，但不能使用在 Personal Finance 中关联的账户。

### 创建方式

| 方式 | 步骤 |
|------|------|
| 在对话中描述（新版统一体验） | 直接说出任务和频率，例如"每周一上午 9 点，汇总上周团队 Slack 频道的消息"；回答 Claude 的追问，确认名称、时间和说明后点击 **Schedule** |
| Create with Claude（Cowork） | 侧边栏 **Scheduled** > **New task** > **Create with Claude**，Claude 提问后给出名称、时间和任务，点击 **Schedule** |
| Set up manually（Cowork） | 在 Create scheduled task 窗口中填写名称、提示、审批模式、频率、可选模型、可选文件夹，点击 **Save** |

频率选项：每小时、每天、每周、工作日，或手动（按需运行）。

### 本地还是云端

```
创建任务时选择了文件夹？
    ├─ 是 → 自动开启 "Require this computer"
    │       只在电脑唤醒且 Claude Desktop 打开时运行
    │       （仅限开启了 Computer access 的组织）
    └─ 否 → 远程运行，电脑睡眠或 Claude Desktop 关闭时仍会运行
```

在 Pro、Max、Ultra，以及开启了云端 Cowork 的 Team / Enterprise 上，你之前创建的本地任务会**自动迁移到云端**。

### 审批

如果某个连接器工具设置为 **Always ask**，或组织要求审批，运行可能会停下来等待你的回答，或者在不使用该工具的情况下完成。组织要求审批时，无法为所有定时运行统一放行该工具。

### 管理

在侧边栏 **Scheduled** 或 claude.ai/scheduled-task 中可以：

- 查看所有任务，以及即将进行和已完成的运行；
- 修改说明、频率或审批模式；
- 暂停、恢复、删除，或立即运行。

### 迁移到新版时

Pro / Max / Ultra 的现有项目迁移到新版时，**定时任务会随项目一起迁移**，不会丢失。

## 8.3 新版项目的定时任务

### 它是什么

在新版项目中要求做定时工作时，Claude 会创建一个 **Claude Code 云端定时任务**。它的运行以**线程**的形式出现在项目中，并显示在 Overview 面板的 **Scheduled tasks** 视图（在面板标签页后的 **+** 中选择）。项目外创建的定时任务继续独立运行，不受影响。

云端定时任务本身是一个"保存好的 Claude Code 配置"：一段提示 + 一个或多个仓库 + 一组连接器，打包一次后自动运行。

### 如何创建

- 在项目对话中直接说，例如"每个工作日早上 9 点检查一次依赖更新，有安全公告就开 PR"。
- 创建第一个项目后，Claude 的第一轮可能给出 **Setup recommendations**，其中包含推荐创建的定时任务，默认勾选，点击 **Update setup** 即可创建。

### 一次运行发生了什么

```
触发（定时 / 一次性 / API / GitHub 事件）
    ↓
启动一个线程（或继续已有线程）
    ↓
线程带上常驻上下文：项目指令、项目记忆、仓库与 CLAUDE.md、云环境、连接器
    ↓
作为完整的 Claude Code 云端会话自主运行：执行命令、使用 skills、调用连接器
    ↓
产出：PR、文件、回报给项目对话
```

几个细节：

- **权限模式**：创建定时任务时不选择权限模式。继续已有线程的运行会沿用该线程当时的模式（线程创建时，有 auto mode 就用 auto mode）。需要审批时，提示在线程内等待你回答。
- **MCP**：项目中的定时任务**不使用**仓库里的 `.mcp.json`，需要把 MCP 服务器添加为 claude.ai 连接器。
- **Skills**：仓库中提交的 skills 是否加载，遵循新版项目线程的规则（见 [第 3 章](./03-context.md)）。
- **身份**：定时任务属于你个人的 claude.ai 账号，不与他人共享。它通过你的 GitHub 身份和连接器做的事都会**以你的名义**出现：提交和 PR 署你的 GitHub 用户名，Slack 消息等使用你关联的账号。

### 项目状态对定时任务的影响

| 项目状态 | 定时任务 |
|---------|---------|
| 正常 | 按触发条件运行 |
| 暂停（Pause） | 阻止定时任务运行，恢复后继续 |
| 归档（Archive） | 不运行 |
| 删除（Delete） | 关闭项目的定时任务 |
| 组织关闭 Project coordinator | 跳过运行 |
| 组织关闭定时任务开关 | 已有任务停止运行，不能新建 |

### 管理

除了在项目中让 Claude 修改，也可以直接管理底层的云端定时任务：

- 网页：claude.ai/code/routines（桌面应用 Code 标签页侧边栏的 **Scheduled**）。详情页可以查看仓库、连接器、提示、计划、API 令牌、GitHub 触发器和历史运行；可以 **Run now**、开关暂停、编辑、删除。
- CLI：`/schedule list`、`/schedule update`、`/schedule run`；还可以问"为什么今早的夜间评审什么都没做？"，Claude 会读取运行日志解释原因。

历史记录中的状态：**Succeeded**（会话正常结束，不代表任务目标一定完成，需要打开看记录）、**Failed**（会话未正常结束）、**Cancelled**（运行未失败，但其会话被归档）。

## 8.4 触发方式、限额与用量（新版）

### 触发方式

一个定时任务可以组合多种触发器：

| 触发器 | 说明 |
|-------|------|
| 定时（Schedule） | 每小时、每天、每周等预设；或自定义 cron（最频繁每小时一次）。预设按本地时区填写；纯 5 字段 cron 按 UTC。整点运行可能延迟几分钟，建议错开，例如 9:07 |
| 一次性（One-off） | 在指定时间运行一次，之后自动关闭并标记为 Completed；CLI 可用自然语言，如 `/schedule tomorrow at 9am, ...` |
| API | 向任务专属端点发送带 bearer token 的 HTTP POST 触发，返回会话链接；适合接入告警、部署流水线 |
| GitHub 事件 | PR、Release、Issue 事件触发，可过滤；需要仓库安装 Claude GitHub App；每个事件启动独立会话 |

### 运行次数限额（与订阅用量分开计算）

| 动作 | 限额 | 计数对象 |
|------|------|---------|
| 定时运行（含一次性） | 每小时 100 次 | 你的账号（超出后等待重置） |
| Run now + API 触发 + 重新设置一次性任务 | 每小时 30 次 | 每个任务 |
| Run now + 重新设置一次性任务 | 每小时 100 次 | 你的账号 |
| API 触发 | 每小时 100 次 | 你的账号 |
| GitHub 事件 | 按任务和账号的小时上限，超出的事件被丢弃 | — |

### 订阅用量

- 定时任务与交互式会话一样消耗订阅用量。
- 触达用量上限后：开启了用量额度（usage credits）的可以继续按量计费运行；否则新的运行会被拒绝，直到用量窗口重置。
- 订阅暂停期间，定时任务暂停运行；恢复订阅后需要手动重新开启。
- 在新版项目中，定时任务是"唤醒空闲项目"的原因之一，空闲项目本身不消耗用量。

## 8.5 使用建议

1. **任务要可重复、目标明确**：适合"每晚整理 issue""每周检查文档与 API 是否脱节"这类无人值守、有清晰结果的工作。
2. **把范围收窄**：定时任务能访问什么，由所选仓库、环境的网络权限和连接器决定，只给它需要的。
3. **先手动跑一次**：用 **Run now**（新版）或手动运行（经典版）确认结果符合预期，再交给计划。
4. **避开整点**（新版）：整点运行可能延迟，选 9:07 这类时间。
5. **看记录而不是只看状态**：Succeeded 只表示会话正常结束，任务是否真的完成要打开运行记录确认。
6. **需要本机资源时慎用**（经典版）：选了文件夹的任务只在电脑开机且 Claude Desktop 打开时运行。
7. **注意以你的名义行事**：定时任务的提交、消息都以你的身份发出，提示中写清楚哪些动作需要先确认。

## 参考资料

- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)（Claude Code 官方文档）
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)
