# Chapter 4: Memory

> **Chapter guide**: Context ([Chapter 3](./03-context.md)) is what you give Claude; memory is what Claude **gathers on its own** while working and keeps for later. Both kinds of project have "project memory", implemented very differently: in classic projects it is a per-project part of the account memory system; in new projects it is a set of files Claude reads and writes. 4.1 compares them; 4.2 covers memory in classic projects; 4.3 covers memory in new projects; 4.4 draws the lines between memory and other mechanisms; 4.5 gives advice.
>
> This chapter follows the official documentation as of December 2026; details may change.

## 4.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Stored as | Entries saved by topic in the account memory system, one separate space per project | A set of memory files in the project, indexed by `MEMORY.md` |
| Who writes it | Claude saves as you chat; you can also say "remember this" | Claude saves from the project conversation or any cloud thread; you can ask it to remember or forget |
| When it's read | Used in chats in the project | Every cloud thread reads `MEMORY.md` at start and opens other files when needed; the coordinator relies on it too |
| Relation to other memory | Uses account memory alongside by default (can be turned off) | Separate from Claude Code's local auto memory and from repositories' `CLAUDE.md`; relation to account memory not stated in the docs |
| Where to view / edit | **Manage** next to Your memory in Settings > Your Claude; or ask Claude in a chat | **Project settings > Memory** (Auto memory list); or ask Claude |
| When the project is deleted | Project memory is deleted | Project memory is deleted |
| Prerequisite | Memory on for the account | Memory on in claude.ai settings |

## 4.2 Memory in classic projects

### Isolation rules

- **Each project has its own memory**, separate from other projects.
- Inside a project, Claude uses **that project's memory plus account memory from non-project chats**, never other projects' memory.
- New memories from a project are saved to that project; if account memory is on, Claude can reference them in non-project chats too.
- To isolate a project fully, turn off **Use account memory** under Memory on the project page.

