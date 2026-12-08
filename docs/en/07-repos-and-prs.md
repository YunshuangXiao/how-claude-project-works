# Chapter 7: Repositories and the PR Workflow

> **Chapter guide**: Both versions can connect to GitHub, in completely different ways: classic projects **read repository files into project knowledge** for chats to reference; new projects let threads **clone repositories, change code, and open PRs**. 7.1 compares them; 7.2 covers the classic GitHub integration; 7.3 covers what new projects need from GitHub; 7.4 follows a new-project thread from code change to merge; 7.5 covers multi-repository projects; 7.6 lists common errors.
>
> This chapter follows the official documentation as of December 2026; details may change. Where the official docs are silent, this chapter says so.

## 7.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Purpose | Let Claude **read** code | Let threads **change** code and deliver it |
| How to connect | Choose **GitHub** in project knowledge and pick files and folders | Add repositories when creating the project or in **Project settings > Environment**; threads can also add them as needed |
| What's read | Names and contents of the selected files on one branch; no commit history, PRs, or other metadata | A full clone in the thread's sandbox |
| Updates | Click **Sync** | Cloned when each thread starts |
| Capacity | Must fit in the context window | No separate limit given in the official docs (repositories are cloned into the thread's sandbox) |
| Writes back to GitHub | The docs describe reading only | Pushes branches, opens PRs, handles CI and reviews |
| Hosting | GitHub | github.com only (not GitHub Enterprise Server, GitLab, or Bitbucket) |

## 7.2 Classic: reading a repository into project knowledge

### Steps

1. Click **+** at the top right of the project knowledge section and choose **GitHub**.
2. Search your accessible repositories or paste a URL.
3. Pick specific files and folders in the file browser.
4. The selection is added to project knowledge.

Afterward you can:

- click the **Sync** icon to pull the latest version ("Sync now" updates all previously selected files and folders);
- click the **Configure files** icon to change which files and folders are included.

In a regular chat, you can also add a repository with **+** > **Add from GitHub**.

### What's synced

Per the official article, only files (names and contents) in a repository on a specific branch are synced. Commit history, PRs, and other metadata aren't retrieved.

### Capacity and advice

- You can add several repositories, but they must fit within Claude's context window.
- The official advice is to start with a small subset and skip files you don't need.

### Private repositories and access

| Situation | What to do |
|-----------|------------|
| A valid URL won't load | Usually a private repository; grant access through the GitHub App link. Admins can allow all repositories or specific ones |
| You're not an org admin | Request access; org admins get an email, and once they approve you can sync |
| The org requires SSO | Each user authorizes the Claude app under **Organization access** at github.com/settings/applications (**Grant**, or **Request** if an admin must approve); disconnecting and reconnecting doesn't fix this |
| The org has zero data retention (ZDR) for Claude Code | Can't link the GitHub App |
| You lose access to the repository | The project loses the repository preview; chat history is kept |

## 7.3 New: what GitHub needs to be set up

Most setup happens once:

1. **Connect your GitHub account**: your first visit to claude.ai/code walks you through it.
2. **Install the Claude GitHub App** and grant it the project's repositories. For an organization-owned repository, only an organization owner can complete the install; otherwise GitHub sends the owner a request, and the project can't use the repository until they approve.
3. **Authorize SSO**: if an organization enforces SAML SSO, reconnect GitHub and authorize the Claude app for that organization; until then its private repositories don't appear in the **New project** dialog or **Project settings > Environment**.

Your GitHub account also needs **push access** to the repository.

When a step is missing, the **New project** dialog and the project page name it and link to where you finish it; then click **Check again**. If a repository is still missing, open the Claude GitHub App's installation on GitHub (github.com/settings/installations for a personal account) and confirm the repository is under **Repository access**.

## 7.4 New: from code change to merge

### Default behavior

```mermaid
graph LR
    A["#nbsp;#nbsp;Thread starts#nbsp;#nbsp;"] --> B["#nbsp;#nbsp;New branch from the default branch#nbsp;#nbsp;"]
    B --> C["#nbsp;#nbsp;Change code / run tests#nbsp;#nbsp;"]
    C --> D{"#nbsp;#nbsp;Open a PR?#nbsp;#nbsp;"}
    D -->|"#nbsp;when you ask#nbsp;<br/>#nbsp;or for a concrete fix#nbsp;"| E["#nbsp;#nbsp;Open PR#nbsp;#nbsp;"]
    E --> F["#nbsp;#nbsp;Watch the PR with auto-fix#nbsp;#nbsp;"]
    F -->|"#nbsp;CI fails#nbsp;"| G["#nbsp;#nbsp;Push fixes#nbsp;#nbsp;"]
    F -->|"#nbsp;review comments#nbsp;"| H["#nbsp;#nbsp;Address comments#nbsp;#nbsp;"]
    G & H --> F
    F -->|"#nbsp;checks pass#nbsp;"| I["#nbsp;#nbsp;Tell you in the thread it's ready#nbsp;#nbsp;"]
    I --> J["#nbsp;#nbsp;You review and merge#nbsp;#nbsp;"]

    style A fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style B fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style C fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style D fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style E fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style F fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style G fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style H fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style I fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style J fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

| Step | Default |
|------|---------|
| Branch | A new branch from the repository's default branch |
| Pull request | Opened when you ask; may be opened on its own for a bug fix or another concrete change |
| After it opens | Watches the PR with auto-fix on (whether or not auto-fix is on for your other cloud sessions): pushes fixes when CI fails, addresses review comments, and replies in the thread when checks pass and the PR is ready |

To change this, say so in the task or in project instructions, such as "only open a PR when I ask" or "branch from develop".

### Tracking in Overview

| Group | Relation to the PR |
|-------|--------------------|
| Ready for review | PR open and awaiting review |
| Landing | PR queued to merge, or approved with auto-merge on |
| Resolved | Claude marks the thread done once you take the last step, such as merging its PR |

### Review and merge

- Review and merge happen on GitHub. The official docs don't say threads merge PRs on their own; the official example project instructions say "Don't merge, force-push, or change CI configuration without asking me in the thread", and it's worth stating that in your own instructions.
- Overlapping changes from several threads show up as ordinary merge conflicts.
- To keep an idle thread from waking (and using your plan) on CI or reviews, ask it in the thread to stop watching the PR.
- Deleting a project doesn't affect branches and PRs already on GitHub; a resolved thread's branch and PR also stay on GitHub until you delete them.

### Limits of cloud repositories

- Cloud threads **don't apply** permission rules, hooks, or `env` from a repository's `.claude/settings.json`, and don't load `.mcp.json` (see [Chapter 3](./03-context.md)).
- If a sandbox can't resume, the thread continues from a fresh clone and **uncommitted changes can be lost**; ask Claude to commit and push on long tasks.
- If a thread's repositories include one whose name starts with a dot (such as `.github`), the thread doesn't load repository skills, agents, or commands.

## 7.5 Multi-repository projects

| Approach | Effect |
|----------|--------|
| Add to the project | Every cloud thread clones it and loads its `CLAUDE.md` at start |
| Let threads add it as needed | That thread only; its `CLAUDE.md` isn't loaded at start; same prerequisites (GitHub App installed, push access) |

Official advice: add the one or two repositories nearly every task touches, and name the others in project instructions. For a feature spanning server, web, mobile, and desktop code, add the core repositories and let threads pull in the rest.

Typical use: one goal across many repositories (such as "bring every service up to the new lint config"), with a thread and a PR per repository, tracked in Overview.

## 7.6 Common errors (new projects)

| Message | Cause | Fix |
|---------|-------|-----|
| "Couldn't start the session — Claude doesn't have GitHub access to this project's repository" | Reported before the thread starts: the Claude GitHub App isn't installed on the repository, is suspended, or isn't linked to the GitHub account you connected | Click the button the message offers (such as **Install on GitHub** or **Select repositories**), then ask the coordinator to start a new thread for the same work |
| "Unable to access your repository" | The thread's clone failed: GitHub rejected it, the repository wasn't found under that name, or the starting branch doesn't exist | Same as above; check the branch name |
| "Unable to connect to repository" + "Claude couldn't reach GitHub..." | GitHub couldn't be reached | Wait, then ask the coordinator to start a new thread |
| "Unable to connect to repository" + "Claude couldn't access your repository or environment" | Push access is required, and the environment must still exist | Check both in **Project settings > Environment**, then retry |

## References

- [Use the GitHub integration](https://support.claude.com/en/articles/10167454-use-the-github-integration) (Claude Help Center)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects) (Claude Code docs)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
