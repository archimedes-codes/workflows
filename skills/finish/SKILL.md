---
name: finish
description: Use when a plan or feature branch is ready to merge into main (e.g. user says "merge this", "ship it", "finish up", or "land this").
---

# Finish

Complete the plan lifecycle: validate the PR/branch via subagents using `check-pr`, merge into main, sync local main, and clean up roadmap documents.

## Core Architecture: Subagent Delegation

> ⚠️ **DISPATCH GUARD — NO MANUAL POLLING OR CODE EDITING IN MAIN AGENT**
>
> - **Delegate PR inspection, comment resolution, and local verification to `general` subagents using the `check-pr` skill.**
> - **Do not run repeated `sleep` / polling loops or automatically request another manual review.**
> - `check-pr` performs one bounded inspection/fix pass and reports current CI/review status. The user decides whether to wait, request a review, or merge.

```
Main Agent (Finish Orchestrator)
  │
  ├── 0.  Determine PR state + capture FEATURE_TIP
  │
  ├── 0b. Select the safe worktree operation — PR creation/merge may run linked; direct merge may not
  │
  ├── 0c. No PR: push the branch and create a PR (default)
  │
  ├── 1. PR Path: Delegate to general subagent running `check-pr`
  │        ├── Inspect reviews, comments & threads once
  │        ├── Batch any fixes & run local verification
  │        └── Report current CI/review status without polling for manual reviews
  │
  ├── 2. If pending human reviewers: Prompt user (ask tool)  ← opt-in key only; approval: does NOT cover it
  │
  ├── 3. Merge PR (`gh pr merge --squash --delete-branch`) — local+remote, unless a worktree holds it
  │        ├── 🔒 GATE: CI green — no failing/missing/queued checks; name any allowed SKIPPED check
  │        └── confirm the LOCAL branch actually went
  │
  ├── 4. Sync local main in the PRIMARY checkout (`git -C <primary> …`)
  │
  ├── 4b. Remove leftover worktrees — enumerate ALL, never filter by name
  │
  └── 5. Check for leftover repo run files & report summary
```

---

## When to Use

- After a plan's work is complete and ready to land on main
- When the user says "merge this", "ship it", "finish up", or "land this"
- After `implement` has opened a PR, or after a review loop is clean

**Don't use when:**
- Design isn't approved yet — use `research` (its Path B)
- Work is incomplete — finish implementation first

**Standing answers:** read `AGENTS.md` for `## Standing answers` before any `ask` in this skill. This
skill owns `merge-mode` and, by opt-in only, `pending-reviewers` (`wait` / `merge-anyway`); it inherits
`delivery` from the handoff it was called with. **`approval: auto-approve` does not cover the
pending-reviewer fork** — it needs its own line. [Standing Answers](../research/guides/guide-standing-answers.md).

---

## Process

### Step 0: Determine Merge Mode

Check whether an open PR exists for the current branch. **Capture the branch tip here** — step 4b needs it, and by then the branch is gone:

```bash
CURRENT_BRANCH=$(git branch --show-current)
FEATURE_TIP=$(git rev-parse HEAD)     # before any merge; 4b's only reliable reference point
gh pr list --head "$CURRENT_BRANCH" --state open --json number,title,url --jq '.[0]'
```

