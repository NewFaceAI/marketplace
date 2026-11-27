# Compliance

## verify_compliance

This checks a character or a real person. Do not call it for a product-only shot. Call it only when the asset shows a real person, or a tool has already returned a real-person or compliance error.

| Field | Rule |
| --- | --- |
| `file_id` + `node_id` | Check a canvas node and write the result back onto that node. `node_id` requires `file_id` |
| `url` | When the file is not on the canvas, a URL alone is enough |

At least one of `node_id` and `url` is required. The call waits until the check finishes. Do not submit a generation that depends on this asset in parallel.

- `compliant`: this check passed. It does not guarantee the later generation will succeed.
- `violation`: replace this asset. Do not keep generating with it.
- `isError`: report the error unchanged. If the check is unavailable, do not treat that as a pass.
