# Chapter 0: What Are Projects?

> **Chapter guide**: Claude currently has two kinds of "projects": **classic projects** and the **new version of projects (beta)**. They share a name but work very differently. 0.1 compares them at a glance; 0.2 covers classic projects; 0.3 covers new projects; 0.4 explains how to choose and how the two relate. How new projects work is covered in depth in [Chapter 2](./02-overview.md).
>
> This chapter follows the official documentation as of December 2026. New projects are still in beta, and details may change.

## 0.1 The two kinds of projects at a glance

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| In one sentence | A self-contained workspace with its own chat history and knowledge base | One ongoing conversation where Claude splits work into parallel threads |
| Unit of work | Several independent chats | One coordinating conversation plus threads |
| Who does the work | You go back and forth with Claude in each chat | Claude, as Project coordinator, starts threads that run in the cloud or on your computer |
| Shared context | Project knowledge (uploaded files), project instructions, project memory | Project instructions, project memory, repositories / files / cloud environment |
| Typical output | Answers in the chat | Branches, pull requests (PRs), files |
| After you close your laptop | Cowork scheduled tasks run in the cloud by default and keep running while your computer sleeps; chats themselves aren't covered by the docs | Cloud threads keep running |
| Sharing | Shareable with organization members on Team / Enterprise | Belongs to its creator only; can't be shared |
| Plans | All users, including free (free accounts: up to 5) | Pro, Max, Ultra, Team, Enterprise (beta, rolling out) |
| Where | claude.ai chat, Cowork | claude.ai/code, the desktop app's Code tab, Claude mobile apps; can also be created from chat and Cowork |

## 0.2 Classic projects

### What they are

A classic project is a **self-contained workspace** with its own chat history and knowledge base. You upload documents, provide context, and have focused chats with Claude inside it.

Projects are available to all users. Free users can create up to five projects.

### Core concepts

| Concept | Description |
|---------|-------------|
| **Project knowledge** | The knowledge base on the right of the project page. Upload documents, text, or code snippets; Claude uses them as context in every chat in the project |
| **Project instructions** | Instructions that apply to every chat in the project, such as "use a more formal tone" or "answer from the perspective of a specific role or industry" |
| **Memory** | On by default on eligible plans. Each project has its own memory, separate from other projects; Claude can also use account memory alongside it |
| **Chats** | Chats in a project **don't share context** with each other unless the information is in project knowledge |

To isolate a project completely, turn off **Use account memory** under Memory on the project page. You can also turn memory off for a single chat before sending its first message.

### Project knowledge and RAG

Limits for files in project knowledge:

- Up to 30 MB per file.
- Unlimited number of files, but total content must fit in Claude's context window (see RAG below for paid plans).
- Supported documents: PDF, DOCX, CSV, TXT, HTML, ODT, RTF, EPUB, JSON, XLSX (XLSX requires code execution and file creation to be on); images: JPEG, PNG, GIF, WebP.
- Project files are text-extraction only (except multimodal PDFs).

**Expanding capacity with RAG** (paid plans only: Pro, Max, Ultra, Team, Enterprise):

- When project knowledge nears the context limit, Claude automatically switches to retrieval augmented generation (RAG) mode, with no setup; the interface shows an indicator.
- In RAG mode, Claude uses a project knowledge search tool to retrieve only the most relevant content instead of loading every file at once, expanding capacity by up to 10x.
- If knowledge drops back below the threshold, Claude can switch back to context-based processing.
- Tips: upload complete material, use clear file names, group related documents, and name specific documents in your questions.

### Create and manage

