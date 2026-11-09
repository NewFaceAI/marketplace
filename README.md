# NewFace Marketplace

Codex plugin catalog for NewFace. It ships one production plugin: [`newface`](plugins/newface).

| Install id | Display name | Endpoint | Version |
| --- | --- | --- | --- |
| `newface` | NewFace | `https://mcp.newface.ai/mcp` | `1.0.0` |

The connection is Codex native HTTP remote MCP. The plugin does not ship a client ID, a callback URL, or credentials, and it does not include a local server. The client registers and signs in from the server's OAuth metadata.

## Install

The repository is publicly readable. Git on this machine only needs to reach GitHub.

```bash
codex plugin marketplace add https://github.com/NewFaceAI/marketplace.git --ref main
codex plugin add newface@newface
```

Reload plugins or start a new Codex task, then complete NewFace OAuth for `newface` in MCP connection management. Each person authorizes with their own NewFace account.

## Skill

| Skill | Display name | Purpose |
| --- | --- | --- |
| `newface` | NewFace | Turn a product or marketing request into a script, images, and short video on the NewFace canvas |

The skill depends on the NewFace remote MCP. Authorize before generating. A script-only request does not need a generation.

## Update

```bash
codex plugin marketplace upgrade newface
codex plugin add newface@newface
```

Start a new Codex task after updating. Before authorization, the endpoint returns `401` with `WWW-Authenticate: Bearer`, and both OAuth well-known endpoints return `200`. That is the expected state.
