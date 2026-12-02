# Ch. 10 · Using Claude Code Desktop

How to move from one agent working in sequence to several agents working at the same time. The Claude desktop app has a **Code** tab that runs Claude Code with a graphical interface, locally or in Anthropic's cloud. Locally, each agent works in its own **Git worktree**. In the cloud, background agents clone the repository and work on their own branches. The chapter builds three HookHub features in parallel, merges them into one branch, and then starts a new feature from a phone.

**Main topics**

- The Code tab in Claude Desktop and its two working modes: local worktree and cloud.
- Git worktrees: several branches of the same repository checked out at once.
- Three features in parallel: a local agent, a cloud agent and a research chat.
- Merging the branches through a temporary integration branch, and testing before pushing.
- Claude Code on mobile, fully in the cloud.
- When parallel agents are counterproductive.

## The Code tab and its two modes

The desktop app's **Code** tab uses the same engine and configuration as the CLI (`CLAUDE.md`, MCP servers, hooks). Development work and ordinary chat now live in the same app, and the integration brings cloud background agents out of the box.

| | Local worktree | Cloud (Claude Code on the web) |
|---|---|---|
| **Where it runs** | On your machine | In containers on Anthropic's infrastructure |
| **What you give it** | A folder, usually a Git repository | Access to your GitHub repositories |
| **How it isolates work** | One Git worktree per task | Each instance clones the repository and works on its own branch |
| **What it can do** | Edit, run and commit locally | Clone, edit, commit and open pull requests, like any developer on the project |
| **Scale** | Limited by your machine | As many instances as you provision and pay for |

## Git worktrees

```mermaid
flowchart TD
    R[("Repository<br/>project/hookhub")] --- M["hookhub/<br/>original checkout"]
    R --- W1["vigilant-feistel/<br/>worktree, its own branch"]
    R --- W2["zealous-jemison/<br/>worktree, its own branch"]
    W1 --> A1["Agent 1<br/>animations"]
    W2 --> A2["Agent 2<br/>hooks.json update"]
```

A worktree is a separate directory linked to the same repository but checked out to a different branch. You get several branches active at once without cloning the repository again and without stashing or switching branches. Claude Code follows the same steps every time:

1. It creates a worktree with a new branch (with an auto-generated name such as `vigilant-feistel`).
2. All edits happen inside that directory.
3. Commits go to the worktree's branch.
4. The original branch (`project/hookhub`) stays untouched.
5. If the result is good, you merge it. If not, you delete the worktree and the branch and nothing is left behind.

Each worktree folder looks like a full copy of the project, but each one is on a separate branch. This is the isolation that [Chapter 6](06-planning-and-multi-agent-workflows.md) said was missing when several agents shared one branch.

## Three features at the same time

With the workspace pointing at the book's repository (`project/hookhub` branch), Claude Code first runs HookHub locally: it finds `package.json`, runs `npm install` and `npm run dev`, and picks port 3001 because 3000 is busy. Then three tasks start at once:

| Task | Where | Result |
|---|---|---|
| Find Claude Code hook repositories with many GitHub stars | A separate **Claude chat** used for research | A list of repository links |
| "Add animations to the application" | **Local** session, worktree `vigilant-feistel` | Animations across the site |
| "Add to the project/hookhub branch a much cooler hero, make it anthropic style" | **Cloud** background agent | A new branch, `claude/anthropic-hero-design-<id>` |

When the research finishes, its links go into a third local session (worktree `zealous-jemison`), which adds them to `hooks.json`. Each change is reviewed and approved before it is applied.

One detail matters: the cloud agent first checked out `main` instead of `project/hookhub`. Working from the wrong base would cause inconsistencies at merge time. It corrected itself with `git checkout origin/project/hookhub`, but the lesson is to **state the starting branch in the prompt**.

## Merging the parallel branches

Committing inside a worktree puts the commit on that worktree's branch, not on `project/hookhub`. After pushing, the repository has three new branches: `vigilant-feistel`, `zealous-jemison` and the hero design branch. To bring them together, a single prompt (*merge all the commits here to branch project/hookhub*) hands the job to Claude Code:

