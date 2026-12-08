# 第 9 章：本机设备

> **本章导读**：项目默认在云端工作，但有些任务需要你电脑上的东西：本地文件、本地数据库、设备模拟器、VPN 后面的 API。本章说明两个版本的项目如何使用你的电脑：9.1 给出对比；9.2 讲经典版（Cowork 项目的本地文件夹、桌面扩展、需要本机的定时任务）；9.3 讲新版（通过 Remote Control 在你电脑上运行线程）；9.4 讲本机线程与云端线程的差异；9.5 讲断线与排障；9.6 给出选择建议。
>
> 本文内容以 2026 年 12 月的官方文档为准，细节可能随版本变化。官方文档未说明的地方，文中会注明。

## 9.1 总览对比

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 本机入口 | Claude Desktop 中的 Cowork | Remote Control（桌面应用或 `claude remote-control`） |
| 本机能做什么 | Cowork 项目使用本地文件夹作为上下文；定时任务可绑定本机文件夹 | 单个线程在你电脑的某个文件夹中作为 Claude Code 会话运行 |
| 授权方式 | 创建项目或任务时选择文件夹 | 文件夹先在 Remote Control 中开放；不在项目白名单中的文件夹，协调者会发授权卡片 |
| 运行条件 | 绑定本机的定时任务需电脑唤醒且 Claude Desktop 打开 | 电脑唤醒且 Remote Control 开启 |
| 替代方案 | — | 只需要本地文件时，直接上传到项目 |

## 9.2 经典版项目与本机

### Cowork 项目的本地文件夹

- 创建 Cowork 项目时可以**使用已有文件夹**，或从零开始创建新文件夹。
- 项目的 Context 可以是本地文件夹、关联的聊天项目或粘贴的 URL。
- 文件夹和文件**留在你的电脑上**，不会被上传或删除。
- 在 Pro / Max / Ultra（以及开启 Chat and Cowork unified 的 Team / Enterprise）上，基于文件夹的项目会自动移到你的 Claude 账号（名称、描述、指令迁移），文件仍在本地；未开启该设置的 Team / Enterprise，基于文件夹的项目只留在那台电脑上。
- 归档项目只是从界面移除，不影响本地文件。
- 本地运行的 Cowork 会话**不使用记忆**；只有 Cowork 在云端运行时才与记忆共享。

### 需要本机的定时任务

创建 Cowork 定时任务时选择了文件夹，会自动开启 **Require this computer**：任务只在电脑唤醒且 Claude Desktop 打开时运行。该选项仅对开启了 Computer access 的组织显示。详见 [第 8 章](./08-scheduled-tasks.md)。

### 桌面扩展

连接器中有一类 **Desktop extensions（桌面扩展）**，所有用户都可以在 Claude Desktop 中使用。官方文档没有单独说明它与项目的关系。

## 9.3 新版项目：在你电脑上运行线程

### 适用场景

任务需要只有你电脑才有的东西时，例如本地数据库、设备模拟器、VPN 后面的 API，可以让这个任务的线程在你电脑上运行。这个线程是你电脑某个文件夹中的一个 Claude Code 会话，通过 Remote Control 连接到项目。

官方建议：如果工作**只需要本地文件**，直接上传到项目即可，不需要本机线程；如果**所有任务**都需要本机，用本地会话或 agent view 更合适。

### 前提

- Team / Enterprise：所有者需先为组织开启 Remote Control。
- 电脑上安装 Claude Code v2.1.302 或更高版本。

### 第 1 步：开放文件夹

二选一：

| 方式 | 步骤 |
|------|------|
| Claude 桌面应用 | **Settings > Code**（或 **Settings > Claude Code**）中开启 **Let your phone and claude.ai start sessions here**，把文件夹加入其下方的列表。应用打开期间线程可以在这台电脑上运行 |
| 终端 | 在文件夹中运行 `claude remote-control` 并保持运行。git 仓库中可以加 `--spawn worktree`，让每个线程使用自己的 worktree |

### 第 2 步：发起任务

在项目对话中，从 **+** 菜单选择 **Work locally**（桌面应用中为 **Work in a local folder**），写下要做的事。也可以直接在消息里说明这个任务要在你电脑上运行。

