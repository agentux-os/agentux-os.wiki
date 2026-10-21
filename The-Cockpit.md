The **cockpit** is AgentUX's desktop window over every coding agent. It starts at login; **Super+C** brings it up on Plasma and COSMIC. It talks to **agentuxd**, the local daemon that runs the work.

## How a run works

A **run** is one task for the agents, in one project (a git repository). agentuxd gives it its own **git worktree** on a branch `aux/<run-id>`, so your checkout is never touched, and moves it through a **pipeline**. Without an `agentux.yaml` in the project, the built-in pipeline is:

1. **Plan** — the *planner* writes a plan. You approve it (or not) in the inbox.
2. **Implement** — the *implementer* makes the change; agentuxd commits it.
3. **Gate** — the project's checks (detected lint and test commands) run; a failure goes back to Implement with the output, up to 3 times.
4. **Review** — the *reviewer*, preferably another vendor's agent, reviews the diff; requested changes go back to Implement, up to 2 rounds.
5. **Pull request** — the branch is pushed and the pull request opened (with `gh`, when the project is on GitHub).

Which agent plays each role: the project's `agentux.yaml`, else your [[Agent Preferences|Agent-Preferences]] and the agents you are signed in to.

## Views

| View | Key | What it shows |
|---|---|---|
| **Run board** | `B` | Every run as a card moving across the pipeline's steps, per project |
| **Approvals** | `I` | Everything waiting for you: plans, steps, an agent asking before a tool call, a question from an agent, a run over its budget, an agent at its usage limit |
| **Agent bus** | `M` | What the agents say to each other (and to you): messages, review requests, handoffs, questions |
| **Agents** | `G` | Every agent CLI: sign-in, version, spending, limits, with Test, Sign in, Update. See [[Agent CLIs and Sign-in\|Agent-CLIs-and-Sign-in]] |
| **Settings** | `,` | See [[Settings]] |

In the inbox, `A` approves, `D` denies, `1`–`9` picks an answer to an agent's question, `J`/`K` move.

## Starting a run

**New run** (`N`):

- **Project** — a directory inside any git repository, or **Clone a repository**: GitHub's `owner/repo` (through the GitHub CLI when you are signed in, so private repositories work) or the https/SSH URL of any Git host. Clones go to `~/src` (or the folder set in [[Settings]]).
- **Prompt** — what the agents should do.
- **Agents** — per role (plans, implements, reviews), an agent and optionally a model; **Automatic** leaves it to the project and your preferences. Agents at a usage limit say so here, with **Limit lifted**.

## Following a run

Click a run to open its panel: the steps, each session's messages and tool calls, diffs, the plan, check output, cost. From there you can send a message into a session, or post on the run's bus.

**Terminal mode** (`T`) opens a session in its vendor's own interactive TUI (Claude Code, Codex, OpenCode resume the same session), in the run's worktree. Turns the daemon would send wait meanwhile. `Ctrl+]` or `Shift+Esc` leaves it, and the session goes back to agentuxd with what you did in it. Antigravity, which cannot resume a session in its TUI, gets a shell instead.

## The penguin

`F1` asks the penguin: answers from AgentUX's own documentation, offline, and optionally from one of your agents (off by default; it sends the question, matching docs and the view you are on, never files). **What's this?** (`Shift+F1`) explains anything you point at. The guided tour is offered on first launch.

## Keys

`?` lists every key. `[`/`]` cycle projects.
