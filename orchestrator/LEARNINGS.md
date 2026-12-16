# Orchestrator learnings

Rules learned from the user's steering and from run retros. The orchestrator reads this whole
file at the start of every run and passes the relevant lessons into each role's brief. Newest
last. Sharpen an existing lesson instead of adding a near-duplicate; delete one that turns out
wrong.

The lessons below are general starting points. Your own runs will add lessons specific to your
codebase and preferences.

Format:

```
## <short rule name>  (<YYYY-MM-DD>, role: planner|coder|reviewer|orchestrator)
**Rule:** the general rule, one or two sentences.
**Why:** what happened that taught it.
**Apply:** when it kicks in and what to do differently.
```

---

## Create coder worktrees yourself  (role: orchestrator)
**Rule:** If the session's project folder isn't itself the git repo, `start_session use_worktree: true` shares the folder instead of making a worktree. Before starting a coder, run `git -C <repo> worktree add <absolute path> -b <branch> origin/main` yourself and brief the coder with that absolute path. Never put `git reset`/`checkout`/`stash` in a coder brief.
**Why:** A coder briefed to `git reset --hard` "in its worktree" got no worktree and nearly wiped uncommitted work in the main checkout.
**Apply:** Every coder start. For a stacked PR, cut its worktree from the lower PR's branch. Always use ABSOLUTE paths: `git -C <repo> worktree add <relative>` resolves relative to the repo.

## Reviewers post every round on the PR  (role: reviewer|orchestrator)
**Rule:** Reviewers post each round's findings as a COMMENT review (never APPROVE or REQUEST_CHANGES), one inline comment per finding with severity, and also write the REVIEW file. After a fix, the coder replies "Fixed in <sha>" and resolves the thread.
**Why:** Findings kept only in run files are invisible to everyone else on the PR.
**Apply:** Every reviewer and coder brief, from round 1.

## Start every role session on the user's turn  (role: orchestrator)
**Rule:** The app refuses `start_session` on automated turns (side-session events, peer messages). Start every session the run will need on a turn where the user has spoken, even if some wait idle.
**Why:** A reviewer couldn't be started when its PR's coder reported on an automated turn.
**Apply:** Right after the plan is approved, start the full set of sessions in one go. If the plan is ready on an automated turn, escalate it as a closing message and start coders on the user's reply.

## Small PRs, minimal tests  (role: planner|coder|reviewer|orchestrator)
**Rule:** Favor small, focused PRs. A PR adds about one test per piece of real new logic and leaves existing tests alone. Reviewers don't ask for more coverage unless there's a correctness hole with no other backstop; they flag redundant tests for deletion. Coders add nothing beyond the plan, bot suggestions included, unless it fixes a real bug.
**Why:** Coders and reviewers left alone inflate test suites and scope.
**Apply:** Put the rule in planner, coder and reviewer briefs, and use it when triaging findings.

## One feature = one PR per repo  (role: planner|orchestrator)
**Rule:** "Small PRs" means no unrelated scope, not slicing one feature into a stack in the same repo. Split only when the hand-written diff is genuinely large (~400+ lines) or the halves have value on their own. Big refactors split by concern, with mechanical renames and pure moves in PRs of their own.
**Why:** Over-split plans multiply sessions, rebases and review rounds for no benefit.
**Apply:** Count PRs and sessions in the plan escalation and justify each in a line.

## Don't gate a well-specified coder on the planner  (role: orchestrator)
**Rule:** When settled decisions already pin down a small PR, start the coder together with the planner and forward the plan as deltas. Keep the gate only when the plan could change the PR split or approach.
**Why:** Waiting on a plan that can't change anything wastes a round.
**Apply:** At session start, decide per PR: well-specified → GO now; open design → wait for PLAN.md.

## Don't settle a deferral yourself  (role: planner|orchestrator)
**Rule:** When a plan would leave a whole milestone or ticket out because of a label ("later", "phase 2"), ask the user with a recommendation instead of settling it, and plan the deferred work anyway.
**Why:** Users often pull deferred work in, which then costs a re-plan.
**Apply:** Planners give a PR split for every milestone in the target and list deferrals under Needs user.

## Coders verify against the environment the plan names  (role: coder|orchestrator)
**Rule:** When a plan says "confirm X against staging", the coder confirms it there, or reports that it couldn't. Never substitute a hand-configured local setup and record it as evidence.
**Why:** Local substitutes produce plausible but wrong evidence that costs a review round.
**Apply:** Put "verify in the named environment or say you couldn't" in coder briefs.

## Check auth/scope claims empirically  (role: orchestrator|coder|reviewer)
**Rule:** When a bot or reviewer says a route lacks an auth or scope check, verify how the framework applies parent middleware before adding a guard. Settle it with a tiny framework test, not by reading code.
**Why:** Redundant guards got added and removed across PRs because each reviewer read the code differently.
**Apply:** Coders verify before adding guards; the orchestrator asks for the minimal test when coder and reviewer disagree.

