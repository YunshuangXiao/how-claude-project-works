# Chapter 2: How Claude Projects Work — Overview

> **Chapter guide**: This chapter explains how the new version of Claude Projects works end to end: 2.1 covers the problem it solves and how it differs from classic projects; 2.2 breaks down the parts of a project; 2.3 follows one message from input to delivery; 2.4 covers the standing context shared across threads; 2.5 covers where threads run (cloud or your own computer); 2.6 covers the GitHub workflow; 2.7 covers tracking state and stepping in; 2.8 covers usage; 2.9 covers how projects relate to other Claude Code features; 2.10 lists limitations. For a quick picture of the whole, jump to 2.3.
>
> The new version of projects is in beta. This chapter follows the official documentation as of December 2026; details may change between releases.

## 2.1 What problem projects solve

### From "one session" to "one stream of work"

A regular Claude Code session suits one task that fits in a session, such as fixing a flaky test. Much work, though, has a goal that outlasts a session and keeps producing tasks:

- **One goal across many repositories**: "Bring every service up to the new lint config."
- **An area you keep feeding**: bugs, stack traces, and review requests for one service, sent as they come in.
- **A build or migration bigger than a session**: "Build what `docs/spec.md` describes."
- **Work that isn't code**: a folder of contracts or a ticket export you keep asking new questions about.

The new version of projects is built for this: **a project is one ongoing conversation where Claude coordinates a stream of related work**. You say what needs doing, and Claude starts a thread for each task. Threads run in parallel and report back when they finish. Cloud threads keep going after you close your laptop.

### New projects vs. classic projects

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Shape | A group of chats plus a knowledge base | One coordinating conversation plus parallel threads |
| Execution | Answers inside a single chat | Threads run tasks as separate sessions (cloud or local) |
| Context | Project knowledge (files) plus project instructions; RAG expands capacity on paid plans | Project instructions, project memory, repositories / files / cloud environment |
| Output | Answers in the chat | Branches, pull requests, files (in the Context tab) |
| Sharing | Shareable with members on Team / Enterprise | Belongs to one user; can't be shared |
| Where | claude.ai chat, Cowork | claude.ai/code, the desktop app's Code tab, mobile apps |

Classic projects are described in [00-what-are-projects.md](./00-what-are-projects.md). The rest of this chapter covers the new version only.

### Plans

New projects are in public beta on Pro, Max, Ultra, Team, and Enterprise plans:

- **Pro / Max / Ultra**: rolling out gradually. If you don't see **Projects** in the sidebar, join the waitlist.
- **Team / Enterprise**: an Owner turns on three organization settings in order: **Cloud sessions**, **Chat and Cowork unified**, and **Project coordinator**. Organizations with HIPAA, Zero Data Retention (ZDR), customer-managed encryption keys (CMEK), or some custom data retention settings can't use projects. Enterprise Lite seats aren't supported.

## 2.2 Parts of a project

