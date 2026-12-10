# AI Prompt Vault

**→ [Browse the vault as a web page](https://lemon-infinityone.github.io/ai-prompt-vault/)** — every play as a card with its result image, its numbers, and a way to try it.

**Prompts for image generation, video generation, installable skills, and manga — collected, credited, and (in the manga section) actually tested.**

Most prompt libraries scrape thousands of posts and never run a single one. This vault is built differently:

- **Four sections, one vault** — [Image prompts](#image-prompts) · [Video prompts](#video-prompts) · [Skills](#skills) · [Manga prompts](#manga-prompts)
- **One play, one prompt** — the vault is organised by play, not by post. When the same play appears in fifty posts, only the highest-engagement version is kept, with its numbers shown.
- **Every entry carries its source and a result image** — official example, collected post, or our own production. No mystery prompts, no text-only entries.
- **✅ Tested means tested** — entries marked ✅ were run by the maintainers, and the real output (including what drifted or failed) is documented next to the prompt. Unmarked entries are collected as-is and labelled as such.
- **Free, no login, copy and go.**

Maintained by the team behind [Genify](https://gogenify.com) — the tool that turns a story into an illustrated manga or storybook with the same character on every page. Single-image prompts work in any generator; the manga section is where a sequence of prompts becomes a story, and that is what Genify is built for.

---

## Image Prompts

General text-to-image and image-editing prompts: transformations, posters, grids, portraits, illustration styles.

→ **[Browse image prompts](image-prompts.md)** — starter set live, collected entries added continuously.

## Video Prompts

Text-to-video and image-to-video prompt structures: camera language, first/last-frame control, character-led clips.

→ **[Browse video prompts](video-prompts.md)**

## Skills

Prompts packaged as **installable agent skills** (SKILL.md format for Claude Code, Cursor and compatible agents) — not text you copy, but capabilities you install once and call by name.

→ **[Browse skills](skills/README.md)**

| Skill | What it does |
| --- | --- |
| [character-sheet](skills/character-sheet/SKILL.md) | Builds a complete character anchor (appearance, outfit, palette, negative anchors) that keeps one character consistent across images |
| [storyboard-sequence](skills/storyboard-sequence/SKILL.md) | Turns a short story beat list into a sequence of scene prompts that share one character anchor and one style block |

## Manga Prompts ✅

The deep section. Multi-scene manga and picture-story prompt sets where the character, outfit and style must survive from panel to panel — the category the big general libraries barely cover. Every set here was run in production by the maintainers, with honest quality notes: what held, what drifted, what to watch for.

→ **[Browse manga prompts](manga-prompts.md)**

Featured tested set — **Milo & Biscuit, modern gouache** (4 scenes, one boy, one dog, one style block):

> Character anchor: *Milo, a 7-year-old boy with messy chestnut-brown hair, freckles, a green hooded raincoat, mustard-yellow sweater, blue jeans and red sneakers; and Biscuit, a small brown-and-white dog with floppy ears and a red collar.*
>
> Style block: *Contemporary gouache picture-book illustration: flat bold shapes, limited palette of deep teal, rust orange, mustard and cream, visible dry-brush gouache texture and paper grain, strong silhouettes, confident editorial composition with generous negative space. No soft watercolor wash, no pastel, no photorealism.*
>
> ✅ Tested result: style and palette held across all 4 scenes; the boy's face, hair and outfit stayed consistent. Honest defect: the dog drifted (ear length and body size vary between scenes) — a dog needs a stronger anchor than one line. Full set and notes in [manga-prompts.md](manga-prompts.md).

**→ [Run a full story sequence like this in Genify](https://gogenify.com)**

---

## How entries are labelled

| Label | Meaning |
| --- | --- |
| ✅ Tested | Maintainers ran it; output and defects documented |
| Official | Published by the model maker as an official example |
| Collected | Gathered from a public post; original author credited in [SOURCES.md](SOURCES.md), prompt reproduced as published |
| Template | A reusable structure written by the maintainers, not a single finished prompt |

## Contributing

Found a prompt worth keeping, or ran one of ours and got a better result? Open an issue or PR with the prompt, the model used, and the output. Tested contributions (prompt + real output + honest notes) are the fastest way in. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Prompts credited to original authors belong to those authors and are reproduced for reference with a source link. Maintainer-written templates and skills are MIT licensed.