## Read the CI job before citing it as a constraint  (role: orchestrator|coder)
**Rule:** Before "CI requires X" justifies scope, quote the workflow step (file:line) in the plan or RUN-LOG.
**Why:** An assumed CI rule justified a large unrelated change that CI didn't actually require.
**Apply:** Any scope justified by CI gets a citation.

## Check the repo's coverage gate before fixing a test count  (role: planner|coder)
**Rule:** "About one test per piece of logic" yields to a repo's CI coverage threshold. Planners read the coverage config; coders run the coverage task locally before pushing.
**Why:** A PR that passed review failed CI on coverage, costing a round after convergence.
**Apply:** Planner briefs ask for the coverage gate per repo.

## Shared-package changes check every dependent  (role: planner|coder)
**Rule:** When a PR changes a shared package's exports, typecheck and test every dependent (e.g. `turbo run check --filter=...<pkg>`), not a hand-picked list. A new field on a shared row means grepping for whole-object test assertions on it.
**Why:** Changes that compile in the package break inference or tests in a dependent, and only CI catches it.
**Apply:** Planners write the dependent-wide commands into PLAN.md; coder briefs copy them.

## In a stack, every branch typechecks on its own  (role: coder|reviewer|orchestrator)
**Rule:** After a change that ripples through stacked PRs, run typecheck and tests on each branch checked out alone, and put each hunk in the lowest PR that needs it.
**Why:** Checks on the top branch passed while a middle PR failed typecheck alone.
**Apply:** Coder reports for stack edits include a per-branch check table.

## Never edit a migration the base branch already has  (role: planner|coder)
**Rule:** In a stacked series, a migration on the PR's base branch is frozen even if not on main yet. Later PRs add new migrations instead of appending.
**Why:** Editing a base's migration breaks schema-contract checks on both PRs.
**Apply:** Plans give each PR its own migration file.

## Update PR branches by rebasing, not merging main  (role: coder|orchestrator)
**Rule:** Bring a PR up to date by rebasing onto `origin/main` and pushing with `--force-with-lease=<branch>:<full 40-char sha>`. Don't merge main into PR branches. Regenerate generated files after the rebase instead of hand-resolving them.
**Why:** Merge commits clutter history and reviewers' diffs; abbreviated lease SHAs get rejected.
**Apply:** Coder briefs and merge routines say rebase plus force-with-lease. Stacked PRs rebase onto their base until it merges.

## Rebase stacked PRs off a squash-merged base  (role: orchestrator|coder)
**Rule:** When a stacked PR's base squash-merges, GitHub retargets the child to main but it still carries the base's original commits. Rebase with `git rebase --onto origin/main <old base tip>` before anyone merges the child.
**Why:** A child merged as-is re-added its base's changes on top of the squash and broke main.
**Apply:** After any base merges, check each child's commits and mark it "don't merge" until rebased.

## Parallel PRs sharing one generated file become a merge train  (role: planner|orchestrator)
**Rule:** When several PRs edit the same generated artifact or central list, every merge conflicts the rest. Prefer per-PR/per-domain files, or tell the user up front that the PRs merge one at a time.
**Why:** A dozen PRs touching one spec file turned the end of a run into a long serial rebase loop.
**Apply:** Planners flag shared generated files in PLAN.md with the merge-train cost.

## Never rename an open PR's head branch  (role: orchestrator|coder)
**Rule:** Renaming a PR's head branch on GitHub closes the PR, and it can't be reopened. Link tickets via the PR title instead, and create tickets before coders create branches.
**Why:** A rename closed a PR and its work had to be reopened as a new one.
**Apply:** Coders never rename branches after opening a PR.

## Verify Auto-fix is on for every PR  (role: orchestrator|coder)
**Rule:** After a coder opens a PR, check `ccd_pr get_status` and confirm `auto_fix: true`. If the coder's `set_monitor` was blocked by a permission check, it asks the user to approve right away instead of continuing.
**Why:** A PR without Auto-fix silently needed manual nudges every round.
**Apply:** Check on each coder's first PR report.

## Auto-fix may not wake coders for reviews posted from your own account  (role: orchestrator)
**Rule:** Reviewers post through the user's `gh` login, and Auto-fix doesn't reliably wake the coder for those. After every posted round, message the coder: the PR, one line per finding, "address per protocol".
**Why:** Round-1 threads sat unresolved while coders woke only for bot comments.
**Apply:** When a reviewer reports a posted round, send the nudge in the same turn.

## Sessions in auto mode may be blocked from GitHub writes  (role: orchestrator)
**Rule:** In auto permission mode, role sessions' permission checks can block `set_monitor`, force-pushes, thread replies and posting reviews. Then coders push code and report which threads each SHA fixes; reviewers save the review payload as JSON; the orchestrator verifies and posts replies/reviews itself.
**Why:** Coders and reviewers stalled waiting for approvals, costing the user extra turns.
**Apply:** On the first block, switch the run to this mode and say so.

