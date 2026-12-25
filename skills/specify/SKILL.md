---
name: specify
description: Use when an approved design or a researched decision needs to become a written spec plus an implementation plan with concrete tasks, file paths, and test steps before coding begins. This skill is the ONLY writer of a plan; the plan is attached to the Task card, never written into the repo.
---

# Specify

Write the spec and the plan in one pass, in one file: the WHAT/WHY, then the HOW-IN-ORDER that
delivers it, as independent, commitable tasks.

**You are the only writer of the plan.** `research` produces evidence and an approved
design in chat; it deliberately writes no plan so that one skill owns one document. That is why
the spec and the plan arrive together from you rather than being authored by two skills that would
each phrase the same decisions differently.

Write for a capable agent. The executing agent has no memory of your conversation, so preserve the intent, constraints, and acceptance criteria it cannot infer. Do not turn every design option into a prescribed implementation: name exact paths and signatures only where the tree confirms them or where a public contract must stay stable. Leave genuine ambiguity as `UNVERIFIED` and route it back instead of guessing.

## Where the plan lives

**The plan is a Task card artifact, not a repo file.** Never write it to `docs/roadmap/` or anywhere else in the repository, gitignored or not.

- **Working copy:** `<scratch>/plan.md`, where `<scratch>` is `~/.cache/agent-plans/<topic>/`. It is outside every repo, so nothing in it is committed or ignored by accident. Write here first.
- **Durable copy:** the card's `plan` artifact. Attach it with `write_artifact` after every write and every reviewer round, then confirm with `get_artifact`. The card copy is the only copy that survives, so the plan is not finished until the attach is verified.
- **No card** (no `<task>` block and no `task:` key): the plan lives only in scratch on this machine. Say so once in your report. Do not present it as attached.
- The attach procedure, the key table and the no-card rule are in `research`'s Durable Capture guide.

## When to Use

- After `research` hands off — either an approved design (its Path B) or a delivered report whose
  answer the user chose (its Path A)
- When a user asks directly for a spec and a plan
- When work is large enough to benefit from task breakdown (2+ tasks)

**Don't use when:**
- **The design is not settled** — the gap is intent, not wording. Load `research` (Path B) instead.
  `specify` writes down a design; it does not have the conversation that produces one. If you find
  yourself inventing answers to questions nobody has asked, that is the signal to stop and route back.
- Change is small enough to implement directly (single file, obvious fix)

## Invocation Modes

This skill runs in one of three modes. The mode is chosen by an **explicit marker in the invoking text** — never inferred from the filesystem. **For an already-approved cohesive slice, the phrases `implement this now`, `build it now`, or `do this without more planning rounds` select lightweight mode directly; no magic marker is required.**

### Lightweight vertical-slice mode

Entered when the invoking text contains the exact marker `LIGHTWEIGHT VERTICAL SLICE`, **or** when it contains an explicit request to implement/build an already-approved cohesive slice now (for example, `implement this now`) with no request for further planning rounds. Use this for one cohesive feature whose storage, API, controller, and UI must land and be verified together; do not use it to avoid an unsettled design, skip tests, or bypass review/approval.

- Ground the real tree inline or in **one grounding round**. That round may dispatch one researcher per independent area concurrently; it does not require serial research phases. Confirm the paths and public contracts that matter; mark anything unconfirmed `UNVERIFIED`.
- Write **one short plan**, normally well under 100 lines: the approved intent and non-obvious decisions, an end-to-end slice with its files, steps, tests, acceptance criteria, and exact verification commands.
- Keep the slice as **one commitable task** when it fits one implementation context. Split only at real dependency or context boundaries; do not manufacture per-layer tasks merely to create a plan.
- Use one compact task with a required two-part parallelisation block: `## Parallelisation` containing `**Verdict:** SERIAL — one cohesive serial slice`, plus the task line `**Parallel:** none — one cohesive serial task`. Both parts are mandatory; omitting either returns `NEEDS_CONTEXT`. Keep its `Context`, `Files`, `What to implement`, `Steps`, `Acceptance criteria`, and plan-level `Verification` concise but present. If there is genuinely more than one task, include the normal per-task wave lines before `implement` can run a wave.
- Start with **one reviewer pass**, scoped to the plan's referenced files, direct callers/imports, build configuration, and parallelisation constraints. Further rounds are only for actionable findings, for at most **three total rounds**; cosmetic rewrites and whole-repo re-reads are not a reason to prolong planning. Critical findings route back to research or the full planner rather than being waved through. Attach once after the final reviewer pass (and after each subsequent substantive revision), then approve using the normal card rules below.
- All existing verification, implementation review, and PR gates remain in force. Lightweight describes the **plan**, not the testing or review of the code.

