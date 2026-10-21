AgentUX is built on **Fedora Atomic** and **bootc**: the operating system is a signed container image, installed and updated as a whole. The system (`/usr`) is read-only; your data and settings live in `/var` and `/etc`.

## Compared with a traditional distribution

**What you gain**

| | Atomic (AgentUX) | Traditional (`dnf` changes packages in place) |
|---|---|---|
| Updates | All or nothing: a new image is prepared next to the running one | Package by package; an interrupted update can leave the system half-updated |
| Going back | The previous version is in the boot menu (`bootc rollback`) | Undoing an update is manual, when possible |
| Same everywhere | Every machine runs exactly the image that was tested | Machines drift apart over time |
| Safety | The system cannot be changed by a program or an agent, by mistake or on purpose | Anything with `sudo` can change `/usr` |
| Fleets | Every node on the same version, one command each | Needs configuration management to stay alike |

This matters for AgentUX in particular: coding agents run commands on your machine, and a read-only system means a misguided agent cannot break it.

**What it costs**

| | Atomic | Traditional |
|---|---|---|
| Installing system packages | Not with plain `dnf install`; use the alternatives below (or `rpm-ostree install` and reboot) | `dnf install` |
| System updates | Take effect after a reboot | Mostly at once |
| Changing `/usr` | Only through a derived image | Anything goes |
| Some tutorials | Assume a writable system | Work as written |
| Third-party kernel modules (some GPU drivers, VirtualBox host modules) | Have to be part of the image | `akmod`/`dnf` |

## Where to install software

| What | How |
|---|---|
| Desktop apps | Flatpak (the software center, or Welcome & setup's Tools & SDKs) |
| Languages and CLI tools | `mise` (`mise use --global node@22`), or `~/.local/bin` |
| JetBrains IDEs | JetBrains Toolbox |
| Anything from a distribution's packages | A Distrobox or Toolbox container (`distrobox create --image fedora`) |
| The agent CLIs | Installed in your home at first login; they update themselves |

AgentUX's own parts (agentuxd, the cockpit, the desktop setup) come with the image and update with it.

## Why your home is `/var/home`

Only `/var` and `/etc` keep data across updates, so homes live in **`/var/home`**, and **`/home` is a link to it**: `/home/you` and `/var/home/you` are the same folder, and either path works everywhere. The installer records `/var/home/you` as your home, as Fedora Silverblue, Kinoite and other atomic systems do, because some tools compare the recorded path with the real one. Making `/home` a real directory is not possible: it would be part of the read-only image and replaced at each update.
