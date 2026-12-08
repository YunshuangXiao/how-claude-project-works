# Chapter 8: Scheduled Tasks

> **Chapter guide**: Scheduled tasks let Claude work on a schedule while you're away. Both classic projects (mainly in Cowork) and new projects can have scheduled tasks, but they run differently: in classic projects each run is a Cowork session; in new projects each run is a thread in the project, backed by a Claude Code cloud scheduled task. 8.1 compares them; 8.2 covers classic projects; 8.3 covers new projects; 8.4 covers triggers, limits, and usage; 8.5 gives advice.
>
> This chapter follows the official documentation as of December 2026. Claude Code cloud scheduled tasks (formerly routines) are in research preview, and details may change.

## 8.1 Comparison

| Aspect | Classic projects (Cowork) | New projects (beta) |
|--------|---------------------------|---------------------|
| Underlying feature | Cowork scheduled tasks | Claude Code cloud scheduled tasks (formerly routines) |
| What a run is | Its own Cowork session | A thread in the project (a new one, or continuing an existing one) |
| How to create | Describe the task and cadence in the project, or create one under Scheduled | Ask Claude in the project conversation; your first project's Setup recommendations may suggest some |
| Where to see them | **Scheduled** in the sidebar, or claude.ai/scheduled-task | The **Scheduled tasks** view in the project's Overview pane |
| Where they run | Cloud by default; a task with a local folder needs your computer on | Cloud (Anthropic-managed or your organization's self-hosted environment) |
| What they can use | Connectors, skills, and plugins set up in Cowork | The project's repositories, cloud environment, connectors, plus a thread's standing context |
| Triggers | Cadence (hourly / daily / weekly / weekdays / manual) | Schedule, one-off, API, GitHub events |
| Plans | All paid plans | Pro, Max, Ultra, Team, Enterprise |

## 8.2 Scheduled tasks in classic projects

### What they are

Claude saves your prompt as the task's instructions and runs it at the cadence you choose. **Each run is its own Cowork session**, and you review results when they're ready. Classic projects in Cowork can have **project-specific scheduled tasks**. The official docs don't say how a run uses the project's instructions and context.

Tasks can use the connectors, skills, and plugins you set up in Cowork, but not accounts linked in Personal Finance.

### Creating one

| Method | Steps |
|--------|-------|
| Describe it in a conversation (new unified experience) | Say the task and cadence, such as "Every Monday at 9 AM, summarize last week's messages in my team's Slack channels"; answer Claude's questions, check the name, schedule, and instructions, then click **Schedule** |
| Create with Claude (Cowork) | **Scheduled** in the sidebar > **New task** > **Create with Claude**; Claude asks questions, proposes a name, schedule, and task; click **Schedule** |
| Set up manually (Cowork) | In the Create scheduled task dialog, enter a name, prompt, approval mode, frequency, optional model, and optional folder; click **Save** |

Cadence options: hourly, daily, weekly, weekdays, or manual (on demand).

### Local or cloud

```
Did you pick a folder when creating the task?
    ├─ Yes → "Require this computer" turns on
    │        Runs only while the computer is awake and Claude Desktop is open
    │        (only for organizations with Computer access on)
    └─ No  → Runs remotely, even while the computer sleeps or Claude Desktop is closed
```

On Pro, Max, Ultra, and Team / Enterprise with Cowork in the cloud on, local tasks you created earlier **move to the cloud automatically**.

### Approvals

If a connector tool is set to **Always ask**, or your organization requires approval, a run may wait for your answer or finish without that tool. When your organization requires approval, you can't allow the tool for all scheduled runs.

### Managing

Under **Scheduled** in the sidebar or at claude.ai/scheduled-task you can:

- see every task and its upcoming and past runs;
- edit instructions, cadence, or approval mode;
- pause, resume, delete, or run a task now.

### When migrating to the new version

When existing Pro / Max / Ultra projects migrate to the new version, **their scheduled tasks move with them**; nothing is lost.

## 8.3 Scheduled tasks in new projects

### What they are

When you ask for scheduled work in a new project, Claude creates a **Claude Code cloud scheduled task**. Its runs appear in the project as **threads**, and it shows in the Overview pane's **Scheduled tasks** view (select it from the **+** after the pane's tabs). Scheduled tasks you create outside a project keep running on their own.

A cloud scheduled task is itself a saved Claude Code configuration: a prompt, one or more repositories, and a set of connectors, packaged once and run automatically.

### Creating one

- Say it in the project conversation, such as "Every weekday at 9 AM, check for dependency updates and open a PR if there's a security advisory."
- After you create your first project, Claude's first turn may post **Setup recommendations** that include scheduled tasks to create, all on by default; click **Update setup** to create them.

### What happens in a run

