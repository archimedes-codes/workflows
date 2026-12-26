---
name: wrap-up
description: Use when a session's work is finished and it must hand off — attach its documents to the Task card, advance the card, and claim the Session done. Called at the end of research, specify, implement, finish, and trees-and-branches with a closing manifest, or directly by a person ("wrap it up", "move it to approved", "we're done here then what"), or at the terminal ask of those skills.
---

# Wrap up a session

## Overview

A Task card is the handoff medium: the card carries the artifacts, and whatever session or person picks
it up next reads them from the card. So the handoff comes **last**, and only after the card holds every
durable document this session produced. A session that ends without this step leaves its output in a
transcript nobody reads and its card stranded on the board.

Wrap-up is **mechanics, not authorship**. The calling skill owns *what* it produced and *where* it lives —
that is its domain. This skill owns *how* it becomes durable and how the session is closed: attach,
verify, checkpoint, claim, report. You never compose a document's contents here, and you never decide
what the deliverable should have been.

**Decide the direction first, because the two directions are two different verbs.** A **forward** move —
the column the board's arrows lead to — goes through **`mark_done`**, which flags this Session as finished
and advances the card. `move_task` moves a card **backward or sideways** only; a forward `move_task` is
refused outright. The artifact checkpoint gates both doors: attach everything first, then take the door
that matches the direction. A person's drag is never gated by the forward rule (a `board_strict` graph
still binds it).

Run this at the end of any finishing session. A task id comes from a `<task id="tsk_…">` block or a
document's `task:` front-matter key. No id means no card: attach nothing, skip every board step, and
still call `mark_done` at the end — it marks the Session done and moves nothing, which is the honest
outcome for a session whose output is a file and nothing else. Do not create a card just to have
something to move.

## The closing manifest

A caller that knows what it made hands it over. Do not go mining the transcript for a document the caller
could simply name:

```
wrap-up:
  skill:         research                      # who is closing, for the checkpoint's wording
  card:          <the id from the <task> block, or empty if there is no card> # not a plan's task: key if you hold the block
  deliverables:
    - path: docs/research/<name>.md  kind: location  key: research   spec_path: yes
    - path: <scratch>/plan.md        kind: content   key: plan
  claim:         yes                           # no → move only, backward or sideways
  outcome:       —                             # exact verified edge only; never default for an unmerged PR
  next:          "a person reviews, then clicks the card's arrow pill"
```

Read the manifest as a **claim about what exists**, not an instruction to create anything. Verify each
entry against the filesystem before trusting it, and report a mismatch rather than papering over it:

- **Path missing** → the caller's write did not land. Say which deliverable is missing and stop before
  claiming; a card that names a file which does not exist is a false record.
- **Path exists but untracked** (repo documents) → `git ls-files --error-unmatch <path>` fails. Track it
  on the working branch, or say it is untracked and do not attach the path as durable.
- **Key already holds a different document** → pick a distinct key (see the key table). Never collapse two
  documents into one key, and never overwrite approved text you have not read with `get_artifact`.
- **No manifest** (a person asked to wrap up, or the caller genuinely does not know) → fall back to the
  inventory: read the transcript, then `ls ~/.cache/agent-plans/<feature>/`. Plans and run records are not
  in the repo, so `git status` will not show them.

**`claim: no` is the backward/sideways case only** — the user asked to move the card back a column, or to
a lane that is not the next one. Your own work being finished normally means `claim: yes`, whatever the
card's `done-when` says. **Exception for an unmerged PR:** claim only after verifying an explicitly wired
non-completion edge and using that exact edge as `outcome`. If no such edge exists, do not call
`mark_done`; omitting `outcome` can still fire the default edge to Done. Report the blocker and leave the
Session open for a person.

## Order is load-bearing