### 第 3 步：授权文件夹

```
目标文件夹在 Project settings > Environment 的
"Folders Claude can use without asking" 中？
    ├─ 是 → 直接开始
    └─ 否 → 协调者发出 "Allow Claude to work in a folder on your computer" 卡片
             ├─ 卡片列出多个文件夹时，选一个
             ├─ 是 git 仓库时，可以在文件夹选项中开启 Worktree
             └─ 点击 Allow once
```

两个线程同时在同一个文件夹中工作，可能互相覆盖改动。文件夹是 git 仓库时，开启 **Worktree** 让该线程使用自己的 worktree。

### 运行中

- 线程以 **auto mode** 运行，在该文件夹中执行命令和编辑文件时不逐一询问。如果那台电脑的 Claude Code 中 auto mode 不可用或被关闭，线程不使用它，权限请求在线程中等你回答。
- 想用其他权限模式：用 `--settings` 启动 `claude remote-control`，指定一个把 `disableAutoMode` 设为 `"disable"` 的文件，再用 `permissions.defaultMode` 选择 `default`、`plan` 或 `dontAsk` 等模式。
- 线程头部的**电脑图标**显示电脑是否已连接；点击可查看线程使用的文件夹，或断开连接。
- 电脑睡眠时线程暂停；桌面应用或 `claude remote-control` 退出时线程停止。桌面应用中开启 **Keep this computer awake for Remote Control** 可以防止电脑自动睡眠。

## 9.4 本机线程与云端线程的差异

| 维度 | 云端线程 | 本机线程 |
|------|---------|---------|
| 运行位置 | 项目的云环境 | 你电脑上的文件夹 |
| 工具与配置 | 云环境 + claude.ai 账号的连接器、skills、插件 | 本机的文件、工具、MCP 服务器和 Claude Code 设置，**包括 hooks 和权限规则** |
| 启动上下文 | 项目指令 + 项目记忆 | 项目指令；**不加载**项目记忆文件 |
| 仓库 | 克隆到沙箱，在自己的分支上工作 | 直接使用文件夹（可选 worktree） |
| 运行条件 | 关掉电脑仍继续 | 电脑唤醒且 Remote Control 开启 |
| 项目暂停 / 归档后 | 停止 | **仍会继续**，需点电脑图标选择 **Disconnect** |
| 组织关闭 Project coordinator 后 | 需暂停项目来停止 | 需退出桌面应用或 `claude remote-control` 来停止 |

## 9.5 断线与排障

| 现象 | 处理 |
|------|------|
| "Lost contact with your folder" | 那台电脑上的 Claude Code 会话没有响应，通常是电脑睡眠，或桌面应用 / `claude remote-control` 退出。唤醒电脑；桌面应用：重新打开并确认 **Let your phone and claude.ai start sessions here** 仍开启；终端：在同一文件夹中重新运行 `claude remote-control` |
| "Claude is out of date on your device" | 那台电脑需要 Claude Code v2.1.302 或更高版本；更新 Claude Code（或负责连接文件夹的桌面应用），再让协调者重新运行任务 |
| 线程在等权限请求 | auto mode 不可用时会出现，在线程内回答 |

### 关于"从项目中继续本机会话"

你在本机自己启动的会话不能直接加入项目。如果它通过 Remote Control 连接到了 claude.ai，在 Pro / Max / Ultra 上可以从 claude.ai/code 侧边栏中该会话的菜单选择 **Continue in project**；但如果连接时你的账号开启了 **Require trusted devices**，项目无法读取该会话的记录。否则，可以在项目对话中描述它的工作，或推送它的分支并告诉协调者分支名。

## 9.6 如何选择

| 你的情况 | 官方建议的做法 |
|---------|---------------|
| 只需要本地的一些文件 | 上传到项目（新版）；或用 Cowork 项目的本地文件夹（经典版） |
| 少数任务需要本地数据库、模拟器、VPN 后的 API | 新版项目中让这些任务的线程在你电脑上运行 |
| 所有任务都需要你的电脑 | 不用项目，使用本地会话或 agent view |
| 需要用到仓库里的 hooks 或权限规则 | 新版项目中让线程在你电脑上运行 |

## 参考资料

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)（Claude Code 官方文档）
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
