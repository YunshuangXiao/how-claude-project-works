# Chapter 3: Context

> **Chapter guide**: Context decides what Claude "knows" in a project. Both classic and new projects offer context you set once and every chat or thread shares, but what it's made of and how it loads differ completely. 3.1 compares them; 3.2 covers context in classic projects (project knowledge, project instructions, RAG, context sources in Cowork projects); 3.3 covers context in new projects (instructions, repositories, files, cloud environment, connectors and skills); 3.4 gives advice on writing project instructions; 3.5 lists common pitfalls. Memory has its own chapter, [Chapter 4](./04-memory.md).
>
> This chapter follows the official documentation as of December 2026; details may change.

## 3.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Made of | Project knowledge + project instructions (+ memory) | Project instructions + repositories + files + cloud environment + connectors / skills / plugins (+ memory) |
| Applies to | Every chat in the project | Every new thread, plus the coordinator in the project conversation |
| How it loads | Knowledge goes straight into the context window; on paid plans it switches to RAG retrieval when it outgrows it | Instructions are sent when a thread starts; repositories are cloned into the sandbox; files are readable under `/mnt/project-files` |
| Between chats / threads | Chats don't share context unless the information is in project knowledge | Threads don't share context windows; instructions, memory, and the coordinator carry information |
| When changes apply | Not stated in the docs | New threads (running threads are unaffected) |
| Outputs flowing back | Not stated in the docs | Files threads produce appear in the Context tab |

## 3.2 Context in classic projects

### Project knowledge

The knowledge base sits on the right of the project page. Use **+** to upload documents, text, or code snippets. Claude uses them as context in **every chat** in the project.

| Limit | Value |
|-------|-------|
| File size | 30 MB per file |
| Number of files | Unlimited, but total content must fit in the context window (paid plans can extend this with RAG) |
| Document types | PDF, DOCX, CSV, TXT, HTML, ODT, RTF, EPUB, JSON, XLSX (XLSX needs code execution and file creation on) |
| Image types | JPEG, PNG, GIF, WebP |

### Project instructions

Click **Set project instructions**, write them, and save. They apply to **every chat** in the project. Use them for tone, format, a role's perspective, or fixed rules, such as "use a formal tone" or "answer as a financial analyst".

Note: **Claude can't see a project's name or description**. Anything Claude needs to know goes in the instructions or the knowledge.

### RAG: when knowledge outgrows the context

Paid plans only (Pro, Max, Ultra, Team, Enterprise):

```
Project knowledge below the context limit
    → everything goes straight into context
Project knowledge nears the limit
    → switches to RAG mode automatically (indicator shown, no setup)
    → Claude uses a project knowledge search tool to retrieve only the most relevant parts
    → capacity expands by up to about 10x
Project knowledge drops back below the threshold
    → can switch back to loading it into context
```

Retrieval quality in RAG mode depends on how the material is organized. Official tips:

- Upload complete material rather than scattered fragments.
- Use clear, descriptive file names.
- Keep related documents together.
- Name specific documents in your questions.

RAG works alongside web search, extended thinking, and Research.

### Classic projects in Cowork

In Cowork, a classic project draws context from more places:

| Part | Description |
|------|-------------|
| Instructions | Tone, format, and rules for every task in the project |
| Context | A local folder, a linked chat project, or a pasted URL |
| Scheduled tasks | Recurring tasks specific to the project (see [Chapter 8](./08-scheduled-tasks.md)) |
| Memory | The project's own memory (see [Chapter 4](./04-memory.md)) |

There are three ways to create one: **start from scratch** (a new folder with instructions and files), **import from a chat project** (copies files and instructions; no bulk import), or **use an existing folder**. Files in a local folder **stay on your computer** and aren't uploaded. On Pro / Max / Ultra (and Team / Enterprise with Chat and Cowork unified on), the project's name, description, and instructions are saved to your Claude account.

### How chats share context

In a classic project, **chats are independent**. A conclusion reached in chat A isn't visible in chat B unless:

- you put it into project knowledge or instructions;
- memory records it (see Chapter 4);
- on paid plans, Claude finds it through chat search (inside a project, search covers only that project).

## 3.3 Context in new projects

New projects split context into **standing context** every thread starts with, and what a thread fetches as it works.

### What a cloud thread starts with

```
Project instructions (≤ 16,000 characters)
  + project memory index MEMORY.md (other memory files opened when needed)
  + project repositories: cloned into the sandbox, loading each root's CLAUDE.md / .claude/CLAUDE.md / .claude/rules/
  + skills, agents, and commands from the repositories
  + project files: readable under /mnt/project-files
  + connectors, skills, and plugins enabled on your claude.ai account (subject to the environment's network policy)
  + cloud environment: network access, environment variables, network secrets, tools installed by the setup script
```

