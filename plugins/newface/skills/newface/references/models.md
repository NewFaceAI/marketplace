# Models and parameters

There is only `list_models`. There is no separate model-detail tool. One result is the detail.

## Arguments

| Field | Rule |
| --- | --- |
| `type` | Optional. `image` or `video`. Pass `image` for a still, `video` for a video |

If the user names a model, find that row by `name` and use it. If they left the choice to you, pick a row whose constraints fit the aspect ratio, duration, and reference mode, continue, and write the display name in the reply so they can switch. Otherwise list the display names of the rows that fit, and wait. Do not generate in that turn. Do not ask whether to generate. In replies, questions, and link text, use `name` only.

## Fields to read

Each row has `id`, `name`, and `modality`. Constraints are in `constraints`:

- `aspectRatios`
- `resolutions`
- `durationRange`: seconds, a closed interval. Video only
- `allowedDurations`: when present, only these integer seconds are allowed
- `referenceTypes`: video reference modes. A video node's `--reference-type` must be one of these
- `supportsAudio`: when true, pass `--enable-sound` only if the user asked for sound
- `defaultDuration`, `defaultResolution`: used by the runtime when the matching flag is omitted

Other `constraints` fields on the same row count too, including a cap on how many references are allowed. Do not exceed them.

## Writing the node

Command shape is in [nodes.md](nodes.md). This file only constrains the values that go into the command.

`--model` is the chosen row's `id`. A video `--reference-type` must appear in that row's `referenceTypes`. Do not invent names other than `text-to-video`, `start-end`, `multiple-images`, and `multiple-media`. Those four are usable only when they appear on that row.

Choose the aspect ratio and the duration separately, in this order: a value the user stated, then a platform or use they named, then the Defaults in the skill. A platform that only sets a ratio still uses the skill's duration when the user did not state one. Platform and use: TikTok, Douyin, Reels, YouTube Shorts, WeChat Channels, and Xiaohongshu video are 9:16; Xiaohongshu image posts are 3:4; an e-commerce hero is 1:1; a brand film or landscape ad is 16:9. The skill defaults are a short video at 9:16 and 10 seconds, a poster at 3:4, and a product-image set at 1:1.

Write `--aspect-ratio` when the chosen ratio is inside the row's `aspectRatios`. Write `--duration` when the chosen duration is inside `durationRange`, and also inside `allowedDurations` when that list is present. A poster or a product-image set supplies a ratio and no duration. Write `--resolution` only when the user stated one, and only when it is inside `resolutions`. Use the chosen ratio and duration as constraints while choosing the model.

If a value the user stated does not fit, say it cannot be used and ask them to change it. Do not substitute the nearest number. If an inferred or default value fits no candidate, omit that flag, use the model default, and say so in the reply. Do not stop to ask.

A total runtime longer than one clip's maximum is not a mismatch. Split it into separate video nodes whose `--duration` fits. If those durations cannot add up to the exact total, use the closest combination. Say how it was split and what the actual total is.

There is no quality parameter. If the user says "high quality" or names an internal model id, still confirm the row by its display name. Do not pass a tier name or `--quality`.

Do not hard-code a default model. Every choice comes from the list returned this turn. If the list is empty, tell the user. Do not invent an id.
