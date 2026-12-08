# Chapter 5: Threads and the Coordinator

> **Chapter guide**: The biggest change in new projects is moving from "you and Claude going back and forth" to "Claude coordinating several threads that work for you". This chapter explains that mechanism: 5.1 compares the unit of work in each version; 5.2 covers the coordinator's role and routing; 5.3 covers a thread's lifecycle; 5.4 covers states, what needs you, and notifications; 5.5 covers tuning how Claude coordinates; 5.6 covers models, effort, and context; 5.7 covers troubleshooting.
>
> This chapter follows the official documentation as of December 2026; details may change.

## 5.1 Unit of work in each version

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Unit of work | Chats | One project conversation plus threads |
| Who decides how | You: you start and drive each chat | The coordinator: answers in place, starts a thread, or hands work to an existing thread |
| Parallelism | You open several chats yourself | Several threads run in parallel |
| What it can do | Answers in the chat, using the connectors you turn on | Each thread is a full Claude Code session: reads and edits code, runs commands, opens PRs, produces files |
| After you leave | Not stated in the docs (Cowork scheduled tasks run in the cloud by default) | Cloud threads keep running |
| Where results are | In each chat | Full results stay in the thread; the coordinator reports in the project conversation; files go to the Context tab |

Classic projects have no coordinator or threads: each chat is independent, and chats share background through project knowledge, instructions, and memory (see [Chapter 3](./03-context.md) and [Chapter 4](./04-memory.md)). The rest of this chapter is about new projects.

## 5.2 The Project coordinator

### Role

The project conversation is one long-running session where Claude acts as the Project coordinator. It:

- takes everything you send: tasks, bug reports, stack traces, updates, loose thoughts;
- decides where each message goes;
- keeps track of every thread it started;
- relays what threads report, telling you what's done and what's waiting on you.

The coordinator sees what threads **report back**, not every step they take.

### Routing

```
Your message
  ├─ Quick question          → usually answered in the project conversation
  ├─ New work                → a new thread, or a thread already working in that area (it tells you which)
  ├─ Several unrelated tasks → separate threads
  └─ Follow-up on existing work → reaches a thread when the coordinator matches it to that thread
```

Each new thread shows up in the project conversation; click it to open the thread.

### Proposing vs. starting

Sometimes the coordinator proposes threads instead of starting them, in a **Suggested threads** list: click the arrow on a suggestion to start it; when several are listed, a button under the list starts all of them.

On your first project, the coordinator's first turn may also post **Setup recommendations**: repositories to add and scheduled tasks to create, all on by default. Turn off the ones you don't want and click **Update setup**.

### How the coordinator remembers

The coordinator **doesn't read its full history**. It works from recent messages, recent threads, and project memory. Anything it should remember long-term should go into project memory (see Chapter 4).

## 5.3 A thread's lifecycle

