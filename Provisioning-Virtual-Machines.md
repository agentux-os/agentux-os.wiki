*AgentUX 0.6.6 and later.*

For fleets of virtual machines, each new machine can set itself up on first boot from a **provision file**: its profile, the user whose agents run there, the [[AgentUX Command|AgentUX-Command]] server to join, its [[Node Policy|Node-Policy]] and the [[agent preferences|Agent-Preferences]]. No one has to log in.

## The file

```yaml
version: 1
profile: node                  # workstation, node, command, executive, complete, custom
hostname: build-01             # optional
user: dev                      # whose agentuxd and gateway run here (must exist)
command:                       # optional: join this Command server
  url: https://command.acme.org
  enrollmentToken: auxe1_cmd-…_…   # single use, issued by that server
  nodeName: build-01           # optional
policy:                        # optional: /etc/agentux/node-policy.yaml
  commands:
    run.start: allow
preferences:                   # optional: the user's agent preferences
  order: [opencode, claude-code]
```

JSON works too. The whole file is checked before anything changes; a mistake (unknown key or profile, a policy method that does not exist, a token that is not an enrollment token) changes nothing.

## Getting the files

Ask Command for tokens **with provision files**: in the console's **Add nodes**, choose *Provision files* and the user; or through the API:

```json
POST /v1/enrollment-tokens
{ "organizationId": "acme", "count": 20,
  "provision": { "profile": "node", "user": "dev", "policy": { "commands": { "run.start": "allow" } } } }
```

Each token comes with its machine's file, pointing at `AGENTUX_COMMAND_PUBLIC_URL`. One file per VM: a token works once.

## Giving a VM its file

On first boot, `agentux-provision.service` runs `aux provision auto`, which takes the first file it finds:

| Source | How |
|---|---|
| Kernel command line | `agentux.provision=/path/to/file` |
| QEMU fw_cfg | `-fw_cfg name=opt/org.agentux/provision,file=build-01.yaml` |
| A disk or ISO labelled `AGENTUX` | with `agentux-provision.yaml` at its root |
| `/boot/agentux-provision.yaml` or `/etc/agentux/provision.yaml` | in a prepared disk image |

**libvirt / virt-install:**

```sh
virt-install --name build-01 … \
  --qemu-commandline='-fw_cfg name=opt/org.agentux/provision,file=/srv/agentux/build-01.yaml'
```

**Proxmox** (`/etc/pve/qemu-server/<vmid>.conf`):

```
args: -fw_cfg name=opt/org.agentux/provision,file=/srv/agentux/build-01.yaml
```

**Any hypervisor** (VirtualBox, VMware, Hyper-V), with a small ISO:

```sh
cp build-01.yaml agentux-provision.yaml
genisoimage -V AGENTUX -r -J -o build-01-provision.iso agentux-provision.yaml
```

## What it does

As root, once (`/var/lib/agentux/provisioned.json` records it):

1. sets the host name;
2. records the profile, which `agentux-profile-apply` then applies;
3. writes the node policy;
4. lets the user's services run without a login (`loginctl enable-linger`), so a headless node's agentuxd and gateway run;
5. writes the user's agent preferences;
6. joins Command as the user (the token passed in the environment, never on a command line) and starts agentuxd and the gateway.

A file in `/boot` or `/etc` is deleted afterwards: its token is spent. By hand: `sudo aux provision apply file.yaml` (add `--dry-run` to only check it).
