# Claude Code instructions

@AGENTS.md

## Claude Code notes

- Claude Code is the third supported host, alongside Codex and GitHub Copilot. It follows the same root `AGENTS.md` (imported above) and the same shared Skill `.agents/skills/english-coach/SKILL.md`; there is no separate Claude workflow or learning database.
- Claude Code discovers Skills only in `.claude/skills/`. The Skills there are thin wrappers that point to `.agents/skills/`; they add no rules. Entry points: `/start-english`, `/start-english --weekend`, `/english-progress`, and `/english-coach start-english` or `/english-coach english-progress`.
- Use Claude Code's native Read, Edit, Write, Bash, or PowerShell tools. Follow the shared Skill's portable-runtime rules for the Python launcher, shell quoting, and the learner's local date. Respect Claude Code's permission prompts; a push still needs the learner's explicit yes in the current conversation.
- `.claude/settings.json` pre-approves only the learning scripts, read-only Git checks, `git pull --ff-only`, and the Skill's session commit (`git add -- data logs`, `git commit -m "Session ..."`). `git push` always asks.
