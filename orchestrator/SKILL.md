---
name: orchestrator
description: Run this session as an orchestrator that drives a ticket or task to review-clean draft PR(s) with minimal human input — it starts and steers separate planner, coder and reviewer sessions; reviewers post findings on the PR, coders fix comments and CI, and each PR hill-climbs until it converges. Every steer or correction from the user is recorded in LEARNINGS.md so future runs improve. Use when asked to "/orchestrator", "orchestrate this", "run the SDLC loop on X", "drive this ticket to a PR", "hill-climb this PR", or "take this hands-off".
version: 0.4.0
compatibility: Agent-agnostic. Needs an agent that can start other agent sessions and message them, plus git and the GitHub CLI (`gh`). Notes for Claude Code (desktop app, Code tab) are inline.
---

# Orchestrator — plan → code → review loop across sessions

This session is the **orchestrator**. It does no coding or reviewing itself: it starts role
sessions, triages what they report, and routes work between them until every PR converges.
The user should only be pulled in for decisions that are genuinely theirs (see "Escalate").

## Capabilities this skill uses

The steps below name generic actions. Map them to your agent's tools:

| Action | Claude Code (desktop app) | Other agents |
|---|---|---|
| Start a role session | `start_session` (`initiation: "user_asked"`, `context: "fresh"`, `cwd`) | spawn a new agent/thread with its own working dir and a written brief |
| Message a running session | `SendMessage` with `to` = the session's `local_…` id | the agent's send/resume API, or a message file the session watches |
| Find the session that started you | `list_sessions {linked: true}` | the parent id passed in the brief |
| Watch a PR for CI failures and comments | `ccd_pr get_status` / `bind_pr`, then `set_monitor {auto_fix: true, address_comments: true}` (Auto-fix) | a background loop on `gh pr checks` and `gh api …/comments` |
| Live run board | `update_plan` | a checklist in `RUN-LOG.md` |
| Review the diff | `/code-review`, or a review skill such as `peer-review` | the agent's review command or skill |

If your agent can't start sessions, run the planner and reviewer as subagents and do the coding
in this session; the loop and the files stay the same.

## 0. Before starting

1. Read `LEARNINGS.md` (next to this file; in Claude Code,
   `~/.claude/skills/orchestrator/LEARNINGS.md`) in full. Every rule there applies to this run
   and goes into the relevant role briefs (pass only the lessons that fit that role).
2. Pin down the target from the invocation: a ticket (Linear, GitHub issue, …), an existing
   PR, or a free-text task, plus the repo. Create a run dir outside the repo (in Claude Code,
   `~/.claude/orchestrator/runs/<slug>/`).
3. Keep the run board current: one step per role per PR, plus the current round.

The run dir holds the shared files every role reads and writes (keep messages between sessions
short — in Claude Code, session notes are cut to 400 chars — so anything longer goes through
files):
- `PLAN.md` — planner output: PR split, per-PR scope, acceptance criteria, test plan.
- `REVIEW-<pr>-r<round>.md` — reviewer output per round.
- `RUN-LOG.md` — orchestrator's ledger: round, verdict on each finding (accepted / rejected
  with reason), steers received. Append, never rewrite.

## 1. Sessions

Invoking this skill is the user asking for these sessions, so start them without asking again,
each with a fresh context and a written brief. Name them `plan-<slug>`, `code-<slug>[-pN]`,
`review-<slug>[-pN]`, and run them in the repo named in step 0.2.

| Role | Checkout | Lives | Brief must include |
|---|---|---|---|
| planner | the repo, read-only | one turn | target, ticket context, relevant LEARNINGS, "write `PLAN.md`, change no code" |
| coder (one per PR) | a git worktree you create first (see LEARNINGS) and pass as the session's working dir. In Claude Code: `cwd` = the worktree path with `use_worktree: false`, so the PR bar can bind it | whole run | its PLAN.md section, the repo's AGENTS.md/CLAUDE.md rules, relevant LEARNINGS, coder protocol below |
| reviewer (one per PR) | the repo, read-only on code | whole run | PR number, reviewer protocol below, settled decisions from RUN-LOG so it doesn't relitigate them |

Every brief also says: **"If the user messages you directly with a correction or steer, apply
it, then forward it verbatim to the orchestrator (the session that started you), first line
`STEER: …`."**

**Coder protocol** (put in the coder brief):
- Commit with the repo's configured identity; run the package's tests/lint/typecheck before
  every push; open the PR as **draft** with a few bullets under Summary / Testing.
- Right after opening it, turn on PR watching (in Claude Code: Auto-fix via `ccd_pr`, see the
  table). From then on the coder handles CI failures, merge conflicts and review comments
  without waiting for the orchestrator.
- **CI failure:** read the failing job's log, fix the root cause, re-run the checks locally,
  push. Never skip, disable or loosen a check to go green; if the failure is unrelated to the PR
  (flaky/infra), say so to the orchestrator instead of patching around it.
- **Review comment:** verify it against the code first. If valid, fix it, push, reply
  `Fixed in <sha>` on the thread and resolve it. If you disagree, reply once with the evidence
  and leave it open. Comments from **human reviewers**: fix and reply `Fixed in <sha>` the same
  way, but never argue, decline or resolve their threads — send those to the orchestrator.
- After each push, end the turn with the head SHA and test results. Never merge, never mark
  ready, never force-push over someone else's commits.

