## Installing

**The installer seems stuck after partitioning (VirtualBox).** It is copying the system image, which takes several minutes without a progress bar, longer with 1 CPU. Give the VM 4 CPUs, 8 GB RAM, a 60 GB disk, EFI and 128 MB of video memory; on Windows, Hyper-V slows VirtualBox down. The live ISO also downloads the image (3.5–4 GB) at this point; with a slow network, use the offline installer ISO. See [[Installing AgentUX|Installing-AgentUX]].

## Agents

**An agent shows "not signed in" but I signed in.** AgentUX reads the sign-in where each CLI keeps it. For OpenCode configured through its own config and for Antigravity, it may not be able to tell: use **Test** in the Agents view (or `aux test opencode`). If you use an API key exported in `~/.bashrc`, add it in **Settings → API keys** instead: agentuxd does not read `~/.bashrc`.

**Runs use an agent I did not set up.** Without an `agentux.yaml`, runs use agents you can use (installed, not signed out). The first login installs every CLI, so set your choices in **Settings → Agents** ([[Agent Preferences|Agent-Preferences]]), or choose per run in New run.

**A run waits with "Usage limit".** No other agent could take the role. It goes on by itself at the reset time shown; if you added credits or reset the limit, use **Retry now**. See [[Usage Limits and Stalled Agents|Usage-Limits-and-Stalled-Agents]].

**An agent "stopped responding".** A turn went 10 minutes without activity (60 while a command ran) and was given up on. If your builds are longer, raise `tool_minutes` in your preferences.

## AgentUX Command

**`aux node enroll` says the server "was issued by" another instance.** The token was issued by a different Command server than the URL you gave. Use that server's address, or a token from this one.

**The gateway log says "Command instance mismatch".** The address the node enrolled with now answers as another Command server (a DNS change, a reinstall). The node stops talking to it on purpose. If the server was really replaced, revoke the old node, issue a new token and `aux node enroll` again.

**A node is "waiting for approval".** Its token required approval: approve it in the Command console.

**Command's commands do nothing on a node.** Check `aux node pending`: `run.start` and `preferences.set` wait for someone at the node by default. `aux node status` shows the [[Node Policy|Node-Policy]].

## Logs

```sh
journalctl --user -u agentuxd -e            # the daemon
journalctl --user -u agentux-gateway -e     # the node gateway
journalctl --user -u agentux-first-login -e # the first-login installs
journalctl -u agentux-provision -e          # provisioning (system)
```
