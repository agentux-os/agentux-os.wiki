`aux` is AgentUX's command line (from agentux-core). It talks to agentuxd over its local socket. `aux --help` and `aux <command> --help` list every option.

## Runs

| Command | What it does |
|---|---|
| `aux run [DIR] -p "PROMPT" [--title T] [-w]` | Start a run in a project; `-w` follows it |
| `aux run … --agent ROLE=HARNESS --model ROLE=MODEL` | Choose agents and models per role (repeatable) |
| `aux ps [-a] [--json]` | Active runs and approvals waiting (`-a`: finished too) |
| `aux watch RUN` | Follow a run's events and bus until it ends |
| `aux approve ID [-m NOTE]` / `aux deny ID` | Answer an approval |
| `aux answer ID TEXT…` | Answer an agent's question |
| `aux cancel RUN` | Cancel a run (its worktree and branch stay) |
| `aux bus RUN [--post TO TEXT…]` | A run's agent bus, or post on it |
| `aux say SESSION TEXT…` | Message a live agent session |
| `aux attach SESSION [--shell]` | Open a session in its vendor's TUI here (`Ctrl+]` detaches) |
| `aux validate [PATH]` | Check an `agentux.yaml` |

## Agents

| Command | What it does |
|---|---|
| `aux agents [--json]` | The agent CLIs: installed, signed in, version, spending, plan usage, limits |
| `aux test HARNESS [--model M]` | Send an agent a short prompt to see that it answers |
| `aux limits` | Usage limits in force |
| `aux limits clear HARNESS [--model M]` | Say a limit was lifted (waiting runs go on) |
| `aux preferences [--json]` | Show the [[agent preferences\|Agent-Preferences]] |
| `aux preferences --set FILE` | Replace them (YAML or JSON; `-` for stdin) |

## AgentUX Command *(0.6.6)*

| Command | What it does |
|---|---|
| `aux node enroll URL [--node-id NAME]` | Join a Command server with an enrollment token (asked for, or `$AGENTUX_NODE_TOKEN`) |
| `aux node status` | Where this node reports, pinned instance, and its [[Node Policy\|Node-Policy]] |
| `aux node gateway` | Run the gateway in the foreground (normally `agentux-gateway.service`) |
| `aux node pending` / `confirm ID` / `reject ID` | Commands from Command waiting for someone here |
| `aux node leave` | Forget the Command server |

## Provisioning *(0.6.6, as root)*

| Command | What it does |
|---|---|
| `aux provision apply FILE [--dry-run]` | Set the machine up from a [[provision file\|Provisioning-Virtual-Machines]] |
| `aux provision auto` | Find a provision file and apply it, once (first boot) |

## Other tools

- `agentux profile show|plan|apply|seed` — the machine's [[profile|Profiles]].
- `agentux-version` — the AgentUX release this system runs.
- `agentux-setup` — the backend of Welcome & setup (installs, sign-in, keys); see its `--help`.
