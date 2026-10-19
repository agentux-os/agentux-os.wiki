Screenshots of AgentUX v0.6.0 on its two desktops, KDE Plasma and COSMIC. Click an image to open it at full size (1920×1080).

They come from the release tests: CI boots the real ISOs in QEMU and captures the screen. The live demo uses fake agents, so the runs and plans are scripted.

## Live ISO: a run waiting for plan approval

The live session opens the cockpit with two demo runs. One waits for you to approve its plan; the other is running its gate checks.

| KDE Plasma | COSMIC |
|---|---|
| [![The cockpit on the Plasma live ISO, with a plan waiting for approval](images/v0.6.0/plasma-live-plan-approval.png)](images/v0.6.0/plasma-live-plan-approval.png) | [![The cockpit on the COSMIC live ISO, with a plan waiting for approval](images/v0.6.0/cosmic-live-plan-approval.png)](images/v0.6.0/cosmic-live-plan-approval.png) |

## Live ISO: after the plan is approved

Nothing waits for you anymore, and the approved run moved on to the gate.

| KDE Plasma | COSMIC |
|---|---|
| [![The Plasma run board after the plan was approved](images/v0.6.0/plasma-live-gate.png)](images/v0.6.0/plasma-live-gate.png) | [![The COSMIC run board after the plan was approved](images/v0.6.0/cosmic-live-gate.png)](images/v0.6.0/cosmic-live-gate.png) |

## Installer

Both desktops install with Anaconda, branded for AgentUX. The COSMIC installer also creates your account. On Plasma, the first boot asks for it instead.

| KDE Plasma | COSMIC |
|---|---|
| [![The AgentUX installer on the Plasma ISO](images/v0.6.0/plasma-installer.png)](images/v0.6.0/plasma-installer.png) | [![The AgentUX installer on the COSMIC ISO](images/v0.6.0/cosmic-installer.png)](images/v0.6.0/cosmic-installer.png) |

## First boot of the installed system

| KDE Plasma | COSMIC |
|---|---|
| [![Plasma's first-boot setup over the AgentUX wallpaper](images/v0.6.0/plasma-installed-first-boot.png)](images/v0.6.0/plasma-installed-first-boot.png) | [![The COSMIC login screen on the installed system](images/v0.6.0/cosmic-installed-first-boot.png)](images/v0.6.0/cosmic-installed-first-boot.png) |

The boot splash animation is in the [agentux README](https://github.com/agentux-os/agentux#readme). To try the system yourself, see [Download](https://agentuxos.org/download/).