- **PR exists** → Follow the [PR Merge Path](#pr-merge-path) (Steps 1–5).
- **No PR exists → Push the branch and open a PR by default, then follow the [PR Merge Path](#pr-merge-path).**
  Do not ask whether to open a PR and do not fall back to a direct merge. Direct merge requires an
  explicit user instruction or a recorded standing answer choosing `merge-mode: direct`; see
  [Direct Merge Path](#direct-merge-path).

Before creating a PR, verify that the feature branch has committed changes beyond its target branch
and that the work is ready to publish. **Never commit, stash, discard, or silently include uncommitted
or untracked work.** If the branch has no diff beyond `main`, or its ready-to-publish changes are only
uncommitted, report `BLOCKED` and identify what must be committed or resolved. An empty branch cannot
produce a meaningful PR.

```bash
# From the repository containing CURRENT_BRANCH; use the correct repository per task.
git push -u origin "$CURRENT_BRANCH"
gh pr create --base main --head "$CURRENT_BRANCH" \
  --title "[feature summary]" --body "$(cat <<'EOF'
## Summary
- [bullets]

## Test plan
- [ ] [verification steps]
EOF
)"
gh pr view --json number,url
```

Capture the new `PR_NUMBER` and URL. If the branch already has a remote but no open PR, push the
current tip and create the PR without first deleting or rewriting that remote. If pushing or PR
creation fails, report `BLOCKED`; do not attempt a direct merge as a fallback.

**Explicit direct-merge exception:** only when the user explicitly says to merge directly without a
PR, or standing answers legally select `merge-mode: direct`, use the Direct Merge Path. Otherwise,
the absence of an open PR always means **create a PR**.

### Step 0b: Select the safe operation for this worktree

Determine the checkout shape after Step 0 has established whether an open PR exists:

```bash
ROOT=$(git rev-parse --show-toplevel)
COMMON=$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null)
if [ -z "$COMMON" ]; then COMMON=$(git rev-parse --git-common-dir); fi   # git < 2.31: may be RELATIVE
case "$COMMON" in /*) : ;; *) COMMON="$ROOT/$COMMON" ;; esac
if [ "$COMMON" = "$ROOT/.git" ]; then echo "PRIMARY"; else echo "LINKED"; fi
```

The `case` arm is load-bearing, not tidiness: the pre-2.31 spelling returns a path relative to the
toplevel, so comparing it unresolved reports **LINKED for the primary checkout** and blocks every
normal run. And do not write the fallback as `a || b && c` — that parses as `(a || b) && c`, so the
fallback always runs and clobbers the good value.

- **PRIMARY + no open PR:** push and create a PR, then continue through the PR Merge Path.
- **LINKED + no open PR:** push and create a PR from the linked checkout, then continue through the
  PR Merge Path. PR creation and `gh pr merge` do not require checking out `main` here. Direct merge
  remains unavailable from a linked checkout; sync the primary checkout in Step 4 after a PR merge.

The direct-merge hazard remains real: in a linked worktree, `git checkout main` fails with exit 128
because the primary checkout already holds `main`. If that failure is ignored, `git merge --squash
"$CURRENT_BRANCH"` can report **“Already up to date”** and exit 0 while merging the branch into
itself; deleting the remote branch can then succeed while local deletion fails because the linked
worktree still holds it. A successful command exit is not evidence that `main` received the work.

> **Explicit direct-merge exception:** If the user explicitly chose direct merge, or standing answers
> legally select `merge-mode: direct`, follow the Direct Merge Path. Otherwise, never choose direct
> merge merely because no PR exists; create a PR as specified in Step 0. Any other requested mode
> remains ambiguous and requires the user using `ask`:
>
> **Two things settle this before you ask.** An inherited decision — `implement` and `review` name the
> delivery fork in the handoff they pass down — and a standing answer in `AGENTS.md` (`merge-mode`:
> `pr-then-merge` / `direct`, or `delivery`: `open-pr` / `merge`). Either one means act and say which
> you acted on, in one line. A value outside the legal set is not an answer: ask. See
> [Standing Answers](../research/guides/guide-standing-answers.md).
>
> ```typescript
> ask({
>   questions: [{
>     id: "merge-mode",
>     question: "No open PR found for this branch. What would you like to do?",
>     options: [
>       { label: "Open a PR then merge" },
>       { label: "Merge directly without PR" },
>       { label: "Cancel" },
>       { label: "Always do this — record it in AGENTS.md" }
>     ],
>     description: "**Always do this** writes `merge-mode: pr-then-merge` or `merge-mode: direct` under `## Standing answers` in `AGENTS.md`, appends and commits it in this turn — no second confirmation."
>   }]
> })
> ```

---

## PR Merge Path

### 1. Validate PR via `check-pr` Subagent

Dispatch a `general` subagent to execute the `check-pr` skill's single-pass workflow. The subagent inspects reviews and comments once, batches any fixes, runs local verification, and reports current CI/review status. It must not automatically request another manual review or start a long polling loop.

```typescript
subagent({
  agent: "general",
  task: `Execute the check-pr single-pass workflow for PR #${PR_NUMBER} on branch ${CURRENT_BRANCH}:
1. Inspect review decision, reviewer statuses, unresolved review threads, checks, and mergeability once.
2. If actionable feedback exists, batch all fixes into one commit/push, run local verification, and reply/resolve addressed threads.
3. Do not automatically request another review or poll for a manual review. Report current CI/review status; if checks are still pending, report their age rather than starting a long wait.
4. Return a readiness report:
   - All review threads resolved (yes/no)
   - Review decision (APPROVED / CHANGES_REQUESTED / REVIEW_REQUIRED / null)
   - Pending human review requests (list of users/teams)
   - Local verification results after any fixes
   - Final CI check conclusions — report EVERY check's name and conclusion, and count them. Distinguish SUCCESS from SKIPPED from NEUTRAL from a MISSING required check: a check that never ran is NOT a pass. State the numbers ("9 SUCCESS, 1 SKIPPED, 0 failing, 0 missing").
   - Mergeability status (MERGEABLE / CONFLICTING / DIRTY)
   - Final verdict: READY TO MERGE or BLOCKED (with reasons).
     **READY TO MERGE requires ALL of:** mergeability MERGEABLE · zero failing checks · every
     check accounted for as SUCCESS or an explicitly-allowed SKIPPED · no unresolved threads ·
     review decision not CHANGES_REQUESTED. A check that is missing, queued, or still running is
     BLOCKED, not green — report what is outstanding and how long it has been waiting.`
})
```

### 2. Handle Human Reviewers & Blockers

Review the subagent's readiness report:

- **If pending human review requests exist:**
  **No umbrella key covers this** — `approval: auto-approve` stops here, and neither does any other.
  Merging over a pending human review bypasses a person's process, and this gate exists so the agent
  cannot route around it. So it asks **unless** `AGENTS.md` opts in by name:

  - `pending-reviewers: wait` → do not merge. Report who is outstanding and stop. This is the default
    behaviour and the safe one; the key exists so a repo can state it rather than have it assumed.
  - `pending-reviewers: merge-anyway` → merge, and say in one line that you did so against a pending
    review, naming the key and the reviewer. That line is mandatory: it is the only record that the
    gate was crossed on purpose.
**Explicit user override:** an explicit instruction in the current conversation, such as “just merge,” takes precedence over a pending manual-review wait and resolves Step 2 without another ask. State that the override was user-directed. This does not override failing or pending CI.

  Ask the user via `ask`:
  ```typescript
  ask({
    questions: [{
      id: "pending-reviewers",
      question: "@<reviewer> has not submitted their review yet. Wait or merge anyway?",
      options: [
        { label: "Wait for review" },
        { label: "Merge anyway" }
      ],
      recommended: 0
    }]
  })
  ```
  If the user chooses to wait, stop and report.

- **If review comments or CI failures remain:**
  The subagent must resolve them before merging. Every unresolved comment blocks merge unless explicitly overridden by user.

### 3. Merge the PR

> 🔒 **GATE — the PR must be totally green before this merge, and "green" has one definition.**
>
> Every check that ran passed, **every check that should have run ran**, and nothing is missing,
> queued or still running. `SKIPPED` is **not** a pass: a required check that never executed is the
> false-green this gate exists to catch, and it is indistinguishable from a pass in a summary line
> that says "all green". Count the checks and name any SKIPPED one before you merge — a path-filtered
> skip is legitimate and you may proceed past it once you have said which; a check absent because CI
> never started is BLOCKED.
>
> **Not green → do not merge.** Report BLOCKED with the outstanding checks and stop. The caller
> (`implement`) must not describe the run as shipped or claim that a merge landed. It may still close
> the Session through `wrap-up` with `claim: yes` and a blocked `next`, as that skill requires.

Once the subagent confirms CI is green, no unresolved actionable feedback remains, and any review gate is cleared or explicitly overridden by the user:

```bash
gh pr merge "$PR_NUMBER" --squash --delete-branch
```

`--delete-branch` deletes the **local and remote** branch (its own help text says so) — but git refuses
to delete a branch a **linked worktree** has checked out, so on that path the local half cannot
succeed. Do not treat the flag as proof the local branch is gone; verify it:

```bash
git branch --list "$CURRENT_BRANCH"     # empty = gone; non-empty = something still holds it
```

If it still exists, inspect the worktree and clean up in Step 4b after Step 4 has moved the primary
checkout off `main`. Never `git branch -D` while standing on the branch itself; from a linked worktree
holding `$CURRENT_BRANCH`, Step 4 must use the primary checkout, not this worktree.

*Note: Use squash merge by default. If the project/user prefers merge commits, use `--merge`.*

### 4. Sync Local Main

Run these commands in the **primary checkout**, using `git -C <primary>` when the session started in
a linked worktree. Do not run `git checkout main` in the linked feature worktree.

**Before selecting `main`, inspect the primary checkout's current branch and working files:**

```bash
git -C <primary> branch --show-current
git -C <primary> status --porcelain
```

Do not run `checkout main` until both have been checked. If the working files are dirty, stop for
a decision. If the primary checkout is on another branch and another person or session may be using
it, stop for a decision too; switching branches can change that session's checkout and carry its
unfinished edits onto `main`. Only after confirming the checkout is clean and safe to switch may
Step 4 select `main`; never switch its branch just to make this step succeed.

```bash
git -C <primary> checkout main || { echo "STOP: primary checkout cannot select main"; exit 1; }
git -C <primary> pull origin main
```

The primary checkout is the first entry in `git worktree list`. If this session started in a linked
worktree and that worktree is to be removed, move subsequent work to the primary checkout **before**
removing it. Later cleanup, branch-deletion, verification, and report commands must run there; do
not continue from the session worktree after its directory has been removed. A failure here
is not noise to continue past: it means the merge target was never reached and synced. Do not claim
`SHIPPED` unless the merged PR and the primary checkout's updated `main` were both verified.

### 4b. Remove Leftover Worktrees

A parallel wave creates one worktree and branch per task (`feature/<topic>-taskN`, per
`trees-and-branches`); the run itself may also live in a `feature/<topic>` worktree. A successful wave
removes its own, so anything still present is debris — and it outlives the merge, because git
**refuses** to delete a branch a worktree has checked out. `gh pr merge --delete-branch` asks for the
local delete, receives that refusal, and carries on; `git branch -D` gets the same refusal. So the
leftover worktree is what strands both the directory *and* its branch.

Enumerate **every** worktree. Do **not** filter by a name pattern:

```bash
git worktree list
```

> ⚠️ **Never scope this to `*-taskNN`.** Branches are created as `feature/<topic>-task$n` from
> `for n in 1 2 3` — `task1`, **unpadded** — while plan *files* are zero-padded
> (`-taskNN-<slug>.md`). A literal `*-taskNN` glob matches neither the real branches nor the real
> directories: the loop body runs zero times, the step reports "no leftovers", and every worktree on
> disk survives. The feature worktree is matched by no task pattern at all, and it is the one most
> likely to hold the only copy of the work.

For **each** entry that is not the primary checkout, ask whether it shipped. If the current shell is
in a linked worktree, leave it for the primary checkout **before** any cleanup that could remove
that worktree. Later commands must run from the primary checkout, not from the removed directory.

```bash
cd <primary>   # required before cleanup when the current shell is in a linked worktree