```
Trigger (schedule / one-off / API / GitHub event)
    ↓
A thread starts (or an existing thread continues)
    ↓
The thread loads standing context: project instructions, project memory, repositories and CLAUDE.md,
cloud environment, connectors
    ↓
Runs autonomously as a full Claude Code cloud session: runs commands, uses skills, calls connectors
    ↓
Output: PRs, files, a report back to the project conversation
```

Details:

- **Permission mode**: you don't pick one when creating the task. A run that continues a thread keeps the mode that thread is in (a thread starts in auto mode when available). If approval is needed, the prompt waits inside the thread for your answer.
- **MCP**: a scheduled task in a project **doesn't use** a repository's `.mcp.json`; add the MCP server as a claude.ai connector.
- **Skills**: whether skills committed to a repository load follows the rules for new-project threads (see [Chapter 3](./03-context.md)).
- **Identity**: scheduled tasks belong to your individual claude.ai account and aren't shared. What they do through your GitHub identity and connectors **appears as you**: commits and PRs carry your GitHub user, and Slack messages and similar use your linked accounts.

### How project state affects scheduled tasks

| Project state | Scheduled tasks |
|---------------|-----------------|
| Normal | Run on their triggers |
| Paused | Blocked until you resume |
| Archived | Don't run |
| Deleted | The project's scheduled tasks are turned off |
| Organization turns off Project coordinator | Runs are skipped |
| Organization turns off the scheduled tasks toggle | Existing tasks stop; no new ones can be created |

### Managing

Besides asking Claude in the project, you can manage the underlying cloud scheduled task directly:

- Web: claude.ai/code/routines (or **Scheduled** in the desktop app's Code tab sidebar). The detail page shows repositories, connectors, prompt, schedule, API tokens, GitHub triggers, and past runs; you can **Run now**, toggle it off, edit, or delete.
- CLI: `/schedule list`, `/schedule update`, `/schedule run`; you can also ask "why did my nightly review do nothing this morning?" and Claude reads the run logs to explain.

Run outcomes in History: **Succeeded** (the session ended normally; it doesn't prove the goal was met, so open the run), **Failed** (the session didn't finish normally), **Cancelled** (the run didn't fail, and its session was archived).

## 8.4 Triggers, limits, and usage (new projects)

### Triggers

One scheduled task can combine several triggers:

| Trigger | Description |
|---------|-------------|
| Schedule | Presets such as hourly, daily, weekly, or a custom cron (at most once per hour). Presets use your local time zone; a bare five-field cron is in UTC. Runs exactly on the hour may start a few minutes late, so pick something like 9:07 |
| One-off | Runs once at a set time, then turns itself off and shows **Completed**; the CLI accepts natural language, such as `/schedule tomorrow at 9am, ...` |
| API | An HTTP POST with a bearer token to the task's own endpoint starts a run and returns a session URL; good for alerting and deploy pipelines |
| GitHub event | Pull request, release, and issue events, with filters; needs the Claude GitHub App on the repository; each event starts its own session |

### Run limits (separate from subscription usage)

| Action | Limit | Counted for |
|--------|-------|-------------|
| Scheduled runs (including one-off) | 100 per hour | Your account (over the limit, runs wait) |
| Run now + API fires + re-arming a one-off task | 30 per hour | Each task |
| Run now + re-arming a one-off task | 100 per hour | Your account |
| API fires | 100 per hour | Your account |
| GitHub events | Per-task and per-account hourly caps; extra events are dropped | — |

### Subscription usage

- Scheduled tasks draw on your subscription like interactive sessions.
- At your usage limit: with usage credits on, runs continue on metered overage; otherwise new runs are rejected until the window resets.
- While your subscription is paused, scheduled tasks are on hold; turn them back on after it's active again.
- In a new project, a scheduled task is one of the things that wakes an idle project; an idle project uses nothing on its own.

## 8.5 Advice

1. **Pick repeatable tasks with clear outcomes**: unattended work like "triage issues every night" or "check weekly whether docs drifted from the API".
2. **Keep the scope narrow**: what a task can reach depends on its repositories, the environment's network access, and its connectors; give it only what it needs.
3. **Run it once by hand first**: use **Run now** (new) or a manual run (classic) to check the result before trusting the schedule.
4. **Avoid the top of the hour** (new): on-the-hour runs can start late; pick a time like 9:07.
5. **Read the run, not just its status**: Succeeded only means the session ended normally; open the run to see whether the work got done.
6. **Be careful with local resources** (classic): a task with a folder runs only while the computer is on and Claude Desktop is open.
7. **Remember it acts as you**: commits and messages go out under your identity, so say in the prompt which actions need your confirmation.

## References

- [Schedule recurring tasks in Claude Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork)
- [Organize your tasks with projects in Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork)
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines) (Claude Code docs)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)
