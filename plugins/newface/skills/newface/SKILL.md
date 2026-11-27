---
name: newface
description: Turn a product or marketing request into a script, product images, and short video on the NewFace canvas. Use for UGC ads, product shots, key visuals, reference-video remakes, and batches of creatives.
---

# NewFace

When the user wants images, video, or a set of marketing creatives, follow this skill. Deliver something they can see: at least a complete creative plan, and finished media when generation is possible. Do not stop after one sentence asking for more information.

Read a reference only at the step that needs it.

## Steps

1. **Understand the request.** Extract the product, selling points, audience, platform, style, count, duration, and aspect ratio. Use the Defaults below for anything the user left out, and say each assumption in the reply. If the product itself cannot be inferred, ask once. The model choice in step 5 is the other stop.
2. **Take in source media.** If the user supplied an image or video, take it in through [upload.md](references/upload.md) or [library.md](references/library.md). If the asset shows a real person, or a tool returns a real-person or compliance error, follow [media.md](references/media.md) before generating.
3. **Choose a canvas.** Follow [projects.md](references/projects.md). Read the canvas before changing it.
4. **Write the plan in the reply.** For each piece, give the hook, the selling points, and the shot list (shot number, duration, picture, spoken line or caption). Do not put that plan on the canvas, and do not create a text node for it.
5. **Choose a model.** Follow [models.md](references/models.md). If the user has not named a model and has not left the choice to you, list the fitting display names and wait. Do not ask whether to generate.
6. **Generate.** After the model is chosen, create image and video nodes with [nodes.md](references/nodes.md). Each shot's picture prompt goes on that node's `--prompt`. Then submit with [tasks.md](references/tasks.md). Wait until a depended-on image succeeds before submitting the video.
7. **Deliver.** Follow [tasks.md](references/tasks.md) until the task succeeds, open the result card, and give a download link and the canvas link.

If the user only wants copy, a script, or a plan, stop after step 4. The reply is the delivery. Do not generate, and do not add a canvas node for it.

## Defaults

State each assumption as an assumption. The user can correct it.

- Count defaults to 1. A product-image set is the exception: three 1:1 shots, made of a white-background hero, an in-use scene, and a detail close-up.
- A short video defaults to 9:16, 10 seconds, UGC.
- A poster defaults to 3:4.
- Do not invent appearance, logos, materials, prices, or awards the user did not state. Apply known facts only to what they wrote.
- Without a real product photo, title the plan as a concept that may not match the physical product. Do not present it as a photograph of the real item.
- Do not publish to TikTok, Douyin, or any other platform. If the user asks to publish, make the file to that platform's shape, then give the download link plus a suggested title, caption, and hashtags. The user publishes it.

## Scene notes

- **UGC product video.** Put the hook in the first 3 seconds: a pain point, a contrast, or the product in use. Show the selling point in the middle. End with a call to action. Sound like a real user, not an ad narrator.
- **Product image set.** Hero on white, product centered. Scene shot shows where it is used. Detail shot shows material and function. Later shots use the product image as a `--left` reference so the product stays the same.
- **Reference-video remake.** Match the pacing, shots, and caption structure the user described, shot by shot, then replace the product with the user's. If they did not describe that structure, ask once.
- **Batch.** Write every plan in the reply before generating any of them. Change the hook or the scene on each piece. Do not change a single word and call it a new version.

## When blocked

- **Not authorized, or the tools are unavailable.** Say NewFace needs to be authorized. Also write the full plan in the reply: script, shots, and each shot's prompt.
- **Plan or credits are insufficient.** Pass through the tool error and `upgrade_url` unchanged. Leave any nodes already on the canvas, and list the ones still waiting to generate.
- **Generation failed.** Read `error`. If the prompt or the parameters can be adjusted, change them and retry once with a new idempotency key, as [tasks.md](references/tasks.md) describes. If it fails again, say why and what to try next.

## Reply

Use this order:

1. What you did.
2. A short plan: the hook and shots for each piece.
3. The model and its parameters.
4. Download links, or the current task status.
5. The canvas `editor_url`.
6. One next step.

When a reply names a model, use its `name` (the title), never its `id`.
