AgentUX is a Linux distribution where coding agents from different vendors (Claude Code, Codex, OpenCode, Antigravity) work as one team, with you in charge. It is built on Fedora Atomic, comes with KDE Plasma or COSMIC, and adds a local orchestration engine (**agentuxd**), a desktop **cockpit** to follow and steer the agents, and, for teams, **AgentUX Command** to run many machines from one place.

This wiki explains how to install it, what each part does and how to use it day to day. The [project overview](https://github.com/agentux-os/agentux) has the design records; each repository's `docs/` has the technical reference.

## Start here

| | |
|---|---|
| [[Installing AgentUX\|Installing-AgentUX]] | ISOs, hardware and virtual machines, live session vs installer |
| [[Profiles]] | What this machine is for: Workstation, Agent Node, Command Server, Executive, Complete, Custom |
| [[Welcome Wizard\|Welcome-Wizard]] | The first-login setup, step by step |
| [[The Cockpit\|The-Cockpit]] | Runs, approvals, the agent bus, terminal mode, starting a run |

## Agents

| | |
|---|---|
| [[Agent CLIs and Sign-in\|Agent-CLIs-and-Sign-in]] | Which agents AgentUX runs, signing in, API keys, the Agents view |
| [[Agent Preferences\|Agent-Preferences]] | Which agent plays which role, models, fallbacks |
| [[Usage Limits and Stalled Agents\|Usage-Limits-and-Stalled-Agents]] | What happens when an agent runs out or stops responding |
| [[Settings]] | Everything you can set in the cockpit |

## Many machines

| | |
|---|---|
| [[AgentUX Command\|AgentUX-Command]] | The control plane: how nodes and Command fit together |
| [[Enrolling Nodes\|Enrolling-Nodes]] | Joining a machine to a Command server, safely |
| [[Node Policy\|Node-Policy]] | What Command may do on each machine |
| [[Provisioning Virtual Machines\|Provisioning-Virtual-Machines]] | Fleets of VMs that come up already configured |
| [[Headless Nodes\|Headless-Nodes]] | Servers without a desktop |

## The system

| | |
|---|---|
| [[Updates and Rollback\|Updates-and-Rollback]] | Release channels, upgrading, going back |
| [[The Atomic System\|The-Atomic-System]] | Why AgentUX is image-based, `/var/home`, installing software |
| [[aux Command Reference\|aux-Command-Reference]] | The `aux` command line |
| [[Troubleshooting]] | Known problems and fixes |
| [[Screenshots]] | AgentUX on Plasma and COSMIC |

## Versions

Pages say which release a feature arrived in. AgentUX Command, node enrollment and provisioning arrive with **AgentUX 0.6.6** (agentux-core 0.4.9, agentux-desktop 0.5.10); everything else is in **0.6.5**.

## For contributors

Each component has its own wiki, on how it is built and how to change it:

| Wiki | What it covers |
|---|---|
| [agentux-core](https://github.com/agentux-os/agentux-core/wiki) | agentuxd, `aux`, pipelines, harnesses, the node gateway, provisioning |
| [agentux-desktop](https://github.com/agentux-os/agentux-desktop/wiki) | The cockpit, the welcome wizard, `agentux-setup`, the COSMIC and Plasma bundles |
| [agentux-command](https://github.com/agentux-os/agentux-command/wiki) | The Command server: API, enrollment, node commands, deployment |
| [agentux-protocol](https://github.com/agentux-os/agentux-protocol/wiki) | AUXP: messages, errors, node policy, what is implemented |
| [agentux-apps](https://github.com/agentux-os/agentux-apps/wiki) | The Command console and AgentUX Office |

Elsewhere: [agentuxos.org](https://agentuxos.org) for downloads, [`latest.json`](https://download.agentuxos.org/latest.json) for the current release.
