---
name: check-pr
description: Use when checking a pull request for review comments, reviewer status, CI/approval status, or resolving code review feedback — and on `archimedes-codes`, to request an AI review, which is manual there and triggered by nothing else.
---

# Check PR

Orchestrate pull request inspection, resolution, and monitoring by delegating all execution tasks to **general subagents**. The main agent acts strictly as an orchestrator: launching subagents for investigation, dispatching a fixer subagent to apply all findings in **one batched push**, **requesting the AI review explicitly** (reviews are manual on `archimedes-codes` — nothing triggers one any more), and watching PR and CI status until green.

---

## ⚠️ REVIEW ECONOMICS — READ BEFORE ANY PUSH

**Reviews are MANUAL on `archimedes-codes`. A push does not trigger one; an explicit `@greptileai` mention does.**

That changed on 2026-12-17, and every cost claim below was measured before and after it. The old model — "every push buys a review" — is **dead**, and acting on it now would mean never asking for a review at all.

| Action | Cost |
|---|---|
| `gh pr view` / polling every 20 s | **free** — read-only, triggers nothing |
| `git push` | **free** — no automatic review |
| `@greptileai` mention on the PR | **one full AI review** — the only spend |

Measured, on `archimedes-codes/fulcrum` PR **#70**, after the change:

- Pushed at **`12:21:37Z`**. Newest Greptile comment on that PR: **`11:29:34Z`** — **52 minutes EARLIER**. The push triggered nothing.
- Before the change, on `archimedes-codes/archimedes` PR **#313**: pushed `11:17:07` → review `11:20:29`; pushed again `11:24:23` → review `11:26:57`. Every push re-triggered. That behaviour is **gone**.
- `#314`'s `Greptile Review` check ran at `11:24:49`, 14 s after its `11:24:35` push — the last auto review. Nothing has triggered since.

⚠️ **Two mistakes this section exists to prevent, one in each direction.**

1. **"Polling is burning credits."** It is not. Polling is read-only and always was. Do not throttle the watcher — that reduces nothing and makes the watch slower.
2. **"Pushes are free, so stop batching."** Batching is still right, for a reason that has nothing to do with money: one round of findings is one logical change, and one commit per finding makes a squash-merge history unreadable. **Batch anyway.** What changed is that a push is no longer the thing you have to ration.

**What you must now do that you did not before: ASK FOR THE REVIEW.** Greptile will not come looking. If the work is ready and unreviewed, post `@greptileai` — see **Phase 4**. Skipping this is how a PR sits unreviewed indefinitely while everyone waits for findings that will never arrive.

**The one rule that survives the change:**

- **Batch one round into one push.** All findings in a round go into ONE commit and ONE push, including any CI fix. Still correct, still for history's sake.

And one discipline survives intact: **the loop-back is still capped at 2 rounds.** Pushes used to be the expensive act; now each round is an explicit request for another opinion, and a reviewer that keeps finding nits would otherwise keep you asking forever. Ask only when there is something worth reviewing.

---

## ⚠️ STRICT RULE: ZERO BASH IN MAIN AGENT

> **CRITICAL DISPATCH GUARD:**
> - **The main agent MUST NOT run any `gh`, `git`, or bash inspection/polling commands directly in the main session.**
> - **DO NOT run `gh pr view`, `gh api graphql`, `git commit`, `sleep 20`, or any shell commands in the main agent context.**
> - **All execution, querying, file reading, code editing, test running, and status polling MUST occur inside a `general` subagent.**
> - The main agent's sole responsibilities are: (1) dispatching subagents, (2) reading their reports, and (3) reporting the final outcome.

