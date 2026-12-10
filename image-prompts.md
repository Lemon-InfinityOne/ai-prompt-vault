# Image Prompts

General text-to-image and image-editing prompts. Labels: **Official** = published by the model maker · **Collected** = from a public post, source in [SOURCES.md](SOURCES.md) · **✅ Tested** = run by the maintainers.

---

## Transformations

### Anime Style Transformation — Official (OpenAI GPT-Image example)

> Create a trending anime art style image from the uploaded subject. Use confident line-work with slight variation and minimal cel shading using flat shadow shapes. Use bright, saturated colors and clean graphic lighting. The style is defined by exaggerated, cartoonish character proportions featuring highly expressive, simplistic facial features that allow for immense emotional range, with highly varied stretched anatomy. Transform the environment into a slightly warped space with playful perspective distortion and simplified objects. Composition and tone should be energetic, lively, and comedic in a fully stylized, non-realistic world.

Input: one uploaded photo. Works as an image-edit prompt.

### Nighttime Flash Photography — Official (OpenAI GPT-Image example)

> Transform the photo into nighttime chic flash photography. Use harsh direct on-camera flash with strong highlights, deep shadows, and slight overexposure on the subject. Set the scene at night with a dark, moody background while keeping realistic colors. Add a candid, editorial feel, slightly imperfect framing, motion energy, and spontaneous expression. Emphasize high contrast, glossy skin highlights, and subtle film grain for a raw, fashion-nightlife aesthetic.

## Posters & Design

### Blueprint Poster — Official (OpenAI GPT-Image example)

> Create a single-subject blueprint poster using only the main subject from the uploaded image. Render it as a clean white technical line drawing on a deep cobalt-blue blueprint background with a subtle grid. Use flat 2D schematic linework, orthographic contours, construction lines, measurement ticks, arrows, and minimal technical labels. The composition may also include 2-3 smaller inset studies or alternate views. Keep the layout simple and balanced with no shading, no 3D, no lighting, no extra objects.

### Icon Design Grid — Official (OpenAI GPT-Image example)

> Transform this image into a grid of minimalist logos using the main subject as the core icon. Abstract and simplify the primary element into multiple unique vector-style logo marks. Each variation should reinterpret the same subject in different ways (geometric, line art, negative space, emblem, badge, monogram). Arrange 16-20 logos evenly on a light background. Keep designs clean, modern, with balanced spacing. Maintain consistency while exploring creative variations of the original subject as a cohesive branding set.

## Grids & Sequences

### Cinematic Film Strip — Official (OpenAI GPT-Image example)

> Transform the uploaded image into cinematic 3-frame sequential film stills (horizontal frames stacked vertically), full bleed edge-to-edge. Each frame should show a different moment from the same scene, with clear progression. Vary the composition, camera angle, and distances to create a sense of movement and storytelling. Use a cinematic, cooler-toned, high-contrast film look with deep-space blacks and a natural color grade. Add subtle film grain, slight motion blur, and natural imperfections to emulate analog photography.

Note: a single image that behaves like a mini-storyboard — a good bridge into the [manga section](manga-prompts.md).

## Portraits & Avatars

### 3D Designer Toy Avatar — Official (OpenAI GPT-Image example)

> Create a premium glossy 3D "designer toy" render of the subject(s) using the uploaded image as the only reference. Render one floating head per person (no duplication), cropped cleanly below the jaw with a visible neck and full head comfortably framed. Style: high-quality vinyl figure with ultra-smooth, simplified forms, rounded volumes, and strong glossy reflections across key facial areas. Hair should be sculpted, glossy, and stylized, with embedded playful accessories. Include oversized retro wraparound sunglasses with vibrant, matching frame/lens colors. Use strong studio lighting with pronounced highlights. Background: blue sky with soft clouds.

## Layer Splitting & Live2D Prep (Nano Banana 3) — Collected

The breakout play of December 2026: one instruction splits a finished illustration into usable layers for Live2D rigging, outfit swaps and compositing. Engagement data collected from X on 2026-12-10.

### Split a Character and Generate Replacement Outfits — Collected (@notoro_ai)

Three Japanese instructions used in sequence: ① split the character into body, hair, eyes, brows, mouth, nose, outfit, accessories and held items; ② generate a new outfit without changing the character's outline, features or accessory motifs, same pose, same body type, same framing; ③ fit the new outfit exactly to the reference's pose, body, framing and perspective. (Third instruction truncated in the archived case page.)

Data: 611 likes, 585 bookmarks, 27,878 views (posted 2026-12-09). Source: https://x.com/notoro_ai/status/2130477526321618957

### Sprite Sheet on a True Transparent Background — Collected (@fofrAI)

> Isolated on a transparent background with a true transparent alpha channel (no white background, no checkerboard pattern, no solid backdrop behind the sprites). Create a single 3:4 vertical composite image containing two tightly synchronized zones…

Full prompt in the source post (long-form sprite sheet spec for a red cardinal, 3×3 grid).

Data: 369 likes, 670 bookmarks, 32,890 views (posted 2026-12-10). Source: https://x.com/fofrAI/status/2130742065646682340

### Split One Image into Background / Character / Items / OpenPose / Depth Map — Collected (@riddi0908)

> 背景、人物、人物が着けているもの（アングルを維持）、OpenPose、Depth Mapで分けます

Data: 182 likes, 190 bookmarks, 12,825 views (posted 2026-12-09). Source: https://x.com/riddi0908/status/2130465534869410204

### Split an Illustration into Layers with One Japanese Instruction — Collected (@notoro_ai)

> このイラストをレイヤー分離して

Data: 133 likes, 16 bookmarks, 2,847 views (posted 2026-12-09). Source: https://x.com/notoro_ai/status/2130362727872987549

### Split a Complex Fashion Image into Four Layers — Collected (@ximanuki)

> この画像をレイヤーに分割して

Data: 64 likes, 40 bookmarks, 15,356 views (posted 2026-12-09). Source: https://x.com/ximanuki/status/2130356721843573015

---

*Collected entries are added continuously. Each addition lands here with its label and source.*
