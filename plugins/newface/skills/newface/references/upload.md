# Upload

`upload_media` does not accept file bytes, and it has no public-URL argument. It only issues an upload ticket.

## Arguments

| Field | Rule |
| --- | --- |
| `file_name` | Required, at most 200 characters |
| `content_type` | Required. Must be image, video, or audio |
| `file_size` | Required, a positive integer, in bytes |

If the local file's size or type is unknown, ask the user for the file. Do not guess.

## Result

A success includes `upload_url`, `fields`, `file_url`, `max_bytes`, `expires_at`, and a ready-made `curl`. If `file_size` is greater than `max_bytes`, the tool returns an error. Do not shrink the size and upload anyway.

Run the ready-made `curl` unchanged. Its file field is already last. HTTP 204 means the upload succeeded. Any other status is not an upload.

## Attach to the canvas

After 204, create a resource as described in [nodes.md](nodes.md). Set `--url` to the returned `file_url`. Do not rewrite it. Do not say the file is on the canvas before that resource node exists.

Audio can be a resource. It cannot be saved with `save_library_asset`. See [library.md](library.md).