git merge-base --is-ancestor <branch> "$FEATURE_TIP"   # 0 = shipped, 1 = unmerged work
git log --oneline "$FEATURE_TIP..<branch>"             # what would be lost
git -C <worktree> status --porcelain                   # uncommitted edits
```

Test against `$FEATURE_TIP` (step 0), **never against `main`**: this merge is a squash, so no task
branch is an ancestor of post-merge `main`, and every branch — including the ones that shipped — would
read as unmerged. The captured tip is also the only reference left once `--delete-branch` has removed
the remote feature branch.

**Unmerged commits or uncommitted edits are work nobody shipped — report them and stop before removing
anything.** A worktree with a non-empty `status --porcelain` or a non-empty log is not debris, it is a
backup. Only after confirming nothing is lost:

```bash
git worktree remove <worktree>        # refuses while dirty; never --force past that
git branch -D <branch>                # only once the worktree is gone
git worktree prune                    # clears registrations left by an earlier rm -rf
```

`git worktree remove` refuses on uncommitted **or untracked** work, but **gitignored build output does
not block it** — a populated `target/` or `node_modules/` never forces `--force`. If it refuses,
something real is uncommitted: read it before forcing.

No leftover worktrees → say so in one line and continue. That never gates the merge — **but a worktree
holding unmerged work does: report it rather than removing it.**

### 5. Clean Up Leftover Run Files & Final Report

Plans, status files, grounding reports and follow-ups are **not in the repo**. They live on the Task card as artifacts, with scratch copies under `~/.cache/agent-plans/<feature>/`. So this step has no repo deletions to make in the normal case.

1. **Check for leftover repo files** from an older run that wrote into `docs/roadmap/`:

   ```bash
   leftovers=$(git ls-files -- docs/roadmap 2>/dev/null; git ls-files --others --ignored --exclude-standard -- docs/roadmap 2>/dev/null)
   printf '%s\n' "$leftovers" | sed '/^$/d'
   ```

2. **If nothing is listed**, say so in one line and continue to the final report.

3. **If files are listed**, do not delete them yet. For each file, decide:
   - **Its content is a plan, status file or follow-ups** → the card should hold it. Check with `get_artifact` on the card (`list_board` names the card). If the card copy exists and is current, the repo copy is redundant. Ask the owner before deleting.
   - **Its content is a finding that is not on any card** → fold it into `docs/features/<feature>.md` or an ADR first, and stage that file yourself with `git add -- <target>`.
   - **Only then** delete it with `git rm -- <path>` and commit `docs: remove leftover roadmap file <name>`.

Never glob-delete `docs/roadmap/*`. Each file gets its own decision, because a file the repo still tracks may be the only copy of something.

**Card pointers:** if the card's `spec_path` names a file you are removing, clear it with `edit_task(task_id, spec_path: null)`. An explicit `null` writes NULL. Never use `""`. Omitting the field keeps the stale pointer.

---

### Direct Merge Path (Explicit Exception Only)

Use this path **only** when the user explicitly requested a direct merge without a PR, or standing
answers legally select `merge-mode: direct`. The default for “no open PR” is to push and create a PR;
never use this section as a fallback after a failed push or `gh pr create`.

When merging directly without a PR:

1. **Verify branch**: Ensure not already on `main`.
2. **Dispatch validation subagent**:
   ```typescript
   subagent({
     agent: "general",
     task: `Validate branch ${CURRENT_BRANCH} before direct merge:
1. Check AGENTS.md or CLAUDE.md for project build, lint, and test commands.
2. Run validation suite (e.g. npm test, make lint, cargo test, etc.).
3. Report pass/fail result — name each command, its exit code, and its pass count. A suite that discovered no tests exits 0 and is a FAIL, not a pass: report a zero pass count as BLOCKED.`
   })
   ```
   > 🔒 **GATE — red validation does not merge.** A non-zero exit, a failing lint, or a zero pass count
   > stops here. Report BLOCKED with the failing command and its output tail, and do **not** run step 3.
   > This path has no CI to fall back on, so the subagent's run is the only evidence the merge would be
   > green — "report pass/fail" without a gate means a red suite merges and the caller then claims a
   > shipped run that was never green.
3. **Squash-merge into main from the primary checkout:**
   ```bash
   git -C <primary> checkout main || { echo "STOP: primary checkout cannot select main"; exit 1; }
   git -C <primary> merge --squash "$CURRENT_BRANCH"
   git -C <primary> commit -m "feat: [plan summary]"
   git -C <primary> push origin main
   ```
   This path is where the linked-worktree failure is most destructive: without the guard, the failed
   checkout leaves you on `$CURRENT_BRANCH`, `git merge --squash "$CURRENT_BRANCH"` then answers
   *"Already up to date"* and **exits 0**, and the commit + push publish a main that never received
   the work. Step 0b therefore keeps direct merging restricted to the primary checkout.
4. **Delete local & remote feature branch**:
   ```bash
   git push origin --delete "$CURRENT_BRANCH"
   git branch -D "$CURRENT_BRANCH"
   ```
5. **Remove leftover worktrees** — same as step 4b above: enumerate **all** of them, never a name
   pattern. Both a wave's task worktrees and the `feature/<topic>` worktree survive this path. If a
   worktree held `$CURRENT_BRANCH`, step 4's `git branch -D` **errored** (`used by worktree at …`)
   with nothing gating on it, so confirm with `git branch --list "$CURRENT_BRANCH"` rather than
   assuming it went.
6. **Check for leftover run files** (Step 5 above).

---

## Session handoff after a verified merge

After either merge path has produced a verified **SHIPPED** result, load `wrap-up` and follow its
closing-manifest procedure: attach and verify durable documents, perform the artifact checkpoint,
then call `mark_done`. Use this manifest, adjusting `card` and `deliverables` to the documents that
actually exist:

```
wrap-up:
  skill:         finish
  card:          <task id from the session, or empty if there is no card>
  deliverables:  <attach the run's status, follow-ups, parent, and other durable documents>
  claim:         yes
  next:          "<branch> merged into main as <merge sha or PR url>; CI green. A person closes or deploys as appropriate."
```

This is required even when the session has no card id; in that case wrap-up closes the Session without
a board move. `finish` itself calls `mark_done`; do not delegate that step back to `implement`.

Do not call `mark_done` for a **BLOCKED** result as though the work shipped. A blocked run is handed
back to its caller (normally `implement`) to record the blocker and perform any session close there.
Never let the board handoff substitute for verifying the merge or syncing `main`.

Report what `mark_done` actually did: the destination column it named, or plainly that the card stayed
put and needs a person to move it. The board handoff does not prove that the merge landed; the merge
and primary-checkout checks above remain the source of that claim.

## Summary Report

Present the final confirmation to the user:
- PR merged (with link) or direct branch merged
- Local `main` branch synced with origin
- Leftover worktrees removed — list each path removed, or "none remaining" (from `git worktree list`, not from a name pattern)
- Any worktree that held **unmerged work**: named, NOT removed, and reported as needing a decision
- Feature branch gone — confirm with `git branch --list "$CURRENT_BRANCH"`, since a worktree can hold it
- Roadmap doc cleaned up
- Any durable architecture notes documented

### The verdict line — always the last thing you print

The verdict reports the verified merge result, not the board handoff. Print exactly one of:

```
VERDICT: SHIPPED   <branch> → main as <merge sha or PR url> · CI <n> SUCCESS, 0 failing
VERDICT: BLOCKED   <reason> · nothing merged · <what is outstanding>
```

- **SHIPPED** — the merge landed **and** the green gate passed. Complete the required `wrap-up` and
  `mark_done` handoff before printing this verdict; its result does not change the merge evidence.
- **BLOCKED** — a red gate, a conflict, a failed checkout, or unmerged work you refused to remove.
  Nothing was merged. **The caller must not claim a shipped run** and must not say the work landed.

Never print SHIPPED for a merge you did not verify reached `main` and synced in the primary
checkout. The linked-worktree hazard is attempting a direct local merge; an open-PR merge still
requires separate verification that the PR merged and the primary checkout's `main` was updated.
