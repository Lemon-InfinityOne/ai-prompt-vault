# Skills

Prompts packaged as installable agent skills (SKILL.md format). Instead of copying text, you install the skill once and your agent (Claude Code, Cursor, or any SKILL.md-compatible tool) applies the method whenever the task matches.

## Install

Copy the skill folder into your agent's skills directory, e.g. for Claude Code:

```
~/.claude/skills/<skill-name>/SKILL.md
```

## Available skills

| Skill | What it does | File |
| --- | --- | --- |
| character-sheet | Builds a verbatim character anchor (appearance, outfit, palette, negative anchors) that keeps one character consistent across images | [SKILL.md](character-sheet/SKILL.md) |
| storyboard-sequence | Turns story beats into a sequence of scene prompts sharing one anchor and one style block | [SKILL.md](storyboard-sequence/SKILL.md) |

Both skills come from the tested production method documented in the [manga section](../manga-prompts.md). New skills are added as their underlying methods get tested in production.