Cloud threads **don't** have the skills, MCP servers, plugins, and tools installed only on your machine, and don't load a repository's `.mcp.json` or the hooks, permission rules, and `env` in `.claude/settings.json`.

### Project instructions

- Where: **Project settings > Memory > Project instructions**, or ask Claude to change them.
- Sent to: every new thread and the coordinator in the project conversation.
- Limit: 16,000 characters.
- Changes reach new threads only.

### Repositories

| Approach | Effect | Use for |
|----------|--------|---------|
| Add to the project | Every cloud thread clones it and loads its `CLAUDE.md` at start | The one or two repositories nearly every task touches |
| Let threads add it when needed | That thread only; the clone happens mid-task, so its `CLAUDE.md` isn't loaded at start; the next thread doesn't get it | Repositories used occasionally |

For multi-repository projects, add only the core repositories and name the others in project instructions so threads pull them in as needed. A project doesn't need a repository at all.

### Files and folders (Context tab)

- Add them in the **New project** dialog's **Context** field, or with **Add context** in the project's Context tab.
- Threads read them under `/mnt/project-files`; files threads produce also appear in the Context tab.

| Limit | Value |
|-------|-------|
| Per upload | Up to 1,000 files and 2 GB |
| Single file | Up to 480 MB |
| Folders | Up to 10 folders and Google Drive folders combined (single files don't count); hidden files and `node_modules` are skipped |
| Sync | Uploads are copies; after a local change, upload again and choose **Replace** |

### Cloud environment

Every new cloud thread runs in the project's cloud environment, which sets:

- which domains threads can reach (the default environment already reaches common package registries);
- which environment variables they have;
- which network secrets are added to their requests;
- which tools the setup script installs.

If threads need an internal API, a private package registry, or a token, change the **environment**, not the project. Pick it in **Project settings > Environment**.

### Connectors, skills, plugins, command-line tools

| To give threads | Do this |
|-----------------|---------|
| Skills | Enable them on your claude.ai account, or commit them under the repository's `.claude/` |
| Plugins | Enable them at claude.ai/customize/plugins |
| MCP servers | Connect them as connectors at claude.ai/customize/connectors |
| Command-line tools and packages | Install them in the environment's setup script |

Choose **Connectors** from a thread's **+** menu to see which connectors it has.

### Context of a thread on your computer

A thread running on your computer through Remote Control starts with the project instructions but **not the project memory files**, and uses your machine's files, tools, MCP servers, and Claude Code settings (including hooks and permission rules) instead of the cloud environment.

### The coordinator's context

The coordinator **doesn't read its full history**. It works from recent messages, recent threads, and project memory, and sees what threads report back, not every step they take. Threads compact automatically; a thread that outgrows its context shows "Claude ran out of context on this turn".

## 3.4 Writing good project instructions

Both versions have project instructions, but in new projects they are every thread's brief, so they deserve care. The official guidance says to cover:

1. What the project is for;
2. Where the work happens: which repositories, which branch to start from, how to name PRs;
3. How a thread checks its own work before calling it done;
4. What to do when something it needs is missing;
5. What needs your go-ahead first.

Official example:

```text
This project holds p95 latency for the payments API under 200 ms.

- Branch from main and open one draft pull request per thread.
- Before you call work done, run `make test` and `make lint` and paste the summary lines in your final message.
- If you can't reach something you need, such as a repository, a secret, an API, or a connector, say exactly what's missing in your first message and stop. Don't substitute, mock, or guess.
- Don't merge, force-push, or change CI configuration without asking me in the thread.
```

Where each kind of content goes:

| Content | Where |
|---------|-------|
| Rules every thread follows | Project instructions |
| Rules about one repository (such as build commands) | That repository's `CLAUDE.md` |
| Decisions, preferences, and pitfalls learned along the way | Project memory |
| Reference material | Classic: project knowledge; new: Context files or repositories |

## 3.5 Common pitfalls

- **Assuming Claude reads the project name / description** (classic): it doesn't; put it in instructions or knowledge.
- **Assuming one chat's conclusions reach other chats** (classic): chats don't share context by default.
- **Editing instructions and expecting running threads to pick it up** (new): only new threads do.
- **Configuring `.mcp.json` or hooks in a repository and expecting cloud threads to use them** (new): they aren't loaded; use connectors, or run the thread on your computer.
- **Editing a file locally and assuming the project updated** (new): uploads are copies; upload again and choose **Replace**. In classic projects, use **Sync** for GitHub content.
- **Adding every repository to the project** (new): every cloud thread clones them all and loads each one's `CLAUDE.md`, whether or not the task touches it; the docs suggest adding the one or two repositories nearly every task touches.

## References

- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Upload files to Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
