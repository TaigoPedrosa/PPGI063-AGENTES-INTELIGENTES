# Ch. 6 · Planning and multi-agent workflows

Ad hoc prompting is risky once a system grows: the agent may change things nobody asked for, and its behavior gets harder to predict. This chapter adds structure in two ways. **Plan mode** separates thinking from doing, which leads to spec-driven development. **Several Claude Code instances in parallel** split independent work between agents. The examples use HookHub, the hook marketplace app built in [Chapter 2](02-the-gist-of-claude-code.md), but the principles apply to any agentic system.

**Main topics**

- Plan mode: a read-only phase that produces a plan or a spec.
- The planning workflow: research, plan, review, approve, execute.
- Spec-driven development and why a persisted spec helps.
- Refining the HookHub spec through feedback.
- Which tasks can run in parallel and which must run in sequence.
- Two agents improving HookHub at the same time, and the limits of that setup.

## Plan mode

Plan mode is turned on with **Shift + Tab** or the `/plan` command. The [official documentation](https://code.claude.com/docs/en/common-workflows#how-to-use-plan-mode) gives a short overview.

In plan mode, Claude Code is limited to **read-only** operations:

| Can | Cannot |
|---|---|
| Read files and analyze the code | Edit, create or delete files |
| Call MCP servers and search docs | Make Git commits |
| Design the solution | Install packages or run anything with side effects |

Its job in this mode is to research the problem and write a plan or a spec. No code changes are allowed until a person has reviewed and approved that plan. The author compares this to how a senior engineer works: first gather context, requirements and business constraints, then plan, and only then execute.

```mermaid
flowchart TD
    A["1 · Research and<br/>analyze the code"] --> B["2 · Write a plan<br/>or spec"]
    B --> C["3 · Human review<br/>and adjustments"]
    C -->|"changes"| B
    C -->|"approved"| D["4 · Leave plan mode<br/>and implement"]
```

Separating strategy from execution makes the work more consistent and safer, especially in large or complex codebases.

## Spec-driven development

Instead of implementing right away, you spend time defining the business problem, what is being solved and how it will be solved. A good spec:

- **scopes the problem** for the model and sets clear boundaries,
- **reduces hallucinations**, and
- **prevents side effects**, such as changes to unrelated files or regressions elsewhere.

A common practice is to export the plan to a **Markdown file**. The file can be shared, reviewed together and reused for the whole project. Committed to the repository or kept in `.claude/`, it becomes **persistent project memory**: it guides Claude during implementation and gives subagents the same reference. The author notes this can shorten overall implementation time, especially when combined with subagents (Chapter 7).

## Example: the HookHub spec

In plan mode, the prompt asks for a detailed spec of a web app called HookHub that should:

- display the available Claude Code hooks,
- render them as cards,
- link each card to its GitHub repository, and
- support filtering by hook event type.

Claude makes a task list, gathers information and writes the spec, without writing any code. The first version needs work, and it is refined through feedback:

| First spec | After feedback |
|---|---|
| Featured hooks in a carousel | All hook cards on the home page |
| Only a few hook event types | More event types, including ones triggered after code generation |

When the spec is final, it is exported to a `.md` file. In the book, the author interrupts the implementation that had already started and asks Claude to "dump the spec into a .md file".

## Agents in parallel: what can run together?

Claude Code can run as several instances in the same project, each one an agent, so that more work gets done in less time. This is the simplest form of a multi-agent system.

Several agents on the same branch are like several developers on the same branch: each can read and write the whole codebase. That makes collaboration possible, but tasks must be assigned with care to avoid conflicts.

| Independent: can run in parallel | Dependent: run in sequence |
|---|---|
| Unrelated bug fixes | A full-stack feature where the frontend calls an endpoint the backend is still building |
| Separate UI pages | Any task that needs the result of another |
| Independent components of a library | |

When dependent tasks run in parallel, the frontend agent may call an API that does not exist yet. It then writes mocks or makes assumptions that do not match the final API. Telling independent tasks from sequential ones is the key skill. The engineer's role changes: less direct implementation, more coordination and review of what the agents produce.

## Example: HookCard and Hero at the same time

The starting point is HookHub with a basic hero section and hook cards in a simple layout, with no visual polish. Two parts of the page can be improved separately, so each one goes to a different terminal:

```text
Terminal 1 · claude
Improve the visual design of the HookCard component.
Modify only: src/components/HookCard.tsx
Do not modify other files.

Terminal 2 · claude
Redesign the hero section.
Modify only: src/components/Hero.tsx
Do not modify HookCard.tsx.
```

This works because the two components live in **different files**. If they were in the same file, the edits would conflict. Splitting components into separate files is good practice anyway (easier to maintain, read and test), and it matters even more with agents.

When both agents finish, review and commit:

```bash
git status
git diff
git add .
git commit -m "Refine HookCard and Hero using parallel Claude Code agents"
```

The author points out a limit: several agents on the same branch is **fragile**. If they touch the same files or make incompatible changes, conflicts appear. In real projects, the standard is to isolate each agent on its own branch or **Git worktree**: its own working folder, its own branch and its own copy of the code, merged later in a controlled way. The book covers this in Chapter 10.

## Summary

Plan mode makes Claude Code research and plan before touching any code. A reviewed spec, saved as Markdown, becomes project memory that keeps the implementation and any subagents on track. With that structure in place, independent tasks can be split across agents running in parallel, as long as each one works on its own files. For real work, each agent should also get its own branch or worktree.

Source: Eden Marco, *Agentic Coding with Claude Code* (Packt, 2026), chapter 6, and the group's seminar slides.
