# 第 1 章：项目工作区

> **本章导读**：工作区指的是"项目在哪里、长什么样、东西放在哪"：你在界面上看到的区域，以及 Claude 实际干活的环境。1.1 给出对比；1.2 讲经典版项目的工作区（聊天中的项目页、Cowork 中的项目文件夹）；1.3 讲新版项目的工作区（项目对话、Overview 面板、项目设置、线程的云端沙箱）；1.4 讲文件在两个版本中的流向；1.5 讲项目的暂停、归档与删除。
>
> 本文内容以 2026 年 12 月的官方文档为准，界面名称可能随版本变化。

## 1.1 总览对比

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 入口 | claude.ai 左侧栏 **Projects**（claude.ai/projects）；Cowork 侧边栏 Projects | claude.ai/code 或桌面应用 Code 标签页的 **Projects**（claude.ai/code/projects/browse）；Claude 移动端 |
| 主界面 | 项目页：项目内的对话 + 右侧项目知识 | 项目对话 + 右侧 Overview 面板 |
| Claude 在哪干活 | 对话中；Cowork 项目可操作本地文件夹 | 每个线程一个云端沙箱（或你电脑上的文件夹） |
| 文件放在哪 | 项目知识；Cowork 项目的本地文件夹 | Context 标签页（线程内为 `/mnt/project-files`）；仓库分支 |
| 设置在哪 | 项目页上的指令、知识、记忆开关、共享按钮 | **Project settings**：General / Memory / Environment / Usage / Advanced |
| 产出在哪 | 对话中的回答 | PR、Context 标签页中的文件、线程内的完整结果 |

## 1.2 经典版项目的工作区

### 聊天中的项目页

> 以下按官方帮助中心描述的位置整理，官方没有提供完整的界面布局图。

| 区域 | 作用 |
|------|------|
| Projects 页 | 列出项目；Team / Enterprise 有 **Your projects**、**Organization**、**Shared with you** 三个标签页；归档项目在归档标签页 |
| 项目知识区（项目页右侧） | 通过 **+** 添加文件、文本、代码片段，或通过 **GitHub** 选择仓库中的文件和文件夹 |
| 项目指令 | **Set project instructions** |
| 记忆设置 | 项目页的 Memory 中，**Use account memory** 开关 |
| 共享与菜单 | **Share project**（Team / Enterprise）；**…** 菜单（置顶、归档、删除）；置顶项目显示在左侧栏 |

对话可以通过对话名称旁 **…** 菜单中的 **Add to project** 移入项目，也可以移出。

### Cowork 中的项目

Cowork 中的经典版项目以**文件夹**为中心：

| 组成 | 说明 |
|------|------|
| 项目文件夹 | 新建项目时创建，或使用已有文件夹；文件留在你的电脑上，不会上传 |
| Instructions | 作用于项目内所有任务 |
| Context | 本地文件夹、关联的聊天项目、粘贴的 URL |
| Scheduled tasks | 项目专属定时任务 |
| Memory | 项目记忆 |
| 任务列表 | 项目中的每个 Cowork 任务（会话） |

在 Pro / Max / Ultra（以及开启 Chat and Cowork unified 的 Team / Enterprise）上，Cowork 新建的项目保存在你的 Claude 账号里，可以在其他设备上打开；基于本地文件夹的项目会自动移到账号中（名称、描述、指令随之迁移；账号开启记忆时还会复制一份项目记忆），但文件夹和文件**仍留在电脑上**。归档只是从界面上移除，不影响本地文件。

## 1.3 新版项目的工作区

### 界面组成

> 以下按官方文档描述的位置整理，官方没有提供完整的界面布局图。

