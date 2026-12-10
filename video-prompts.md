# Video Prompts

Text-to-video and image-to-video prompt structures. Most entries here are **Templates** — reusable structures written by the maintainers — because a video prompt that works is a structure (subject + action + camera + light + duration behaviour), not a magic sentence.

---

## Camera Language Template — Template

The block most beginners omit. Append one camera instruction per clip; stacking three camera moves in one clip is the fastest way to get mush.

> [Subject and action]. Camera: [one of: slow push-in / steady tracking shot following the subject / static tripod shot / gentle handheld sway / slow orbit around the subject]. Light: [golden hour / overcast soft light / neon night]. Mood: [one or two words]. No cuts, one continuous shot.

Camera phrases that survive across models (Veo, Kling, Seedance, Wan family): `slow push-in`, `tracking shot`, `static shot`, `aerial drone shot descending`, `close-up, shallow depth of field`. Phrases that regularly break: multiple simultaneous moves, `fast zoom while panning`, cuts inside one generation.

## First / Last Frame Template — Template

For models that accept first-frame and last-frame images (image-to-video with end-frame control):

> Start exactly on the provided first frame. [One simple motion: the character stands up / the door opens / the boat leaves the dock]. End exactly on the provided last frame. Keep the character's face, outfit and proportions unchanged throughout. Background elements stay fixed except [the one element that must move].

Rule from production: one motion per clip. Two motions is where faces and hands start paying for it.

## Character Clip Template — Template

For turning one illustrated character into a short clip (the bridge from our [manga sets](manga-prompts.md) to motion):

> The same character from the reference image, [age and one-line appearance], performs [one small action: waves once / turns to look at the camera / takes three steps]. Preserve the illustration style of the reference image exactly — same line work, same palette, no photorealism, no style shift. Camera static. Loop-friendly ending: the character returns to the starting pose.

## Story-to-Clip Sequence — Template

A 3-clip mini sequence, same character, escalating shots. Generate the three keyframes as images first (use the manga section's anchor method), then animate each:

1. Wide shot: character enters the scene. One environment motion (leaves, water, crowd blur).
2. Medium shot: the character's one action.
3. Close-up: reaction. Smallest motion of the three — a blink, a smile, a held breath.

Why images first: a video model improvising a face for 5 seconds drifts further than an image model drawing it once. Lock the face in a still, then spend the video model's budget on motion only.

---

*Tested video entries (with the actual clips and what broke) are added as the maintainers run them.*