### Standalone mode (default)

The behavior described in the rest of this document, unchanged: read the input → **ground (dispatch `researcher` when available; ground inline otherwise)** → **write the spec section** → write the plan → reviewer vet (max 3 rounds) → **HARD BREAK** → `ask` → optionally load the `implement` skill. Use when a user or entry skill loads `specify` directly without selecting lightweight mode.

There is **one** approval gate — the HARD BREAK — and it covers the whole document, spec and plan
together. Section-by-section design approval already happened upstream, in `research` Path B; asking
again here is the same question twice.

### Consumed mode

Entered **only** when the invoking task text contains the exact marker `SPECIFY CONSUMED MODE`. Used by the
`implement` skill's COARSE path, which runs `specify` once per task. Consumed mode is normally run **as a dispatched child**
(`researcher`, `agentName: "researcher"`), which has **no `subagent` tool** — so consumed mode never dispatches anything itself; the caller
owns every sub-agent. In consumed mode:

- Plan exactly **ONE task** (described by the task text), NOT a whole feature. The invocation also supplies a
  **grounding report path** and the task's **owned file set** — consume both (see *Ground the Plan First*); a
  missing report path is the only grounding you should ever have to do yourself.
- **`Builds on:`** — the verbatim signatures this task consumes from other tasks in the same run, each with its
  producing task id, or `none`. Plan against these signatures. Other tasks' plan files do not exist yet (all plans
  are written in one response), so do not read them. Do not invent a signature that is not listed.
- **Ground the plan inline** — read the files, grep the real signatures, confirm each path exists (see *Ground the Plan First*). If you genuinely have a `subagent` tool, dispatch `researcher` instead and say so.
- The target path is the `target:` stated in the invocation text (e.g. `<scratch>/plan-a1.md`). If no `target:` is present, **stop and report NEEDS_CONTEXT** — never guess a path.
- Write the plan to the target path with front-matter `status: committed`, a `parent: <feature>` key (the run's topic; its parent doc is the card's `parent` artifact), and `done-when`. The target file is the **only** file you write — never a grounding report, never source, never the status file.
- **The reviewer vet is the caller's, not yours.** Do not dispatch a reviewer — a child cannot, and promising one silently produces an un-vetted plan. `implement`'s COARSE path vets the plan you write (see its Step 4) and re-dispatches you to refine it if the vet finds anything. If you *are* running with a `subagent` tool, run the vet as described in *After Plan is Written*.
- Perform **neither** the card attach **nor** the issue-tracker mirror — the caller (`implement` COARSE) owns both. Its Step 4 attaches your target to the card as `plan-<id>`; subagents cannot touch the board.
- Do **NOT** perform the HARD BREAK, do **NOT** call `ask`, do **NOT** load the `implement` skill. Return control with a one-line "plan written to <target>" report, plus anything you could not verify so the caller's vet can target it.

## Input

**Read `AGENTS.md` / `CLAUDE.md` before you ask anything.** If it holds `## Standing answers`, some of
the forks below are already answered there and you act instead of asking — see
[Standing Answers](../research/guides/guide-standing-answers.md). This skill owns two: `approval` at
the HARD BREAK, and `tracker-mirror` at the mirror step. An instruction given in this conversation
outranks both.

Three things can arrive. **A missing plan is the normal case, not an error** — `research` deliberately
writes no plan, so a handoff from it has nothing to read. The input is the handoff text.

**In consumed mode ignore this section** — the target path is the `target:` given in the invocation text, no `ask` is permitted, and the 'no plan yet' branch never applies. If a `status: committed` plan already exists at the target (a re-run after a BLOCKED task), REFINE it in place (as the standalone committed-branch already describes) rather than re-planning from scratch.

Read the existing plan first: with a card, `get_artifact(task_id, "plan")` and restore it to `<scratch>/plan.md`; with no card, read `<scratch>/plan.md`.

- **No plan yet** (the common handoff from `research`, or a direct ask) → **you write the spec section
  yourself, then the plan.** Take the design from the handoff text or the research report it names.
  If the design is genuinely absent — no approved design, no chosen answer, nothing to write the WHAT
  from — **do not invent one.** Route back: tell the user the design isn't settled and load `research`
  (Path B). The failure this guards is the confident invented requirement, which the executing agent
  will follow exactly as written.
