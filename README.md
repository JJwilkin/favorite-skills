# favorite-skills

Claude Code skills I use day to day.

## Skills

- [`orchestrator`](orchestrator/SKILL.md): turns a session into an orchestrator that drives a ticket to review-clean draft PRs. It starts separate planner, coder and reviewer sessions, routes review findings and CI failures between them, and records every correction you make in `LEARNINGS.md` so later runs improve.

## Install

```bash
git clone https://github.com/JJwilkin/favorite-skills.git
cp -r favorite-skills/orchestrator ~/.claude/skills/
```

Then ask Claude Code to `/orchestrator <ticket or task>`.

## Requirements (orchestrator)

- The Claude desktop app's Code tab. The skill uses its session tools (`start_session`, `SendMessage`, `list_sessions`) and PR tools (`ccd_pr` Auto-fix).
- The GitHub CLI (`gh`), signed in, for posting reviews and reading threads.
