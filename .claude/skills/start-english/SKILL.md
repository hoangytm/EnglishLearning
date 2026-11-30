---
name: start-english
description: "Start or resume Vietnamese-to-English practice with /start-english in Claude Code. Forward optional --weekend to the shared English Coach workflow."
argument-hint: "[--weekend]"
disable-model-invocation: true
---

# Start English Learning (Claude Code wrapper)

Request: `start-english`. Arguments: `$ARGUMENTS`

Forward any supplied `--weekend` argument (also written `-- weekend` in chat) to the shared workflow; do not drop it when delegating.

Read `AGENTS.md`, `.agents/skills/start-english/SKILL.md`, and `.agents/skills/english-coach/SKILL.md` in full. Follow that shared Skill's learning workflow and portable-runtime rules to prepare or reuse today's lesson and start or resume practice. Do not define a separate workflow here.