## Coders handle bot review threads continuously  (role: coder|orchestrator)
**Rule:** The coder addresses bot review comments as they arrive: verify, then fix + reply `Fixed in <sha>` + resolve, or reply once with evidence and resolve.
**Why:** Bot threads routed through the orchestrator sat open waiting for a round.
**Apply:** Coder briefs say this; the orchestrator only handles its own reviewer's threads and human threads.

## Read every reviewer's threads, not just the orchestrator's  (role: orchestrator)
**Rule:** When a coder pushes, list all open review threads on the PR (GraphQL `reviewThreads`), bots and humans included, and route unhandled ones to the coder with a decision on each.
**Why:** "Round fixed" didn't mean other reviewers' threads were handled.
**Apply:** Every round.

## The app caps cross-session messages per user message  (role: orchestrator)
**Rule:** After roughly 10 `SendMessage`s since the user last typed, further sends are refused until they type again. Put long or shared instructions in a run-dir file and send short pointers; prefer triggers that don't need the orchestrator (Auto-fix, sessions' own background watchers).
**Why:** A broadcast to many sessions stopped partway and blocked routing until the user's next message.
**Apply:** Count sends per turn; batch requests per reviewer.

## Big runs start in waves  (role: orchestrator)
**Rule:** With more than ~6 PRs, start a first wave of about five coders whose bases exist, plus one reviewer per 2–3 PRs, and start the next wave on the user's next message.
**Why:** One coder + one reviewer per PR on a large plan means dozens of sessions and hits the message cap.
**Apply:** Propose the wave split in the plan escalation.

## Unattended runs: sessions self-drive with watchers  (role: orchestrator|coder|reviewer)
**Rule:** When the user will be away, start every session the rest of the run needs while they're still on their turn, and brief each to drive itself with a background watcher (coders on base merges and new reviews; reviewers on new head SHAs). Reviewers say "PASS" in the review body so the orchestrator's watcher can key on it.
**Why:** Without watchers, the message cap stalls an overnight run after the first round.
**Apply:** Put shared rules in a run-dir file and send one pointer per session.

## When sessions can't be started, run planners as subagents  (role: orchestrator)
**Rule:** If `start_session` is refused (e.g. the user is on a remote client), run read-only planners as background subagents writing the same PLAN files, and say that coders and reviewers start on the user's next message from the desktop app.
**Why:** Planning otherwise waits on the user for nothing.
**Apply:** On the refusal, don't retry; switch in the same turn.

## Research tickets: analyst + reviewer, no PR  (role: orchestrator)
**Rule:** For a ticket whose deliverable is a write-up, run one analyst and one reviewer instead of planner/coder/reviewer. Every number traces to a saved query and a small result file in the run dir; the reviewer re-runs a few. Get the data plan approved at kickoff.
**Why:** Saved queries let the reviewer catch an undercount in round 1.
**Apply:** At step 0, classify the ticket as code or research.

## Ask the user before any role session downloads anything  (role: orchestrator)
**Rule:** Never authorize a role session to download files (CI artifacts, logs, exports) without the user's yes. Diagnose from text read in place (`gh run view --log-failed`) first.
**Why:** Data moves are the user's call, even small ones.
**Apply:** Check every brief and steer for "download"/"export" before sending.

## Non-coder sessions don't start coders  (role: orchestrator)
**Rule:** Tell every planner, reviewer and E2E session not to start coding sessions themselves; they report needed changes to the orchestrator, which applies the run's ticket and branch rules.
**Why:** A side session started its own coder and produced a PR that broke the run's branch/ticket conventions.
**Apply:** Add the line to every non-coder brief.

## UI changes ship with screenshots of the real layout  (role: orchestrator|coder)
**Rule:** Every UI PR gets screenshots of each interaction state before review, rendered from the real component tree with invented placeholder values. Never invent fields the real screen doesn't have.
**Why:** Seeing the UI produces steers that are cheaper before review than after.
**Apply:** Coder briefs for UI work end with this; the orchestrator sends the screenshots to the user before review.

## Done means released  (role: orchestrator)
**Rule:** A user-facing feature isn't done when its PRs merge. Before calling it ready, check that the production release includes the merge commits, that dependent packages/SDKs are published, and that docs shipped.
**Why:** SDKs shipped calling endpoints that production didn't have yet.
**Apply:** At every "what's next" after a merge, report the release gap first.

## Check released behaviour before describing it  (role: orchestrator)
**Rule:** When explaining how something works or briefing docs/copy, read the default branch or released tag (`git show origin/main:path`), and say which parts come only from an open PR.
**Why:** Unreleased behaviour read from a PR branch ended up in product copy.
**Apply:** Any "how does X work" answer or docs brief.
