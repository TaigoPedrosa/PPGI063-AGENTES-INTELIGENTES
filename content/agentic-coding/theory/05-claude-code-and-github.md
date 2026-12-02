# Ch. 5 · Automating your workflow with Claude Code and GitHub

How to take Claude Code out of the terminal and into the repository. Once the Claude GitHub App is installed, Claude can be tagged in issues and pull request comments, and it can review every new pull request on its own. GitHub Actions runs the automation. The chapter installs the integration on IceBreaker, an open-source repository, asks Claude to fix an issue, catches a wrong fix in review, and shows how a `CLAUDE.md` file leads to a correct one.

**Main topics**

- GitHub Actions: workflows triggered by repository events.
- Prerequisites: the GitHub CLI, authentication and admin access.
- Installing the Claude GitHub App and choosing the workflows.
- The installation pull request and how the token is kept secret.
- Tagging `@claude` on an issue: to-do list, branch and pull request.
- Why a missing `CLAUDE.md` led to a breaking change, and how adding one fixed it.

## GitHub Actions in one paragraph

GitHub Actions is GitHub's serverless workflow platform, usually used for CI/CD. A workflow runs **in response to an event**, such as a new comment on an issue or a newly opened pull request. Workflows are YAML files under `.github/workflows/` that say which events trigger them and which commands run. In this integration, the workflows run the Claude Code CLI and SDK. Anthropic uses the same setup in its own open-source repositories to handle issues.

## Prerequisites and installation

Two conditions must hold before starting:

- You need **admin access** to the repository, because installing the app and adding workflows requires it.
- Claude Code must be opened in a folder that is **already a Git repository connected to GitHub**. Otherwise the installation fails. The fix is to reopen Claude Code in the right folder and run the setup again.

The GitHub CLI (`gh`) must be installed and authenticated. The book uses macOS with Homebrew. On Linux or Windows, follow [cli.github.com](https://cli.github.com/).

```bash
brew install gh        # install the GitHub CLI (macOS)
gh --help              # check that it is available
gh auth login          # choose HTTPS and log in through the browser
```

Then, inside Claude Code, type `/git` to find the `/install-github-app` command. The setup has four steps:

```mermaid
flowchart LR
    A["1 · Install the<br/>Claude GitHub App<br/>on the repository"] --> B["2 · Choose the<br/>workflows"]
    B --> C["3 · Choose the<br/>authentication"]
    C --> D["4 · Authorize<br/>Claude opens a PR<br/>with the workflows"]
```

The two workflows offered are:

| Workflow | What it does |
|---|---|
| **Tag Claude** | Lets you mention `@claude` in issues and pull request comments; the mention runs a workflow. |
| **Claude Code Review** | Reviews every new pull request automatically. |

Someone has to pay for the tokens Claude uses, so you pick an authentication method. A **long-lived token** tied to a Claude subscription fits small to medium use. An **Anthropic API key** fits large-scale or high-frequency workflows that would exceed subscription limits.

## The installation pull request and security

After authorization, Claude opens a pull request that adds two YAML files under `.github/workflows/`: `claude.yml` and `claude-code-review.yml`. A simplified excerpt of the first one:

```yaml
name: Claude Code

on:
  issue_comment:
    types: [created]

jobs:
  claude:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run Claude Code
        id: claude
        uses: anthropics/claude-code-action@beta
        with:
          claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

The full file also listens to pull request review comments, reviews and newly opened issues, and runs only when the text contains `@claude`. It can be customized further: the model, the tools Claude may use, and more.

Three security points:

- **Secret**: the token is stored as a GitHub Actions secret, created automatically during setup. It never appears in the YAML.
- **Access**: only people with the right access to the repository can trigger the workflow.
- **Powers**: when tagged, Claude can create branches, commits and comments.

A curious detail: the review workflow already runs on this installation pull request. Claude reads the two files it has just added, checks them for security and quality, and approves them. After the merge, the repository has a `.github/workflows/` folder that did not exist before.

## `@claude` on an issue

The example issue in IceBreaker asks to rename `linkedin_username` to `linkedin_url`, because the variable holds a LinkedIn URL, not a username. The comment `@claude, can you fix this` starts the flow:

```mermaid
flowchart LR
    A["1 · The comment<br/>triggers a<br/>GitHub Action"] --> B["2 · Claude posts<br/>a to-do list<br/>on the issue"]
    B --> C["3 · First item:<br/>read CLAUDE.md"]
    C --> D["4 · Creates a<br/>claude/issue-&lt;n&gt;<br/>branch and edits"]
    D --> E["5 · A PR is opened and<br/>Claude Code Review<br/>reviews it"]
```

The Actions log streams the raw JSON of every tool call. It is useful for deep debugging, but hard to read. The issue itself is a better place to follow the work: Claude keeps a to-do list there and checks items off as it goes.

Claude always works on a **new branch** (`claude/issue-<number>`), never on `main`. You decide whether to review, change or merge the result. The same idea lets several Claude instances run in parallel, each on its own branch, which leads to Git worktrees later in the book.

## A wrong fix, then a right one

The first attempt looks fine in the pull request description, but the diff shows a problem. Claude renamed the `linkedInUrl` key in the request sent to a **third-party API**. That API expects the payload with specific field names, so the change breaks the contract and the code fails. The pull request should not be accepted.

The repository had no `CLAUDE.md`, on purpose, to make the point: agents make mistakes, and their changes must be reviewed, not accepted blindly. A `CLAUDE.md` gives Claude the stack, the structure and the conventions of the project. This is context engineering, as in [Chapter 1](01-context-engineering.md).

The fix:

1. Run `/init` locally to generate `CLAUDE.md`, review it, then commit and push it. Committed, the file is versioned, shared with the team, and available to Claude in GitHub Actions.
2. Tag Claude again on the issue, this time with a hint: the change belongs in the `ice_break_with` function.
3. The new branch renames the variable in the function definition and at the call site, and leaves the external API contract alone. The logic is correct.
4. When the pull request is opened, the review workflow runs, produces a checklist of findings and approves.

The author admits the experiment is slightly biased by the hint. Still, the difference shows the effect of giving the agent proper context. The review system is configurable: linters, tests or custom checks can be added to it.

## Summary

The GitHub integration turns Claude Code into a teammate that answers issues and reviews pull requests through GitHub Actions. It always works on its own branch and keeps its credentials in secrets, so you keep full control over what gets merged. The chapter's main lesson is that automation does not replace review: without repository context, Claude made a change that looked reasonable and broke an external contract. With a committed `CLAUDE.md`, the same request produced a correct change.

Source: Eden Marco, *Agentic Coding with Claude Code* (Packt, 2026), chapter 5, and the group's seminar slides.