```mermaid
flowchart LR
    H["claude/anthropic-<br/>hero-design"] --> T["project/hookhub-merge<br/>temporary integration<br/>branch, new worktree"]
    V["vigilant-feistel<br/>animations"] --> T
    Z["zealous-jemison<br/>hooks.json"] --> T
    T -->|"test locally<br/>then push"| P["project/hookhub"]
```

1. Claude creates another worktree and a **temporary integration branch**, `project/hookhub-merge`, instead of merging straight into the target.
2. It merges the hero branch first. A conflict appears in the global CSS file; Claude proposes a fix and it is approved.
3. It merges `vigilant-feistel`, then `zealous-jemison`.
4. When Claude asks to push, **do not approve yet**: run the merged project first. `npm run dev` fails (`npm` not found); Claude loads `.zshrc`, runs `npm install`, and the server starts on port 3002.
5. The result combines all three features: the new hero (grid background, banner, statistics), the longer repository list and animations across the site. Only then is the push approved.

The target branch ends with one merge commit per feature, each one built by a different Claude Code instance, two local and one remote. The author's conclusion: you scale yourself as a developer by delegating features in parallel, even in areas such as frontend where your own experience is limited.

## Claude Code on mobile

The same flow starts from the Claude mobile app. Nothing runs on the phone: the repository is cloned, branched and committed **in the cloud**. Asked to switch to `project/hookhub` and add an Anthropic-style footer, Claude creates `footer.tsx`, adds it to `page.tsx`, commits and opens a pull request.

Two points to watch:

- The pull request targeted `main` and had to be retargeted to `project/hookhub` on GitHub.
- The default cloud environment has **no MCP servers, custom hooks or output styles**. They must be configured separately.

A `git fetch`, `git pull` and `npm run dev` locally confirm the new footer. The interface changes, but the method stays the same: state the intent, let Claude reason over the repository, review and iterate.

## When parallel agents are counterproductive

| Situation | Why it backfires |
|---|---|
| **Tightly coupled features** | Agents editing the same files, or needing each other's output, cause conflicts or overwrite each other. |
| **Shared state and ordering** | Migrations, config files, shared types and route files create hidden dependencies. Resolving the collisions costs more than the time saved. |
| **Small tasks** | Each session has to load context, read the code and plan. A two-minute task takes longer once you split, review and merge it. |
| **High coordination cost** | If you need very detailed specs just to keep agents out of each other's way, the gain is gone. |
| **Exploratory work** | When the approach is still unclear, parallel agents multiply the uncertainty. One focused session works better. |

The rule of thumb: parallel agents work best on **independent, well-scoped tasks that touch different parts of the code**. When in doubt, start in sequence and parallelize only after confirming the tasks do not interact. Before parallelizing, check that:

- each task works on its own files or components,
- each agent's prompt names the correct starting branch,
- the merged result is tested before pushing to the target branch, and
- worktree directories are cleaned up after merging.

## In the seminar

The group reproduced the chapter in Claude Desktop. The local session ran HookHub with "run locally the nextjs app", and the research ran in a separate chat. To use the cloud agent, the book's repository ([emarco177/claude-code-crash-course](https://github.com/emarco177/claude-code-crash-course)) had to be **forked** first, so that the agent had a repository of the group's own to push to. Then the agent was asked to attach the fork to the session, create `project/hookhub` from `main`, build the hero, and push it. As in the book, the final step merged the branches with "merge all the commits here to branch project/hookhub".

## Summary

Claude Code Desktop puts local and cloud agents side by side. Locally, Git worktrees give each agent its own directory and branch, so features grow in parallel without touching the original branch. In the cloud, background agents clone the repository and open pull requests on their own. You then have to bring the work together: merge through an integration branch, resolve the conflicts, test, and only then push. The same flow works from a phone. Parallelism pays off only when tasks are independent, so starting in sequence is still the safe default.

Source: Eden Marco, *Agentic Coding with Claude Code* (Packt, 2026), chapter 10, and the group's seminar notebook.
