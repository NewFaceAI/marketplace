# Library

All four tools handle images and video only. Audio cannot be saved. These tools do not create folders.

Omitted `scope` means `personal`. `team` works only in a team workspace. A personal workspace that asks for the team library gets `Team assets require a team workspace`.

## Tools

| Tool | Role | Arguments |
| --- | --- | --- |
| `list_library_folders` | Read only. List folders | Optional `scope` |
| `search_library_assets` | Read only. Search, returns signed URLs | See below |
| `get_library_asset` | Read only. Read one asset by id and return a fresh signed URL | `asset_id` |
| `save_library_asset` | Save an image or video from a URL | See below |

Folder fields: `id`, `name`, `parent_folder_id`, `asset_count`.

Asset fields: `id`, `scope`, `folder_id`, `asset_type`, `name`, `url`, `thumbnail_url`, `width`, `height`, `duration_ms`, `mime_type`.

### search_library_assets

| Field | Rule |
| --- | --- |
| `scope` | `personal` or `team` |
| `folder_id` | Omit to search the whole library. JSON `null` searches only the root. Any other value must be a folder id already returned |
| `asset_type` | Optional, `image` or `video` |
| `q` | Optional, at most 200 characters |
| `cursor` | Optional. The next page uses the previous `next_cursor` |
| `limit` | Optional, 1–50 |

Returns `items` and `next_cursor`.

### save_library_asset

`url` and `asset_type` (`image` or `video`) are required. Optional: `name`, `folder_id`, `scope`, `thumbnail_url`, `width`, `height`, `duration_ms`, `file_size`, `mime_type`, and `source` (`generation_type`, `generation_id`, `project_id`, `file_id`, `canvas_node_id`).

After an upload ticket returns 204, that `file_url` can be saved. A canvas or generation URL can be saved the same way. Saving the same URL in the same `scope` again moves it to the new `folder_id`. It does not create a second asset.

`folder_id` must come from `list_library_folders`. Do not invent a folder name and pass it as an id.

## Back onto the canvas

A URL from search expires. Before attaching a node, call `get_library_asset` for the current signed URL, then create a resource as described in [nodes.md](nodes.md). Do not rewrite that URL.
