# Chapter 9: Your Own Computer

> **Chapter guide**: Projects work in the cloud by default, but some tasks need something on your computer: local files, a local database, a device emulator, or an API behind your VPN. This chapter covers how each version uses your computer: 9.1 compares them; 9.2 covers classic projects (local folders in Cowork projects, desktop extensions, scheduled tasks that need your computer); 9.3 covers new projects (running a thread on your computer through Remote Control); 9.4 compares local and cloud threads; 9.5 covers disconnections and troubleshooting; 9.6 helps you choose.
>
> This chapter follows the official documentation as of December 2026; details may change. Where the official docs are silent, this chapter says so.

## 9.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Local entry point | Cowork in Claude Desktop | Remote Control (desktop app or `claude remote-control`) |
| What it can do locally | A Cowork project uses a local folder as context; scheduled tasks can be tied to a local folder | A single thread runs as a Claude Code session in a folder on your computer |
| How access is granted | Pick a folder when creating the project or task | Make the folder available in Remote Control; for a folder not on the project's allow list, the coordinator posts an approval card |
| When it runs | Tasks tied to the computer need it awake with Claude Desktop open | While the computer is awake with Remote Control on |
| Alternative | — | If you only need local files, upload them to the project |

## 9.2 Classic projects and your computer

### Local folders in Cowork projects

- You can create a Cowork project from an **existing folder**, or start from scratch with a new folder.
- A project's Context can be a local folder, a linked chat project, or a pasted URL.
- Folders and files **stay on your computer**; nothing is uploaded or deleted.
- On Pro / Max / Ultra (and Team / Enterprise with Chat and Cowork unified on), folder-based projects move to your Claude account automatically (name, description, instructions), while files stay local. On Team / Enterprise without that setting, folder-based projects stay on that computer.
- Archiving only removes the project from the interface; local files are unaffected.
- Local Cowork sessions **don't use memory**; memory is shared with Cowork only when it runs in the cloud.

### Scheduled tasks that need your computer

If you pick a folder when creating a Cowork scheduled task, **Require this computer** turns on: the task runs only while the computer is awake and Claude Desktop is open. The option appears only for organizations with Computer access on. See [Chapter 8](./08-scheduled-tasks.md).

### Desktop extensions

One kind of connector is **Desktop extensions**, available to all users in Claude Desktop. The official docs don't describe how they relate to projects.

## 9.3 New projects: running a thread on your computer

### When to use it

When a task needs something only your computer has, such as a local database, a device emulator, or an API behind your VPN, ask for its thread to run on your computer. That thread is a Claude Code session in a folder on your computer, connected to the project through Remote Control.

Official advice: if the work **only needs local files**, upload them to the project instead; if **every task** needs your machine, a local session or agent view fits better.

### Prerequisites

- Team / Enterprise: an Owner must turn on Remote Control for the organization first.
- Claude Code v2.1.302 or later on that computer.

### Step 1: make the folder available

Either:

| Method | Steps |
|--------|-------|
| Claude desktop app | In **Settings > Code** (or **Settings > Claude Code**), turn on **Let your phone and claude.ai start sessions here** and add the folder to the list under it. Threads can run on this computer while the app is open |
| Terminal | Run `claude remote-control` in the folder and leave it running. In a git repository, add `--spawn worktree` to give each thread its own worktree |

### Step 2: ask for the task

In the project conversation, choose **Work locally** from the **+** menu (**Work in a local folder** in the desktop app) and write what you want done. Saying in the message that the task should run on your computer works too.

### Step 3: allow the folder

```
Is the folder in "Folders Claude can use without asking"
under Project settings > Environment?
    ├─ Yes → starts directly
    └─ No  → the coordinator posts an "Allow Claude to work in a folder on your computer" card
             ├─ if it lists several folders, pick one
             ├─ for a git repository, you can turn on Worktree in the folder's options
             └─ click Allow once
```

Two threads working in one folder at the same time can overwrite each other's changes. For a git repository, turn on **Worktree** so the thread gets its own worktree.

### While it runs

- The thread runs in **auto mode**, running commands and editing files in that folder without asking each time. If auto mode is unavailable or off in that computer's Claude Code, the thread runs without it, and permission prompts wait for your answer in the thread.
- For another mode, start `claude remote-control` with `--settings` and a file that sets `disableAutoMode` to `"disable"`; then `permissions.defaultMode` can pick a mode such as `default`, `plan`, or `dontAsk`.
- A **laptop icon** in the thread header shows whether your computer is connected; click it to see the folder in use or to turn the connection off.
- The thread pauses while the computer sleeps and stops if the desktop app or `claude remote-control` quits. In the desktop app, **Keep this computer awake for Remote Control** keeps it from sleeping on its own.

## 9.4 Local vs. cloud threads

| Aspect | Cloud thread | Thread on your computer |
|--------|--------------|-------------------------|
| Runs in | The project's cloud environment | A folder on your computer |
| Tools and settings | Cloud environment + connectors, skills, plugins from your claude.ai account | Your machine's files, tools, MCP servers, and Claude Code settings, **including hooks and permission rules** |
| Starting context | Project instructions + project memory | Project instructions; memory files **not** loaded |
| Repositories | Cloned into the sandbox, on its own branch | Uses the folder directly (worktree optional) |
| When it runs | Keeps going after you close your laptop | While the computer is awake with Remote Control on |
| After the project is paused / archived | Stops | **Keeps running**; click the laptop icon and choose **Disconnect** |
| After the org turns off Project coordinator | Pause the project to stop it | Quit the desktop app or `claude remote-control` to stop it |

## 9.5 Disconnections and troubleshooting

| Symptom | What to do |
|---------|------------|
| "Lost contact with your folder" | The Claude Code session there stopped responding, usually because the computer slept or the desktop app / `claude remote-control` quit. Wake the computer. Desktop app: reopen it and confirm **Let your phone and claude.ai start sessions here** is still on. Terminal: run `claude remote-control` again in the same folder |
| "Claude is out of date on your device" | That computer needs Claude Code v2.1.302 or later; update Claude Code (or the desktop app if that connects the folder), then ask the coordinator to run the task again |
| The thread is waiting on a permission prompt | Happens when auto mode is unavailable; answer it in the thread |

### Continuing a local session in a project

A session you started yourself on your machine can't be added to a project directly. If it's connected to claude.ai through Remote Control, on Pro / Max / Ultra you can choose **Continue in project** from that session's menu in the claude.ai/code sidebar; but if it connected while **Require trusted devices** was on for your account, the project can't read its transcript. Otherwise, describe its work in the project conversation, or push its branch and tell the coordinator the branch name.

## 9.6 Choosing

| Your situation | What the official docs suggest |
|----------------|-------------------------------|
| You only need some local files | Upload them to the project (new); or use a Cowork project's local folder (classic) |
| A few tasks need a local database, emulator, or VPN-only API | In a new project, run those tasks' threads on your computer |
| Every task needs your computer | Skip projects; use a local session or agent view |
| You need a repository's hooks or permission rules | In a new project, run the thread on your computer |

## References

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects) (Claude Code docs)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
