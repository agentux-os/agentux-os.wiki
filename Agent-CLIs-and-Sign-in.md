AgentUX does not ship its own AI. It runs each vendor's own coding agent CLI (a **harness**) and talks to it through the Agent Client Protocol (ACP). Inference stays with the provider you sign in to, under its terms.

| Agent | CLI | Sign in | API key variable |
|---|---|---|---|
| Claude Code (Anthropic) | `claude` | `claude` (a Claude subscription, in the browser) | `ANTHROPIC_API_KEY` |
| Codex (OpenAI) | `codex` | `codex login` (ChatGPT, in the browser) | `OPENAI_API_KEY` |
| OpenCode | `opencode` | `opencode auth login` (asks which provider) | any of the keys below |
| Antigravity (Google) | `agy` | `agy` (your Google account) — experimental | `GEMINI_API_KEY` |

## Installing

At your first login, `agentux-first-login` installs the CLIs into your home (`~/.local/bin`), together with dev tools and the ACP adapters. They update themselves. **Update** in the Agents view (or `agentux-setup update-agent <agent>`) forces an update the same way the first login installed them.

## Signing in

**Sign in** (in the [[Welcome Wizard|Welcome-Wizard]] or the Agents view) opens a terminal with the vendor's own sign-in. AgentUX never sees your password or token.

An agent counts as **signed in** when its sign-in is found where the CLI keeps it: Claude Code's `~/.claude/.credentials.json`, Codex's `~/.codex/auth.json`, OpenCode's `auth.json`, a token under `~/.gemini/antigravity-cli` for Antigravity — or an API key (below). When AgentUX cannot tell (OpenCode configured with its own config, Antigravity's undocumented layout), **Test** asks the agent for a short answer.

## API keys

If you use an agent with an API key instead of a subscription, add it in **Settings → API keys** (Anthropic, OpenAI, Google Gemini, OpenRouter). The key is kept in the desktop's secret service (KWallet, GNOME Keyring) under `agentux-key=<VARIABLE>`, never in a file, and is never shown again. agentuxd looks it up when it starts an agent and hands it to the agents that read it only.

From a terminal: `secret-tool store --label="Anthropic API key" agentux-key ANTHROPIC_API_KEY`. On servers without a desktop, see [[Headless Nodes|Headless-Nodes]].

> A key exported in `~/.bashrc` works in your terminals but does not reach agentuxd, which is a system service. Use Settings → API keys.

## The Agents view

**Agents** (`G` in the cockpit) shows each CLI: installed, signed in, version, what its sessions cost today and over 7 days, **Codex's plan windows** (from its own session logs) and any [[usage limit|Usage-Limits-and-Stalled-Agents]], with **Test**, **Sign in**, **Update** and **Limit lifted**.

From a terminal: `aux agents`, `aux test <agent>`.