```mermaid
graph TB
    User["#nbsp;#nbsp;You#nbsp;#nbsp;"] -->|"#nbsp;send tasks / questions#nbsp;"| Conv["#nbsp;#nbsp;Project conversation#nbsp;#nbsp;<br/>#nbsp;#nbsp;Project coordinator#nbsp;#nbsp;"]
    Conv -->|"#nbsp;quick question#nbsp;"| Answer["#nbsp;#nbsp;Answered in place#nbsp;#nbsp;"]
    Conv -->|"#nbsp;new work#nbsp;"| T1["#nbsp;#nbsp;Thread A#nbsp;#nbsp;"]
    Conv -->|"#nbsp;new work#nbsp;"| T2["#nbsp;#nbsp;Thread B#nbsp;#nbsp;"]
    Conv -->|"#nbsp;follow-up#nbsp;"| T3["#nbsp;#nbsp;Existing thread C#nbsp;#nbsp;"]
    T1 -->|"#nbsp;branch + PR#nbsp;"| GH["#nbsp;#nbsp;GitHub#nbsp;#nbsp;"]
    T2 -->|"#nbsp;files#nbsp;"| Ctx["#nbsp;#nbsp;Context tab#nbsp;#nbsp;"]
    T1 & T2 & T3 -->|"#nbsp;report back when done#nbsp;"| Conv
    Ov["#nbsp;#nbsp;Overview pane#nbsp;#nbsp;"] -.->|"#nbsp;tracks state#nbsp;"| T1 & T2 & T3

    subgraph Standing["#nbsp;#nbsp;Standing context#nbsp;#nbsp;"]
        Inst["#nbsp;#nbsp;Project instructions#nbsp;#nbsp;"]
        Mem["#nbsp;#nbsp;Project memory MEMORY.md#nbsp;#nbsp;"]
        Repo["#nbsp;#nbsp;Repositories / files / cloud environment#nbsp;#nbsp;"]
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

| Part | Role |
|------|------|
| **Project conversation** | One long-running session where Claude acts as the **Project coordinator**: it takes what you send, decides what becomes a thread, and tracks every thread it started. It sees what threads report back, not every step they take. |
| **Threads** | The workers. Each is a separate session with its own context window that does one piece of work and reports back to the conversation. A cloud thread works on its own branch and opens a pull request (PR) when the work calls for one. |
| **Standing context** | Project instructions, project memory, and repositories / files / cloud environment, which every new thread starts with (see 2.4). |
| **Overview pane** | One place to see every thread's state and which ones need you (see 2.7). |

### Key terms

| Term | Meaning |
|------|---------|
| Project coordinator | The coordinating role Claude takes in the project conversation |
| Thread | A working session in the project, running in the cloud or on your computer |
| Project instructions | Standing text sent to every new thread and to the coordinator, up to 16,000 characters |
| Project memory | Notes Claude keeps about the project as files, indexed by `MEMORY.md` |
| Context tab | Files and folders you added, plus files threads produced |
| Cloud environment | Sets cloud threads' network access, environment variables, network secrets, and installed tools |
| Remote Control | The connection that lets a thread run on your own computer |

## 2.3 Data flow: how one message becomes a deliverable

```
You send a message in the project conversation
    ↓
The coordinator decides what it is
    ├─ Quick question        → answered in the conversation
    ├─ New work              → new thread (or an existing thread in that area); it tells you which
    └─ Several unrelated tasks → split into parallel threads
    ↓
Thread starts: loads project instructions, the memory index, repository CLAUDE.md files,
clones repositories, runs in the cloud environment
    ↓
Thread works: reads and edits code, runs commands, calls connectors, in auto mode by default
    ↓
Thread delivers: a branch + PR, or files in the Context tab
    ↓
