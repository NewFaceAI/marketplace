# Projects and canvases

Canvas calls use `file_id`. A project id cannot stand in for it.

## Tools

| Tool | Role | Arguments |
| --- | --- | --- |
| `list_projects` | Read only. List this user's projects in the current organization | `offset` optional, default 0. `limit` optional, 1–50, default 20 |
| `create_project` | Create a project and its first canvas | `title`, 1–200 characters |
| `read_canvas` | Read only. Read one live canvas | `file_id` required. `action` is `getNode`, `listNodes`, `getConnections`, or `searchNodes` |

`list_projects` is newest update first. Each item has `id`, `name`, and `files`. Each canvas in `files` has `id`, `title`, and an `editor_url` added by the tool. The result also has `total`, `offset`, `limit`, and `hasMore`.

`create_project` returns `project_id`, `file_id`, and `editor_url`.

## Which canvas

1. If this conversation already has a `file_id`, keep using it. Switch only when the user names another canvas.
2. If there is no canvas yet, call `list_projects`. Use the first item, the most recently updated project, and take one canvas id from `files[].id`.
3. Call `create_project` only when the list is empty, or the user explicitly asks for a new project.

Do not open several projects for the same piece of work.

## Reading

Call `read_canvas` before editing the canvas, attaching media, or submitting.

- `listNodes`: a short list. Optional `nodeType`: `text`, `image`, `video`, `resource`, `group`, `script`, `video-story`. `limit` max 20. Optional `offset`.
- `searchNodes`: a short list. Optional `keyword` and `nodeType`.
- `getNode`: requires `nodeId`. Returns the full node.
- `getConnections`: reads connections.

`video-story` appears only as a read filter. Whether it can be created is decided by `cli node create -h`. See [nodes.md](nodes.md).

## Hand-off

When a write or a read returns `editor_url`, give that link to the user. It opens this canvas.