1. **Create**: open **Projects** in the left sidebar (or go to claude.ai/projects), click **+ New Project** at the top right, and enter a name and description (Claude can't see either). On Team / Enterprise you can choose private or organization-wide visibility; Enterprise organizations that require project tags must set them.
2. **Add knowledge**: click **+** on the right of the project page to upload files or add text.
3. **Set instructions**: click **Set project instructions**, write them, and save.
4. **Pin**: use the **…** menu on the Projects page or the pin icon inside the project; pinned projects show in the left sidebar.
5. **Move chats in**: choose **Add to project** from the **…** menu next to a chat's name, or move / remove it from the chat's dropdown menu.
6. **Archive**: from the project's **…** menu. Archived projects move to the archived tab at the bottom of the list; their chats remain accessible, and sharing and knowledge are kept. You can unarchive at any time.
7. **Delete**: archived projects can't be deleted; unarchive first, then delete from the **…** menu and confirm.

### Collaboration and sharing (Team and Enterprise only)

**Visibility:**

- **Public**: everyone in the organization can find and use the project in the **Organization** tab of Projects.
- **Private**: only invited members can view and use it.
- The creator can switch at any time under General access via the **Share** button next to the project name.
- Even in a public project, **chats stay private by default** unless someone shares them manually.

**Ways to share:**

- Add people one at a time by name or email, or paste a list of emails; Enterprise can also share with groups (beta; an admin must first allow sharing for the group).
- Added members get an email notification and see the project under **Shared with you**.
- Sharing gives access to the project and its knowledge base, **not to your chats**.

**Permission levels:**

| Permission | What it allows |
|------------|----------------|
| Can view | See project contents, knowledge, and instructions, and chat in the project; can't edit |
| Can edit | Change instructions and knowledge, manage members (add, change roles, remove), add project tags (Enterprise beta) |
| Creator | Change visibility, add members, set permissions |

**Admin controls:**

- Owners can turn off public projects and project sharing for the whole organization; Enterprise can also turn sharing off per role. Turning off sharing also turns off public projects.
- After that, users can't add new people, but existing shares stay. Public projects become private, so people who had access only through the public setting lose it, and projects don't become public again when sharing is turned back on.

## 0.3 New projects (beta)

### What they are

In the new version, **a project is one conversation**: send work whenever it comes to mind, and Claude, acting as **Project coordinator**, splits it into parallel **threads**. Each thread is a separate session that runs in the cloud by default and keeps going after you close your laptop; a task that needs something on your machine can run its thread on your computer instead. Claude tells you what's done and what's waiting on you.

Every thread starts with the project's instructions; cloud threads also start with its files, repositories, and memory. The project's **Context** tab collects the files you add and the files threads produce.

```mermaid
graph LR
    You["#nbsp;#nbsp;You#nbsp;#nbsp;"] --> Coord["#nbsp;#nbsp;Project conversation#nbsp;#nbsp;<br/>#nbsp;#nbsp;Project coordinator#nbsp;#nbsp;"]
    Coord --> T1["#nbsp;#nbsp;Thread 1#nbsp;#nbsp;"]
    Coord --> T2["#nbsp;#nbsp;Thread 2#nbsp;#nbsp;"]
    Coord --> T3["#nbsp;#nbsp;Thread 3#nbsp;#nbsp;"]
    T1 & T2 & T3 -->|"#nbsp;report back#nbsp;"| Coord
    T1 -->|"#nbsp;branch / PR#nbsp;"| GH["#nbsp;#nbsp;GitHub#nbsp;#nbsp;"]
    T2 -->|"#nbsp;files#nbsp;"| Ctx["#nbsp;#nbsp;Context#nbsp;#nbsp;"]

    style You fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Coord fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T1 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T2 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style T3 fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style GH fill:#f6f8fa,stroke:#57606a,color:#1f2328
    style Ctx fill:#f6f8fa,stroke:#57606a,color:#1f2328
    linkStyle default fill:none,stroke:#57606a,stroke-width:1.5px
```

### What they're good for

New projects suit work with a long-running goal that keeps producing tasks, such as:

- One goal across many repositories ("bring every service up to the new lint config").
- An area you keep feeding (bugs, errors, and review requests for one service).
- A build or migration bigger than one session.
- Work that isn't code (repeatedly analyzing a set of contracts or tickets).

For a single task that fits in one session, work where every task needs your machine, or a task that only repeats on a schedule, a regular session, a local session, or a scheduled task fits better.

### Availability and setup

- **Pro, Max, Ultra**: rolling out as a beta in chat, Cowork, and Claude Code. If you don't see **Projects** in the sidebar, join the waitlist (claude.com/form/projects).
- **Team, Enterprise**: Owners decide whether to turn it on (Cloud sessions, Chat and Cowork unified, then Project coordinator). Once on, a **Project coordinator** toggle appears when you click **New project** in chat or Cowork; turning it off creates a classic project. Organizations with HIPAA, Zero Data Retention, customer-managed keys, or some custom data retention settings can't use it; Enterprise Lite seats aren't supported.
- **For code work**: the code is on github.com, your GitHub account has push access, and the Claude GitHub App is installed on the repository.

### Ways to create one

- **From scratch**: in **Projects** at claude.ai/code or the desktop app's Code tab, click **New project**, enter a name, an optional goal (What do you want to work on?), and optional context (GitHub repositories, files, folders, Google Drive folders), keep **Project coordinator** on, and create it.
- **From an existing cloud session** (Pro / Max / Ultra): choose **Continue in project** in the session's sidebar menu to start a new project or join an existing one.
- **Move a chat or session in**: choose **Move to project** from a chat's or cloud session's menu, and it continues as a thread in the project (rolling out gradually on Pro and Max).

### Migrating and upgrading existing projects

- **Pro, Max, Ultra**: existing projects for some users are being migrated to the new version. Nothing is lost or deleted: instructions, files, full chat history, and scheduled tasks all move over. If you used a project in the last 30 days, you get an email before it's migrated. Other projects stay classic for now and will move as the rollout widens.
- **Team, Enterprise**: existing projects stay classic unless their creator upgrades them. An upgrade creates a new project (with copies of the original's instructions, files, and memory; `UPGRADE-NOTES.md` lists anything skipped) and archives the original, which can be restored. Shared or archived projects, and some projects with scheduled tasks or local folders, can't be upgraded.

### Usage

New projects draw on your plan like any other Claude use. Running several threads at once, the coordinator reading thread reports, and threads woken by CI or reviews on a watched PR all use your plan, so a project uses it faster than a single session.

### Key limitations

- Available only at claude.ai/code, in the desktop app, and in the Claude mobile apps; not in the terminal CLI or IDE extensions.
- A project belongs to its creator and **can't be shared** with other members.
- A thread belongs to one project and can't be moved or copied to another; two projects can't be merged.

For how it all works (standing context, where threads run, the PR workflow, the Overview pane, controlling usage), see [Chapter 2: How Claude Projects Work — Overview](./02-overview.md).

## 0.4 How to choose

| Your need | Recommendation |
|-----------|----------------|
| Repeated questions and writing over a set of material, with the same background in every chat | Classic project |
| Sharing one knowledge base and set of instructions with teammates | Classic project (Team / Enterprise) |
| A free account | Classic project |
| A long-running goal that keeps producing tasks, handled in parallel and delivered as PRs or files | New project |
| Handing off work, walking away, and coming back to results | New project |
| One task that fits in a single session | A regular chat or a single cloud session |

The two can coexist: on Team / Enterprise, classic projects stay in the same list as new ones after the new version is turned on, keep working, and can be upgraded one at a time by their creator; on Pro / Max / Ultra, existing projects move to the new version as the rollout expands (see 0.3).

## References

- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects) (Claude Help Center)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [Upload files to Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects) (Claude Code docs)
- [Turn on the new version of projects for your Team or Enterprise organization](https://support.claude.com/en/articles/18672918)
