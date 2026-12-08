# Chapter 1: The Project Workspace

> **Chapter guide**: The workspace is where a project lives, what it looks like, and where things are kept: the areas you see in the interface and the environment where Claude actually works. 1.1 compares the versions; 1.2 covers the classic workspace (the project page in chat, the project folder in Cowork); 1.3 covers the new workspace (project conversation, Overview pane, project settings, a thread's cloud sandbox); 1.4 covers how files flow in each version; 1.5 covers pausing, archiving, and deleting.
>
> This chapter follows the official documentation as of December 2026; interface names may change. Where the official docs are silent, this chapter says so.

## 1.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Entry point | **Projects** in the claude.ai sidebar (claude.ai/projects); Projects in the Cowork sidebar | **Projects** at claude.ai/code or the desktop app's Code tab (claude.ai/code/projects/browse); Claude mobile apps |
| Main view | Project page: the project's chats + project knowledge on the right | Project conversation + Overview pane beside it |
| Where Claude works | In chats; Cowork projects can work with a local folder | A cloud sandbox per thread (or a folder on your computer) |
| Where files live | Project knowledge; a Cowork project's local folder | Context tab (`/mnt/project-files` inside a thread); repository branches |
| Where settings live | On the project page: instructions, knowledge, memory switch, Share button | **Project settings**: General / Memory / Environment / Usage / Advanced |
| Where output lives | Answers in chats | PRs, files in the Context tab, full results inside threads |

## 1.2 The classic workspace

### The project page in chat

> Arranged from the positions the official Help Center describes; the official docs don't provide a full layout diagram.

| Area | Purpose |
|------|---------|
| Projects page | Lists projects; Team / Enterprise has **Your projects**, **Organization**, and **Shared with you** tabs; archived projects are in the archived tab |
| Project knowledge (right side of the project page) | Add files, text, or code snippets with **+**, or pick files and folders from a repository via **GitHub** |
| Project instructions | **Set project instructions** |
| Memory | **Use account memory** switch under Memory on the project page |
| Sharing and menu | **Share project** (Team / Enterprise); **…** menu (pin, archive, delete); pinned projects show in the left sidebar |

Move a chat into a project with **Add to project** from the **…** menu next to the chat's name; you can also move it out.

### Projects in Cowork

Classic projects in Cowork center on a **folder**:

| Part | Description |
|------|-------------|
| Project folder | Created with a new project, or an existing folder; files stay on your computer and aren't uploaded |
| Instructions | Apply to every task in the project |
| Context | A local folder, a linked chat project, or a pasted URL |
| Scheduled tasks | Recurring tasks specific to the project |
| Memory | The project's memory |
| Task list | Every Cowork task (session) in the project |

On Pro / Max / Ultra (and Team / Enterprise with Chat and Cowork unified on), projects created in Cowork are saved to your Claude account and reachable from other devices. Projects made from a local folder move to your account automatically (name, description, and instructions, plus a copy of the project's memory if memory is on for your account), but the folders and files **stay on your computer**. Archiving removes a project from the interface without touching local files.

## 1.3 The new workspace

### Interface parts

> Arranged from the positions the official docs describe; the official docs don't provide a full layout diagram.

| Area | Purpose |
|------|---------|
| Sidebar | Project list; a project's sidebar menu has **Settings**, **Notifications**, **Archive**, **Delete** |
| Project conversation | Talk to the coordinator; shows new threads, **Suggested threads**, **Setup recommendations**, and local folder approval cards |
| Message box | Send work; the **+** menu has **Work locally** (**Work in a local folder** in the desktop app) |
| Overview pane · **Threads** | Threads grouped by state; click one to open it in the pane |
| Overview pane · **Context** | Files and folders you added, plus files threads produced |
| Overview pane · **Scheduled tasks** | Select from the **+** after the tabs; lists cloud scheduled tasks created from this project |
| Project header | The gear opens **Project settings**; the side panel button at the top right opens or closes the Overview pane (it shows a dot when a thread is waiting on you) |

The Overview pane is open the first time you open a new project.

### Project settings

| Section | Settings |
|---------|----------|
| General | Name, icon, one-line goal; coordinator model; model and effort for new threads; whether to continue automatically when usage limits reset |
| Memory | Project instructions; project memory files (Auto memory) |
| Environment | Repositories every thread clones; cloud environment; **Folders Claude can use without asking** |
| Usage | Token use by thread and for the project conversation |
| Advanced | Restart Claude (restart the coordinator); Pause |

Settings save as you change them; text fields such as the goal or instructions show **Save changes** and **Discard** while you edit. Changes to instructions, repositories, and environment reach new threads only.

### A thread's cloud sandbox

Each cloud thread runs in its own sandbox, where Claude actually works:

```
Cloud sandbox (one per thread)
├── Repository clones   ← project repositories + any the thread adds, on the thread's own branch
├── /mnt/project-files  ← project files (the files and folders you added in the Context tab)
├── Cloud environment   ← network access, environment variables, network secrets, setup-script tools
└── Connectors / skills / plugins ← from your claude.ai account
```

- The sandbox pauses between turns and resumes when the thread continues; if it can't resume, the thread continues from a fresh clone and **uncommitted changes can be lost**, so commit and push on long tasks.
- Cloud threads don't have the skills, MCP servers, plugins, and tools installed only on your machine.
- A thread that needs local resources can run in a folder on your computer instead (see [Chapter 9](./09-local-devices.md)).

## 1.4 How files flow

### Classic

```
You ──upload──→ project knowledge ──→ context for every chat in the project
GitHub ──pick files/folders──→ project knowledge (Sync pulls the latest)
Cowork ──reads/writes──→ the local project folder
```

### New

```
You ──Add context──→ Context tab ──→ threads read it under /mnt/project-files
Threads ──deliver files──→ Context tab
Threads ──push──→ GitHub branches / PRs
Threads (local) ──read/write──→ a folder on your computer
```

Note: in new projects, uploads are copies; after a local change, upload again and choose **Replace**. In classic projects, GitHub content in project knowledge can be refreshed with **Sync**; the official docs don't separately describe how to update other uploaded files.

## 1.5 Pause, archive, and delete

| Action | Classic projects | New projects |
|--------|------------------|--------------|
| Pause | Not mentioned in the official docs | **Project settings > Advanced > Pause**: interrupts the conversation and every running cloud thread, and blocks new threads, scheduled task runs, and messages; click **Resume** to continue |
| Archive | **…** menu; moves to the archived tab, chats stay accessible, sharing and knowledge are kept | Sidebar menu; hides the project and archives its cloud threads (stopping running ones and PR watching); scheduled tasks don't run; click **Unarchive** on the Projects page, then tell the coordinator which work to pick up |
| Delete | Unarchive first, then delete from the **…** menu | Permanently removes threads, memory, and files and turns off scheduled tasks; can't be undone; branches and PRs already on GitHub aren't affected |
| Threads on your computer | — | **Keep running** after pause or archive; click the laptop icon in the thread header and choose **Disconnect** |

## References

- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Use the GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
