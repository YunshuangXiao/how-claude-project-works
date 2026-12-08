# 第 6 章：连接器与工具

> **本章导读**：项目里的 Claude 能做什么，取决于它能用哪些"工具"：连接器（MCP）、skills、插件、命令行工具，以及产出物的载体（Artifact、项目文件）。6.1 给出对比；6.2 讲连接器的通用规则；6.3 讲经典版项目中的工具；6.4 讲新版项目中的工具；6.5 讲 Artifact；6.6 讲项目文件与产出。
>
> 本文内容以 2026 年 12 月的官方文档为准，细节可能随版本变化。官方文档未说明的地方，文中会注明。

## 6.1 总览对比

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 连接器 | 在每个对话中通过 **+** > **Connectors** 开关 | 云端线程使用 claude.ai 账号上的连接器（受云环境网络策略约束）；线程 **+** 菜单 > **Connectors** 查看和开关 |
| 仓库内 `.mcp.json` | 不适用 | 云端线程**不加载**；本机线程可用本机 MCP 服务器 |
| Skills | 官方帮助中心未单独说明与经典版项目的关系 | claude.ai 账号中启用的 skills；仓库 `.claude/` 下的 skills |
| 插件 | 官方帮助中心未单独说明与经典版项目的关系 | 在 claude.ai/customize/plugins 启用后，线程会加载 |
| 命令行工具 | 不适用 | 写进云环境的 setup script |
| 产出物 | 对话中的回答（Artifact 与经典版项目的关系官方未说明，见 6.5） | PR、Context 标签页中的文件；线程中的 Artifact |

## 6.2 连接器的通用规则

连接器让 Claude 访问应用和服务、读取数据并执行操作。这些规则对两个版本都适用：

- **继承你的权限**：Claude 只能访问你本人能访问的内容；使用共享凭证的自定义连接器，能访问该凭证可访问的一切。
- **类型**：

| 类型 | 说明 |
|------|------|
| Directory connectors | Connectors Directory 中的预置连接器 |
| Web connectors | 在 Claude、Cowork、Claude Desktop、Claude Mobile 中可用 |
| Desktop extensions | 在 Claude Desktop 中可用 |
| Custom remote MCP connectors | 在 Customize > Connectors > Add > Custom > Web 添加；从 Anthropic 云端运行，服务器必须能从公网访问；免费用户限 1 个 |

- **组织管理（Team / Enterprise）**：所有者为组织启用连接器，但每个人仍需各自认证（另有一次授权全组织的 auto-connect）；所有者可以把每个工具设为 **Always allow**、**Always ask** 或 **Blocked**，用户不能覆盖；可以允许或禁止成员申请连接器；文件传输（测试版）默认关闭。
- **工具加载**：默认 **Auto**；启用 10 个及以上连接器时，官方建议使用 **On demand**。

## 6.3 经典版项目中的工具

### 连接器

在对话左下角点 **+**（或输入 `/`），悬停 **Connectors**，为当前对话开启需要的服务。连接器帮助文章中与项目相关的说明只有一条：如果组织关闭了 **Share chats that use connectors**，用户不能分享使用了连接器的对话，**包括项目中所有带同步内容的对话**。

### GitHub

GitHub 内容可以作为项目知识加入并同步（见 [第 7 章](./07-repos-and-prs.md)）。

### Cowork 项目

Cowork 中的定时任务可以使用你在 Cowork 中设置的连接器、skills 和插件（见 [第 8 章](./08-scheduled-tasks.md)）。连接器工具设置为 **Always ask** 或组织要求审批时，定时运行可能停下等你，或在不使用该工具的情况下完成。

## 6.4 新版项目中的工具

### 云端线程能用什么

