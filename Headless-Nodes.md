An **Agent Node** usually has no desktop: a server or VM that runs agents for a team. Everything works from a terminal (SSH) or from [[AgentUX Command|AgentUX-Command]].

## Services without a login

agentuxd and the gateway are **user services** of the account whose agents run there. On a machine nobody logs into, let that account's services run anyway:

```sh
sudo loginctl enable-linger dev
```

([[Provisioning Virtual Machines|Provisioning-Virtual-Machines]] does it for you.)

## Signing the agents in

Over SSH, run each CLI's sign-in in your session (`claude`, `codex login`, `opencode auth login`, `agy`); the browser step can be done on another device where the CLI prints a URL and code.

## API keys without a secret service

A server has no KWallet or GNOME Keyring session. Give agentuxd the keys as **systemd credentials** instead; it reads them from `$CREDENTIALS_DIRECTORY/<VARIABLE>` first:

```sh
mkdir -p ~/.config/credstore.encrypted
systemd-creds encrypt --user --name=ANTHROPIC_API_KEY - ~/.config/credstore.encrypted/ANTHROPIC_API_KEY.cred
# paste the key, then Ctrl-D

mkdir -p ~/.config/systemd/user/agentuxd.service.d
cat > ~/.config/systemd/user/agentuxd.service.d/keys.conf <<'EOF'
[Service]
LoadCredentialEncrypted=ANTHROPIC_API_KEY:%h/.config/credstore.encrypted/ANTHROPIC_API_KEY.cred
EOF
systemctl --user daemon-reload && systemctl --user restart agentuxd
```

The key is handed to the agents that read it only (`ANTHROPIC_API_KEY` to Claude Code and OpenCode, `OPENAI_API_KEY` to Codex and OpenCode, `GEMINI_API_KEY` to Antigravity and OpenCode, `OPENROUTER_API_KEY` to OpenCode).

## Everyday commands

```sh
aux agents                     # agent CLIs: sign-in, versions, spending, limits
aux test claude-code           # does it answer?
aux limits                     # agents at a usage limit
aux limits clear codex         # the limit was lifted
aux preferences                # show ~/.config/agentux/agents.yaml
aux preferences --set prefs.yaml
aux ps                         # runs and approvals
aux run ~/src/app -p "…" --agent implementer=opencode --model planner=opus
aux node status                # where this node reports, and its policy
aux node pending               # commands from Command waiting for you
```

See [[aux Command Reference|aux-Command-Reference]].
