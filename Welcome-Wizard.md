**Welcome to AgentUX** opens at your first login (after COSMIC's own first-login setup, on COSMIC). Every step can be skipped and revisited; reopen it any time from the app menu (**Welcome to AgentUX**), the cockpit's sidebar (**Welcome & setup**) or `agentux-cockpit --welcome`. Keys: `Alt+←`/`Alt+→` between steps.

The steps depend on the [[profile|Profiles]] you choose first.

## 1. Profile

*What is this machine for?* Each profile explains what it does, who it is for, what runs on the machine, how it works with your other machines and what it needs. Moving on records your choice.

## 2. Command

For the roles that use [[AgentUX Command|AgentUX-Command]]:

- **Workstation / Agent Node / Complete — connect this machine.** Enter the Command server's address and the **enrollment token** your administrator issued for this machine. The machine checks it reached the server that issued the token before sending it, then talks to that server only. A Workstation may stay on its own. *(AgentUX 0.6.6)* See [[Enrolling Nodes|Enrolling-Nodes]].
- **Command Server — what to set up**, in order: the configuration file, turning the services on, a DNS name with TLS, and tokens for the nodes.
- **Executive — which server to follow.**

## 3. Agents

Only for profiles that run agents. Shows the agent CLIs installing in the background (Claude Code, OpenCode, Antigravity CLI, Codex, then dev tools and the ACP adapters), with a retry if the network was down. Each agent has **Sign in**, which opens a terminal with the vendor's own sign-in, and a note on API keys. See [[Agent CLIs and Sign-in|Agent-CLIs-and-Sign-in]].

## 4. Tools & SDKs

Only on desktops. One searchable catalog (editors and IDEs, languages and SDKs, cloud, databases, API clients, Git, containers, browsers, design, communication, utilities). Items install for you only, in your home directory, without `sudo`, in the background:

| How | What |
|---|---|
| **Flatpak** (Flathub, per user) | VS Code, VSCodium, Zed, Kate, DBeaver, … |
| **JetBrains Toolbox** | IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider, CLion, RustRover, … |
| **mise** | Languages and CLIs (Java, Node.js, Python, Go, Rust, …), with versions |
| **Distrobox** | A Fedora or Ubuntu dev container, and packages in it |

## 5. Git & SSH

Your Git name, e-mail and default branch; an SSH key (`~/.ssh/id_ed25519`, with an optional passphrase) with **Add to GitHub**; and GitHub's sign-in through `gh`.

## 6. Done

What is installed and what is still installing (installs keep going if you close the window), and **Take the tour** of the cockpit with the penguin helper.
