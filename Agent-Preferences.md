Which agent plays which role in a run is decided in this order:

1. **New run → Agents**, for that run.
2. The project's **`agentux.yaml`** (`roles:`), when the project has one.
3. Your **agent preferences**, below, for projects without one.
4. Otherwise the defaults (Claude Code plans and implements, Codex reviews), each replaced by an agent you can use when it is not.

An agent **you can use** is installed, not known to be signed out, and not at a [[usage limit|Usage-Limits-and-Stalled-Agents]]. The reviewer prefers a different agent than the implementer.

## Your preferences

Set them in **Settings → Agents** in the cockpit, or edit `~/.config/agentux/agents.yaml` (`aux preferences` shows it; `aux preferences --set file.yaml` replaces it). They apply to the next run, without restarting anything.

```yaml
order: [opencode, claude-code]   # most preferred first; the others follow
roles:                           # for projects without agentux.yaml
  planner:
    harness: claude-code
    model: opus
fallback: [opencode]             # who takes a role whose agent is at a limit
idle_minutes: 10                 # give up on a turn with no sign of life
tool_minutes: 60                 # the same while a command runs
notifications: true              # desktop notifications
```

| Setting | Meaning |
|---|---|
| `order` | The order automatic picks and fallbacks try agents in |
| `roles.<role>.harness` / `.model` | Your choice for the built-in roles (`planner`, `implementer`, `reviewer`) |
| `fallback` | Agents that take a role while its agent is at a limit; unset: any agent you can use, in your order; `[]`: wait for the limit to reset |
| `idle_minutes`, `tool_minutes` | When a [[stalled agent|Usage-Limits-and-Stalled-Agents]] is given up on |
| `notifications` | Desktop notifications for limits, takeovers and runs that wait or go on |

## In a project: `agentux.yaml`

A project can pin its own roles and fallbacks:

```yaml
roles:
  implementer:
    harness: antigravity
    fallback: [opencode, claude-code]   # [] = wait for the limit instead
```

The full pipeline format is in agentux-core's [`docs/api.md`](https://github.com/agentux-os/agentux-core/blob/main/docs/api.md) and ADR 0005.

## Models

A role's model is passed to its agent when the agent supports choosing one (for example `opus`, `sonnet`, `gpt-5-codex`, `gemini-2.5-pro`). A model chosen for one agent is dropped when another agent takes the role.
