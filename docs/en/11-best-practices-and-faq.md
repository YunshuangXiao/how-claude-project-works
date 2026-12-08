# Chapter 11: Best Practices and FAQ

> **Chapter guide**: This chapter gathers the official advice, limits, and troubleshooting from earlier chapters for quick reference. 11.1 covers best practices for classic projects; 11.2 covers best practices for new projects; 11.3 is the FAQ; 11.4 summarizes limits. Each item names the chapter it comes from; details and official links are there.
>
> This chapter follows the official documentation as of December 2026. It includes only advice backed by the official sources; questions they don't answer are marked as such.

## 11.1 Best practices for classic projects

| Advice | Why | Chapter |
|--------|-----|---------|
| Put what Claude needs to know in instructions or knowledge | Claude can't see the project's name or description | 3 |
| Save conclusions to project knowledge | Chats in a project don't share context | 3 |
| Organize material for RAG | Upload complete material, use clear file names, group related documents, name documents in questions | 3 |
| Start small with GitHub content | Pick a small subset and skip unneeded files to stay within the context window | 7 |
| Turn off account memory for isolation | Turn off **Use account memory** under Memory on the project page | 4 |
| Keep sensitive data out of project tags | Tag names and values are visible to the whole organization | 10 |
| Remove members to revoke access | Archiving doesn't revoke sharing | 10 |

## 11.2 Best practices for new projects

### Before you start

1. **Check that a project fits**: the work has a goal that outlasts one session and keeps producing tasks. One task: a cloud session; every task needs your machine: a local session or agent view; a task that only repeats on a schedule: a scheduled task; several people in Slack: Claude Tag. (Chapter 0)
2. **Check prerequisites**: plan, GitHub (github.com, push access, Claude GitHub App, SSO authorization), the environment's network and tools, and connectors showing as connected. (Chapters 6, 7)

### Your first batch

The official first-batch steps:

1. **Write project instructions first**: what the project is for; where the work happens (repositories, starting branch, PR naming); how a thread checks its work; what to do when something is missing; what needs your go-ahead. (Chapter 3)
2. **Send one small task**: when it finishes, open the thread to see how it reports back and what it did on its branch.
3. **Check model and effort**: under **Threads** in **Project settings > General**.
4. **Start tight, then loosen**: ask Claude to propose threads first and run only a few at a time; drop those limits once a few threads come back the way you want.

### Day to day

| Advice | Why | Chapter |
|--------|-----|---------|
| Add only core repositories | Name the others in instructions; threads add them as needed | 3, 7 |
| Put rules in the right place | Project-wide rules → instructions; one repository's rules → `CLAUDE.md`; decisions and pitfalls along the way → project memory | 3, 4 |
| Ask Claude to remember corrections | Later cloud threads start with them | 4 |
| Put rules that must be exact in instructions | Preferences given in conversation are conventions, not enforced settings | 4, 5 |
| Approve inside the thread | Telling the coordinator to proceed doesn't reach a waiting thread | 5 |
| Commit and push on long tasks | Uncommitted changes can be lost if a sandbox can't resume | 1 |
| Say "ask before merging" | The official example instructions ask before merging, force-pushing, or changing CI | 3, 7 |
| Upload files if that's all you need locally | No need for a local thread | 9 |

### Controlling usage

| Practice | Chapter |
|----------|---------|
| Check per-thread usage in **Project settings > Usage** | 2 |
| Start a fresh thread for new work once a thread has been idle past the cache lifetime | 2, 5 |
| Use a smaller model or lower effort where the largest model isn't needed | 2, 5 |
| Ask the coordinator to run fewer threads at once and answer small questions itself | 2, 5 |
| Ask a thread to stop watching its PR when you don't need it | 2, 7 |
| Turn off **Continue threads automatically when usage limits reset** if you don't want automatic continuation | 5 |

## 11.3 FAQ

### General

**Q: Can I use classic and new projects at the same time?**
Yes. On Team / Enterprise, classic projects stay and keep working after new projects are turned on; on Pro / Max / Ultra, existing projects move to the new version as the rollout expands. When creating a project in chat or Cowork, turning off the **Project coordinator** toggle creates a classic project. (Chapter 0)

**Q: Will my classic projects be migrated automatically?**
Pro / Max / Ultra: migration has started for some users; nothing is lost (instructions, files, full chat history, scheduled tasks), and you get an email first if you used the project in the last 30 days. Team / Enterprise: projects stay classic unless the creator upgrades them; shared or archived projects, and some with scheduled tasks or local folders, can't be upgraded. (Chapter 0)

