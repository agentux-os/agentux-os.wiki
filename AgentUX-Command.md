*AgentUX 0.6.6 and later.*

**AgentUX Command** is the control plane for teams: one server that sees and steers many AgentUX machines (**nodes**). Each node keeps doing the technical work itself — worktrees, agent sessions, approvals, checks, pull requests — and Command coordinates: who works on what, what waits for people, which agents are at their limits, what it costs.

```
            operators (Command console, Office view)
                              │  HTTPS
                     ┌────────▼─────────┐
                     │  AgentUX Command  │   one per organization or team
                     │ (instance cmd-…)  │
                     └──▲─────────────▲─┘
          AUXP over TLS │             │ AUXP over TLS
       (opened by node) │             │ (opened by node)
              ┌─────────┴───┐   ┌─────┴───────┐
              │ node gateway │   │ node gateway │
              │   agentuxd   │   │   agentuxd   │   workstations, servers, VMs
              │  agent CLIs  │   │  agent CLIs  │
              └──────────────┘   └──────────────┘
```

## How a node and Command talk

- The **node gateway** (`agentux-gateway.service`, `aux node gateway`) runs on each node. It **connects out** to Command over TLS — nothing listens on the node, so it works behind NAT and firewalls — and speaks the [AgentUX Protocol (AUXP)](https://github.com/agentux-os/agentux-protocol).
- It **reports**: a hello and a heartbeat every 30 s, the agent CLIs (sign-in, versions, spending, plan usage), usage limits, approvals waiting and run progress. Messages wait in order while Command is unreachable.
- It **takes commands** over a WebSocket it opens: look at a run, cancel it, answer an approval, post on a run's bus, test an agent, lift a limit, start a run, replace the agent preferences. Each one goes through the node's own [[Node Policy|Node-Policy]]: run, wait for someone at the node, or refuse.
- It reads everything through agentuxd's API. Command never touches the node's socket, database, worktrees or credentials, and there is no remote shell.

## Why not SSH

| | Gateway (AgentUX) | SSH from Command |
|---|---|---|
| Network | Outbound from the node only | Port 22 reachable on every node, and an inventory of addresses |
| What Command can do | A closed list of operations, each checked by the node's policy | Anything a shell can |
| Credentials | One revocable token per node, no shell | Keys with shell access everywhere |
| State | Live events, replayed after a disconnect | Polled |

SSH stays useful for an administrator's own access, not as the management channel.

## Several Command servers

Every Command server has its own **instance id**. Nodes join one server with a token it issued, pin its instance id, and from then on refuse answers and commands from any other — so two Command servers in one institution never take each other's nodes, even if a DNS name moves. Nodes are never discovered or joined automatically. See [[Enrolling Nodes|Enrolling-Nodes]].

## Running a Command server

On a machine with the [[Command Server profile|Profiles]]: write `/var/lib/agentux/command/command.env` (database password, public address — start from `command.env.example` in agentux-command), turn it on (`sudo AGENTUX_COMMAND_IMAGE=… agentux profile apply command`), and give it a DNS name with TLS. Set `AGENTUX_COMMAND_PUBLIC_URL` to the address nodes use. The server's API is described in the [agentux-command README](https://github.com/agentux-os/agentux-command#readme).

## The Command console

`apps/command` in [agentux-apps](https://github.com/agentux-os/agentux-apps) is the operators' fleet console: every node with its state, agents, limits, spending, runs and approvals; per node or in batches, test an agent, lift a limit, cancel a run, answer an approval or push agent preferences; enrollment tokens (with provision files for VMs) and approving or revoking nodes. Serve it on the same address as Command (behind the same reverse proxy).