| 想让线程用上 | 做法 |
|-------------|------|
| MCP 服务器 | 在 claude.ai/customize/connectors 连接为连接器（仓库 `.mcp.json` 不加载） |
| Skills | 在 claude.ai 账号中启用；或提交到仓库 `.claude/` 下（部分情况不加载，见下） |
| 插件 | 在 claude.ai/customize/plugins 启用 |
| 命令行工具和包 | 写进云环境的 setup script |
| 访问内部 API、私有包仓库、令牌 | 修改云环境的网络访问、网络密钥 |

前提：使用 MCP 的工作，先确认连接器在 claude.ai/customize/connectors 中显示为已连接。

### 查看和调整线程的连接器

在 claude.ai/code 打开线程，从输入框旁的 **+** 菜单选择 **Connectors**：

- 可以看到该线程拥有哪些连接器；
- 在这里关闭某个连接器，会把它从该线程中移除，**并保存为你的账号默认值**：之后的新线程和 claude.ai 对话都不带它，直到你重新开启；
- 新增或重新连接的连接器，线程在你下一次给它发消息后生效。

### 不加载仓库 skills 的情况

- 2026 年 10 月 1 日之前启动的线程：让协调者开新线程；
- 线程的仓库中有以点开头的仓库名（如 `.github`）：改用本机线程，或在 claude.ai 账号中启用 skills；
- 自托管环境：把 skills、agents、commands 加进 runner 镜像。

### 本机线程

本机线程使用你电脑上的文件、工具、MCP 服务器和 Claude Code 设置（见 [第 9 章](./09-local-devices.md)）。

## 6.5 Artifact

### 它是什么

官方帮助中心把 Artifact 定义为"Claude 为你做的、你会拿给别人看的东西"，例如设计、幻灯片、文档、仪表盘或小型交互工具。它在对话旁打开，可以编辑、回看和分享。

| 项 | 说明 |
|----|------|
| 适用方案 | Free、Pro、Max、Ultra、Team、Enterprise；Claude Code 中所有包含 Claude Code 的方案 |
| 前提 | 在设置（Team / Enterprise 为组织设置）中开启 **Create and edit files** |
| 模板 | Docs、Slides、Design（所有方案）；Data（Pro 及以上）；Sheets、Whiteboards（Pro 及以上，测试版）；Motion（Team / Enterprise，测试版） |
| 可见性 | 默认只有你自己能看到 |
| 汇总位置 | claude.ai/artifacts |

### 与项目的关系

- **经典版项目**：Artifact 帮助文章没有提到项目，官方未说明 Artifact 与经典版项目的具体关系。
- **新版项目**：官方发布文章说明，你添加的文件和 Claude 产出的 Artifact 会汇集在一处（Library）。Claude Code 的 Artifact 文档说明，Artifact 是 Claude Code 从会话发布到 claude.ai 私有 URL 的实时网页，默认只有你可见，可在页面头部分享。

### Claude Code 中 Artifact 的几个要点

- 是单个自包含网页，没有后端；受严格的内容安全策略限制，渲染后不超过 16 MiB。
- 可以通过 claude.ai 连接器在打开时拉取实时数据，调用使用**查看者自己的账号**，查看者需先授权。
- 分享：Team / Enterprise 可以分享给组织内指定的人或所有人；公开链接默认关闭，需所有者开启。
- 需要 claude.ai 账号登录，使用 Anthropic API；开启 CMEK、HIPAA 或零数据保留的组织不可用。

## 6.6 项目文件与产出

| 产出 | 经典版项目 | 新版项目 |
|------|-----------|---------|
| 参考资料 | 项目知识 | Context 标签页 / `/mnt/project-files` |
| 文档类产出 | 对话中的回答 | 线程把文件交付到 Context 标签页 |
| 代码类产出 | — | 分支和 PR |
| 网页 / 可视化 | 官方未说明 | Artifact（汇集在 Library） |

## 参考资料

- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
- [Share session output as artifacts](https://code.claude.com/docs/en/artifacts)（Claude Code 官方文档）
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
