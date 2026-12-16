# favorite-skills

Agent skills I use day to day. Each one is a folder with a `SKILL.md` (the
[Agent Skills](https://agentskills.io) format), so any coding agent that loads skills can use
them. Where a step depends on a specific agent, the skill says how to do it in Claude Code.

## Skills

- [`orchestrator`](orchestrator/SKILL.md): turns a session into an orchestrator that drives a ticket to review-clean draft PRs. It starts separate planner, coder and reviewer sessions, routes review findings and CI failures between them, and records every correction you make in `LEARNINGS.md` so later runs improve.
- [`peer-review`](peer-review/SKILL.md): a skeptical, evidence-driven review of a PR or diff. It covers correctness, risk and security, then does a simplicity pass and a clean-code pass, and reports findings by severity with `path:line`.

## Install

```bash
git clone https://github.com/JJwilkin/favorite-skills.git
```

Copy the skill folders you want into your agent's skills directory:

- **Claude Code:** `cp -r favorite-skills/<skill> ~/.claude/skills/`, then run `/<skill>`.
- **Other agents:** copy the folder into that agent's skills directory, or point the agent at the `SKILL.md`.

## Requirements

- `git`, and the GitHub CLI (`gh`) signed in for PR targets.
- `orchestrator` needs an agent that can start other agent sessions and message them. In
  Claude Code that's the desktop app's Code tab. The skill's first table maps each action
  to Claude Code tools and to what other agents need.