1. **Check the manifest** against the filesystem and against `get_task` (which lists artifact **key names
   only**, never content). Resolve every mismatch above before writing anything. Use the card's own
   `space_path` for `list_board`; do not substitute the current worktree path, which may be a sibling checkout
   rather than the board's Space.
2. **Attach each deliverable.** `get_artifact` first, because `write_artifact` **upserts** — it replaces the
   whole artifact. If the existing content is an earlier revision of the same document, overwrite; if it is
   a different document, stop and pick a distinct key. Then `write_artifact`, then `get_artifact` again to
   prove it landed (see *Verifying a write*).
3. **Set `spec_path`** for any deliverable marked `spec_path: yes`:
   `edit_task(task_id, spec_path: "<repo path>")`. A **plan's `spec_path` stays null** — the plan is not in
   the repo, and a `spec_path` naming an untracked file reads like a record. If the card's `spec_path`
   already names a `docs/roadmap/...` path, clear it with `spec_path: null`.
4. **Checkpoint, in your reply, before the move (either door):** answer *"Did I attach every durable
   document this session produced?"* from evidence, using the template below. Any "no" means you do not
   move. Go back to step 2.
5. **`list_board(space_path)`** using the card's own `space_path` from `get_task` (normally your working
   directory/Space; never a sibling worktree path), and take the destination's **real slug** from the rows.
   Pass that same `space_path` to `move_task`; do not guess or reconstruct a path. Never assume a slug; a
   wrong one errors naming the valid set. You need the slug for `move_task`, and the row's `label` to name
   the column to the user; a forward `mark_done` needs neither (the graph picks the destination), but read
   the rows anyway so you can report where the card landed and which outcomes are actually wired.
