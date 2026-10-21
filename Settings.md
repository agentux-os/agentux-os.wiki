**Settings** (`,` in the cockpit) holds everything you can set:

| Section | What |
|---|---|
| **Agents** | Your [[Agent Preferences\|Agent-Preferences]]: order, agent and model per role, what happens at a usage limit, when a stopped agent is given up on, notifications |
| **API keys** | Anthropic, OpenAI, Google Gemini, OpenRouter keys, kept in the desktop's secret service and handed to the agents that read them. See [[Agent CLIs and Sign-in\|Agent-CLIs-and-Sign-in]] |
| **Projects** | Where **Clone a repository** puts repositories (`~/src` by default; `~/…` or an absolute path) |
| **Appearance & help** | Theme, the penguin helper, and whether the penguin also asks one of your agents |
| **Git & SSH** | Opens Welcome & setup for your Git identity, SSH key and GitHub sign-in |
| **Remote control** | This machine's link to [[AgentUX Command\|AgentUX-Command]]: where it reports, and the commands from Command waiting for you to **Accept** or **Reject** (AgentUX 0.6.6) |
| **About** | The cockpit's version and the agentuxd it is connected to |

Agent preferences live in `~/.config/agentux/agents.yaml` (shared with `aux preferences`); the clone folder, theme and penguin settings in the cockpit's own storage.