- **Plan exists, `status: approved`** (a spec, no plan yet — written by an earlier `specify` run, or a
  doc predating this merge) → keep the spec content, add the plan below it, and move `status` to
  `committed`. Read the existing spec first; do not rewrite decisions the user already approved.
- **Plan exists, `status: committed`** (a plan already exists) → **refine the existing plan; do NOT
  re-plan from scratch.** Read the existing plan and update it in place: fill gaps, add the
  information and rules this skill carries (concrete file paths, exact signatures/types, test steps,
  acceptance criteria, task breakdown), and keep what is already correct. This is the path taken when
  `research`'s pre-check routes an existing plan back here. The file stays `status: committed` — you
  are improving the plan, not regenerating it.

If the topic isn't already known (no handoff named it, no path given) and more than one plan is in scratch with no card naming one,
ask the user which plan to work on. **A topic you invent will not match the scratch directory and filenames the run uses** — when a handoff names a topic, use it verbatim.

## Ground the Plan First

**Never write a plan from memory of the codebase.** Ground it — write the plan from what the tree actually
contains. The plan's entire value is that it names *exact* paths, signatures and commands; an invented path is
worse than no plan, because the executing agent follows it confidently and nothing downstream can tell a
verified path from a plausible one.

**How you ground depends on whether you can dispatch — and only you know that.** Do not assume, and do not
stall looking for a tool you were never given:

- **You have a `subagent` tool** (you are the main agent, running standalone `specify`) → **dispatch
  `researcher`** and write the plan from its report.