6. **Take the door that matches the direction** (your own work being finished opens the forward door — you
   do not first establish that the card is complete):
   - **Forward** (the column the board's arrows lead to, e.g. Research → Approved): **`mark_done`**, with
     `outcome` naming the exact edge when one is required. For an unmerged PR, first verify an explicitly
     wired non-completion edge and use it; otherwise do not call `mark_done`, because omitting `outcome`
     can still fire the default edge to Done. Its answer names the column the card advanced to, or says
     plainly why the card stayed. **This door moves the card this Session was launched from, and no other
     card** — `mark_done` claims **this Session** and takes no card id. So check that the id in your own
     `<task id="tsk_…">` block is the card you were asked to close. When the id you hold came from a
     document's `task:` key or from the user and is not that block's id, this door does not carry it: your
     own Session's card moves (or nothing moves) and the requested card stays exactly where it is. Say
     that, and say a person must move the requested card from the board.
   - **Backward or sideways:** `move_task(space_path, task_id, <slug>)`. It is inert — it starts nothing
     (see *Facts*).
7. **Verify**: `get_task` for a `move_task`, or the `mark_done` answer plus `get_task` for a forward claim
   — `stage_slug` changed, and `artifact_keys` still contains every key from the checkpoint.
8. **Report (see below), clear the session's todo list, then stop.** Do not load the destination's launch
   Skill, and do not keep working on the card's content.

## Deciding whether to claim

Two different questions get conflated here, and conflating them is how a finished session leaves a card
silently stranded. Answer them separately:

1. **Is the work this Session was launched to do finished?** If yes, the session may be claimed—but first
   verify that the selected board edge is safe. For an unmerged PR, claim only through an explicitly wired
   non-completion transition; otherwise leave the Session open and report the blocker.
2. **Is the card's `done-when` satisfied?** You are usually not the one who decides this and often cannot
   satisfy it yourself. It is written for the person closing the card.

A card whose next step belongs to a human is a reason to look for a **safe handoff**, but `mark_done` is
not always that handoff. Whether the card moves is decided by the destination edge and its `auto` flag;
an omitted or invented `outcome` can still select the default edge. For an unmerged PR, require an
explicit non-completion edge before calling it. It cannot merge, approve, or decide anything on your behalf.

**But `next` is a measured claim, and it is the only part of the manifest a human reads first.** The
flag says *this session ended*; `next` says *what state the work is in*. That second half is where an
unmeasured branch turns into a wrong story: a card advanced with `next` implying shipped work, when
nothing merged and CI was never looked at, is worse than no card at all — the next person trusts it.

So before writing `next`, **measure whatever it asserts**:

| You are about to write | Measure it first |
|---|---|
| anything implying the work landed or merged | `git log --oneline main..HEAD` empty, or the merge sha — not the intent to merge |
| "CI green" | `gh pr checks <n>` — every check passed. A pending run is not green |
| "waiting on a human to review" | the reviewer is actually requested, and CI is not red |
| "blocked" | the blocker, named |

**"CI still pending" is not a reason to withhold a safe session handoff — it is a state `next` must name.**
Report what is outstanding and let the bell say so. What you may not do is close *past* it as though it had
passed, or call `mark_done` without a verified non-completion edge: that can advance an unmerged PR to
Done. When no safe edge exists, report the blocker and leave the Session open instead. **A red you have not
looked for is worse than a red you have**, because it arrives as someone else's surprise with your name on
the card.

| Excuse for not calling it | Reality |
|---|---|
| "My work is done but the card's done-when isn't, so there's no honest forward move" | The flag reports *your* Session, not the card's completion. `done-when` is the human's criterion; "waiting on a human" is the state the bell advertises. |
| "The done-when says a human must merge/approve, and I can't do that" | Correct, and that is why you look for a safe handoff. For an unmerged PR, use `mark_done` only with a verified non-completion edge; otherwise report the blocker and leave the Session open. |
| `mark_done` might advance the card and launch the next Skill off a decision nobody made | Only when the destination column's `auto` flag is ON — which is not something you can read or set from here, and not something you choose. Where it is OFF the card stays put and only raises its bell. **But first verify the edge itself:** an omitted or invented `outcome` can still fire the default edge. For an unmerged PR, require an explicitly wired non-completion transition; otherwise do not call `mark_done`. |
| "The caller's merge came back BLOCKED, so this Session should stay open until it ships" | If a verified non-completion edge exists, claim the Session and name the block in `next`; otherwise leave it open and report the blocker. Never select a completion edge for unmerged work. `finish` prints `VERDICT: BLOCKED` for this, and an absent verdict counts as blocked. |
| "I'll ask the user instead" | If the user is present, fine, and ask. If they are away, an unclaimed session tells nobody anything; a claimed one puts the card on the board for the next person. |
| "CI was still pending, so I closed and let CI tell them" | Pending is a state, not a pass. If a verified non-completion edge exists, close with `claim: yes` and name it in `next`; otherwise do not call `mark_done`, because the default edge may advance the unmerged PR to Done. Report the pending state and leave the Session open. The alternative is a card that reads as shipped work sitting on a branch that later went red, which is the one outcome neither of you chose. |
| "The card is in a review/approval lane, so it is not finished" | That line bounds the **destination** — do not send it to `done`. For an unmerged PR, also require a verified non-completion edge before claiming; otherwise leave the Session open and report the blocker. |
| "The caller's work is done but a later skill still runs" | Then this is not the wrap-up for that session. The **outermost** skill wraps up: `finish` after a shipped merge, `implement` after PR-only or blocked delivery, and `wrap-up` for research-only/standalone sessions. A mid-chain skill (`research`, `specify`, `review`, a grounding pass, or a planner child) never calls this when another skill remains in the same explicit run. |

**Red flags — you are about to strand the card:**

- You finished the work and have a verified safe handoff, wrote the checkpoint, and are typing a final
  "status: complete" message with no `mark_done` in it. If no safe non-completion edge exists for an
  unmerged PR, instead report the blocker and leave the Session open—do not manufacture a claim.
- You caught yourself reasoning about whether the *card* is finished to decide whether to call the tool.
- You are leaving a human decision pending and your plan for telling them is the transcript.

**Red flags — you are about to misreport it** (the opposite failure, and the one that costs more):

- `next` says the work shipped, merged, or is ready to merge, and **nothing you ran proves it**. Opening
  a PR is not shipping; `gh pr create` succeeding is not CI passing.
- You saw CI "pending" and moved on without looking again. That is the exact sentence that produced a
  card claiming work which then went red — the red was real, the card was wrong, and neither was a lie
  anyone told on purpose.
- You wrote "waiting on review" while a check you never read was failing.

**Violating the letter of this — settling silently instead of claiming — is violating its spirit.** The
skill's purpose is a transfer of context, and an unclaimed session leaves that transfer waiting on
somebody noticing the card by accident.

## Which document gets which key

| Document this session produced | Key | Notes |
|---|---|---|
| `<scratch>/plan.md` (from `specify`) | `plan` | Spec and plan live in this one file. Attach the whole file. Do not add a separate `spec` key for it. |
| `<scratch>/plan-<id>.md` (a COARSE task's plan) | `plan-<id>` | One per task. Do not put it in `plan`. |
| `<scratch>/parent.md` (a COARSE run's parent doc) | `parent` | Its own key. |
| `<scratch>/status.md` (from `implement`) | `status` | Its own key. Do not put it in `plan`. |
| `<scratch>/follow-ups.md` (from `implement`) | `follow-ups` | Its own key. |
| `docs/research/<name>.md` (from `research`) | `research` | **Location attachment:** the body is the repo path, not the report. Leave an existing one alone unless the path changed. |
| `docs/research/<topic>-design.md` (`research` Path B) | `research`, or `<topic>` if a report already holds it | **Location attachment.** Two documents never share a key. |
| A spec written on its own, with no plan | `spec` | Only when no `plan` exists for the same topic. |
| `docs/decisions/NNNN-slug.md` (ADR) | `adr-NNNN` | **Location attachment:** the body is the repo path. One key per ADR written this session. |
| `docs/features/<topic>.md` closeout | `<topic>` | **Location attachment:** the body is the repo path. Keys are `[a-z0-9][a-z0-9-]{0,39}`: lowercase, digits, hyphens, no path, no dot. |

Keys are `[a-z0-9][a-z0-9-]{0,39}`. Markdown is capped at 256 KiB, and a refused write stores nothing.

**Content attachments** (plan, plan-<id>, parent, status, follow-ups) hold the full markdown, because
nothing else holds it. **Location attachments** (research, adr-NNNN, <topic>) hold one line — the
repo-relative path — and nothing else. The file on disk is the record; pasting a second copy into the card
is the failure this rule prevents.

## Checkpoint template

Fill this in from evidence, not memory, and put it in your reply before the move (whichever door you
take):

```
Durable documents this session produced:
- <scratch>/plan.md               → key: plan      attached: yes  verified: yes
- docs/research/<name>.md        → key: research  attached: yes  verified: yes  (path only)
- (none beyond the above)
Card artifact_keys now include: plan, research
spec_path: docs/research/<name>.md
Missing: none
```

If the session produced **no** durable documents (a talk-only session, a tree-only session, or a card with
no written output), write `Durable documents this session produced: none` and say so. The gate passes with
nothing to attach.

## Verifying a write

**Content attachments**: `get_artifact` returns the markdown. Compare it with the source file:

- every heading in the source (`grep '^#'`) appears in the returned content;
- the returned content ends with the same last lines as the source;
- it is not shorter than the source.

A silent truncation or paraphrase fails this check. Re-attach from the source file.

**Location attachments**: `get_artifact` must return exactly the repo path, and that path must exist and be
tracked: `git ls-files --error-unmatch <path>` succeeds. Do not compare contents; the file is the record.

## Reporting depends on the door, then the destination

**When the move went through `mark_done`, the answer is the report — and that holds for every destination.
**Distinguish the Session claim from the card's delivery state:** `mark_done` closes this Session and may
select a board transition, but it does not prove that a PR merged. **For an unmerged PR-only run, call
`mark_done` only after verifying an explicitly wired non-completion edge and using that exact edge as
`outcome`.** Never select `done`, `complete`, `finished`, or an archive transition. **If no such edge is
verified, do not call `mark_done` at all**: omitting `outcome` takes the default edge, and an invented
outcome can also fall back to it (`advanced_unnamed_edge`). Report the blocked PR and leave the Session
open for a person or a later explicit merge instruction. A session claim never proves that the PR merged.
Read what the tool said and say that, rather than describing a move you did not make:

- It named a destination column → say the card advanced there and that the column's launch Skill was
  started (or that a Session is already running on the card, if the answer said so). Do not tell the user
  to click the pill for a move that already happened.
- It said the column is not automatic → the card stayed put and carries an **amber bell**; a person moves
  it, or clicks the pill to move *and* launch. Say that, and say the card is flagged for review.
- It said the column leads nowhere, or the chain is at its step bound or cost ceiling → nothing moved.
  Say so in the same words the answer used.
- It said this Session is not linked to a card → nothing on the board moved, whatever the document's
  `task:` field or the user named. Say the card is untouched and who moves it.

Use the caller's `next` line as the closing sentence — it is the one thing the caller knows and this skill
does not ("the report is on the card; a person reviews it, then clicks the pill").

The two headings below are for the **inert** door — a `move_task`, or a card a person moved — where nothing
has started and a person still has to. Never use them for a `mark_done` that already advanced the card.

### Approved (or any parking lane that starts work later)

Use this wording when the card reached Approved **without** a `mark_done` advance — a person moved it, or a
`mark_done` answer said the column is not automatic and a person still has to move it. Say all three parts,
in this order, and name the controls the way the UI names them:

> The card is now in **<real Approved label>**, and its artifacts are: `plan`, `research` (verified). To implement it:
> 1. **Archive this session**: hover its row in the sidebar and click **Archive** (it is
>    a hover-revealed action). This session's context is done; the card now holds the
>    artifacts.
> 2. **Open the Tasks board** for this Space.
> 3. **Click the arrow pill on the card**. It is labelled with the next column's name, which
>    you read from `list_board` in step 5 (quote the real label; never guess it). That click
>    moves the card and starts a **fresh Session** on it, which loads that column's launch
>    Skill and reads the card's artifacts. **If the user explicitly requested implementation in the current session, do not call `wrap-up` mid-chain; follow the explicit `specify` → `implement` handoff instead.**

### Any other stage

Say which column the card is now in (quote the real label), list its artifact keys, and say that the move
itself starts nothing. If the user wants the work to start, they click the card's arrow pill on the board.
Then stop.

### Done

Only move to a completion stage when the user asked for it or the work is actually complete. A card in an
approval or review lane is not finished.

This constrains the **destination**, never the **flag**: it forbids sending a review or approval card to a
completion column, and says nothing about withholding `mark_done`. A session that has finished its own work
on such a card claims done anyway — see *Deciding whether to claim*. This line is the one agents reach for
as a reason to settle silently; it is not one.

## Facts that read opposite to intuition

- **`move_task` takes only a slug, so nothing in the call looks at artifacts.** Assume it will not stop a
  card with missing documents. The checkpoint is this skill's job, not the tool's.
- **A model `move_task` fires no `on_enter` hook and no launch — and neither does a drag.** The full verb
  (move, then start a Session on the card, then send it its prompt) lives in `launchTaskSession`, which has
  exactly three callers: the card's **arrow pill**, the buttons in the card's detail dialog, and the chain
  runtime that acts on a `mark_done` advance. A board **drag** goes through a different path whose live
  half is the compaction boost, so it launches nothing either. So the move is safe but inert — "safe but
  inert because only a human drag runs the full verb" is wrong twice over: a drag is inert too, and the
  **pill** is the real door. Nothing starts until a person clicks the pill or `mark_done` advances an
  `auto` column.
- **`mark_done` is the only forward door, and the column's `auto` flag decides what the claim does.** `auto`
  ON: the card advances to the destination edge names and that column's `on_enter_skill` launches. `auto`
  OFF: the card does **not** move; an amber bell tells a person it is ready to be moved. A Session that
  settles **without ever calling `mark_done`** moves nothing, closes the chain run with a stated reason,
  and says so in the transcript. **The edge must still be safe:** `outcome: null` selects the head edge,
  and an invented outcome falls back to it as `advanced_unnamed_edge`. For an unmerged PR, do not call it
  unless a non-completion edge is explicitly verified.
- **A stage's launch behaviour is data, not a word you can guess.** Which Skill a new Session loads comes
  from the destination Stage's `on_enter_skill` (NULL on a parking lane such as `approved` by default). It
  varies per Space and changes without warning. Read the stage rows; never name a Skill you have not read
  there.
- **The pill's label is the DESTINATION column's name, read from `list_board`.** A Space owner can rename
  columns, so `Doing →`, `Implement →` and `WIP →` are each correct on some board. Renaming a column does
  **not** change which Skill it launches: `slug` and `label` are separate columns.
- **There are TWO refusals on `move_task`, and they ask different questions.** Under `board_strict = 1`, a
  move that is not a **declared edge** refuses, writing nothing — relay the refusal's allowed list and do
  not retry with a guessed slug. And **unconditionally**, a forward move by a model refuses with a sentence
  that is the whole lesson — it arrives as an "invalid arguments" result, so you will not be tempted to
  retry it:

  > cannot move {task_id} forward from {from} to {to}: forward moves go through `mark_done`, which flags
  > the Session and advances the card. Call `mark_done` when the work is finished and a person should look
  > at it; move backward or sideways with this verb.

  The second refusal is a **graph-reachability** rule: it walks the column graph, and a column with no
  drawn edges still has a next step at `sort_order + 1`. **So it fires on a default, never-configured
  board** — the plain backlog → research → approved → doing → done shape is a chain to this rule. Nothing
  about it says "only if you configured a workflow". Backward and sideways moves stay unaffected on every
  board.

## Do not

- **Do not move past a missing artifact.** If you cannot attach a document because no `write_artifact`
  tool is available or the write is refused, stop and tell the user which document would be lost. Do not
  move the card so it looks finished. The no-card-id case is different: attach nothing, skip the board
  steps, and still call `mark_done` as described in the Overview.
- **Do not author or rewrite a deliverable here.** The caller writes its documents; wrap-up attaches them.
  If a manifest names a file that does not exist, that is the caller's unfinished work — report it, do not
  compose a replacement.
- Do not load a destination's launch Skill after the move. The board starts it when the user clicks, in a
  fresh Session.
- **Do not call `move_task` for a forward move.** It is refused, and the refusal is not a bug to work
  around: `mark_done` is the forward door. Do not try to dodge it by moving backward first, by re-reading
  the slug, or by retrying — the rule is graph reachability, not a spelling check.
- Do not move a card with no task id, and do not create one to have something to move.
- Do not move to a completion stage on your own initiative. This bounds the destination you may pick; it
  is not a reason to call `mark_done` with an omitted or invented outcome. For an unmerged PR, require a
  verified non-completion edge; otherwise report the blocker and leave the Session open.
- Do not assume a slug. Read it from `list_board`.
- Do not wrap up mid-chain. A skill that still has work to hand to a later skill in the same session (`specify` inside an explicit implementation run, or `review` inside `implement`) is not finished. **The outermost skill owns the single wrap-up:** `finish` after a shipped merge, `implement` after a PR-only or blocked exit, and `wrap-up` directly only for research-only or standalone sessions.