```
Main Agent (Strict Orchestrator - ZERO BASH, NO UNNECESSARY ASKS)
  │
  ├── 1. Launch [General Subagent: PR Checker]
  │        ├── Detects PR, queries GraphQL, inspects code context
  │        └── Returns structured inspection report with all suggested fixes
  │
  ├── 2. TWO-STAGE GATE — ask for nothing until CI has blessed the branch
  │        ├── STAGE 1: is CI green? (read-only; free)
  │        └── STAGE 2: has the head actually changed since the last review?
  │
  ├── 3. Launch [General Subagent: PR Fixer] (AUTONOMOUS - DO NOT ASK)
  │        ├── ALL findings in ONE commit and ONE push — never per finding
  │        ├── Runs linters/tests, commits, pushes
  │        ├── Posts reply comments & resolves GraphQL review threads
  │        └── Returns fix summary
  │
  ├── 4. Launch [General Subagent: Review Requester]  ← MANDATORY, and it comes FIRST
  │        ├── Verifies the head has NEW work since the last review, and CI is green
  │        ├── Posts "@greptileai review" as ONE top-level comment
  │        └── Nothing else triggers a review, so skipping this stalls the PR
  │
  └── 5. Launch [General Subagent: PR Watcher]
           ├── Loops/polls until ALL CI & bot checks reach terminal completion
           └── Returns final PR readiness report
```

⚠️ **The request comes BEFORE the watch, not after.** The watcher waits for findings, and findings cannot arrive until a request is posted — so watching first is a deadlock that looks like a clean PR. The numbering above is the execution order.

---

## The Two-Stage Gate

Run this after the checker reports and before ANY push. Both stages are read-only, so the gate costs nothing.

```
STAGE 1 — IS CI GREEN ON THIS BRANCH?
  │
  ├── checks still running/queued ──► WATCH FIRST (Phase 5), then re-evaluate.
  │                                   Never review a commit CI has not blessed.
  ├── checks failed ───────────────► fix it, in the SAME batched push as this
  │                                   round's findings. If there are NO findings to
  │                                   ride with, HOLD the commit and REPORT it.
  └── all green ──────────────────► continue to Stage 2

STAGE 2 — IS THERE SOMETHING WORTH ASKING FOR A REVIEW?
  │
  ├── round < 2 AND findings or new commits ──► Phase 3 (one batched push),
  │                                              then Phase 4 asks for the review
  ├── round ≥ 2 ────────────────────► STOP. Report what remains. Ask the human.
  └── nothing changed since the last review ──► ask for NOTHING. A review request
                                                on an unchanged head is pure waste.
```

⚠️ **The cap is `< 2`, not `≤ 2` — in the gate AND in the Summary.** Both must agree, because an agent that reads one and not the other gets a different cap. `round < 2` permits rounds 0 and 1 (two review requests); `round ≤ 2` permits three. Write it the same way in both places, and if you ever change one, change the other.

**One dispatch per round.** The main agent re-enters Phase 3 at most once per round. A fixer that fails its own local tests does NOT get re-dispatched inside the same round — that would ask for two reviews of one round's worth of work. Report the failure and stop.

**Why Stage 1 still gates on CI even though reviews are manual.** A human or bot reviewing a commit that does not build wastes the whole review. Green CI first means the review is spent on a commit that at least passes its own tests. The cost moved from the meter to the reader's attention, which is not cheaper — it is just no longer in credits.

**Why Stage 2 now has a "nothing changed" branch.** When reviews were push-triggered, every push got one for free. Now each request is deliberate, so asking on an unchanged head buys a second opinion on work already reviewed. Phase 4's guard decides this from the BOT'S OWN TIMESTAMPS versus the head commit date — never from a SHA held in session memory, and never from `commit_id` (see the trap documented there).

---

## Autonomous Resolution Rule: Do Not Ask

> ⚡ **AUTONOMOUS FIX POLICY:**
> If a review thread has suggested fixes, bot recommendations (e.g. CodeRabbit, Sonar), or clear reviewer requests:
> **DO NOT prompt the user with `ask`. Just apply the fixes immediately.**
> The user wants fixes executed and threads resolved autonomously without being asked for approval on each comment.

---

## Workflow Phases

### Phase 1: Launch Checking Subagent

The main agent immediately dispatches a `general` subagent. If the PR number is not already known, the subagent detects it from the current branch.

