# 第 7 章：仓库与 PR 流程

> **本章导读**：两个版本的项目都能接入 GitHub，但用法完全不同：经典版把仓库里的文件**读进项目知识**，供对话参考；新版让线程**克隆仓库、改代码、开 PR**。7.1 给出对比；7.2 讲经典版的 GitHub 集成；7.3 讲新版连接 GitHub 的前提；7.4 讲新版线程从改代码到合并的流程；7.5 讲多仓库项目；7.6 讲常见错误。
>
> 本文内容以 2026 年 12 月的官方文档为准，细节可能随版本变化。官方文档未说明的地方，文中会注明。

## 7.1 总览对比

| 维度 | 经典版项目 | 新版项目（测试版） |
|------|-----------|-------------------|
| 用途 | 让 Claude **阅读**代码 | 让线程**修改**代码并交付 |
| 接入方式 | 项目知识中选择 **GitHub**，挑选文件和文件夹 | 新建项目时或 **Project settings > Environment** 中添加仓库；线程也可按需添加 |
| 读取内容 | 指定分支上被选中文件的名称和内容；不含提交历史、PR 等元数据 | 完整克隆到线程的沙箱 |
| 更新方式 | 手动点 **Sync** | 每个线程启动时克隆 |
| 容量 | 需要放进上下文窗口 | 官方未给出单独限制（仓库克隆到线程沙箱） |
| 写回 GitHub | 官方只描述了读取 | 推送分支、开 PR、处理 CI 和评审 |
| 代码托管 | GitHub | 仅 github.com（不支持 GitHub Enterprise Server、GitLab、Bitbucket） |

## 7.2 经典版：把仓库读进项目知识

### 添加步骤

1. 在项目知识区右上角点击 **+**，选择 **GitHub**。
2. 搜索你有权限的仓库，或粘贴仓库 URL。
3. 在文件浏览器中选择要加入的文件和文件夹。
4. 选中的内容加入项目知识。

之后可以：

- 点 **Sync** 图标拉取最新版本（"Sync now" 会更新之前选中的所有文件和文件夹）；
- 点 **Configure files** 图标调整选择的文件和文件夹。

在普通对话中也可以通过左下角 **+** > **Add from GitHub** 添加仓库。

### 同步什么

官方原文的意思是：只同步某个分支上仓库中**文件的名称和内容**。提交历史、PR 等元数据不会被读取。

### 容量与建议

- 可以添加多个仓库，但内容需要放进 Claude 的上下文窗口。
- 官方建议先从一小部分文件开始，跳过不需要的文件。

### 私有仓库与权限

| 情况 | 处理 |
|------|------|
| 有效 URL 却加载不了 | 通常是私有仓库，通过 GitHub App 链接授权；管理员可以授权全部或指定仓库 |
| 不是组织管理员 | 可以申请访问，组织管理员会收到邮件，批准后即可同步 |
| 组织要求 SSO | 每个用户需在 github.com/settings/applications 的 **Organization access** 中为 Claude 应用授权（按钮为 **Grant**，需审批时为 **Request**）；断开重连不能解决 |
| 组织对 Claude Code 开启了零数据保留（ZDR） | 不能关联 GitHub App |
| 失去仓库访问权限 | 项目失去仓库预览，但对话历史保留 |

## 7.3 新版：连接 GitHub 的前提

大部分设置只需做一次：

1. **连接 GitHub 账号**：第一次使用 claude.ai/code 时会引导连接。
2. **安装 Claude GitHub App**：为项目要用的仓库授权。组织拥有的仓库只有组织所有者能完成安装；不是所有者时，GitHub 会向所有者发送安装请求，批准前项目无法使用该仓库。
3. **SSO 授权**：组织启用 SAML SSO 时，需要重新连接 GitHub 并为该组织授权 Claude 应用；否则该组织的私有仓库不会出现在 **New project** 对话框和 **Project settings > Environment** 中。

另外，你的 GitHub 账号需要对仓库有**推送权限**。

任一步未完成时，**New project** 对话框和项目页会指出缺少哪一步并给出链接，完成后点 **Check again**。仓库仍然不在列表里时，到 GitHub 上 Claude GitHub App 的安装页面（个人账号为 github.com/settings/installations）确认该仓库在 **Repository access** 中。

## 7.4 新版：线程从改代码到合并

### 默认行为

