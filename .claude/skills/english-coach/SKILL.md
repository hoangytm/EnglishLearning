---
name: english-coach
description: "Vietnamese-to-English practice with Active Recall and Spaced Repetition: start or resume today's saved lesson (20 questions, or 30 with --weekend), review learned errors, or report progress read-only. Use when the user asks to study English, practise translation, review, or check progress; not for ordinary word-meaning or technical questions."
argument-hint: "[start-english [--weekend] | english-progress]"
---

# English Coach (Claude Code wrapper)

Arguments: `$ARGUMENTS`

This is the Claude Code entry point for the shared Skill. Read `AGENTS.md` and `.agents/skills/english-coach/SKILL.md` in full, then follow that shared Skill exactly. `start-english` (with any `--weekend` argument forwarded) selects the learning workflow; `english-progress` selects the read-only progress workflow. Do not define a separate workflow here.
