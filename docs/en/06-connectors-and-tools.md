# Chapter 6: Connectors and Tools

> **Chapter guide**: What Claude can do in a project depends on the tools it has: connectors (MCP), skills, plugins, command-line tools, and where its output goes (artifacts, project files). 6.1 compares the versions; 6.2 covers general connector rules; 6.3 covers tools in classic projects; 6.4 covers tools in new projects; 6.5 covers artifacts; 6.6 covers project files and output.
>
> This chapter follows the official documentation as of December 2026; details may change. Where the official docs are silent, this chapter says so.

## 6.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Connectors | Turned on per chat with **+** > **Connectors** | Cloud threads use the connectors on your claude.ai account (subject to the environment's network policy); view and toggle with a thread's **+** menu > **Connectors** |
| A repository's `.mcp.json` | Not applicable | **Not loaded** by cloud threads; local threads can use local MCP servers |
| Skills | The Help Center doesn't describe their relation to classic projects | Skills enabled on your claude.ai account; skills under a repository's `.claude/` |
| Plugins | The Help Center doesn't describe their relation to classic projects | Loaded once enabled at claude.ai/customize/plugins |
| Command-line tools | Not applicable | Installed in the cloud environment's setup script |
| Output | Answers in chats (the official docs don't describe how artifacts relate to classic projects; see 6.5) | PRs, files in the Context tab; artifacts from threads |

## 6.2 General connector rules

Connectors let Claude access apps and services, retrieve data, and take actions in them. These rules apply to both versions:

- **Your permissions**: Claude can't reach anything you can't. A custom connector with a shared credential reaches whatever that credential can access.
- **Types**:

| Type | Description |
|------|-------------|
| Directory connectors | Pre-built connectors in the Connectors Directory |
| Web connectors | Available in Claude, Cowork, Claude Desktop, and Claude Mobile |
| Desktop extensions | Available in Claude Desktop |
| Custom remote MCP connectors | Added under Customize > Connectors > Add > Custom > Web; run from Anthropic's cloud, so the server must be reachable over the public internet; free users get one |

- **Organization management (Team / Enterprise)**: Owners enable connectors for the organization, but each person still authenticates (there's also auto-connect, which authorizes once for the whole organization); Owners can set each tool to **Always allow**, **Always ask**, or **Blocked**, which users can't override; they can allow or stop members requesting connectors; file transfers (beta) are off by default.
- **Tool loading**: **Auto** by default; with 10 or more active connectors, the docs suggest **On demand**.

## 6.3 Tools in classic projects

### Connectors

Click **+** at the lower left of a chat (or type `/`), hover over **Connectors**, and turn on the services you want for that chat. The connectors article has one project-specific note: if an organization turns off **Share chats that use connectors**, users can't share chats that use connectors, **including every chat in a project with synced content**.

### GitHub

GitHub content can be added to project knowledge and synced (see [Chapter 7](./07-repos-and-prs.md)).

### Cowork projects

Cowork scheduled tasks can use the connectors, skills, and plugins you set up in Cowork (see [Chapter 8](./08-scheduled-tasks.md)). If a connector tool is set to **Always ask** or your organization requires approval, a scheduled run may wait for you or finish without that tool.

## 6.4 Tools in new projects

### What cloud threads can use

| To give threads | Do this |
|-----------------|---------|
| MCP servers | Connect them as connectors at claude.ai/customize/connectors (a repository's `.mcp.json` isn't loaded) |
| Skills | Enable them on your claude.ai account, or commit them under the repository's `.claude/` (not loaded in some cases; see below) |
| Plugins | Enable them at claude.ai/customize/plugins |
| Command-line tools and packages | Install them in the cloud environment's setup script |
| Internal APIs, private registries, tokens | Change the environment's network access and network secrets |

Prerequisite: for work that needs an MCP server, check that it shows as connected at claude.ai/customize/connectors.

### Viewing and changing a thread's connectors

Open the thread at claude.ai/code and choose **Connectors** from the **+** menu beside its message box:

- you see which connectors the thread has;
- turning one off there removes it from that thread **and saves that as your account default**, so new threads and claude.ai chats start without it until you turn it back on;
- a connector you add or reconnect reaches the thread after your next message to it.

### When repository skills aren't loaded

- Threads started before October 1, 2026: ask the coordinator to start a new one;
- A repository name starting with a dot (such as `.github`) among the thread's repositories: run the thread on your computer, or enable the skills on your claude.ai account;
- Self-hosted environments: add skills, agents, and commands to the runner image.

### Threads on your computer

Local threads use your machine's files, tools, MCP servers, and Claude Code settings (see [Chapter 9](./09-local-devices.md)).

## 6.5 Artifacts

### What they are

The Help Center defines an artifact as anything Claude makes for you that you'd put in front of someone, such as a design, a deck, a document, a dashboard, or a small interactive tool. It opens beside the conversation, and you can edit, revisit, and share it.

| Item | Details |
|------|---------|
| Plans | Free, Pro, Max, Ultra, Team, Enterprise; in Claude Code on every plan that includes it |
| Prerequisite | **Create and edit files** on in Settings (Organization settings on Team / Enterprise) |
| Templates | Docs, Slides, Design (all plans); Data (Pro and up); Sheets, Whiteboards (Pro and up, beta); Motion (Team / Enterprise, beta) |
| Visibility | Private to you at first |
| Where they're listed | claude.ai/artifacts |

### Relation to projects

- **Classic projects**: the artifacts Help Center article doesn't mention projects; the official docs don't describe how artifacts relate to classic projects.
- **New projects**: the launch post says files you add and artifacts Claude produces are collected in one place (the Library). The Claude Code artifacts docs describe an artifact as a live web page Claude Code publishes from a session to a private claude.ai URL, visible only to you until you share it from the page header.

### Key points about artifacts in Claude Code

- A single self-contained page with no backend, under a strict Content Security Policy; the rendered page must be 16 MiB or smaller.
- Can pull live data through claude.ai connectors when opened; calls use **the viewer's own account**, and viewers approve access first.
- Sharing: Team / Enterprise can share with specific people in the organization or everyone; public links are off until an Owner enables them.
- Requires a claude.ai sign-in and the Anthropic API; unavailable to organizations with CMEK, HIPAA, or Zero Data Retention.

## 6.6 Project files and output

| Output | Classic projects | New projects |
|--------|------------------|--------------|
| Reference material | Project knowledge | Context tab / `/mnt/project-files` |
| Documents | Answers in chats | Threads deliver files to the Context tab |
| Code | — | Branches and PRs |
| Web pages / visuals | Not described in the official docs | Artifacts (collected in the Library) |

## References

- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
- [Share session output as artifacts](https://code.claude.com/docs/en/artifacts) (Claude Code docs)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