#### Dispatch Call:
```typescript
subagent({
  agent: "general",
  task: `Check the pull request for the current branch (or PR #${PR_NUMBER} if known):
1. Detect owner, repo, and PR number if not provided ('gh pr view --json number,title,url,headRefName').
2. Fetch review decision, reviewer statuses (approved/changes requested/pending), CI check rollup, and all unresolved review threads using GitHub GraphQL:
   gh api graphql -f query='query($owner: String!, $repo: String!, $pr: Int!) { repository(owner: $owner, name: $repo) { pullRequest(number: $pr) { id title url reviewDecision reviewRequests(first: 20) { nodes { requestedReviewer { ... on User { login } ... on Team { name } } } } latestReviews(first: 20) { nodes { author { login } state submittedAt } } reviewThreads(first: 50) { nodes { id isResolved isOutdated path line originalLine comments(first: 20) { nodes { id databaseId author { login } body createdAt } } } } } } }' -F owner="$OWNER" -F repo="$REPO" -F pr="$PR_NUMBER"
3. For each unresolved review thread (where isResolved == false):
   - Read the referenced file around the specified line to understand the context.
   - Extract suggested fixes (including GitHub suggestion blocks, reviewer advice, bot findings).
   - Formulate concrete code modifications to address the feedback.
4. Output a comprehensive structured report containing:
   - PR Metadata (number, title, branch, URL)
   - Reviewer Status Table (reviewers, decision, pending human requests)
   - CI / Check Runs Status Table
   - Unresolved Comments & Suggested Fixes List (thread ID, comment database ID, file, line, author, comment snippet, concrete code fix to apply)
   - Actionable item count

READ-ONLY. Do not edit any file, do not commit, do not push, do not reply to any
comment, and do not post a review request. This phase INSPECTS; the round counter
and the head-SHA guard that bound a round do not see a push from here. Report only.`
})
```

---

### Phase 2: Autonomous Fix Dispatch (DO NOT ASK)

Parse the checking subagent's report:

1. **If actionable review comments or suggested fixes exist:**
   - **Run the TWO-STAGE GATE first.** Do not ask for a review on a branch whose CI has not blessed it — a review of a commit that does not build wastes the reviewer's whole pass.
   - **DO NOT call `ask()`.**
   - Proceed immediately to **Phase 3 (Launch Fixing Subagent)** with the list of fixes to apply.

2. **If zero actionable comments exist:**
   - **First ask: has this head ever been reviewed?** Reviews are manual, so "no comments" usually means "no review was ever requested" — not "the PR is clean". If the head is unreviewed and CI is green, go to **Phase 4** and request one. This is the case the old push-triggered model handled for free and the new one does not.
   - If checks are pending/running or status needs verification, proceed to **Phase 5 (Launch Watching Subagent)** and re-evaluate after.
   - If the head IS reviewed and all checks passed, present the status summary to the user.

3. **If the round counter is already at 2:** STOP pushing. Report the outstanding findings and ask the human whether another round is worth its review. This is the one case where `ask()` is correct — an uncapped loop spends credits without a human deciding.

---

### Phase 3: Launch Fixing Subagent

The main agent dispatches a `general` subagent to execute all suggested fixes, verify them, commit, push, reply, and resolve the threads autonomously.

#### Dispatch Call:
```typescript
subagent({
  agent: "general",
  task: `Apply all suggested review comment fixes and resolve the threads on PR #${PR_NUMBER}:

Findings to fix:
${ACTIONABLE_FINDINGS_AND_SUGGESTED_FIXES}

Instructions:
1. Apply ALL the specified code modifications — every finding, in one pass. Do not commit per finding.
2. Run project linters, type checks, and tests (e.g. npm test, make lint, pytest, cargo test, etc.) to verify fixes.
3. Stage modified files and commit ONCE: 'git commit -m "<ticket/scope>: address review comments"'.
4. Push ONCE: 'git push origin <branch>'.
   Steps 3 and 4 are singular on purpose: one round of findings is ONE logical
   change, and a per-finding commit makes the squash-merge history unreadable.
   Reviews are manual now, so the push is not the expensive act — the HISTORY is.
   One commit, all findings, one push.
5. For each fixed comment:
   - Reply via REST API: gh api "repos/${OWNER}/${REPO}/pulls/${PR_NUMBER}/comments/${COMMENT_DATABASE_ID}/replies" -f body="Fixed in commit \`\$(git rev-parse --short HEAD)\`: ${FIX_SUMMARY}"
   - Resolve thread via GraphQL mutation: gh api graphql -f query='mutation($threadId: ID!) { resolveReviewThread(input: { threadId: $threadId }) { thread { id isResolved } } }' -F threadId="${THREAD_ID}"
6. For any comments that were already resolved or clearly invalid false positives:
   - Reply with clear technical explanation and resolve the review thread.
   - ⚠ NEVER write a bot mention into a review-thread REPLY. Refer to the bot by name
     in plain prose ("Greptile's finding"). The one legitimate mention is Phase 4's
     top-level trigger comment — and a stray "@greptileai, fixed" in a reply is
     exactly the kind of thing a summarising model writes unprompted.
7. Return a summary of applied fixes, commit SHA, test results, and resolved threads.
   State the commit count explicitly — it must be ONE.
8. RETURN TO THE MAIN AGENT. Do not post a review request yourself and do not start
   watching: after this phase the main agent MUST run Phase 4 before anything else.
   A round that ends here has a pushed head and NO review — nothing will ever look at
   it, because reviews are manual on this org.`
})
```

---

### Phase 4: Ask For The Review (the step that did not used to exist)

**Greptile is manual on `archimedes-codes`. Nothing triggers a review any more, so if nobody asks, nobody reviews.** This phase is the only way findings arrive.

Dispatch a `general` subagent. Post the mention as a **top-level PR comment**, and only after Stage 1 is green:

```typescript
subagent({
  agent: "general",
  task: `Request an AI review on PR #${PR_NUMBER} in ${OWNER}/${REPO}:

1. HAS THIS HEAD BEEN REVIEWED? Measure it by TIME, not by commit id.

     # BOTH surfaces, and this is not pedantry — MEASURED on fulcrum #70: of its 7
     # Greptile comments, only 1 is on the issue surface and 6 are review comments.
     # Reading one alone makes LAST lag by hours and suppresses a real request.
     LAST=$( { gh api "repos/${OWNER}/${REPO}/issues/${PR_NUMBER}/comments" --paginate;
                gh api "repos/${OWNER}/${REPO}/pulls/${PR_NUMBER}/comments?per_page=100" --paginate; } \
       | jq -s -r '[.[].[] | select(.user.login | test("reptile";"i")) | .created_at] | max // ""')
     HEAD_AT=$(gh api "repos/${OWNER}/${REPO}/pulls/${PR_NUMBER}/commits?per_page=100" \
       --jq '.[-1].commit.committer.date')

   # If the bot's own findings are what you are waiting for, note that a HUMAN or
   # another bot reviewing the head does not satisfy this guard — `test("reptile")`
   # matches Greptile only. That is deliberate: a human review is not a reason to
   # skip asking Greptile. Do not "generalise" the match.

   If `LAST` is empty, the PR has never been reviewed — POST.
   If `HEAD_AT` is NEWER than `LAST`, work landed after the review — POST.
   Otherwise the head is already reviewed — STOP and report "no new work since the
   last review".

   ⚠️ DO NOT compare `pulls/<n>/comments[].commit_id`. It looks like exactly the right
   field and it is a trap, MEASURED on this repo: comments created at `11:24:18Z` and
   `11:29:34Z` both carry `commit_id` `294b8225` — a commit that was not pushed until
   `12:21:37Z`. GitHub rewrites `commit_id` to the branch's CURRENT head, so it says
   "reviewed at this head" for work that did not exist at review time. A guard built on
   it would suppress every legitimate request.

   ⚠️ Nor should you compare against a SHA held in session memory: a resumed or
   compacted session has lost it, and an undefined comparison fails in BOTH directions —
   "always post" wastes a review, "always identical" means the PR never gets one.

2. Verify CI is green. If not, STOP and report which check is red.
3. Post exactly one top-level comment whose body is the trigger phrase:
   gh pr comment ${PR_NUMBER} --repo ${OWNER}/${REPO} --body "@greptileai review"
4. Confirm it landed, and report the comment URL.
5. Then hand off to Phase 5 (the watcher) to poll for findings.

DO NOT post any mention from inside a review-thread reply — the mention belongs on
the PR as a top-level comment, once, for this round.`
})
```

**One request per round.** After it posts, watch for findings; do not re-request while the first request is still outstanding. Re-requesting a review that is already running wastes the round and can produce a duplicate.

---

### Phase 5: Launch Watching Subagent

Once fixes are pushed (or if checking revealed pending checks), dispatch a `general` subagent to monitor CI runs, bot re-reviews, and mergeability until terminal status.

> ⚠️ **WATCHER REQUIREMENT:** The watcher subagent MUST NOT return prematurely while checks are in progress. It must actively poll until all checks reach terminal status (`COMPLETED`, `SUCCESS`, `FAILURE`).

#### Dispatch Call:
```typescript
subagent({
  agent: "general",
  task: `Watch the status of PR #${PR_NUMBER} on repo ${OWNER}/${REPO} until ALL checks and reviews complete:
1. Poll the PR status checks every 20 seconds until NO checks are in progress or queued:
   while true; do
     PENDING=$(gh pr view ${PR_NUMBER} --json statusCheckRollup --jq '[.statusCheckRollup[]? | select(.status == "IN_PROGRESS" or .status == "QUEUED" or .status == "PENDING" or .state == "PENDING")] | length')
     if [ "$PENDING" -eq 0 ]; then
       break
     fi
     echo "Waiting for $PENDING pending check(s)..."
     sleep 20
   done
2. Once checks complete, inspect if any checks failed. If failed, fetch logs with 'gh run view <run-id> --log-failed'.
3. Check for any newly submitted review comments or threads (e.g. from review bots or human reviewers) using GraphQL.
4. Fetch final review decision and mergeability ('gh pr view ${PR_NUMBER} --json reviewDecision,latestReviews,mergeable').
5. Return a complete status report:
   - Final CI check status (all passed vs specific failures)
   - Reviewer approval status (APPROVED / CHANGES_REQUESTED / REVIEW_REQUIRED)
   - Any new unresolved comments created by bots/reviewers
   - Final ready-to-merge readiness assessment

READ-ONLY. Do not edit any file, do not commit, do not push, do not reply to any
comment.

⚠️ Greptile DOES NOT ARRIVE ON ITS OWN. Reviews are manual on this org: it appears
only after Phase 4 posts "@greptileai review". So if no request has been made for
the current head, expect NO findings and say so — do not report "no review comments"
as though the PR were clean. Check whether a request is outstanding or needed, and
report that explicitly. Polling is free; a request is not.`
```

---

## Summary & Reporting

After the subagents finish:
- The main agent presents the final consolidated status to the user (list of fixes applied, commits pushed, resolved threads, and CI status).
- If the PR is ready to merge, recommend or invoke `finish`.
- If new CI failures or new review comments appeared during the watch:
  - **Increment the round counter BEFORE looping.** The counter is what bounds how many review requests one session makes.
  - **Round < 2 and new suggested fixes exist:** loop back to Phase 3 — through the TWO-STAGE GATE, so the next push waits for green CI and carries every new finding in one commit.
  - **Round ≥ 2:** DO NOT loop. Report the outstanding findings, the round count, and that each further round means another review request, then ask. The chain is: findings → Phase 3 pushes → **Phase 4 requests a review** → findings. Uncapped, that is a cycle whose only exit is the reviewer running out of nits, and every turn of it is a deliberate request for another opinion.
  - If unexpected test/build errors require developer architectural decisions, present the failure logs and diagnosis.