- **You do not** (you were dispatched as a child, which is how `implement`'s COARSE path runs consumed `specify` via `researcher`) → **read the
  grounding report the caller hands you.** An `implement` COARSE dispatch supplies a path like
  `<scratch>/ground-<area>.md`; open it and plan from it. It already contains the file inventory,
  the verbatim signatures, and the test commands — that is why it exists.
  - **Read the report first, then read only what it does not answer.** Do not re-walk the tree to re-confirm
    what the report already states. A planning child that ignored its report and re-derived the codebase from
    scratch cost **359.7k tokens / 88 tool calls / 281% of its context budget**, compacting and re-reading as it
    went — the report is the fix for exactly that, so ignoring it is the expensive choice, not the careful one.
  - Stay inside the **owned file set** the caller gave you: read your set and the report, and treat files
    outside it as out of scope.
  - No report was supplied? Then ground yourself — read the files, grep the real signatures, confirm each path
    exists — and **say in your report back that no grounding was supplied**, so the caller fixes it for the rest
    of the run. Say once that you are grounding inline; never report it as a blocker.
- Either way the plan must be grounded. The mechanism changes; the requirement does not.

When dispatching, one `researcher` per independent area of the change — all calls in **one response** so they
run concurrently:

```typescript
subagent({ agent: "researcher", task: `Grounding for plan: <feature or task name>

Find and report, with file paths and line references:
1. Every existing file this work will touch or depend on — confirm each path exists on disk.
2. The real signatures / types / field names of anything this plan will call or modify. Quote them verbatim.
3. Conventions this codebase already uses for that kind of change (error handling, module layout, naming).
4. The exact test, format and build commands, and where test files for this area live.
5. Integration points — who calls this code, and what would break.
6. Anything already implemented that the plan might duplicate.

Sources: local codebase. Report findings with paths; flag anything you could NOT confirm.` })
```

- **`researcher` for planning, `general` for implementation** — `general` is the *implementation* child; it writes code and commits.
  Grounding and consumed planning are read-only to code and touch only markdown files; they run via `researcher`. (When you are the consumed-mode child doing inline
  grounding, you are already read-only for the duration — do not edit source while grounding.)
- **Not the `reviewer`** — the reviewer runs *after* the plan exists (see *After Plan is Written*) and checks it
  against the tree. Grounding runs *before*, so the plan starts from facts instead of being corrected afterwards.
- **Report anything that could NOT be confirmed** — by the researcher, or by your own reading. Mark those items
  explicitly `UNVERIFIED: <reason>` in the plan rather than inventing a plausible path. An honest gap is
  actionable; a confident guess is not. The caller's reviewer uses these to target its vet.
- **Scale to the work** — a one-file change needs one quick researcher; a multi-area feature needs one per area.
  Two angles that depend on each other are one angle with N steps: give them to a single researcher.
- **Consumed mode:** the caller supplies a **grounding report path** and the task's **owned file set**. Read the
  report; do not re-derive the tree. Scope everything to the owned set — the caller uses it to prove the wave's
  tasks are disjoint, so a plan that reaches outside it breaks the wave. No `ask` is permitted, so never pause to
  query the user about a gap; record it as `UNVERIFIED: <reason>` in the plan instead.

Never skip grounding silently. If you could not ground part of the plan, say so in the plan itself rather
than writing a confident path you never opened.

## Parallelisation

For multi-task plans, **seek waves. SERIAL is the finding, not the default.** `implement` runs a PARALLEL plan with one
child per task in its own worktree, so a plan that could have been two waves and is written as one
long serial chain costs real wall-clock time — and the cost is invisible, because a serial plan
completes correctly and nothing reports the parallelism that was left on the table. **For one cohesive task or lightweight vertical-slice plan, skip the wave search and emit `**Parallel:** none — one cohesive serial task`. Do not split a feature into artificial tasks just to force parallelism.**

So write the tasks first, then **actively look for the largest set that clears all six gates**, before
reaching for the SERIAL verdict. Three places a hidden wave usually is:

- **Split a shared file's edits into a prep task.** If four tasks all touch `routes.py`, one task that
  adds the routes/scaffolding first can leave four disjoint tasks behind it — that is a wave of four
  behind a serial one, not a serial run of five.
- **Tests are usually disjoint even when sources are not.** Two features that both register a route
  collide in the source; their test files don't. If the collision is only in registration, that
  registration is the prep task.
- **Independent areas of the tree** (a new module, a new command, a new component) almost always
  parallelise; the collision is in whatever barrel file, router, or `mod.rs` wires them in. Extract
  that wiring.

**But the six gates below are absolute, and a gate is never traded for speed.** A wrong PARALLEL is
strictly worse than a right SERIAL: it wastes a whole child's work on a fan-in conflict, or worse, it
lets a child invent an interface that exists only in a sibling's branch — green alone, broken at
integration, unattributable. "It feels independent" is not a gate. If after looking you genuinely
cannot find a wave, write SERIAL **with the reason** and stop — do not manufacture a split to look
parallel.

Decide this while writing the plan, not after. Emit a `## Parallelisation` verdict and a
`**Parallel:**` line on **every** task — those two are all `implement` reads.

**Consumed-mode parallelisation:** write `## Parallelisation` with `**Verdict:** SERIAL — one consumed task` and the task line `**Parallel:** none — one consumed serial task`. `implement` requires both the verdict section and the task line to execute the plan.

Test each candidate wave against ALL SIX gates. A task joins a wave only if it clears every one; a task that clears none runs alone (which does not disqualify the tasks that do clear them).

1. **Disjoint files** — `Files:` lists (Create + Modify + **Test**) share ZERO paths, pairwise.
2. **No build-graph dependency** — A cannot `import`/`use` a symbol B creates in the same wave.
3. **No shared mutable artifact** — lockfiles, migrations, generated code, shared fixtures, `mod.rs`/`__init__.py`/barrel files, route or middleware registration, config. **Check the commands, not just the file lists**: a task verified through `uv run` / `npm test` / `cargo test` can rewrite a lockfile or write snapshots without naming them in `Files:`.
4. **Provable from the base alone** — acceptance criteria provable from the base plus this task's work without needing a sibling's work present. Wave children are edit-only in their worktrees (no cold builds or test runs there); the orchestrator builds and runs the full suite once on the warm primary checkout after fan-in. Needing a *sibling's* work present to pass is still disqualifying.
5. **No tree-wide mutation** — whole-tree formatters, lockfile regeneration, codegen. Harmless inside one worktree, but two children who both rewrote everything collide across every file at fan-in.
6. **Wave size ≤ 4** — keeps fan-in and bisect blast radius manageable if the post-wave gate goes red.

**Why this is not just "are they independent?":** every wave child works in **its own worktree on its own branch** (see the `trees-and-branches` skill), so siblings cannot corrupt each other's tree or index — but they also cannot *see* each other. Two children touching one file each produce a clean commit that collides at fan-in, and gates 2 and 4 prevent a child from inventing an interface for work that exists only in a sibling's branch. The orchestrator builds and runs the full suite once after fan-in on the warm primary checkout.

Consult **[Parallelisation Guide](guides/guide-parallelisation.md)** for worked wave/serial examples, the near-miss checklist, and how to word each `**Parallel:**` line.

**State the verdict even when it is SERIAL — with the reason.** A missing `## Parallelisation` section or task `**Parallel:**` line returns `NEEDS_CONTEXT`; it is not silently treated as serial.

## Document Format

Write **one document** to `<scratch>/plan.md`, then attach it to the card as `plan`, containing **both** sections, in this order: the spec (WHAT/WHY), then the
plan (HOW-IN-ORDER). The spec section **survives** — it is not replaced by the plan. One file, one
writer, both documents, so a later session can read the design decision without reconstructing it from
Lightweight vertical-slice mode may use the shorter contract above instead of this template. **It must still produce an executable LIGHT plan:** one compact task with the required `## Parallelisation` serial verdict and `**Parallel:** none` line, or a complete multi-task plan with the normal verdict and wave lines. An outline without task metadata is not executable by `implement`.

If a `status: approved` spec already exists, keep its body verbatim and append the plan; only revise
spec text the user asks you to change. …unless consumed mode names a different `target:` — then write
there instead, with the extra `parent:` front-matter key, and skip the spec section (the parent doc
holds it).

```markdown
---
status: committed
task: <task_id>            # the card's id; omit only when there is no card
done-when: <observable exit condition — what does "shipped" look like for a real user?>
---

# [Feature]

## Spec

**Problem:** What hurts, or what is missing. One or two sentences.
**Solution:** The chosen approach, and the shape of it. 2-4 sentences.
**Out of scope:** What this deliberately does NOT do. (This line is what stops a plan from quietly
growing — name the adjacent thing you rejected and why.)
**Decisions:** The non-obvious choices, each with its reason. Link any ADR in `docs/decisions/`.
**Evidence:** If this came from a research report, name it (`docs/research/<file>.md`) and the
findings the design rests on, with their sources. A plan with no provenance cannot be re-checked when
the library releases v3.

## Plan

**Goal:** One sentence
**Architecture:** 2-3 sentences
**Tech Stack:** Key technologies
**Verification:** Exact format, build, and test commands (run once at the end of a serial batch, or once per wave after fan-in — not per task)

---

## Parallelisation

**Verdict:** PARALLEL — 2 waves
- Wave 1: Task 1, Task 2, Task 3 (disjoint file sets, verified pairwise)
- Wave 2: Task 4 (needs Task 1's `AuthError`, so it cannot join Wave 1)

<!-- Exactly one verdict. The SERIAL form:
**Verdict:** SERIAL — every task shares `src/routes.py`, so no two tasks have disjoint file sets.
-->

---

### Task N: [Name]

**Parallel:** wave 1 — disjoint from Task 2 (`src/a.py`, `tests/test_a.py`) and Task 3 (`src/b.py`, `tests/test_b.py`)
<!-- or: **Parallel:** none — shares `src/routes.py` with Task 2. Every task carries this line; it is the field `implement` dispatches on. -->

**Context:**
A short paragraph explaining *why* this task exists, what problem it solves, and how it fits into the overall feature. Include any decisions already made and why. Do not assume the agent knows anything about the conversation.

**Files:**
<!-- In consumed mode these MUST fall inside the owned file set the caller gave you. A file outside it is not
     yours to change: mark it `UNVERIFIED: outside owned set` and report it, never silently add it. -->
- Create: `exact/path/file.ext`
- Modify: `exact/path/existing.ext`
- Test: `tests/path/test.ext`

**What to implement:**
A precise description of the change. Include:
- Exact function/struct/module names to add or modify
- Exact signatures, types, or field names where relevant
- Any specific logic, conditions, or edge cases to handle
- What NOT to change (if there's a risk of over-engineering)

**Steps:**
- [ ] Implement [specific thing] in `exact/path/file.ext`
- [ ] Write tests for [specific behavior] in `tests/path/test.ext`
- [ ] Commit with message: "[suggested commit message]"
  - **Wave tasks:** commit on your own task branch (`feature/<topic>-taskN`); do not run installs, builds, or tests in the worktree — the orchestrator verifies at fan-in.
  - **Serial tasks:** implement and write tests for all batched tasks first, then run the plan's **Verification** commands **once** at the end before committing (no RED-first test loops, no per-task builds).

**Acceptance criteria:**
- [ ] [Specific, verifiable outcome]
- [ ] [Another specific outcome]
```


Each task must be independently commitable. The agent executing it has no context beyond what is written here — be exhaustive.

## Parallel wave rules

The invariants the `**Parallel:**` lines encode — `implement` executes these, so a plan claiming PARALLEL must hold all four:

- **Each wave child gets its own worktree and branch** (`feature/<topic>-taskN`, all from one recorded base) and **commits there** with the plan's message. It must never touch the feature branch or `main`. A wave that ends up width 1 runs as a plain serial task, and serial tasks work in the primary checkout and commit as usual.
- **Wave children are edit-only** — children write code and tests and commit in their worktrees without running installs, builds, or test suites, avoiding cold-build overhead per worktree.
- **The orchestrator fans the branches in, in plan order, then runs format, build, and the full suite once on the warm primary checkout** — between every wave, keeping blast radius bounded. Each task stays its own commit, which is what makes a post-wave failure bisectable.
- **A wave is a barrier** — dispatch all of wave N together, wait for all, fan in, then wave N+1. A BLOCKED sibling holds the following waves; its partial work stays isolated in its own worktree.

Full protocol, failure handling, and the child dispatch wording live in the **implement** skill's Parallel Execution Guide — that is `implement`'s to read at execution time, not yours.

## After the Doc is Written

**Attach first, but only after the reviewer pass for lightweight plans.** Plans are not committed; they are card artifacts. In standalone full-planner mode, attach the moment the plan is written to `<scratch>/plan.md`, *before* the reviewer runs, so a crash leaves the card holding the plan. Re-attach after substantive reviewer revisions; cosmetic rounds do not require another attach/verify cycle. The card copy is the durable copy when a session ends.

Dispatch the **reviewer subagent** to review the whole document — the spec section and the plan:

```
subagent({
  agent: "reviewer",
  task: "Review type: spec + plan review. Review the document at `<resolved doc path>`. It has two sections and BOTH need vetting.

SPEC section: is the stated design actually implementable in this codebase? Are the decisions consistent with each other and with the repo's conventions and existing ADRs? Does `Out of scope` conflict with anything the plan does? Name any requirement that is impossible, contradicts the code, or silently assumes something unverified.

PLAN section: this is NOT a review of the file as a document — it is a review of the plan against the actual codebase that will be modified. Read every file the plan references (creates, modifies, tests). Read any additional files needed to verify the plan is correct: existing interfaces, types, imports, dependencies, build configs, and related modules. Report anything the plan should do differently: missing files, wrong paths, incorrect signatures, overlooked edge cases, integration gaps, or anything the executing agent would get wrong. Also check the `## Parallelisation` verdict: for every task you are told is in a wave, verify its `Files:` list is genuinely disjoint from each sibling's — including shared registration points, fixtures, and lockfiles that a task's test command may touch without naming.

If you need to verify a public contract or integration point, read the referenced files and their direct callers/imports. Do not expand into a whole-codebase study for a short plan; missing metadata or a concrete integration defect returns `NEEDS_CONTEXT` instead."
})
```

`<resolved doc path>` is the doc's scratch file in standalone mode, or the invocation's `target:` in consumed mode.

**Fix issues (max 3 rounds).** Round 1 is a full review. A round *after* a fix pass is a different
job, and saying so is what makes it useful: scope it to **verify each fix against the tree** and
**check the fold-in did not introduce a new error** — an edit made to resolve a finding is itself an
unverified edit until a round has seen it. In practice a second round finds errors the fixes created
(a sentence left behind now contradicting the step it describes, a count corrected in one place and not
its twin, a claim that was true of the old text). Do not re-litigate findings the round already
resolved, and do not spend the final round on fixes that then go unvetted: if you edit after the last
round, say in your report that those edits were not reviewed.

**Standalone mode only — attach the plan.** For full-planner mode, attach before review as described above. For lightweight vertical-slice mode, attach after the single scoped reviewer pass and before handing to `implement`. Attach the whole document: `write_artifact(task_id, key: "plan", markdown: <the whole doc as written, spec section included>)`, then `get_artifact` to confirm it landed. Re-attach only after substantive revisions. The upsert replaces the whole artifact, so if the card already holds a `plan` from an earlier run, read it with `get_artifact` first and refine it rather than replacing it. Because you write spec and plan into one file, the `plan` artifact is the copy that carries both. If an earlier `research` run attached a `spec` or `research` artifact, leave those keys alone. Do not set `spec_path` to the scratch file; if the card's `spec_path` already names a `docs/roadmap/` path, clear it with `edit_task(task_id, spec_path: null)`. No `write_artifact` tool, or no card id → say once that the plan exists only at `<scratch>/plan.md` on this machine, and continue.

**Standalone mode only — mirror to the issue tracker.** In consumed mode the caller owns the mirror. Resolve the tracker per `research`'s Durable Capture guide (AGENTS.md / CLAUDE.md first, never `git remote`). **`tracker-mirror` in `AGENTS.md` pre-answers the mirror ask** — `skip` means no mirror and no question, the other two pick the tracker; a value outside `github-issue` / `jira` / `skip` is not an answer, ask instead. The card copy is the durable one; the tracker is the review mirror. Reuse the issue already tied to this topic (the doc's `issue:` front-matter key). If GitHub, attach the scratch file with `gh issue artifact create <issue-number> <scratch>/plan.md`, or update it with `gh issue artifact edit <issue-number> <artifact-number> -F <scratch>/plan.md`, falling back to an issue comment if artifact support is unavailable. If Jira, post an update comment via Atlassian MCP. Carry the key forward if no earlier step posted. No tracker found → say so once and continue; this never gates the HARD BREAK.

**CRITICAL: Do NOT begin implementing unless the invocation already explicitly approved implementation. The `specify` skill otherwise ends once the plan is vetted and presented to the user. The plan is handed off to the `implement` skill, which will ask for plan-selection confirmation only when that confirmation is still needed.**

**Lightweight explicit-implementation exception:** if the invoking text already says `implement this now` / `build it now` for an approved design, that is the explicit confirmation. After the plan is vetted and attached, load `implement` directly in the same session; do not ask the HARD BREAK again. `approval: auto-approve` still does not create that confirmation by itself.

**In consumed mode, skip the HARD BREAK below** — do not ask, do not load `implement` (its COARSE path is what dispatched you — loading it recurses); return control to the caller. **The reviewer dispatch above runs only if you actually have a `subagent` tool** (true standalone, false when you are the consumed-mode child) — when you do not, the caller (`implement`'s COARSE path) vets the plan you wrote; never report a vet you did not run as one you did.

**HARD BREAK — STOP here and ask unless the invocation already explicitly confirmed implementation.** Do NOT continue into implementation on your own.

> **The standing answer to this gate is `approval`.** `AGENTS.md` holding `approval: auto-approve`
> pre-answers it: attach the plan, claim the Session done, say in one line that you acted on
> `approval: auto-approve` from `AGENTS.md`, and stop there — **do not load `implement`**, on this
> branch either. The gate's second half ("only load `implement` on explicit user confirmation") is
> about *this session starting to build*, and nothing pre-answers it. `approval: ask`, a value that
> is not one of the two, or no key at all → ask as written below.

1. **Clear the todo list** — use `manage_todo_list` to remove all entries now that planning is complete.
2. Tell the user the plan is ready (card and artifact key, or the scratch path if there is no card) and give a one-line summary.
3. Get explicit confirmation with the `ask` tool. **The question depends on whether this
   run knows a Task card** — the plan's front-matter `task:` key, or a `<task id="tsk_…">`
   block forwarded by the calling skill.

   **With a Task card** — the handoff replaces "implement now", so load
   `wrap-up` and ask. **Read `list_board` and name the columns the way that board labels
   them** — do not paste a column word from this skill. A card arriving here is usually *already*
   in the parking lane its `<task stage="…">` names, so "move the card to Approved" is a no-op
   question, and a Space owner can rename that column to anything (`Ready for Build`, `Approved`,
   `Groomed` — all the same `slug`). Name the lane the card is in, and take the destination as **the
   next stage row after it** (rows come back in board order; the rows carry no edge data, so treat it
   as likely and let `mark_done`'s answer be the fact). Keep the `id` spelling the board matches on:

   ```
   ask({
     questions: [{
       id: "move-to-approved",
       question: "The plan is attached to the card as its `plan` artifact. The card is in \"<real label of its current stage>\". Claim this Session done so the card advances to \"<real label of the destination>\" and a fresh Session picks it up?",
       options: [
         { label: "Claim done — advance to \"<real destination label>\" (recommended)" },
         { label: "No — keep the card where it is" },
         { label: "Revise the plan first" },
         { label: "Always do this — record it in AGENTS.md" }
       ],
       description: "**Always do this:** acts on the choice now, then prints, appends and commits the matching line under `## Standing answers` in `AGENTS.md` in this turn — no second confirmation, selecting it IS the say-so. The pre-answerable forks here are `approval` (`auto-approve` stops asking at this gate) and `tracker-mirror` (`github-issue` / `jira` / `skip`, which pre-answers the mirror step)."
     }]
   })
   ```

   Never promise what the claim will do. The rows give you `slug` and `label`; the `auto` flag and
   the destination's `on_enter_skill` decide whether the card actually moves and what launches, and
   `wrap-up` forbids naming a Skill you have not read there. Say "hand it forward", not "it will
   start implementing".

   On the **advance** option: load `wrap-up` with the closing manifest. It re-verifies the attach,
   checkpoints, and calls `mark_done` — the destination is **forward**, and forward is not
   `move_task`'s door (a model's forward `move_task` is refused, even on a default unconfigured board,
   and its refusal names `mark_done`). Report what `mark_done`'s answer actually said: either the card
   advanced (then say so, and that a fresh Session holds the card's artifacts), or the column is not
   automatic and a person moves the card or clicks its arrow pill on the Tasks board. **In the research-only/card-handoff path, then stop — do not load `implement`.** The whole point is that implementation happens in a fresh Session with the card's artifacts, not in this session's leftover context. **The explicit approved-slice implementation exception above is the only exception to this stop rule.**

   ```
   wrap-up:
     skill:         specify
     card:          <id from the <task> block, or the plan's task: key>
     deliverables:
       - path: <scratch>/plan.md   kind: content   key: plan   spec_path: no
     claim:         yes
     next:          "a fresh Session starts from the card and implements the plan"
   ```

   `spec_path: no` is deliberate — the plan is not in the repo, so its `spec_path` stays null (clear a
   stale `docs/roadmap/...` one with `edit_task(task_id, spec_path: null)`).

   **Without a Task card** — nothing to move, so keep the old question:

   ```
   ask({
     questions: [{
       id: "proceed-to-implementation",
       question: "The plan is ready at <scratch>/plan.md, but this session has no Task card, so it exists only on this machine. Would you like to proceed with implementation now?",
       options: [
         { label: "Yes — start implementation (load implement skill)" },
         { label: "No — hold the plan for later" },
         { label: "Revise the plan first" },
         { label: "Always do this — record it in AGENTS.md" }
       ],
       description: "**Always do this:** appends the matching line to `## Standing answers` in `AGENTS.md` and commits it in this turn. Note what it cannot pre-answer: `approval: auto-approve` stops the asking, but it never routes HERE — starting to build in THIS session is not a standing answer's to make."
     }]
   })
   ```

4. **Load `implement` only when the invocation already explicitly confirmed implementation (including the lightweight explicit-implementation exception) or the user confirms at this gate.** Otherwise stop and wait for the user to decide. Do NOT load `implement` or do any implementation work without that explicit confirmation — and note that on the card-backed path no answer routes here, because the board launch does instead.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Tasks that depend on each other's uncommitted work | Make each task independently commitable |
| Vague file paths ("update the config") | Use exact paths: `src/config/auth.ts` |
| Omitting tests or repeating build/test commands in every task | Every task writes its own tests, but format/build/test commands live once in `**Verification:**` and run once per wave or once at the end of a serial batch — no RED-first test loops |
| Planning a design that was never agreed | Route back to `research` Path B and settle the design with the user. If you are inventing requirements nobody stated, that is the signal — do not write them down as if they were |
| Too many tasks (10+) | Group related changes; aim for 3-7 tasks |
| Sliding into implementation right after the plan | HARD BREAK — stop, ask via `ask`, and only load `implement` on explicit user confirmation |
| Writing the plan from memory — invented paths, signatures, or test commands | Ground first: dispatch `researcher` if you have a subagent tool, otherwise read the files yourself. Mark anything unconfirmed `UNVERIFIED` |
| Performing the HARD BREAK, attaching to the card, or mirroring to the tracker in consumed mode | Consumed mode writes the plan to its scratch target and returns; the caller owns the card attach + tracker |
| Creating a plan index or done/ folder | No index, no graveyard — plans are self-contained; history lives on the card and in git |
| Writing the plan into the repo (`docs/roadmap/`, gitignored or not) | Plans are card artifacts. Scratch is the working copy; the repo is not a plan location |
| Omitting the `## Parallelisation` verdict | `implement` returns `NEEDS_CONTEXT`; repair the plan before execution |
| Declaring a wave because the tasks are *logically* independent | Independence of features is not disjointness of paths. `routes.py`, a shared fixture, or a `mod.rs` collide regardless of how separate the features feel |
| Letting a wave child certify the combination | Its own worktree proves its own task and cannot see a sibling's. The integrated suite after fan-in is the only measurement of the wave together — and prove it ran tests: a package with no discovered test files still exits 0 |
| Asking the user to "move the card to Approved" | Read `list_board` and name the real labels. The card is usually already in that lane, and the column may not be called Approved. Forward goes through `wrap-up` → `mark_done`; name the destination, promise nothing about what launches |
| Asking a fork `AGENTS.md` has already answered | Read `## Standing answers` before the HARD BREAK and the mirror step. Act, and say in one line which key you acted on — a silent decision is the same failure the ask was avoiding |
| Treating a fix to a plan as verified because a reviewer asked for it | The fix is a new edit. Send it back through a round scoped to "verify these fixes + did the fold-in break anything" |

More parallelisation mistakes and worked examples: **[Parallelisation Guide](guides/guide-parallelisation.md)**.