```mermaid
graph LR
    A["#nbsp;#nbsp;Non-project chats#nbsp;#nbsp;<br/>#nbsp;#nbsp;account memory#nbsp;#nbsp;"] -->|"#nbsp;usable in projects by default#nbsp;"| P1["#nbsp;#nbsp;Project A memory#nbsp;#nbsp;"]
    A -->|"#nbsp;usable in projects by default#nbsp;"| P2["#nbsp;#nbsp;Project B memory#nbsp;#nbsp;"]
    P1 -.-|"#nbsp;not shared#nbsp;"| P2
    P1 -->|"#nbsp;referenced when account memory is on#nbsp;"| A

    style A fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style P1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style P2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

Classic projects in Cowork follow the same rules: no sharing between projects, shared with non-project chats by default, separable with **Use account memory**. Note that Cowork uses memory only when it **runs in the cloud**; local Cowork sessions don't use memory.

### How memory is created (current system)

- Memory is saved **as individual topics** during chats, not as a summary written after a chat ends.
- You can say "remember this".
- Background review (Pro, Max, Ultra only): Claude links related notes, merges duplicates, and moves outdated lines under a History heading, **but doesn't add new facts**.
- Removed lines are kept for up to 30 days and may be restored; to request a restore, contact support within 14 days.

### Viewing and managing

| Action | How |
|--------|-----|
| View / edit / delete | **Manage** next to Your memory in Settings > Your Claude; handle entries under Topics |
| Change it in a chat | Ask Claude to remember, change, or forget something |
| Pause memory | Keeps existing memory but stops using it and making new memories |
| Reset memory | Permanently deletes everything, **including all project memories** |
| One chat without memory | Before the first message, click **+** > **Memory** to turn it off; it locks after sending, a crossed-out memory icon shows by the title, and the chat stays in history and searchable. Works inside projects too |
| Incognito chat | Click the ghost icon; not saved to chat history or memory, and not searchable |

### Sensitive information

- Sensitive topics such as health, politics, and religion **aren't stored** by default; turn on **Include sensitive topics in memory** to include them.
- Government IDs, financial account numbers, and immigration status are **never** saved.

### Chat search and projects

Chat search (paid plans) is another way of "recalling": Claude can search past chats.

- Outside projects: it searches all chats not in a project.
- Inside a project: search is **limited to that project**, and project chats don't appear in searches from outside.
- Switch: **Search and reference chats** in Settings > Your Claude.

### Plans and defaults

- Free, Pro, Max, Ultra: memory is on by default.
- Team, Enterprise: Owners control availability for the organization; members switch it on or off for themselves. Owners can't turn it on for individuals or see members' memories. Organizations created on or after October 31, 2026 start with it on; older ones start with it off.
- HIPAA-enabled organizations, government platforms, and Claude for Teachers don't start with memory on.

### Legacy memory (some Team / Enterprise organizations)

A few organizations still use the earlier system: a memory summary synthesized from non-project chats **every 24 hours**, with a separate memory space and project summary for each project. Edits made in a chat apply to the next conversation right away without waiting for the daily synthesis; deleted chats drop out of the synthesis within 24 hours. It's managed with **Manage** next to Your memory in Settings > Your Claude (in the older layout, **View and manage memory** in Settings > Capabilities).

## 4.3 Memory in new projects

### What it is

Memory in a new project is **a set of files** Claude writes as it works: notes on the project's requirements, decisions, and pitfalls.

```
Project memory
├── MEMORY.md          ← index: read by every cloud thread at start
├── <topic A>.md       ← opened only when needed
├── <topic B>.md
└── ...
```

### When it's read and written

| When | What happens |
|------|--------------|
| A cloud thread starts | Reads `MEMORY.md`, opens other files when needed |
| In the project conversation | The coordinator works from recent messages, recent threads, and project memory, not its full history |
| You ask Claude to remember / forget | From the project conversation or any cloud thread; Claude writes or removes the note |
| You state a coordination preference | Such as "run at most two threads at a time" or "only post when something finishes or is blocked"; Claude saves it **on its own** and later cloud threads follow it |
| A thread on your computer (Remote Control) | Starts with project instructions but **doesn't load** the memory files |

### Viewing and managing

- In **Project settings > Memory**, the files are listed under **Auto memory** (because Claude writes them itself).
- You can read every file and delete any except `MEMORY.md`.
- You can also ask Claude in a conversation to change or delete a note.

### Prerequisite

If memory is off in your claude.ai settings, Claude **can't read or save** project memory. Turn it on, restart Claude (**Project settings > Advanced > Restart Claude**), and start a new thread.

### Memory during migration and upgrade

- When existing Pro / Max / Ultra projects migrate to the new version, nothing is lost.
- When a Team / Enterprise member upgrades a classic project, the new project gets a copy of the original's memory; anything skipped is listed in `UPGRADE-NOTES.md`.

### Memory is a convention, not a setting

Claude follows coordination preferences saved to memory, but they **aren't enforced settings**. "Run at most two threads at a time" isn't a hard cap. Rules you want worded exactly and applied from the first thread belong in project instructions.

## 4.4 Where memory ends and other mechanisms begin

| Mechanism | Contents | Maintained by | Scope |
|-----------|----------|---------------|-------|
| Project instructions | Fixed rules, the task brief | You (or Claude at your request) | Classic: every chat in the project; new: every new thread and the coordinator |
| Project memory | Facts, decisions, and preferences gathered while working | Claude (you can ask for changes) | This project |
| Account memory | Your own preferences and background | Claude | Available in classic projects by default; relation to new projects not stated in the docs |
| Repository `CLAUDE.md` | Rules for one repository | You / your team, committed with the repo | New: threads that clone that repository |
| Local auto memory | Claude Code's memory on your machine, also indexed by `MEMORY.md` | Local Claude Code | Your computer only; unrelated to new-project memory |
| Project knowledge / Context files | Reference material | You upload it | This project |

A simple rule of thumb:

- **Rules** (must hold from the start) → project instructions or `CLAUDE.md`
- **Facts and experience** (learned along the way) → project memory
- **Material** (source text to look things up in) → project knowledge / Context files

## 4.5 Advice

1. **After a correction, ask Claude to remember it**: once you correct a thread or chat, add "remember this" so later chats or threads start with it.
2. **Don't rely on memory alone for what matters**: memory is Claude's notes and may be reorganized or merged; put must-follow rules in project instructions.
3. **Review memory now and then**: in Settings > Manage for classic, in Project settings > Memory for new; delete stale or wrong entries.
4. **Turn off account memory when you need isolation** (classic): for example, in a project for one client, turn off **Use account memory** so it doesn't mix with other work.
5. **Confirm memory is on** (new): if threads keep "forgetting" earlier decisions, check the memory switch in claude.ai settings first.
6. **Threads on your computer don't read memory** (new): put conventions those threads need into project instructions.

## References

- [Use Claude's chat search and memory to build on previous context](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