**Q: Can free users use projects?**
Classic projects, up to five. New projects need Pro, Max, Ultra, Team, or Enterprise. (Chapter 0)

### Classic

**Q: How much can project knowledge hold?**
30 MB per file; unlimited files, but total content must fit in the context window. On paid plans it switches to RAG near the limit, expanding capacity by up to about 10x. (Chapter 3)

**Q: Why doesn't Claude in chat B know what we said in chat A?**
Chats in a project don't share context unless the information is in project knowledge; memory and in-project chat search may also help. (Chapters 3, 4)

**Q: Can members of a shared project see my chats?**
No. Sharing covers the project and its knowledge; chats are private by default and shared separately. (Chapter 10)

### New

**Q: A thread has been quiet for a while. Is it stuck?**
Usually it's still working: Claude doesn't post every step, and a new thread provisions its environment first. Open the thread; if it's waiting on a permission prompt, answer it there. (Chapter 5)

**Q: I told the coordinator to proceed. Why is the thread still waiting?**
Approvals happen inside the thread. (Chapter 5)

**Q: I changed the project instructions. Do running threads pick it up?**
No, only new threads do. (Chapter 3)

**Q: Why don't my repository's `.mcp.json`, hooks, or permission rules work?**
Cloud threads don't load `.mcp.json` or apply hooks, permission rules, and `env` from `.claude/settings.json`. Use claude.ai connectors for MCP; run the thread on your computer when you need hooks or permission rules. (Chapters 3, 6, 9)

**Q: Threads keep forgetting earlier decisions.**
Check that memory is on in your claude.ai settings; when it's off, Claude can't read or save project memory. Turn it on, restart Claude, and start a new thread. Also, threads on your computer don't load project memory. (Chapter 4)

**Q: Several threads guessed wrong or stopped with "blocked".**
Usually one gap in the setup. Ask the coordinator to list each open thread's task, assumptions, what it couldn't reach, and what it's waiting on; deal with threads built on wrong assumptions; fix the gap in instructions or the environment; send one thread to check. (Chapter 5)

**Q: Can I share a project with a colleague?**
No. Work with your team through GitHub PRs and shared artifacts; for several people in Slack, use Claude Tag. (Chapter 10)

**Q: Can I use projects in the terminal CLI or VS Code?**
No. Only at claude.ai/code, in the desktop app, and in the Claude mobile apps. (Chapter 2)

**Q: Does work continue after I close my laptop?**
Cloud threads do; a thread on your computer pauses while it sleeps and stops if the desktop app or `claude remote-control` quits. (Chapter 9)

**Q: Why does a scheduled task show Succeeded but nothing happened?**
Succeeded only means the session ended normally, not that the goal was met; open the run, or ask with `/schedule`. (Chapter 8)

### Not answered by the official docs

The official sources used in this repository don't clearly answer these; check the product or later official docs:

- How artifacts relate to classic projects;
- Whether classic projects can be paused;
- How a Cowork project's scheduled tasks use the project's instructions and context when they run;
- What happens when several threads in a new project write the same project file at once;
- In classic projects, whether edits to instructions or knowledge reach existing chats;
- How new-project memory relates to account memory;
- What classic project chats do after you leave (apart from Cowork scheduled tasks).

## 11.4 Limits

### Classic projects

- Free users: up to five projects.
- Project knowledge: 30 MB per file; total limited by the context window (RAG on paid plans).
- Sharing: Team / Enterprise only.
- Classic projects aren't available in Claude Code.
- Archived projects can't be deleted until unarchived.

### New projects

- Beta; rolling out on Pro / Max / Ultra; Team / Enterprise need an Owner to turn it on; some organizations (HIPAA, ZDR, CMEK, some custom data retention, or using Claude through a third-party provider such as Amazon Bedrock) and Enterprise Lite seats can't use it.
- Only at claude.ai/code, in the desktop app, and in the Claude mobile apps; not in the terminal CLI or IDE extensions, nor through Amazon Bedrock, Google Cloud, or Microsoft Foundry.
- Code must be on github.com.
- A project belongs to one user and can't be shared; threads can't be moved or copied; projects can't be merged.
- A session you started yourself locally can't be added to a project directly.
- Uncommitted changes can be lost if a cloud sandbox can't resume.
- Project instructions up to 16,000 characters; uploads of 1,000 files and 2 GB at a time, 480 MB per file, up to 10 folders.
- Cloud scheduled tasks: custom cron at most hourly; 100 scheduled runs per hour per account, among other limits.

## References

This chapter summarizes earlier chapters; see each chapter's references for official links. Main sources:

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [Use Claude's chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
