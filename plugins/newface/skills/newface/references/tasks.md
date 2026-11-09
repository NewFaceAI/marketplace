# Submit and read back

Submit only after the model is confirmed in [models.md](models.md) and the node is written in [nodes.md](nodes.md). Confirmed means the user named it, picked it from the list, or left the choice to you. Do not ask whether to generate.

## Tools

| Tool | Role |
| --- | --- |
| `submit_generation` | Submit one node. Spends organization credits. Returns immediately and does not wait for the file |
| `get_tasks` | Read only. Read tasks by `task_ids`, at most 100 |
| `show_generation_result` | Open the result card for the same `task_ids` |
| `get_me` | Read only. Current user, organization, plan, spendable credits, and the member credit limit |

### submit_generation

Arguments are only `file_id`, `node_id`, and `idempotency_key`. `idempotency_key` is required and at most 200 characters. Retries of the same submission must reuse the original key.

Returns:

- Accepted: `node_id`, `status` `running`, `task_id`, `credits`, `editor_url`. `credits` is the charge for this call, not a file.
- The original call is still submitting: `status` `pending`, with the original `idempotency_key`. Call `submit_generation` again with that key. There is no `task_id` yet, so do not call `get_tasks`.
- This key was already accepted: the original task comes back. It does not run a second time.
- Failure: `isError` and `error`. An insufficient plan also includes `upgrade_url`. Generation requires Pro or above. Tell the user the tool's words.

If you do not know whether the last call went through, submit again with the original key. Do not mint a new key.

### get_tasks

Argument: `task_ids`. Each status is `pending`, `processing`, `success`, or `failed`. There may be a `progress`. `failed` includes `error`. The file is in `url`, a signed original. A known type also has `media_type`.

The file is done only when status is `success` and `url` is present. For `pending` and `processing`, keep checking only this set of `task_id`s.

### show_generation_result

Call it after the task completes. The result card shows the file. In the reply, add one download link per finished file. Write the link text in the user's language. Use that task's `url`. Do not embed the media in the reply.

## Retry and a new version

- A failed node stays where it is. Submit it again with a new `idempotency_key`.
- A node that already succeeded is not submitted again. The next version is a new node, and that new node is what gets submitted.

When a downstream video depends on an upstream image, submit the image first. Wait until it is `success` and has a `url`, then submit the video. Nodes that do not depend on each other can each be submitted in the same turn.

## Credits

Call `get_me` with no arguments when account information is needed.

- `plan.id` and `plan.name`: the plan currently in effect.
- `credits.remaining`: the balance generation can spend. `credits.used` is what has been spent.
- `credit_limit.remaining` of `null` means this member has no personal cap. Otherwise it is the personal remainder.

Do not invent a price. The charge is the `credits` value returned by `submit_generation`.