```mermaid
graph LR
    A["#nbsp;#nbsp;线程开始#nbsp;#nbsp;"] --> B["#nbsp;#nbsp;从默认分支#nbsp;#nbsp;<br/>#nbsp;#nbsp;新建分支#nbsp;#nbsp;"]
    B --> C["#nbsp;#nbsp;修改代码#nbsp;#nbsp;<br/>#nbsp;#nbsp;运行测试#nbsp;#nbsp;"]
    C --> D{"#nbsp;#nbsp;开 PR?#nbsp;#nbsp;"}
    D -->|"#nbsp;你要求时#nbsp;<br/>#nbsp;或修 bug 等具体改动#nbsp;"| E["#nbsp;#nbsp;开 PR#nbsp;#nbsp;"]
    E --> F["#nbsp;#nbsp;auto-fix#nbsp;#nbsp;<br/>#nbsp;#nbsp;监听 PR#nbsp;#nbsp;"]
    F -->|"#nbsp;CI 失败#nbsp;"| G["#nbsp;#nbsp;推送修复#nbsp;#nbsp;"]
    F -->|"#nbsp;评审意见#nbsp;"| H["#nbsp;#nbsp;处理评审意见#nbsp;#nbsp;"]
    G & H --> F
    F -->|"#nbsp;检查通过#nbsp;"| I["#nbsp;#nbsp;告诉你#nbsp;#nbsp;<br/>#nbsp;#nbsp;PR 可评审#nbsp;#nbsp;"]
    I --> J["#nbsp;#nbsp;你评审、合并#nbsp;#nbsp;"]

    style A fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style B fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style C fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style D fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style E fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style F fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style G fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style H fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style I fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style J fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

| 环节 | 默认行为 |
|------|---------|
| 分支 | 从仓库默认分支新建分支 |
| 开 PR | 你要求时开；修 bug 或其他具体改动也可能主动开 |
| 开 PR 之后 | 开启 auto-fix 监听该 PR（不论你其他云端会话是否开启 auto-fix）：CI 失败时推送修复、处理评审意见，检查通过、PR 可以评审时在线程中告诉你 |

修改默认行为：在任务中说明，或写进项目指令，例如"只在我要求时开 PR"、"从 develop 分支开始"。

### 在 Overview 中跟踪

| 分组 | 与 PR 的关系 |
|------|-------------|
| Ready for review | PR 已开，等待评审 |
| Landing | PR 已进入合并队列，或已批准并开启自动合并 |
| Resolved | 你完成最后一步（如合并 PR）后，Claude 会把线程标记为完成 |

### 评审与合并

- 评审和合并在 GitHub 上进行。官方文档没有说明线程会自行合并 PR；官方示例项目指令中写的是"合并、强制推送或修改 CI 配置前先在线程中问我"，建议在你的项目指令中明确这一条。
- 多个线程改到同一段代码时，表现为普通的合并冲突。
- 不想让空闲线程因 CI 或评审被反复唤醒（会消耗用量），在线程中让它停止监听 PR。
- 删除项目不会影响已推送到 GitHub 的分支和 PR；标记线程完成后，它的分支和 PR 也会留在 GitHub 上，直到你删除。

### 云端仓库的几个限制

- 云端线程**不读取**仓库 `.claude/settings.json` 中的权限规则、hooks 和 `env`，也不加载 `.mcp.json`（见 [第 3 章](./03-context.md)）。
- 沙箱无法恢复时会从全新克隆继续，**未提交的改动可能丢失**，长任务要让 Claude 及时提交并推送。
- 仓库名以点开头（如 `.github`）时，线程不加载仓库中的 skills、agents、commands。

## 7.5 多仓库项目

| 方式 | 效果 |
|------|------|
| 加入项目 | 每个云端线程都克隆，启动时加载其 `CLAUDE.md` |
| 线程按需添加 | 只对该线程有效，启动时不加载其 `CLAUDE.md`；需要同样的前提（安装 GitHub App、推送权限） |

官方建议：只把几乎每个任务都会用到的一两个仓库加入项目，在项目指令中写明其他代码在哪些仓库。例如一个功能横跨服务端、Web、移动端、桌面端时，只加核心仓库，其他按需拉取。

典型用法：一个目标横跨多个仓库（如"所有服务升级到新的 lint 配置"），每个仓库一个线程、一个 PR，在 Overview 中查看哪些已可评审。

## 7.6 常见错误（新版）

| 错误信息 | 原因 | 处理 |
|---------|------|------|
| "Couldn't start the session — Claude doesn't have GitHub access to this project's repository" | 线程启动前报告：仓库未安装 Claude GitHub App、App 被暂停，或未关联到你连接的 GitHub 账号 | 点击消息提供的按钮（如 **Install on GitHub**、**Select repositories**），然后让协调者为同一工作开新线程 |
| "Unable to access your repository" | 线程克隆失败：GitHub 拒绝、仓库名找不到，或指定的起始分支不存在 | 同上；检查分支名 |
| "Unable to connect to repository" + "Claude couldn't reach GitHub..." | 暂时无法连接 GitHub | 稍等后让协调者开新线程 |
| "Unable to connect to repository" + "Claude couldn't access your repository or environment" | 需要推送权限，且环境必须存在 | 在 **Project settings > Environment** 检查后重试 |

## 参考资料

- [Use the GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration)（Claude 帮助中心）
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)（Claude Code 官方文档）
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
