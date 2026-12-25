---
name: check-pr
description: Use when checking a pull request for review comments, reviewer status, CI/approval status, or resolving code review feedback, including repository-specific review workflows.
---

# Check PR

Perform one bounded inspection/fix pass and report status. Do not automatically request another review or wait for a manual review.

## Repository review policy

Read the repository's `AGENTS.md` and `CLAUDE.md`, including `## Standing answers` and review workflow sections. Explicit conversation instructions take precedence. Never invent a provider, mention, command, or mandatory review gate.

Report the policy outcome:

- **No automated trigger:** do not post a review request.
- **Documented trigger:** use only that exact trigger when the user explicitly requests it. Do not trigger reviews automatically as part of this workflow. A manual/on-demand provider is not an automatic trigger.
- **Ambiguous policy:** ask rather than guess.

## Single-pass workflow

Delegate execution to `general` subagents. The main agent must not directly run `gh`, `git`, inspection, tests, or polling.

1. **Inspect once.** Resolve the PR/head and repository review policy. Inspect review decision, latest reviews, reviewer requests, unresolved threads, check rollup, and mergeability. Report every check by name and conclusion, distinguishing `SUCCESS`, `FAILURE`, `SKIPPED`, `NEUTRAL`, pending/queued, and missing.
2. **Resolve actionable feedback once.** Batch all findings into one commit and one push. Run formatting, focused tests, race tests where relevant, and the project gate (`make ci` or equivalent). Reply to and resolve addressed threads. Do not start another review/fix round automatically.
3. **Report current status once.** If checks are already terminal, use that result. Otherwise report them as pending with their age; do not start a long polling loop. Report pending review status without requesting or waiting for another manual review.

Do not post a generic review request. Do not re-request a review after pushing fixes. If the user explicitly requests a documented review trigger, perform that one action and report its status without waiting indefinitely.

## Readiness report

Include:

- Repository review-policy outcome and source.
- PR/head, review decision, pending human reviewers, and unresolved threads.
- Exact check counts and names for non-passing checks.
- Local verification results after any fixes.
- Mergeability and `READY TO MERGE` or `BLOCKED` with reasons.

`READY TO MERGE` requires a mergeable PR, no failing/pending/queued/missing required checks, no unresolved actionable feedback, and no changes-requested review. Pending manual review is reported as such; the user decides whether to wait or override it. `SKIPPED` checks are named and never silently counted as passes.
