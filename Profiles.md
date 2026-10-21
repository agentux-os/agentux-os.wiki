Every AgentUX machine runs the same signed image. Its **profile** says what the machine is for, and decides which services it runs and which setup steps follow. You choose it in the first step of the [[Welcome Wizard|Welcome-Wizard]] (or in a [[provision file|Provisioning-Virtual-Machines]]), and you can change it later.

Choosing a profile records an intent; the system applies it (`agentux-profile-apply.service`). Nothing is downloaded for it.

## The profiles

### Workstation — your own computer, with your coding agents

Coding agents work on your projects on this computer, and the cockpit lets you follow them, approve their plans and step in.

- **For:** a developer's desktop or laptop.
- **Runs here:** agentuxd (runs, worktrees, approvals), the agent CLIs, the cockpit and your developer tools.
- **With other machines:** works on its own. It can also report to an [[AgentUX Command|AgentUX-Command]] server, so a team sees it and can send it work.
- **Setup that follows:** connect to Command (optional), agents, tools, Git and SSH.

### Agent Node — a worker that runs agents for others

Runs coding agents without a desktop. Work arrives from AgentUX Command, or from someone using `aux` over SSH.

- **For:** servers and virtual machines that add agent capacity to a team.
- **Runs here:** agentuxd, the agent CLIs and the **node gateway**, which reports to Command and takes its commands.
- **With other machines:** it connects **out** to its Command server; no port is opened on the node. It does what Command asks within its own [[Node Policy|Node-Policy]], and credentials never leave it.
- **Setup that follows:** connect to Command (recommended), agents, Git and SSH. See [[Headless Nodes|Headless-Nodes]].

### Command Server — the control center for many machines

Coordinates an organization's nodes and workstations: missions, approvals, policies, costs and health in one place. It runs no agents itself.

- **For:** one server per organization or team, reachable by its nodes.
- **Runs here:** AgentUX Command and its services (PostgreSQL, Temporal, NATS, object storage) as containers. They stay off until configured, so nothing listens by accident.
- **With other machines:** nodes join it with enrollment tokens it issues; operators send them work from here or from the Office view.
- **Setup that follows:** what to configure, in order (configuration, image, DNS name and TLS, node tokens).

### Executive — the overview for people who lead

The Office view of an organization: missions, who works on what, approvals waiting and spending, from a Command server.

- **For:** team leads and managers who follow and approve work without running agents.
- **Runs here:** the AgentUX Office client only; nothing runs or is stored here.

### Complete — everything on one machine

Workstation, Agent Node, Command Server and Office together, the local node reporting to the Command server on the same machine. For trying AgentUX end to end, demos or a one-person setup.

### Custom — pick the capabilities yourself

No role for now; add capabilities later with `agentux profile`.

## From the command line

```sh
agentux profile show
agentux profile plan node                 # what a profile would apply
sudo agentux profile apply node
sudo agentux profile apply custom --components node,desktop
```

The applied state is in `/var/lib/agentux/profile.json`.
