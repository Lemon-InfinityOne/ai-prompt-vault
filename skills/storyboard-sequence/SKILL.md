---
name: storyboard-sequence
description: Turn a short story or beat list into a sequence of image prompts (storyboard / manga panels / picture-book pages) that share one character anchor and one style block, so the same character survives every scene. Use when the user wants a storyboard, a manga episode, a picture-book page sequence, or a multi-panel prompt set from a story.
---

# Storyboard Sequence

Convert story beats into production-ready scene prompts. The structure that works: **anchor (verbatim) + style block (verbatim) + one scene sentence (the only thing that changes)**.

## Inputs

- A character anchor — if the user doesn't have one, build it first with the `character-sheet` skill.
- A style block — one named style with a constrained palette and explicit negatives (e.g. "No soft watercolor wash, no pastel, no photorealism").
- The story as 3–12 beats. If the user gave prose, split it into beats yourself: one beat = one image = one visible moment.

## Output format

For each beat, one prompt:

```
SCENE <n> — <beat title>
<character anchor, verbatim>
<style block, verbatim>
Scene: <one sentence — who, where, doing what, one emotion>. 
```

Plus a header listing: anchor, style block, recurring-location anchors, and a defect watchlist (the 2–3 drifts most likely in this set).

## Rules

1. **Never edit the anchor between scenes.** Not a word. Rewording is drift.
2. **One moment per scene.** Two actions in one prompt splits the model's attention and the character pays for it.
3. **Escalate shots.** Wide (place) → medium (action) → close (reaction) reads as a story; twelve medium shots read as a catalogue.
4. **Text stays out.** No signs, captions or speech balloons inside generated images — models garble and duplicate text. Letter afterwards.
5. **Fix one panel, not the book.** When a scene fails, add one targeted sentence (usually scale or a missing anchor) and regenerate that scene only.
6. **Sidekicks and locations get anchors** before scene 1, not after they drift (see `character-sheet`).

## Workflow

1. Confirm or build the anchor and style block.
2. Split the story into beats; show the beat list before writing prompts if the user hasn't seen it.
3. Write the full prompt set in the output format.
4. Close with the defect watchlist and the fix-one-panel rule, so the user knows what to check in the outputs.

## Provenance

Method distilled from production use in Genify story projects. Tested sets using exactly this structure (with honest defect notes): https://github.com/Lemon-InfinityOne/ai-prompt-vault/blob/main/manga-prompts.md · Produce the whole sequence as a finished story: https://gogenify.com
