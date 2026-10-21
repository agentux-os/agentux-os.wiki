AgentUX updates as a whole system image: a new version replaces the old one in one step, and the old one stays available to go back to. See [[The Atomic System|The-Atomic-System]] for why.

## Release channels

| Channel | Image | What it follows |
|---|---|---|
| **stable** (default) | `ghcr.io/agentux-os/agentux:stable`, `…/agentux-cosmic:stable` | Releases: built and tested from `main`, then approved |
| **latest** (nightly) | `…:latest` | Every change merged to `main` |
| a fixed version | `…:v0.6.5` | That release only, until you switch |

How a release is made: a tag (`v0.6.5`) promotes the image already built and tested for that commit; the release workflow boots the installer and live ISOs in VMs on both desktops and architectures, and, once approved, the image becomes `:stable` and the ISOs and [`latest.json`](https://download.agentuxos.org/latest.json) are published. Release notes are on the [releases page](https://github.com/agentux-os/agentux-os/releases).

## Updating a machine

From the software center (Discover on Plasma, COSMIC Store), or:

```sh
sudo bootc upgrade     # download the new image (only the layers that changed) and stage it
reboot                 # boot into it
```

- The new image is prepared **next to** the running one; the running system is not touched. An interrupted download changes nothing — run it again.
- It takes effect at the next boot. AgentUX does not reboot your machine by itself.
- `sudo bootc upgrade --check` only says whether there is one; `agentux-version` names the release you run.

## What an update keeps

Everything in `/var` and your home (`/var/home`): projects, settings, the agent CLIs (which update themselves), agentuxd's runs and history, usage limits, preferences, keys in the secret service, the node's enrollment. Your changes in `/etc` are kept and merged with the new image's. Runs that were in progress resume when agentuxd starts; the step that was interrupted runs again.

## Going back

The previous version stays in the boot menu. Or:

```sh
sudo bootc rollback && reboot
```

To stay on one release: `sudo bootc switch ghcr.io/agentux-os/agentux:v0.6.4`. To follow the nightly channel: `sudo bootc switch ghcr.io/agentux-os/agentux:latest`.

## Fleets

Nodes enrolled in [[AgentUX Command|AgentUX-Command]] report the version they run (the Command console shows it). Updating them from Command is not available yet; run `bootc upgrade` on each node (or with your configuration management) for now.
