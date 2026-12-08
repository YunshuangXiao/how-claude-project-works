# Chapter 10: Sharing and Collaboration

> **Chapter guide**: Sharing is one of the clearest differences between the versions: classic projects can be shared within a Team / Enterprise organization with members and permissions; new projects belong to their creator and can't be shared. 10.1 compares them; 10.2 covers classic visibility; 10.3 covers classic members and permissions; 10.4 covers admin controls; 10.5 covers how new projects work with others; 10.6 helps teams choose.
>
> This chapter follows the official documentation as of December 2026; details may change. Where the official docs are silent, this chapter says so.

## 10.1 Comparison

| Aspect | Classic projects | New projects (beta) |
|--------|------------------|---------------------|
| Can be shared | Yes, on Team / Enterprise | **No**; a project belongs to its creator |
| Visibility | Public (whole organization) / private (invited members) | Creator only |
| Member permissions | Can view / Can edit | Not applicable |
| What's shared | The project, its knowledge, and instructions; **not your chats** | Not applicable |
| Working with a team | Share the project | Through GitHub (branches, PRs) and shared artifacts; for several people in Slack, Claude Tag |
| Free / individual plans | Can't share | Can't share |

## 10.2 Classic: visibility

| Visibility | Who can see it |
|------------|----------------|
| Public | Everyone in the organization; they find it in the **Organization** tab of Projects and can start chats in it |
| Private | Only invited members; chats, project knowledge, and artifacts are hidden from others |

- On Team / Enterprise you choose private or organization-wide when creating a project; afterward the creator can switch at any time under **General access** via the **Share** button next to the project name.
- **Chats are always separate**: even in a public project, chats stay private unless someone shares them manually.

## 10.3 Classic: members and permissions

### Adding members

- Add people one at a time by name or email, or paste a list of emails into **Add people or groups**.
- Enterprise can also add **groups** (beta), if the group's visibility settings allow project sharing.
- Added members get an email with their permission level and see the project under **Shared with you**.
- Sharing gives access to the project and its knowledge base, **not to your chats**.

### Permission levels

| Role | What it allows |
|------|----------------|
| Can view | See project contents, knowledge, and instructions, and chat in the project; can't edit |
| Can edit | Change instructions and knowledge, change member settings, add project tags (Enterprise beta), contribute actively; can open the Share menu, change roles, and remove members |
| Creator / owner | Change visibility, add members, set permissions |

Note: project tag names and values are visible to everyone in the organization, so don't put sensitive information in them.

Removed members lose access to the project and its content.

### Group sharing (Enterprise, beta)

- An admin first turns on **Share resources with this group** in the group's visibility settings.
- Access follows group membership: new members get access automatically, departing members lose it.
- Only group members who also belong to the project's organization get access; even a group spanning child organizations stays scoped to the project's own organization.
- Changes can take up to five minutes; deleting a group removes its access to shared projects.

### Sharing a chat (separate from project sharing)

- Every chat is private by default.
- Sharing creates a link to a snapshot including earlier messages and artifacts; later messages stay private unless you update the snapshot.
- Unsharing makes the chat private again and disables the link.

### Sharing while archived

Archiving keeps sharing permissions, members, and knowledge; unarchiving restores everything as it was. To revoke someone's access, remove them in the sharing settings, before or after archiving.

## 10.4 Classic: admin controls

| Control | Details |
|---------|---------|
| Turn off public projects / project sharing | Owners can turn these off for the whole organization; turning off sharing also turns off public projects |
| By role (Enterprise) | Owners can turn off sharing for specific roles |
| What users can still do | Open the Share menu but not add people or groups; still change or remove existing access |
| Effect on existing projects | Shared projects stay shared and existing members keep access; public projects become private, so people with access only through the public setting lose it; projects don't become public again when sharing is turned back on |
| Chats using connectors | If the organization turns off **Share chats that use connectors**, chats using connectors can't be shared, including every chat in a project with synced content |

## 10.5 How new projects work with others

### No sharing

The official docs are explicit: **a project belongs to one user and can't be shared with another user**; the Help Center also says new (beta) projects are private to their creator and can't be shared. A thread belongs to one project and can't be moved or copied, and two projects can't be merged.

### Acting as you

- A project uses **your own** GitHub access and connectors.
- What threads and scheduled tasks do through your GitHub identity and connectors **appears as you**: commits and PRs carry your GitHub user, and Slack messages and similar use your linked accounts.

### Ways to work with a team (named in the official docs)

| Route | Details |
|-------|---------|
| GitHub | Threads work on branches and open PRs; teammates review on GitHub |
| Shared artifacts | Artifacts from Claude Code are private at first and can be shared from the page header with specific people in the organization, everyone, or (once an Owner enables it) a public link; on Team / Enterprise you can make people Editors or Commenters |
| Claude Tag | Claude in Slack channels on Team / Enterprise: anyone in the channel can give it work, everyone sees and steers it, and it uses connections an admin set up for that channel |

The official comparison: you alone give a project its work, and it uses your own GitHub access and connectors; when several people want to give Claude work and steer it together in a Slack channel, use Claude Tag.

### Organization switches

- On Team / Enterprise, an Owner must turn on new projects (see [Chapter 0](./00-what-are-projects.md)).
- When an Owner turns off **Project coordinator**, members can still open, read, pause, archive, and delete their projects, but can't send messages or start threads; the projects' cloud scheduled tasks skip their runs.
- After new projects are turned on, members keep their classic projects and can upgrade ones they created, but **shared projects can't be upgraded**.

## 10.6 Choosing for a team

| Need | Approach supported by the official docs |
|------|----------------------------------------|
| A team shares one knowledge base and instructions, each chatting with Claude | Classic project shared with members (Team / Enterprise) |
| One person drives a long-running stream of work and delivers PRs for the team to review | New project |
| Show results to the team | Share an artifact, or go through PRs |
| Several people give Claude work and steer it together in Slack | Claude Tag |

## References

- [Project visibility and sharing](https://support.claude.com/en/articles/9519189-project-visibility-and-sharing)
- [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)
- [Use connectors to extend Claude's capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)
- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)
- [Share session output as artifacts](https://code.claude.com/docs/en/artifacts)
