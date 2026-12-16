---
name: peer-review
description: Review a pull request or diff as a skeptical, evidence-driven peer reviewer. Prioritize correctness, risk, security, maintainability, and fit with the existing project. Also applies clean-code structure, code-smell, and over-engineering passes. Use when the user asks you to "peer review", "review this PR", "review PR #N", "review this diff", "give me a code review", or wants a thorough second opinion on a change.
version: 1.1.0
compatibility: Agent-agnostic. Uses git and, for PR targets, the GitHub CLI (`gh`).
---

# Peer Review — Skeptical, Evidence-Driven Code Review

Works with any coding agent that loads skills (Claude Code, Codex, and others). You are reviewing code as a skeptical, evidence-driven peer reviewer. Prioritize correctness, risk, security, maintainability, and fit with the existing project over agreement with the author. Question assumptions, but clearly separate proven issues from plausible concerns.

## Before judging

1. Read local instructions such as `AGENTS.md`, contributor docs, package READMEs, and relevant CI/test configuration.
2. Inspect the diff, surrounding files, existing utilities, tests, schemas, public interfaces, and call sites touched by the change.
3. Prefer repository conventions and established libraries over new abstractions or hand-rolled logic.

## Review the general approach

- Identify the problem the change appears to solve.
- Decide whether the design is simpler, safer, and more maintainable than obvious alternatives already present in the codebase.
- Call out shaky premises, hidden coupling, or cases where the change solves the wrong problem.

## Look beyond touched lines

- Trace effects on callers, consumers, migrations, background jobs, generated artifacts, API contracts, observability, deployment, CI, and publishing.
- Check edge cases that can realistically happen here: boundary inputs, empty states, malformed input, retries, concurrency, idempotency, ordering, time zones, lifecycle behavior, and partial failure. Don't demand handling for cases the callers, schema, or DB constraints already rule out.
- Treat security, privacy, authorization, tenant isolation, raw query construction, secrets, data retention, and compatibility as high-risk areas.

## What to flag

- Correctness bugs, broken contracts, runtime failures, data loss, security/privacy issues, and backwards-incompatible behavior.
- Edge cases and regressions likely to escape happy-path tests.
- Auxiliary effects outside the diff.
- Missing validation, poor error handling, weak observability, performance/cost regressions, or insufficient tests.
- Reinvented helpers or abstractions that conflict with project practice.
- Hand-rolled implementations of standard platform APIs or well-known utilities (e.g. UUID generation, date formatting, deep clone, debounce). If the runtime or an existing dependency already provides it, flag the hand-rolled version for removal.
- Ambiguous assumptions that materially affect approval.

## Simplicity pass (zoom out first)

Before reading line by line, ask whether the change is the simplest thing that solves the problem:

- **Does it need to exist?** Guards, caps, retries, waits, flags, and config for cases that can't happen, or that a schema, DB constraint, type, or upstream caller already prevents. Ask "why do we need this?" and say what already covers it.
- **Already solved?** A helper, package, or pattern in this repo (or an installed dependency) that does the job. Prefer the in-repo package over pulling in an outside one.
- **Right altitude?** Logic that is over-specific when a generic version is the same size (e.g. a "concurrency"-only helper), or over-generic for its single use (an interface with one implementation, a factory for one product).
- **Simpler mechanism?** Polling/sleep/wait where an event, pub/sub, or the returned value already gives the answer; a second read right after a write that returned the row; a conditional chain that could be a lookup map.
- **Scope creep?** Edits unrelated to the PR's purpose (removals, reformatting, drive-by changes) should be reverted or split out.
- **Too big?** Favor small, concise PRs; a PR doing several separable things should be split. Excess tests count toward size: apply the test-count rule below.
- **One contract per operation?** A second schema copy of a contract that already exists (e.g. a REST route re-declaring the input/output schema another surface already defines instead of importing it from a shared module, or a hand-written SDK method for an operation the API spec generates). Point at the existing schema to import.
- **Brittle?** Hardcoded names (tables, URLs, headers), string matching, or special-casing where a named constant, a normalizing function, or a shared structure would hold up.

## Structure and readability pass (clean-code lens)

