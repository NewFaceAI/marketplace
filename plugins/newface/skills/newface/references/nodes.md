# Nodes and connections

`edit_canvas` accepts only `file_id` and `command`. `command` starts with `cli`. One call carries one command. Do not pass fields that are not in the schema.

The commands and flags below are the ones named in the tool description. That list is not the full set. Before using an unlisted subcommand or flag, call `cli -h` or `cli node create -h`, and follow that help text. Do not write a flag the help text does not list. Do not pass `--quality`.

## Commands

```text
cli node create <title> -t resource|text|script|image|video|group
cli node <id> [options]
cli node delete <id>
cli group create <title>
cli group delete <id>
```

`cli group delete` removes only the group container. Child nodes stay on the canvas.

Common flags: `--prompt`, `--model`, `--aspect-ratio`, `--resolution`, `--duration`, `--enable-sound`, `--reference-type`, `--url`, `--resource-type`, `--texts`, `--left`, `--right`, `--near`, `--side`. In the tool description, `--side` is `right` or `bottom`.

## Types

| Type | Notes |
| --- | --- |
| `resource` | `--url` is the address returned by upload or the library, written unchanged. `--resource-type` is `image`, `video`, or `audio` |
| `text` | Body goes in `--texts`. Create one only when the user asks for copy on the canvas. Do not create one to hold the production plan. `--prompt` is only for generating this text node itself |
| `script` | A shot table. Do not store body copy here |
| `image` | Requires `--model`. The id and parameters come from [models.md](models.md) |
| `video` | Requires `--model` and `--reference-type`. Allowed values come from [models.md](models.md) |
| `group` | A title only. Do not create one unless the user asks |

Use node ids returned by this tool or by `read_canvas`. Do not invent coordinates.

## Layout and references

Except for the first node of a new flow, every create includes `--near <existing node>`. The next step uses `--side right`. The next item in the same column uses `--side bottom`. Left to right is the sequence of steps. Top to bottom is several items in the same step.

`--left` may be repeated. It names an upstream node. In the prompt, write `@Image1`, `@Video1`, and so on in `--left` order. Do not put a file URL in the prompt.

Connect the upstream nodes at creation time. Do not leave nodes loose and wire them later.

## Do not

- Do not `cli node delete`, delete an edge, or `cli group create` unless the user asks.
- Do not put the same body both on a text node and in an image or video `--prompt`. An image or video `--prompt` holds only what that node adds.