| 区域 | 作用 |
|------|------|
| 侧边栏 | 项目列表；项目的侧边栏菜单含 **Settings**、**Notifications**、**Archive**、**Delete** |
| 项目对话 | 与协调者沟通；显示新线程、建议线程（Suggested threads）、设置建议（Setup recommendations）、本机文件夹授权卡片 |
| 输入框 | 发送任务；**+** 菜单中有 **Work locally**（桌面应用中为 **Work in a local folder**） |
| Overview 面板 · **Threads** | 按状态分组的线程列表，点击可在面板中打开线程 |
| Overview 面板 · **Context** | 你添加的文件和文件夹，以及线程产出的文件 |
| Overview 面板 · **Scheduled tasks** | 从 **+** 中选择，列出项目中创建的云端定时任务 |
| 项目头部 | 齿轮按钮打开 **Project settings**；右上角按钮开关 Overview 面板（有线程等你时显示圆点） |

Overview 面板在新项目第一次打开时默认展开。

### Project settings

| 分区 | 设置 |
|------|------|
| General | 名称、图标、一句话目标；协调者模型；新线程的模型和 effort；用量上限重置后是否自动继续 |
| Memory | 项目指令；项目记忆文件（Auto memory） |
| Environment | 每个线程都克隆的仓库；云环境；**Folders Claude can use without asking**（本机文件夹白名单） |
| Usage | 按线程统计的 token 用量，以及项目对话的用量 |
| Advanced | Restart Claude（重启协调者）；Pause（暂停项目） |

设置即改即存；目标、指令这类文本框在编辑时会显示 **Save changes** 和 **Discard**。对指令、仓库、环境的修改只影响新线程。

### 线程的云端沙箱

每个云端线程在自己的沙箱中运行，这是 Claude 真正"干活"的地方：

```
云端沙箱（每个线程一个）
├── 仓库克隆           ← 项目仓库 + 线程按需添加的仓库，在线程自己的分支上
├── /mnt/project-files ← 项目文件（Context 标签页中你添加的文件和文件夹）
├── 云环境             ← 网络访问、环境变量、网络密钥、setup script 预装工具
└── 连接器 / skills / 插件 ← 来自你的 claude.ai 账号
```

- 沙箱在两轮之间会暂停，继续时恢复；无法恢复时从全新克隆继续，**未提交的改动可能丢失**，长任务要及时提交推送。
- 云端线程没有只装在你本机上的 skills、MCP 服务器、插件和工具。
- 需要本机资源时，线程可以改在你电脑上的文件夹里运行（见 [第 9 章](./09-local-devices.md)）。

## 1.4 文件的流向

### 经典版

```
你 ──上传──→ 项目知识 ──→ 项目内所有对话的上下文
GitHub ──选择文件/文件夹──→ 项目知识（Sync 拉取最新）
Cowork ──读写──→ 本地项目文件夹
```

### 新版

```
你 ──Add context──→ Context 标签页 ──→ 线程在 /mnt/project-files 读取
线程 ──交付文件──→ Context 标签页
线程 ──推送──→ GitHub 分支 / PR
线程（本机） ──读写──→ 你电脑上的文件夹
```

注意：新版项目中上传的是副本，本地修改后需要重新上传并选择 **Replace**。经典版项目知识中的 GitHub 内容可以用 **Sync** 拉取最新版本；本地上传文件的更新方式官方未单独说明。

## 1.5 暂停、归档与删除

| 操作 | 经典版项目 | 新版项目 |
|------|-----------|---------|
| 暂停 | 官方文档未提及 | **Project settings > Advanced > Pause**：中断项目对话和所有云端线程，阻止新线程、定时任务和消息；点 **Resume** 恢复 |
| 归档 | **…** 菜单；项目移到归档标签页，对话仍可访问，共享和知识保留 | 侧边栏 **…** 菜单；从侧边栏隐藏并归档云端线程（停止运行和 PR 监听），定时任务不运行；在 Projects 页点 **Unarchive** 恢复，再告诉协调者继续哪些工作 |
| 删除 | 需先取消归档，再通过 **…** 菜单删除 | 永久删除线程、记忆和文件，关闭定时任务，不可撤销；已推送到 GitHub 的分支和 PR 不受影响 |
| 本机运行的线程 | — | 暂停或归档后**仍会继续**，需在线程头部的电脑图标中 **Disconnect** |

## 参考资料

- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Use the GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