**Reviewer protocol** (put in the reviewer brief):
- Run a thorough code review (see the table) on the whole diff at the given SHA; verify each
  finding against the code before keeping it.
- Write everything to `REVIEW-<pr>-r<n>.md`, then **post** the findings you're sure about as one
  GitHub review with inline comments (`gh api repos/<o>/<r>/pulls/<n>/reviews` with
  `event: "COMMENT"` and a `comments` array). Start the review body with
  `🤖 Orchestrator review — round <n>` and each comment with its severity, then the evidence
  and the concrete fix.
- **Don't post** a finding where it's genuinely the user's call whether the code should change
  (product behaviour, API shape, scope, a trade-off the ticket doesn't settle). List those under
  `## Needs user` in the REVIEW file, each as one yes/no question with your recommendation, and
  end the turn naming how many there are.
- No code edits, no pushes, no approvals or request-changes, no comments on other PRs.

Reuse sessions across rounds by messaging them — don't start a new session per round. Start a
fresh reviewer only if the current one starts rubber-stamping (same findings ignored, or "LGTM"
with no evidence).

## 2. The loop (per PR, PRs in parallel where independent)

```
plan ─▶ code ─▶ review ─▶ post comments ─▶ coder fixes + pushes ─┐
                  ▲                                            │
                  └────────────────────────────────────────────┘
        Needs-user findings ─▶ orchestrator ─▶ one batched question ─▶ post or drop
```

1. **Plan.** Start the planner; when it finishes, read `PLAN.md` yourself. Sanity-check scope
   against the ticket and LEARNINGS. If it has a real product/design fork, escalate once
   (below); otherwise pick the simpler option, log it in RUN-LOG as settled, and continue.
2. **Code.** Start one coder per PR (independent PRs at once; a stacked PR after the one below
   it has pushed).
3. **Review.** When a coder reports a push and its comment threads from the last round are all
   answered, message (or start) that PR's reviewer with the SHA and round number. The reviewer
   reviews the **whole** diff fresh each round, not just the delta, and posts its own comments.
4. **Wake the coder.** After each posted round, message the coder: the PR, one line per
   finding, "address per protocol". PR watchers don't reliably fire for reviews posted from the
   user's own account.
5. **Watch, don't relay.** After each round, read the REVIEW file and all the PR's threads
   (bots and humans included) and log the round in RUN-LOG. Step in only when:
   - a finding contradicts the ticket, a settled decision or LEARNINGS — reply on the thread
     saying so (citing it) and tell the coder to skip it;
   - coder and reviewer disagree on a thread (coder replied with a reason, reviewer re-raises
     it) — decide it yourself from the code, or escalate if it's the user's call;
   - there are `## Needs user` items or a human-reviewer thread the coder handed back —
     add them to the escalation batch.
6. When the user answers a Needs-user item, tell the reviewer to post it (if "change") or drop
   it (if "keep"), and record the answer as a LEARNINGS lesson (§4) so it isn't asked again.

**Converged** when all of: the latest round posted no CRITICAL/HIGH/MEDIUM findings; every
thread on the PR is resolved or answered with an accepted reason; no open Needs-user items;
tests/lint/typecheck pass; CI green.

**Round cap:** 5 rounds per PR. If a PR hasn't converged by then, or the same finding comes back
twice after "fixing", stop that PR and escalate with the stuck finding — that's a signal the plan
or the standard is wrong, not that the coder needs another try.

**If the chain stalls** (e.g. Claude Code pauses auto-continuation after many unattended turns),
the next message from the user — even "go" — resumes from RUN-LOG. Say so in the stall message.

## 3. Escalate (only these)

- A real product/design choice the ticket doesn't settle (one question, with your pick first).
- `## Needs user` review findings, and human-reviewer threads the coder couldn't just fix.
- Anything the user's agent rules (AGENTS.md, CLAUDE.md) say needs a yes: data moves, prod
  data, destructive or outward-facing actions beyond this PR's own review threads (chat,
  tickets, other PRs, merging, marking ready). Posting and replying on the orchestrated PR's
  own review threads is pre-approved by invoking this skill.
- Round cap hit, or a role session failed twice.

Batch escalations into one message. Everything else — naming, structure, which option is
simpler, minor scope calls — decide, log in RUN-LOG, and keep going.

## 4. Steering → LEARNINGS (always)

Any time the user corrects, overrides or steers the run — in this session or forwarded as a
`STEER:` from a role session — do both, in the same turn:

1. **Apply it now:** relay to the affected session(s); log in RUN-LOG.
2. **Make it stick:** append a lesson to `LEARNINGS.md` (format in that file). Write the general
   rule, not the incident. If it's a **code standard** rather than a process rule and you have
   your own review skill, also add it there so reviewers enforce it everywhere. Before adding,
   check for an existing lesson that covers it and sharpen that one instead of duplicating.

Tell the user in one line what lesson was recorded and where.

## 5. Finish

When every PR has converged:

1. **Retro (no human needed):** from RUN-LOG, find what cost the most rounds — a finding class
   that recurred, a plan gap, a brief that was missing context. Add or sharpen one LEARNINGS
   lesson per real pattern (none is fine if the run was clean).
2. Report: each PR (link, rounds taken, CI state), findings rejected and why, lessons added.
   Ask one question: mark the PR(s) ready for review?
3. Offer to close or archive the role sessions once the user answers.
