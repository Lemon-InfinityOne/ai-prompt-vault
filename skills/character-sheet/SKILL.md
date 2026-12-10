---
name: character-sheet
description: Build a production-ready character anchor for AI image generation — a verbatim-reusable text block (appearance, outfit, palette, negative anchors) that keeps one character consistent across many images, manga panels, or storybook pages. Use when the user wants to create a character, keep a character consistent, fix character drift, or prepare a character sheet / anchor before generating a series of images.
---

# Character Sheet

Produce ONE anchor block the user can paste, unchanged, into every image prompt for this character. Consistency comes from verbatim repetition, not from better adjectives.

## Output format

```
CHARACTER ANCHOR — <name>
<Name>, a <age>-year-old <role/identity> with <hair: colour, length, style>, <face: 2–3 fixed features — eyes, brows, freckles, scar, glasses>, <build/height cue>, wearing <outfit: garment + colour + one distinctive item>, <one signature accessory>.
Palette: <3–5 colours that belong to this character>.
Negative anchors: no <the 3 most likely drifts: e.g. no long hair, no blue eyes, no adult proportions>.
```

## Rules

1. **One outfit.** A character with three outfits is three characters. Additional outfits get their own anchor blocks, labelled separately.
2. **Anchor the sidekick separately.** Animals and companions drift more than leads. A pet gets its own two lines: species/breed look, ear/tail shape, body size relative to the lead ("reaches the boy's knee"), one marking.
3. **Anchor recurring places too.** If a house, shop or vehicle appears in more than one scene, it gets one anchor sentence (colour, material, one feature). Unanchored locations change silently.
4. **Distinctive beats pretty.** One odd, specific feature (a star hairpin, one missing tooth, a patched elbow) does more consistency work than a paragraph of beauty adjectives.
5. **Keep text out of the image.** Anchors describe the character, never signage or captions — models duplicate and garble text.
6. **Scale needs a sentence.** If the character must appear next to doors, adults or vehicles, add an explicit scale cue ("half the height of the door").

## Workflow

1. Ask for (or infer from the user's material): identity, age, hair, 2–3 face features, outfit, signature item. If the user gave a reference image, extract these from it instead of asking.
2. Write the anchor block in the format above. Keep it under 60 words — anchors are pasted into every prompt, so length is a recurring cost.
3. Hand back: the anchor block, the palette, the negative anchors, and one test scene prompt (anchor + one simple scene sentence) so the user can verify the character before producing a series.

## Provenance

Method distilled from production use in Genify story projects, including the tested Milo & Biscuit sets in this vault's manga section — where the lead held across every scene and the under-anchored dog did not. More tested sets: https://github.com/Lemon-InfinityOne/ai-prompt-vault/blob/main/manga-prompts.md · Run a full story with an anchor: https://gogenify.com
