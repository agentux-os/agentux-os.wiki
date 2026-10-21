AgentUX ships for **x86_64** and **aarch64**, with two desktops: **KDE Plasma** and **COSMIC**. Both are the same system underneath; pick the desktop you like.

## Which ISO

| ISO | What it is | Needs network to install |
|---|---|---|
| **Live** (`agentux-<desktop>-live-<arch>.iso`) | Boots a full desktop you can try without installing (with a scripted demo in the cockpit), and has **Install AgentUX** on the dock | Yes: the installer downloads the system image (about 3.5–4 GB) |
| **Offline installer** (`agentux-<desktop>-installer-<arch>.iso`) | Goes straight to the installer; the system image is inside the ISO | No |

Downloads: [agentuxos.org](https://agentuxos.org), or the stable links in the [agentux-os README](https://github.com/agentux-os/agentux-os#readme). Each ISO has a `.sha256` and a signed `.sha256.sigstore.json` next to it:

```sh
sha256sum -c agentux-plasma-live-x86_64.iso.sha256
```

## Hardware

What AgentUX needs depends on the machine's [[Profiles|Profiles]]:

| Profile | RAM | Disk | Network |
|---|---|---|---|
| Workstation | 8 GB | 40 GB | for the agents' providers |
| Agent Node | 4 GB | 20 GB | to Command and the providers |
| Command Server | 16 GB | 100 GB | a stable address with TLS |
| Executive | 8 GB | 40 GB | to Command |
| Complete | 24 GB | 150 GB | yes |

UEFI and legacy BIOS both boot. Secure Boot works with Fedora's signed shim.

## Virtual machines

For a Workstation in a VM, give it at least **4 CPUs, 8 GB RAM, a 60 GB disk and 128 MB of video memory**, and boot it with **EFI**.

- **VirtualBox:** enable EFI (*System → Enable EFI*), set the graphics controller to VMSVGA with 128 MB, and use 4 CPUs. After you confirm the disk layout, the installer copies the system for several minutes without a progress bar; with 1 CPU or a small disk it can look stuck. On Windows hosts with Hyper-V enabled, VirtualBox runs much slower.
- **QEMU/libvirt, Proxmox, VMware:** work out of the box. For fleets of VMs, see [[Provisioning Virtual Machines|Provisioning-Virtual-Machines]].

## Installing

1. Boot the ISO. On the live ISO, choose **Install AgentUX** on the dock.
2. Choose the language, the disk and, on COSMIC, your account. The installer writes the system image to the disk.
3. Reboot into the installed system. On Plasma, the first boot asks for your account.
4. At your first login, AgentUX installs the agent CLIs in the background and opens the [[Welcome Wizard|Welcome-Wizard]].

## Moving an existing Fedora Atomic system to AgentUX

Any Fedora Atomic or bootc system can switch to AgentUX (your files stay):

```sh
sudo bootc switch ghcr.io/agentux-os/agentux:stable          # KDE Plasma
sudo bootc switch ghcr.io/agentux-os/agentux-cosmic:stable   # COSMIC
reboot
```

`sudo bootc rollback` takes you back. See [[Updates and Rollback|Updates-and-Rollback]].
