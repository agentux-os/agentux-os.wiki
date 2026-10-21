*AgentUX 0.6.6 and later.*

Each machine decides what [[AgentUX Command|AgentUX-Command]] may do on it, in **`/etc/agentux/node-policy.yaml`** — a system file, so only whoever administers the machine can change it. Every command method is:

- **`allow`** — runs at once;
- **`confirm`** — waits for someone at the machine to **Accept** or **Reject** it (cockpit **Settings → Remote control**, or `aux node confirm`);
- **`deny`** — refused.

Methods the policy does not know are refused. There is no method that runs a shell command or carries credentials.

## Defaults

| Method | Default | What it does |
|---|---|---|
| `run.snapshot` | allow | Look at a run |
| `harness.list`, `harness.test` | allow | List the agents, test one |
| `run.cancel` | allow | Cancel a run |
| `request.resolve` | allow | Approve or deny a pending approval, or answer a question |
| `bus.post` | allow | Post a message on a run's agent bus |
| `limits.clear` | allow | Say an agent's usage limit is lifted |
| `run.pause`, `run.resume` | allow | Not implemented by agentuxd yet |
| `run.start` | **confirm** | Start a run on the project for a repository (cloned into `~/src` if missing), with chosen agents and models |
| `preferences.set` | **confirm** | Replace the agent preferences |

Starting runs and changing preferences change code or behavior, so by default a person at the machine agrees first. Everything else follows from work the machine already does.

## Changing it

```yaml
# /etc/agentux/node-policy.yaml
commands:
  run.start: allow          # a build server that takes work unattended
  preferences.set: deny     # preferences are managed here only
```

`aux node status` shows the policy in force. A [[provision file|Provisioning-Virtual-Machines]] can set it for new machines.

## What Command sees when a command is held or refused

A held command answers `-32010` (*awaiting local confirmation*), a refused one `-32011` (*denied by policy*), and the node reports a `command.denied` event; when someone accepts or rejects a held command, a `command.completed` event reports the outcome. A command sent again with the same `commandId` gets the same answer, so retries never run twice.