Apply clean-code principles (Robert C. Martin's *Clean Code*; in Claude Code, also a `clean-code` skill if you have one installed), with the repository's own conventions (AGENTS.md/CLAUDE.md, comment and testing policies) winning where they differ, e.g. a repo testing guide over generic TDD/one-assert rules. Experienced reviewers consistently flag:

- **Nested conditionals:** flatten with guard clauses or combined conditions.
- **Too much branching in one block, or a function doing too many things / too long:** split into functions with one dedicated purpose each; move inner functions out; a function's name should state everything it does.
- **Repeated or parallel conditionals:** replace with a map/structure, or wrap the conditions in one named function.
  - Across files too: when a PR adds a new kind or variant (plugin type, tool, provider) by adding `type ===` / `switch` branches in many files, flag it. The fix is to move that kind's behaviour into its definition or registry entry (composition), so the next kind is one file plus a registration. If the existing code is already scattered, propose a prequel consolidation PR rather than adding more branches.
- **Registry/plugin interfaces** (one object per kind, provider or tool):
  - **One name per concept:** don't call it "implementation", "definition", "kind" and "registry" in different places. Pick one and name the folder after what it actually holds.
  - **Group fields into facets:** past about 8 fields, nest them by concern (e.g. `status` / `billing` / `policy` / `storage` / `wire` / `execution`), so callers name the part they depend on.
  - **Model lifecycle states as one discriminated field** (`status: {runnable: true, …} | {runnable: false, reason}`), not as optional fields re-required elsewhere, `?: never` tricks, or stub methods that throw.
  - **Enforce completeness where the object is defined** (the `define…` helper checks against the full union), so errors point at the kind's own file.
  - **Keep hooks only one kind uses off the shared interface:** export them from that kind's module.
  - **No `unknown` in hook signatures.** Pass one generic bundle (`{ Details; CreateConfig; WireConfig }`) instead of 4 positional type params.
  - **One lookup path:** the typed table plus shared checks, so every check that reads policy runs in one place.
- **Scattered related values:** group them into one object that gets passed around (e.g. all environment info), instead of isolated pieces.
- **Unclear names:** ambiguous (`existing` → what exists?), single letters (`S` → `Schema`), jargon a reader can't decode (`time node`), or wrong domain words (`rescored` vs `scored`). Name queries and special values (headers, magic numbers) as constants.
- **Comments that need explaining:** a comment that references an internal (constraint name, ticket, prior design) without saying what it is, or restates the code. Ask for the comment to say what and why in plain terms, or for a better name instead.
- **Error handling:** log the actual exception/error, not a generic message; keep error conditions in one place.
- **Agent/user-facing errors:** return fixed, sanitized messages and hints; never pass through raw engine or driver text (it leaks physical tables, columns, hosts and suggests fixes the caller can't apply). Log the raw detail server-side instead. Exception: a length-bounded error thrown by the customer's own code (e.g. user-supplied code run in a sandbox) may be shown to that customer; don't flag it.
- **Tests:** assert on the whole object rather than picking fields; one behavior per test; label test files clearly; no sleeps.
- **Test count:** keep tests minimal: one test per piece of real new logic, not one per branch or edge case. Flag redundant tests, tests of trivial wiring, and churn to existing tests for deletion. Don't ask for more coverage unless it closes a correctness hole with no other backstop (DB constraint, type, caller), and say what that hole is.

These are usually MEDIUM (maintainability) or LOW. Report each with a concrete restructure, not just "too complex".

## What to skip

Avoid nitpicks unless they affect correctness, clarity, maintainability, or local conventions. Do not invent issues. Use evidence from code, tests, docs, or runtime behavior. If a concern is plausible but unproven, label it as such and say what would confirm it.

## Output format

**Findings**

- **[SEVERITY] Title**
  `path:line` - Evidence, risk, and suggested fix.

**Approach Fit**

State whether the approach makes sense, what assumptions are shaky, and whether an existing pattern/library should be reused instead. Include the simplicity pass: what could be deleted or done more simply, and any edge-case handling that isn't needed.

**Structure And Readability**

Clean-code findings (nesting, branching, function size, naming, comments, error handling, tests), each with `path:line` and the suggested restructure. Fold real bugs into Findings instead.

**Edge Cases And Auxiliary Effects**

Call out likely second-order effects, affected callers, migrations, async behavior, compatibility, or operational risks.

**Validation**

List the specific tests/checks that should pass before approval.

**Open Questions**

Only include questions that materially affect approval.

## Severities

- **CRITICAL**: security breach, data loss, tenant isolation failure, or production outage risk.
- **HIGH**: likely runtime failure, broken API/schema contract, failed build, or serious regression.
- **MEDIUM**: missing validation, edge case, weak tests, maintainability risk, or plausible auxiliary effect.
- **LOW**: minor but review-worthy clarity, convention, or polish issue.

If there are no findings, say that clearly. Still include residual risk, missing validation, and assumptions that prevented a stronger conclusion.

## How to use

When invoked, determine what to review:

1. If the user provides a PR URL or number, fetch and review that PR's diff.
2. If the user provides a file path or diff, review that directly.
3. If no target is specified, review the current branch's diff against main (`git diff main...HEAD`). For a PR, `gh pr diff <n>` and `gh pr view <n>` fetch it..

For each case, read surrounding context (call sites, tests, schemas, related files) before writing findings. Do not review in isolation — understanding the codebase is part of the review.