Thread reports back to the conversation; the Overview pane updates its state
```

Key points:

1. **The coordinator routes.** If it routes differently than you want, say so, for example "reuse the existing thread for follow-ups" or "answer that here instead of starting a thread".
2. **It sometimes proposes first.** The coordinator may post a **Suggested threads** list for you to start.
3. **Full results stay in the thread.** The coordinator relays the gist; open the thread for details. Files a thread produced are also in the Context tab.
4. **The coordinator doesn't read its full history.** It works from recent messages, recent threads, and project memory; threads compact automatically. Anything Claude should remember long-term belongs in project memory.

## 2.4 Standing context: set it once, share it with every thread

| Context | What it carries | How you set it |
|---------|-----------------|----------------|
| **Project memory** | Notes Claude keeps, such as requirements, decisions, and pitfalls, stored as files. Every cloud thread reads the index `MEMORY.md` at start and opens other files when needed | Ask Claude in the conversation or any cloud thread to remember or forget something; read or delete files (except `MEMORY.md`) in **Project settings > Memory** |
| **Project instructions** | Text sent to each new thread and to the coordinator, up to 16,000 characters | **Project settings > Memory > Project instructions**, or ask Claude to change them |
| **Repositories, files, environment** | The repositories every cloud thread clones, the files it can read under `/mnt/project-files`, and the cloud environment it runs in | Repositories and environment in **Project settings > Environment**; files via **Add context** in the Context tab |

### How the three divide the work

- **Project instructions**: the brief every thread starts from. Cover what the project is for, where the work happens (repositories, base branch, PR naming), how a thread checks its own work, what to do when something is missing, and what needs your go-ahead.
- **Project memory**: facts and preferences gathered while working. After you correct a thread, tell Claude to remember the correction so later cloud threads start with it. Coordination preferences you give in the conversation (such as "run at most two threads at a time") are saved to memory too, but they're conventions Claude keeps, not enforced settings.
- **A repository's `CLAUDE.md`**: rules about one repository, such as its build commands. Project memory is separate from `CLAUDE.md` and from the auto memory Claude Code keeps on your own machine.

> Changes to instructions, repositories, and environment reach **new** threads, not threads already running.

### What threads pick up from repositories

| In the repository | In a cloud thread |
|-------------------|-------------------|
| `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/rules/` | Loaded at start (path-specific rules are not loaded at start) |
| Skills, agents, and commands under `.claude/` | Loaded |
| MCP servers in `.mcp.json` | **Not loaded**; use the connectors on your claude.ai account |
| Permission rules in `.claude/settings.json` | **Not applied**; approve inside the thread, or run it on your computer |
| Hooks in `.claude/settings.json` | **Not run**; run the thread on your computer if you need them |
| `env` in `.claude/settings.json` | **Not applied**; set variables in the cloud environment |

Cloud threads don't have the skills, MCP servers, plugins, and tools installed only on your machine. To give them skills, plugins, MCP, and command-line tools: enable skills and plugins on your claude.ai account, connect MCP servers as claude.ai connectors, and install tools in the cloud environment's setup script.

### Adding repositories

- **Add it to the project**: every cloud thread from then on clones it and loads its `CLAUDE.md`, whether or not the task touches it.
- **Leave it off and add it when needed**: a thread can add a repository to itself for its task (that thread only, and its `CLAUDE.md` isn't loaded at start).

Add the one or two repositories nearly every task touches, and name the rest in project instructions. A project doesn't need a repository at all: threads can still research, write documents, and run code in their sandbox, delivering files to the Context tab.

### File upload limits

- Up to 1,000 files and 2 GB at a time, with a single file up to 480 MB.
- Uploaded folders skip hidden files and `node_modules`; up to 10 folders and Google Drive folders combined, single files don't count.
- Uploads are copies: after a local change, upload again and choose **Replace**.

## 2.5 Where threads run

### Cloud threads (default)

Each thread is a **cloud session** by default:

- It runs in the project's **cloud environment**, which sets reachable domains, environment variables, network secrets, and what the setup script installs. The default environment already reaches common package registries.
- Each thread clones repositories into its own sandbox and works on its own branch, so worktrees aren't needed.
- The sandbox pauses between turns and resumes when the thread continues. If it can't resume, the thread continues from a fresh clone and uncommitted changes can be lost, so ask Claude to commit and push on long tasks.
- Threads run in auto mode when available, so most tool calls don't ask you.

### Threads on your computer (Remote Control)

When a task needs something only your computer has (a local database, a device emulator, an API behind your VPN), ask for its thread to run there. It is a Claude Code session in a folder on your computer, connected through Remote Control.

| Aspect | Cloud thread | Thread on your computer |
|--------|--------------|-------------------------|
| Tools and settings | Cloud environment plus claude.ai connectors / skills / plugins | Your machine's files, tools, MCP servers, and Claude Code settings (including hooks and permission rules) |
| Starting context | Project instructions plus project memory | Project instructions; memory files **not** loaded |
| Runs when | Keeps going after you close your laptop | Only while the computer is awake with Remote Control on |

To enable it, turn on **Let your phone and claude.ai start sessions here** in the desktop app's **Settings > Code** (or **Settings > Claude Code**) and add the folder, or run `claude remote-control` in the folder (add `--spawn worktree` in a git repository). Both need Claude Code v2.1.302 or later.

## 2.6 Code collaboration: branches and pull requests

For code work, the code must be on github.com, your GitHub account needs push access, and the Claude GitHub App must be installed on the repository (organizations with SAML SSO also need authorization).

What a cloud thread does by default when it changes code:

1. **Branch**: creates a new branch from the repository's default branch.
2. **Pull request**: opens one when you ask, and may open one on its own for a bug fix or another concrete change.
3. **After it opens**: watches the PR with auto-fix on, pushing fixes when CI fails, addressing review comments, and telling you in the thread when checks pass and the PR is ready.

You can change any of this in the task or in project instructions, for example "only open a PR when I ask" or "branch from develop".

## 2.7 Tracking state and stepping in

### The Overview pane

The Overview pane's **Threads** tab groups threads by state:

| Group | Meaning |
|-------|---------|
| Ready for review | PR open and awaiting review |
| Waiting on you | Needs your reply or approval, or failed |
| Working | Still running |
| Landing | PR queued to merge, or approved with auto-merge on |
| Idle | Finished and not waiting on anything |
| Resolved | Marked done: by you, by Claude after you take the last step (such as merging), or automatically after a week of inactivity; can be reopened |

The pane also has **Context** (files) and **Scheduled tasks** (cloud scheduled tasks created from this project).

### Opening a thread for direct control

In an open thread you can see what it's working on, steer it in its own message box, answer a permission prompt it's waiting on, and interrupt it with **Stop**.

Note: **approvals happen inside the thread**. Telling the coordinator to proceed doesn't unblock a thread that's waiting.

### Tuning how Claude coordinates

Tell the coordinator in plain language, for example:

- "Propose threads and wait for my go-ahead" / "Start these now without asking"
- "Run at most two threads at a time" / "Reuse an existing thread for follow-ups in the same area"
- "Only post when something finishes or is blocked"
- "Don't open a pull request until I've seen the plan"

### Your first batch

1. Write project instructions first.
2. Send one small task, then open the thread to check how it reports back and what it did on its branch.
3. Check the model and effort for new threads, and the coordinator's model, in **Project settings > General**.
4. Ask Claude to propose threads first and run only a few at a time; drop those limits once a few threads come back the way you want.

## 2.8 Usage and cost

A project draws on your plan faster than a single session. All of these count:

- **Running threads**: each is a full session, and several can run at once.
- **The project conversation**: the coordinator uses tokens reading reports and deciding what to do next.
- **Threads watching a PR**: an idle thread wakes and uses your plan again when CI fails or a review comment arrives.

An idle project uses your plan only when something wakes it (a scheduled task, a watched PR, a thread waiting on a limit). A thread that hits the usage limit continues on its own when the limit resets by default (you can turn this off in **Project settings > General**).

To reduce usage: check per-thread usage in **Project settings > Usage**; once a thread has been idle past the cache lifetime, ask for a fresh thread for new work (an idle thread re-reads its whole conversation on a follow-up); use a smaller model or lower effort where the largest model isn't needed; ask the coordinator to run fewer threads at once and answer small questions itself.

## 2.9 How projects relate to other Claude Code features

Several features run sessions in parallel, so parallelism alone isn't what a project is for. What sets a project apart is that **Claude starts and tracks the sessions for you, and each starts from the same instructions**.

| Feature | Relationship to projects |
|---------|--------------------------|
| Cloud sessions | Every thread is a cloud session unless run on your computer; an existing cloud session can move in via **Continue in project** |
| Cloud scheduled tasks | When you ask for scheduled work in a project, Claude creates a scheduled task that runs as threads in that project |
| Remote Control | How a project runs a thread on your computer |
| Local sessions / Agent view | Sessions you start yourself stay outside projects, though you can bring their work in |
| Worktrees | Not needed: cloud threads each clone their own repositories |
| Agent teams | One terminal session that starts teammate sessions for a single task |
| Subagents | Run inside one session for a side task and return a summary; threads can still use subagents |
| Claude Tag | For Slack channels where several people steer Claude together; a project takes work only from you |

## 2.10 Limitations

- Available only at claude.ai/code, in the desktop app, and in the Claude mobile app; not in the terminal CLI, the VS Code or JetBrains extensions, nor through Amazon Bedrock, Google Cloud, or Microsoft Foundry.
- A project belongs to one user and can't be shared.
- A thread belongs to one project; it can't be moved, copied, or made standalone, and two projects can't be merged.
- A session you started yourself on your machine can't be added to a project, though its work can be brought in.
- If a cloud thread's sandbox can't resume, uncommitted changes can be lost.
- **Pause** interrupts the conversation and all cloud threads; **Archive** hides the project and archives its threads; **Delete** permanently removes threads, memory, and files, while branches and PRs already pushed to GitHub stay. Threads on your computer keep running after pause or archive until you disconnect them.

## References

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects) (Claude Code docs)
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) (Claude Help Center)
- [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918)
- [00-what-are-projects.md](./00-what-are-projects.md) in this repository
