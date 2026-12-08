<div align="center">

# How Claude Project Works

**How Claude Projects work and how to use them — classic and new versions side by side**

[![Read online](https://img.shields.io/badge/Read_online-GitHub_Pages-0969da?style=flat-square&logo=github)](https://yunshuangxiao.github.io/how-claude-project-works/#/en/)
[![GitHub stars](https://img.shields.io/github/stars/YunshuangXiao/how-claude-project-works?style=flat-square&logo=github)](https://github.com/YunshuangXiao/how-claude-project-works)
[![GitHub forks](https://img.shields.io/github/forks/YunshuangXiao/how-claude-project-works?style=flat-square&logo=github)](https://github.com/YunshuangXiao/how-claude-project-works/fork)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![Docs](https://img.shields.io/badge/Docs-12_chapters-orange?style=flat-square)](#-contents)
[![Languages](https://img.shields.io/badge/Languages-%E4%B8%AD%E6%96%87_%7C_English-blue?style=flat-square)](./README.md)
[![Updated](https://img.shields.io/badge/Updated-2026--12-lightgrey?style=flat-square)](#-contents)

</div>

---

Claude now has two kinds of "projects":

- **Classic projects**: a workspace with its own chat history, knowledge base, and instructions, where you work with Claude across several chats.
- **New projects (beta)**: one ongoing conversation where Claude, as **Project coordinator**, splits work into parallel **threads** that run in the cloud (or on your computer) and deliver branches, pull requests, and files.

They share a name but work very differently. This repository explains how they work, topic by topic, with both versions compared side by side in each chapter.

## 🏗️ Classic project structure at a glance

```mermaid
graph TB
    Team["#nbsp;#nbsp;Organization members#nbsp;#nbsp;"] -->|"#nbsp;share#nbsp;"| Shared
    User["#nbsp;#nbsp;You#nbsp;#nbsp;"] -->|"#nbsp;start a chat#nbsp;"| Chats
    AccMem["#nbsp;#nbsp;Account memory#nbsp;#nbsp;"] -.->|"#nbsp;can be off#nbsp;"| Chats

    subgraph Shared["#nbsp;#nbsp;Shared project context#nbsp;#nbsp;"]
        direction LR
        Inst["#nbsp;#nbsp;Instructions#nbsp;#nbsp;"]
        KB["#nbsp;#nbsp;Knowledge#nbsp;#nbsp;"]
        Mem["#nbsp;#nbsp;Project memory#nbsp;#nbsp;"]
    end

    subgraph Chats["#nbsp;#nbsp;Chats in the project#nbsp;#nbsp;"]
        direction LR
        C1["#nbsp;#nbsp;Chat A#nbsp;#nbsp;"]
        C2["#nbsp;#nbsp;Chat B#nbsp;#nbsp;"]
    end

    Shared --> Chats
    KB -->|"#nbsp;when it fills up#nbsp;"| RAG["#nbsp;#nbsp;RAG retrieval#nbsp;#nbsp;"]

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

| Part | Description |
|------|-------------|
| Project knowledge | Uploaded docs, text, and code, shared by every chat in the project |
| Project instructions | Apply to every chat in the project |
| Project memory | Separate for each project, isolated from other projects |
| Account memory | Also available by default; can be turned off in the project |
| Chats | Don't share context with each other unless the information is in project knowledge |
| RAG retrieval | Paid plans switch to it automatically when project knowledge nears the context limit |
| Sharing | Team / Enterprise can share the project and its knowledge, not your chats; permissions are Can view and Can edit |

## 🏗️ New project structure at a glance

```mermaid
graph TB
    User["#nbsp;#nbsp;You#nbsp;#nbsp;"] -->|"#nbsp;tasks or questions#nbsp;"| Conv["#nbsp;#nbsp;Project conversation#nbsp;#nbsp;"]
    Conv -->|"#nbsp;quick question#nbsp;"| Answer["#nbsp;#nbsp;Answered in place#nbsp;#nbsp;"]
    Conv -->|"#nbsp;new work#nbsp;"| Threads
    Sched["#nbsp;#nbsp;Scheduled tasks#nbsp;#nbsp;"] -->|"#nbsp;on schedule#nbsp;"| Threads
    Standing -->|"#nbsp;loaded at start#nbsp;"| Threads

    subgraph Standing["#nbsp;#nbsp;Standing context#nbsp;#nbsp;"]
        direction LR
        Inst["#nbsp;#nbsp;Instructions#nbsp;#nbsp;"]
        Mem["#nbsp;#nbsp;Project memory#nbsp;#nbsp;"]
        Repo["#nbsp;#nbsp;Repos and files#nbsp;#nbsp;"]
        Env["#nbsp;#nbsp;Cloud environment#nbsp;#nbsp;"]
    end

    subgraph Threads["#nbsp;#nbsp;Parallel threads#nbsp;#nbsp;"]
        direction LR
        T1["#nbsp;#nbsp;Thread A#nbsp;#nbsp;"]
        T2["#nbsp;#nbsp;Thread B#nbsp;#nbsp;"]
    end

    T1 -->|"#nbsp;delivers#nbsp;"| GH["#nbsp;#nbsp;Branch and PR#nbsp;#nbsp;"]
    T2 -->|"#nbsp;delivers#nbsp;"| Ctx["#nbsp;#nbsp;Files#nbsp;#nbsp;"]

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

| Part | Description |
|------|-------------|
| Project conversation | Run by the Project coordinator: answers quick questions in place, hands new work to threads, and hears back when threads finish |
| Threads | Run in parallel in the cloud or on your computer |
| Standing context | Every thread starts with the project instructions; cloud threads also get the project's files, repositories, and memory |
| Scheduled tasks | Each run is a thread in the project |
| Deliverables | Branches and PRs go to GitHub; files collect in the Context tab |

## 📚 Contents

| Part | Chapter | Covers | English | 中文 |
|------|---------|--------|---------|------|
| Getting started | 0. What are projects | Comparison of the two kinds, their features, plans, migration and upgrade, how to choose | [00-what-are-projects](./docs/en/00-what-are-projects.md) | [00-what-are-projects](./docs/zh/00-what-are-projects.md) |
| Getting started | 1. The project workspace | Interface parts, project settings, a thread's cloud sandbox, file flow, pause / archive / delete | [01-workspace](./docs/en/01-workspace.md) | [01-workspace](./docs/zh/01-workspace.md) |
| Getting started | 2. How it works | Parts of a new project, message flow, standing context, where threads run, PR workflow, Overview pane, usage, limitations | [02-overview](./docs/en/02-overview.md) | [02-overview](./docs/zh/02-overview.md) |
| Core concepts | 3. Context | Project knowledge, RAG, instructions, repositories, files, cloud environment, connectors; writing good instructions | [03-context](./docs/en/03-context.md) | [03-context](./docs/zh/03-context.md) |
| Core concepts | 4. Memory | Classic project memory, account memory, chat search; new-project memory files and `MEMORY.md`; boundaries with instructions and `CLAUDE.md` | [04-memory](./docs/en/04-memory.md) | [04-memory](./docs/zh/04-memory.md) |
| Core concepts | 5. Threads and the coordinator | How the coordinator routes work, thread lifecycle, states and notifications, tuning coordination | [05-threads-and-coordinator](./docs/en/05-threads-and-coordinator.md) | [05-threads-and-coordinator](./docs/zh/05-threads-and-coordinator.md) |
| Going further | 6. Connectors and tools | Connector rules, skills, plugins, environment tools, artifacts, project files | [06-connectors-and-tools](./docs/en/06-connectors-and-tools.md) | [06-connectors-and-tools](./docs/zh/06-connectors-and-tools.md) |
| Going further | 7. Repositories and PRs | Classic GitHub integration; connecting GitHub, branches and PRs, auto-fix, multiple repositories, common errors | [07-repos-and-prs](./docs/en/07-repos-and-prs.md) | [07-repos-and-prs](./docs/zh/07-repos-and-prs.md) |
| Going further | 8. Scheduled tasks | Cowork scheduled tasks; cloud scheduled tasks in new projects, triggers, limits, and usage | [08-scheduled-tasks](./docs/en/08-scheduled-tasks.md) | [08-scheduled-tasks](./docs/zh/08-scheduled-tasks.md) |
| Going further | 9. Your own computer | Cowork local folders; running threads on your computer through Remote Control, approval, troubleshooting | [09-local-devices](./docs/en/09-local-devices.md) | [09-local-devices](./docs/zh/09-local-devices.md) |
| Collaboration and practice | 10. Sharing and collaboration | Classic visibility, members and permissions, admin controls; how new projects work with others | [10-sharing-and-collaboration](./docs/en/10-sharing-and-collaboration.md) | [10-sharing-and-collaboration](./docs/zh/10-sharing-and-collaboration.md) |
| Collaboration and practice | 11. Best practices and FAQ | Best practices for both versions, FAQ, questions the official docs don't answer, limits | [11-best-practices-and-faq](./docs/en/11-best-practices-and-faq.md) | [11-best-practices-and-faq](./docs/zh/11-best-practices-and-faq.md) |

## 🧭 Suggested reading paths

Chapters run from easiest to most advanced. On a first read, go through "Getting started" and "Core concepts" in order (Chapters 0 to 5), then read the rest as needed.

- **New to projects**: Chapter 0 → Chapter 1 → Chapter 2
- **Torn between the two versions**: Chapter 0, section 0.4 (how to choose)
- **About to start with new projects**: Chapter 2 → Chapter 3, section 3.4 (writing project instructions) → Chapter 11, section 11.2 (your first batch)
- **How new projects hand out and track work**: Chapter 5
- **Want Claude to remember decisions and preferences**: Chapter 4
- **Changing code with a new project**: Chapter 7
- **Want Claude to work on a schedule**: Chapter 8
- **Tasks that need your computer**: Chapter 9
- **Working with a team**: Chapter 10
- **Something went wrong**: Chapter 11

## 🔍 The two versions in one table

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Unit of work | Several independent chats | One coordinating conversation plus threads |
| Context | Project knowledge + instructions (RAG on paid plans) | Instructions + repositories + files + cloud environment |
| Memory | A per-project space in the account memory system | Memory files in the project, indexed by `MEMORY.md` |
| Scheduled tasks | Cowork scheduled tasks; each run is a Cowork session | Cloud scheduled tasks; each run is a thread in the project |
| Workspace | Project page: chats + project knowledge on the right; Cowork projects center on a local folder | Project conversation + Overview pane; one cloud sandbox per thread |
| Code | Reads selected files from a GitHub repository into project knowledge | Threads clone repositories, change code on branches, open PRs, and handle CI and reviews |
| Your computer | Cowork projects use a local folder | A single thread can run on your computer through Remote Control |
| Output | Answers in the chat | Branches, PRs, files |
| After you close your laptop | Cowork scheduled tasks run in the cloud by default; otherwise not stated in the docs | Cloud threads keep running |
| Sharing | Shareable on Team / Enterprise | Creator only |
| Plans | All users (free: up to 5) | Pro, Max, Ultra, Team, Enterprise |

## 📁 Layout

```
how-claude-project-works/
├── README.md            # Chinese
├── README_EN.md         # This file (English)
├── LICENSE              # License
├── index.html           # Docs site entry (docsify)
├── .nojekyll            # Disables Jekyll processing
├── _coverpage.md        # Docs site cover page
├── _navbar.md           # Docs site top navigation
├── _sidebar.md          # Docs site sidebar
├── docs/
│   ├── zh/              # Chinese docs, chapters 00 to 11, with the Chinese sidebar
│   └── en/              # English docs, same file names, with the English sidebar
└── .github/workflows/   # GitHub Pages deployment
```

## 🤝 How these docs were made

The documents in this repository were written by the maintainer in collaboration with AI:

- **Maintainer**: chose the topics, chapter structure, and writing requirements, and reviewed and decided the final content.
- **AI**: Claude (Anthropic, model Claude Opus 5.5), working in a new Claude project, researched the official documentation, drafted the Chinese and English versions, and revised them on request.
- **Sources**: all content is compiled from the Claude Help Center, the Claude Code documentation, and the official Anthropic blog, listed at the end of each chapter; where the official docs are silent, the text says so instead of guessing.
- **Structure**: the chapter style follows [how-claude-code-works](https://github.com/Windy3f3f3f3f/how-claude-code-works).

If anything here disagrees with the official documentation, the official documentation wins.

## 📖 Official sources

- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) (Claude Help Center)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects) (Claude Code docs)
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [Use the GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration)
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [Share session output as artifacts](https://code.claude.com/docs/en/artifacts)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned) (Anthropic blog)
- [Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Upload files to Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
- [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918)

## 📄 License

This repository is released under the [MIT License](./LICENSE).


## 📌 Disclaimer

>
> - **Unofficial project**: This repository is a set of personal study notes. It is not affiliated with, sponsored by, or endorsed by Anthropic, and it does not represent Anthropic's official position or commitments.
> - **Trademarks**: Claude, Anthropic, and related names and logos are trademarks or registered trademarks of Anthropic. They are used here only for identification and description.
> - **Sources and timeliness**: The content is compiled from the official Claude Help Center and Claude Code documentation as of December 2026. The new version of projects is in beta; features, plan availability, limits, and the interface may change at any time, and this repository is not guaranteed to keep up.
> - **No guarantee of accuracy or completeness**: Each claim was checked against the source text, but misreadings, translation errors, or omissions may remain. Anything marked "not stated officially" should not be treated as settled. Where this repository and the official documentation differ, the official documentation prevails.
> - **Not professional advice**: Nothing here is legal, compliance, security, data privacy, or purchasing advice. For organization management, data handling, or paid plan decisions, consult the official documentation, the terms of service, Anthropic, or qualified professionals.
> - **Use at your own risk**: The content is provided "as is", without warranty of any kind, express or implied. The author is not liable for any direct or indirect loss arising from using or relying on it (see also the [MIT License](LICENSE)).
> - **External links**: Links point to third-party sites whose content, availability, and changes are outside this repository's control.
> - **Corrections**: If you find an error or outdated content, please open an issue or pull request.