```mermaid
graph LR
    A["#nbsp;#nbsp;Coordinator starts a thread#nbsp;#nbsp;"] --> B["#nbsp;#nbsp;Provision#nbsp;#nbsp;<br/>#nbsp;#nbsp;cloud environment + clone repos#nbsp;#nbsp;"]
    B --> C["#nbsp;#nbsp;Load standing context#nbsp;#nbsp;"]
    C --> D["#nbsp;#nbsp;Do the task#nbsp;#nbsp;"]
    D -->|"#nbsp;needs approval#nbsp;"| W["#nbsp;#nbsp;Wait for your answer in the thread#nbsp;#nbsp;"]
    W --> D
    D --> E["#nbsp;#nbsp;Deliver#nbsp;#nbsp;<br/>#nbsp;#nbsp;PR / files#nbsp;#nbsp;"]
    E --> F["#nbsp;#nbsp;Report to the coordinator#nbsp;#nbsp;"]
    F -->|"#nbsp;watching a PR#nbsp;"| G["#nbsp;#nbsp;Woken by CI failures or review comments#nbsp;#nbsp;"]
    G --> D
    F --> H["#nbsp;#nbsp;Resolved#nbsp;#nbsp;"]

    style A fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style B fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style C fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style D fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style W fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style E fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style F fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style G fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style H fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

| Stage | Description |
|-------|-------------|
| Created | By the coordinator, or by you from a suggestion list; a chat or cloud session can also become a thread via **Move to project** |
| Provisioning | A new cloud thread provisions its cloud environment first, so its first update takes a moment |
| Starting context | Project instructions, the memory index, repositories and `CLAUDE.md`, connectors, cloud environment (see Chapter 3) |
| Working | Runs in auto mode when available, so most tool calls don't ask you; a thread can still split work with subagents, loops, and workflows |
| Delivering | Code changes go through branches and PRs (see [Chapter 7](./07-repos-and-prs.md)); documents go to the Context tab |
| Reporting | Reports back to the project conversation when done |
| Watching | A thread with a PR watches it and wakes on CI failures or review comments |
| Ending | Becomes Resolved when you mark it, when Claude marks it after you take the last step, or after a week of inactivity; can be reopened |

### How threads relate to each other

- Each thread has **its own context window** and can't see other threads' conversations.
- Each cloud thread has its own branch and copy of the repository; overlapping changes to the same code show up as ordinary merge conflicts.
- A thread belongs to one project and can't be moved or copied to another.
- If you delete a thread, the project conversation and other threads keep what Claude already read from it.

## 5.4 States, what needs you, and notifications

### Thread groups in the Overview pane

| Group | Meaning | What you do |
|-------|---------|-------------|
| Ready for review | PR open and awaiting review | Review the PR |
| Waiting on you | Needs your reply or approval, or failed | Open the thread and handle it |
| Working | Still running | Nothing |
| Landing | PR queued to merge, or approved with auto-merge on | Nothing |
| Idle | Finished, not waiting on anything | Mark done if appropriate |
| Resolved | Marked done | Nothing |

### What can need you

| Item | Where it appears | How to handle |
|------|------------------|---------------|
| Permission prompt | Inside the thread | **Answer it in the thread**; telling the coordinator to proceed doesn't reach it |
| A thread's question or decision | Inside the thread, and under Waiting on you | Reply in the thread's message box |
| Suggested threads | Project conversation | Click to start |
| Setup recommendations | Project conversation | Choose, then **Update setup** |
| Local folder approval | An **Allow Claude to work in a folder on your computer** card in the project conversation | Pick a folder and click **Allow once** (see [Chapter 9](./09-local-devices.md)) |
| PR ready for review | Ready for review | Review and merge on GitHub |

### Taking direct control of a thread

Click a thread in the project conversation, or its row in the Threads tab, to open it in the Overview pane. From there you can:

- read Claude's messages and see what the thread is working on;
- write in the thread's **own message box**, which goes straight to that thread (a follow-up in the project conversation reaches it only when the coordinator matches it);
- answer a pending permission prompt;
- interrupt it with **Stop**, which replaces the send button while the thread is working.

### Notifications

- **Desktop app**: by default, a notification appears when Claude posts in the conversation, a thread hits an error, or a thread needs your input; none appears while you're viewing the project. Choose **Notifications** in the project's sidebar menu to also get one each time a thread finishes a turn, or to turn them off for a project.
- **Browser**: check the dot on the Overview pane button, shown when a thread is waiting on you.
- **Phone**: check on and steer threads from the Claude mobile app.

## 5.5 Tuning how Claude coordinates

Tell the coordinator in plain language. Official examples:

| You want | You can say |
|----------|-------------|
| Review first | "Propose threads and wait for my go-ahead before starting them" |
| Hands-off | "Start these now without asking me to confirm" |
| Limit parallelism | "Run at most two threads at a time" |
| Reuse threads | "Reuse an existing thread for follow-ups in the same area" |
| Fewer messages | "Post shorter updates" / "Only post when something finishes or is blocked" |
| Status roll-up | "Give me a status update on every thread" |
| Save usage | "Do this task with a smaller model" |
| Control PRs | "Don't open a pull request until I've seen the plan" |
| Investigate only | "Tell me what's wrong in these repositories and don't fix anything yet" |
| No thread | "Answer that here instead of starting a thread" |

Claude saves preferences like these to project memory on its own, and later cloud threads follow them. They are **conventions, not enforced settings**: "at most two threads" isn't a hard cap. Put rules you want worded exactly and applied from the first thread in project instructions.

## 5.6 Models, effort, and context

In **Project settings > General**:

| Setting | Controls |
|---------|----------|
| Coordinator | The model for Claude in the project conversation |
| Threads | The model and effort level for new threads |

- To use a different model for one task, ask for it in the task; for a running thread, use that thread's model picker.
- Threads compact automatically. A thread that fills its context window shows "Claude ran out of context on this turn"; if the message says it continues in a fresh session it carries on, otherwise ask the coordinator to start a new thread for the remaining work.
- Once a thread has been idle past the cache lifetime, a fresh thread for new work uses less (an idle thread re-reads its whole conversation on a follow-up).

## 5.7 Troubleshooting

| Symptom | Cause and fix |
|---------|---------------|
| A thread looks stuck | Claude doesn't post every step, and a new thread provisions its environment first. Open the thread; if it's waiting on a permission prompt, answer it there |
| Several threads guessed wrong, worked around missing access, or stopped with "blocked" | Usually one gap in the project's setup. Ask the coordinator to list each open thread's task, assumptions, what it couldn't reach, and what it's waiting on; resolve or redirect threads built on wrong assumptions; fix the gap in instructions or the environment; send one thread before resending the rest |
| "Claude's replies aren't getting through" banner | Click **Restart Claude** on it, or restart in **Project settings > Advanced**; a reply in progress is lost, threads aren't affected |
| A thread hit the usage limit | By default it continues when the limit resets; turn off **Continue threads automatically when usage limits reset** in **Project settings > General** to stop that |
| "Reached the turn limit" | The thread hit the cap set by `CLAUDE_CODE_MAX_TURNS`; send another message, or raise or remove the variable |

## References

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
