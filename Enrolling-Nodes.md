*AgentUX 0.6.6 and later.*

A machine joins an [[AgentUX Command|AgentUX-Command]] server with an **enrollment token** that server issued. The token is single use and expires; the machine trades it for a credential of its own and from then on belongs to that server only.

## 1. Issue a token (at Command)

In the Command console, **Add nodes**, or through the API (`node.enroll` capability):

```sh
curl -X POST https://command.acme.org/v1/enrollment-tokens \
  -H "Authorization: Bearer <operator token>" -H "Content-Type: application/json" \
  -d '{"organizationId": "acme", "count": 1, "ttlMinutes": 1440}'
```

| Field | Meaning |
|---|---|
| `organizationId` | The organization the node joins |
| `count` | Up to 500 tokens at once, one per machine |
| `nodeName` | A token for one named node (then `count` is 1) |
| `ttlMinutes` | Validity; 24 hours by default, 30 days at most |
| `requireApproval` | The node may only say hello until an operator approves it |
| `provision` | Also return a ready [[provision file\|Provisioning-Virtual-Machines]] per token |

A token looks like `auxe1_cmd-0123456789abcdef_…`: it names the server's instance. It is shown once; Command keeps only its hash.

## 2. Join (on the machine)

In the [[Welcome Wizard|Welcome-Wizard]] (**Command** step), or in a terminal:

```sh
aux node enroll https://command.acme.org     # asks for the token (or $AGENTUX_NODE_TOKEN)
systemctl --user enable --now agentux-gateway
aux node status
```

What happens:

1. The machine asks the server for its instance id and **stops if it is not the server the token names** — the token never goes to another server.
2. It trades the token for its own credential, a node id unique on that server (from the token's name, else `node-<hostname>`, with a suffix if taken) and its organization.
3. It saves them in `~/.config/agentux/node.json` (readable by you only), with the server's **instance id pinned**.

From then on the node checks every answer and command for that instance id and its organization, and stops talking to a server that answers as another one.

## Approving and revoking

- `requireApproval` nodes wait as *waiting for approval* in the console until an operator approves them (`POST /v1/nodes/<id>/approve`).
- **Revoke** (`POST /v1/nodes/<id>/revoke`) cuts a node off at once and closes its connection. Its id can be enrolled again with a new token.
- `aux node leave` on the machine forgets the server.

## Commands waiting on the machine

What Command may do is set by the machine's [[Node Policy|Node-Policy]]. Commands it holds for you appear in the cockpit's **Settings → Remote control** (Accept / Reject), and in a terminal:

```sh
aux node pending
aux node confirm <commandId>
aux node reject <commandId>
```
