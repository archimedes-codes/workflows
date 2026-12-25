---
name: research
description: |
  Use to investigate before deciding — comparing libraries or frameworks, evaluating
  approaches or architectures, investigating how something works, finding best
  practices, competitive analysis, researching academic papers — OR to talk through an
  idea, design a feature, or brainstorm before coding ("let's discuss", "lets
  brainstorm", "I want to think this through"). Triggers on: "research", "compare",
  "evaluate", "deep-dive", "investigate", "best practices for", "discuss", "brainstorm",
  "let's talk through". Not for: simple file lookups (use explore directly), quick fact
  checks, or tasks requiring code changes.
---

# Research

Turn an unclear question into a decision you can defend — either by gathering evidence
(**Path A**) or by talking through the design with the person (**Path B**). Use the recommendation-first
rule below instead of asking before there is a reason to ask.

**Recommendation-first:** proceed when the evidence or existing decision supports a clear recommendation.
When you are unsure, research first; when research still leaves a material choice unresolved, explain the
problem, possible solutions, and trade-offs in plain language **before** calling `ask`. Never open an ask
just because an option is labelled “recommended”. A recommendation is not permission to skip a genuinely
unresolved user decision.

Usually neither path writes code or hands off to implementation. Each research-only run ends by writing its
document and loading `wrap-up`, which attaches it to the card, advances it, and claims the Session done.

## Architecture

```
Main agent (YOU)
  │
  ├── Which path?  (evidence gap → A · design gap → B)
  │
  ├── Path A — RESEARCH
  │     ├── Phase 0: Check clarity; investigate or ask only if needed
  │     ├── Phase 1: Classify + plan all research angles
  │     ├── Phase 2: Dispatch N parallel researcher subagents   ← pure leaves
  │     ├── Phase 3: Synthesise all findings
  │     ├── Phase 4: Recommend; research if unsure; ask only if still uncertain
  │     └── Phase 5: Deliver (report → tracker → wrap-up)
  │
  └── Path B — DESIGN
        ├── B0: Pre-check the existing doc (don't re-run a finished design)
        ├── B1: Settle the domain language (glossary, fuzzy terms, code cross-check)
        ├── B2: Explore context (AGENTS.md, files, commits)
        ├── B3: Resolve uncertainty; ask only for a material ambiguity
        ├── B4: 2-3 approaches with trade-offs + recommendation
        ├── B5: Present the recommended design once; ask only if a material choice remains
        └── B6: Design settled → write the design doc → wrap-up (or explicit implementation handoff)
```

**You own all orchestration.** Researcher subagents are leaves — one targeted angle each, they never
plan, dispatch, or synthesise. No nesting.

**Research handoff exception:** when the user explicitly requested implementation of an already-approved slice now, the hard-gate exception below permits the direct `specify` → `implement` handoff in this session. In every other case, `specify` is the writer of the plan and `implement` is started only by a fresh session from the card.

## Which path?

| | Path A — RESEARCH | Path B — DESIGN |
|---|---|---|
| **The gap is** | Facts you don't have | Intent you don't have |
| **Typical ask** | "Compare X and Y", "how does X work", "is this library viable", "what do others do" | "Let's discuss X", "design a feature for Y", "brainstorm Z" |
| **Answer comes from** | Sources — web, code, papers, dispatched researchers | The user — through questions and trade-offs |
| **Ends with** | A cited report on disk, its path on the card, then `wrap-up` | An approved design doc on disk, its path on the card, then `wrap-up` |

**Choose on what's missing, not on the verb.** "Should we use Postgres or Postgres + pgvector?" is
Path A even though the user said "should we" — the answer is in the world, not in their head.
"We haven't decided whether notes belong to a Space or a Session" is Path B even after research — the
answer is their intent, and no source can supply it.

**Both signals present → A first, then B.** Research the options, present the findings, then design
with them. Do not design on an unexamined option set, and do not research options the user hasn't
agreed are candidates.

**Ambiguous → investigate before asking.** If the evidence is missing, research it; if only intent is missing, compare the likely designs and recommend one. Ask only when a material choice remains unresolved after that work. The ask must follow a plain-language explanation of the problem, solutions, and trade-offs.

```
ask({
  questions: [{
    id: "path",
    question: "<the thing they said> — do you want evidence about the options, or do you want to talk through what you actually want built?",
    options: [
      { label: "Research it — go find out, then bring back options with sources" },
      { label: "Design it — ask me questions and let's decide together" },
      { label: "Both — research first, then design from what you find" }
    ]
  }]
})
```

A session that picks a path and runs 40 tool calls on it is expensive to undo, so use the smallest useful
investigation rather than automatically asking or automatically running a broad research program.

## Shared foundations (both paths, before anything else)

1. **Read `AGENTS.md` / `CLAUDE.md`** — it carries the project's conventions, its validation bar, and
   **which issue tracker it uses**. It is also the tiebreaker when the conversation and the repo
   disagree about a convention. **It may also hold `## Standing answers`** — forks this project has
   pre-answered, which the agent acts on instead of asking. Read it now, because every `ask` in this
   skill consults it: see [Standing Answers](guides/guide-standing-answers.md).
2. **Read `CONTEXT.md`** at the repo root (or per-context, if `CONTEXT-MAP.md` exists). Use the
   established terms from your very first question. A glossary is how terminology compounds across
   sessions — starting a conversation on a term the project already settled wastes it.
3. **Note the Task card id** if a `<task id="tsk_…" stage="…">` block is in your input. See
   [Durable Capture](guides/guide-durable-capture.md) — it explains where the id comes from, why it
   must be copied into the document's front-matter, and what silently breaks when it isn't. No block →
   not a card session; skip every board step. **A plan with no card has no durable home** — say so
   before you finish, and do not write it into the repo to compensate.
4. **Resolve the tracker once** — order of precedence in
   [Durable Capture](guides/guide-durable-capture.md). Never derive it from `git remote`.
5. **Read `## Standing answers`** if the file has one, and hold the registry in
   [Standing Answers](guides/guide-standing-answers.md). Two of its keys fire in this skill:
   `approval` at the Phase 4 unresolved-choice gate, and `tracker-mirror` at Phase 5's mirror question.
   The rest of the registry belongs to `implement`, `review` and `finish` — do not act on a key you do not own.

---

# Path A — RESEARCH

## Phase 0: Clarify the question (before dispatching anything)

Research is expensive — N subagents, each with its own budget — and the expensive failure is not a bad
answer, it is a **precise answer to the wrong question**. **First check the invocation: if it names the decision, candidates, and stack, or explicitly says the design is already approved, skip the clarifying `ask` and say what you inferred in one line.** Otherwise use **A. One round, up to three questions, via `ask`**. Batch them in a single call; do not drip-feed.

**A. One round, up to three questions, via `ask`.** Batch them in a single call; do not drip-feed.
Ask only what changes the angles you would dispatch:

```
ask({
  questions: [
    { id: "decision", question: "What decision will this feed? (Choosing a library? A one-off design check? Writing a doc?)",
      options: [ { label: "Pick one to adopt now" }, { label: "Understand the landscape" }, { label: "Validate a choice I've already made" } ] },
    { id: "constraint", question: "Any hard constraint I should research inside?",
      options: [ { label: "Must stay in the existing stack" }, { label: "License / self-hosting matters" }, { label: "No constraints — best answer wins" } ] },
    { id: "depth", question: "How much depth?",
      options: [ { label: "Quick — one page of facts" }, { label: "Standard — 2-3 angles" }, { label: "Deep — 4-6 angles, cited" } ] }
  ]
})
```

**Skip the ask when the question is already answerable.** If it names the candidates, the decision,
and the stack, asking is friction — say what you inferred in one line ("researching X vs Y for the
storage layer, staying in Postgres, standard depth — say so if that's wrong") and go. The rule targets
*guessing*, not *reading*.

**B. Challenge fuzzy language the same way Path B does.** If the question contains an overloaded term,
that term is the ambiguity — not the missing detail. "Make it faster" — faster to build, or faster to
run? "Our account system" — the Customer or the User? Resolve it in the same `ask` round. A researcher
dispatched on an ambiguous term returns confident research about the wrong thing.

**C. Check whether the code already answers it.** Before dispatching a web researcher for "how does our
X work", grep. Local facts the tree already contains do not need a subagent, and
`specify`'s grounding rule is the same one: never write from memory what you can read.

**D. Record the settled question in one sentence** and keep it visible in the report. It is what makes
a later "this answered the wrong thing" cheap to spot.

> **Do not ask how to dispatch the angles.** That is not a user decision — see Phase 2.

## Phase 1: Classify (1 min)

1. **Research type:** web, code, academic, video, or hybrid
2. **Depth:** quick / standard / deep → determines number of angles (from Phase 0, or inferred)
3. **Design angles:** 1-6 specific, non-overlapping angles
4. **Task card:** the id noted in *Shared foundations* — Phase 5 needs it

Consult as needed: [Web Research](strategies/strategy-web-research.md) ·
[Code Research](strategies/strategy-code-research.md) · [Academic](strategies/strategy-academic.md) ·
[Video](strategies/strategy-video-research.md)

## Phase 2: Dispatch (main agent dispatches, never delegated)

**Always parallel.** Call `subagent` once per angle, **all in the same response** — N angles means N
tool calls in one message. Do NOT use the `tasks` array. Parallel calls issued from one response
execute simultaneously and each gets its own visible UI block. Quick depth is simply one call.

Never ask the user how to run the angles. There is no case where serial beats parallel here: the
angles are independent by construction (Phase 1). An explicit user instruction outranks that default;
otherwise investigate and resolve the question without polling the user between steps.

**The one exception is an explicit user instruction.** The rule forbids *polling* the user for a
decision you can make, not overriding your default at their direction:

- The user says nothing, or anything short of a dispatch instruction → **parallel. No ask.** Never
  treat a hint, a deadline, or your own guess about their budget as an instruction — that is the same
  offloading, inverted.
- The user explicitly asks for serial / one-at-a-time → **comply for this run.** Name the trade-off in
  one line, then run it their way. Do not re-ask, do not silently switch back, and do not decide an
  informed user is wrong.

"Never ask" buys a default, not the authority to overrule.

```typescript
// Emit all of these as SEPARATE tool calls in ONE response:
subagent({ agent: "researcher", task: `Angle 1: [specific angle]\n\nFind: [exactly what]\nSources: [web / local / specific URLs]\nReport: key facts with citations, gaps if any.` })
subagent({ agent: "researcher", task: `Angle 2: [specific angle]\n\nFind: [exactly what]\nSources: [web / local / specific URLs]\nReport: key facts with citations, gaps if any.` })
// Quick — just one call
subagent({ agent: "researcher", task: "Find: [specific thing]. Report findings with citations." })
```

If an angle cannot be written until another has returned, that is **one angle with N steps**, not two
angles — give it to a single researcher, who sequences its own steps.

**Rules:**
- One `subagent` call per angle — never bundle angles into one call
- Never use `tasks: [...]` for research — that hides all children inside one UI block
- Be explicit about what sources to use (web, local files, specific URLs)
- Do NOT tell researchers to plan, synthesise, or dispatch — they are leaves
- **DO NOT add a `model` parameter to any subagent call.** The agent definition controls its own
  model; adding `model` causes hallucinated model names that break the call.

**Failure modes:** subagent returns nothing → note as gap, retry if critical. Times out → note the
timeout, skip the angle, record the gap.

## Phase 3: Synthesise (main agent only)

1. **Organise by research question**, not by which subagent found it
2. **Resolve contradictions** — present both sides with credibility assessment; never silently discard
   (see [Resolving Contradictions](guides/guide-resolving-contradictions.md))
3. **Build the evidence chain** — every claim linked to its source
4. **Identify gaps** — what remains unanswered

## Phase 4: Recommend, research if needed, then ask only if still uncertain

Present the findings with a clear recommendation. **If the recommendation is clear, proceed to Phase 5; do not call `ask` merely to select the recommended option.** If you are unsure, dispatch focused research on the unresolved choice. If that research still leaves a material choice unresolved, explain the problem, solutions, and trade-offs in plain language before calling `ask`.

> **Standing answer:** after investigation leaves a material choice unresolved, `AGENTS.md` holding
> `approval: auto-approve` pre-answers the selection; explain the problem, solutions, and trade-offs
> first, then act and name the key in one line. It does not skip that explanation. `tracker-mirror`
> remains a separate delivery choice.

```markdown
## Research Draft

### Executive Summary
### Findings            (organised by question, every claim cited)
### Unresolved Contradictions
### Gaps
```

```typescript
// Use only when a material choice remains unresolved after investigation.
// Explain the problem, solutions, and trade-offs in prose before this call.
ask({
  questions: [{
    id: "research-next",
    question: "<The remaining material choice — name the solutions and trade-offs already explained>",
    options: [
      { label: "<Option A — concrete action and its trade-off>" },
      { label: "<Option B — concrete action and its trade-off>" },
      { label: "Targeted deep-dive on <named gap>" },
      { label: "Reframe the question" }
    ]
  }]
})
```

**Compose rules:**
- **Name any deep-dive option from the actual unresolved gap, not from this file.** Do not use a
  deep-dive option merely to defer a material choice. A separate “hand it forward” option is allowed
  only after the report is delivered: call
  `list_board(space_path)` — `space_path` is your working directory, pass your cwd, do not
  reconstruct it — and take as the destination **the next stage row after the card's current one**
  (rows come back in board order, and an unconfigured board's next step is `sort_order + 1`); the
  card's own stage is in the `<task stage="…">` attribute. The rows carry no edge data, so this is the
  *likely* destination, not a proven one — say "hand it forward" and let `mark_done`'s answer name
  where it actually landed. Never print the word "Approved" at the user — column
  **labels are owner-editable per Space** (the `approved` slug has shipped as "Approved", "Ready for
  Build", "Groomed"), and the option must say what the user will actually see. If the card's stage is
  already the last parking lane before work starts, name the destination the arrows lead to anyway —
  do not turn the option into "move the card to where it already is".
- **"Hand it forward" only when a `<task id="tsk_…">` block was found** — an option that cannot run is
  a dead control. It composes with "Write the report" (delivering is a prerequisite, not an alternative).
- **No card → drop "to the card" from the first option's label** ("Write the report — done"), since the
  attach step cannot run; Phase 5's no-card branch covers it.
- **"Hand it forward" does NOT compose with "Just talk"** — that continues work in *this* session; the
  move ends it. If both come back selected, ask once which was meant. Do not resolve it by picking one
  silently.
- **"Just talk" is a real answer, not a stall.** It writes nothing. Do not quietly write the report, and
  do not keep going into planning because the findings "obviously" imply one.
- **No option here loads another skill.** If the user asks for a spec or a plan, say the report path is
  the handoff and that a session started from the card picks it up; offer to name the next step in the
  report's Gaps section. Do not load `specify` or `implement`.

## Phase 5: Deliver (after proceeding or answering)

Every research-only path below ends by loading `wrap-up` with the closing manifest. **Exception:** an explicit approved-slice implementation request may continue directly through `specify` → `implement`; in that case do not call `wrap-up` mid-chain. Otherwise the report, you decide its path and key, and you pass them over. Nothing is loaded after `wrap-up` in research-only work.

```
wrap-up:
  skill:         research
  card:          <id from the <task> block>
  deliverables:
    - path: docs/research/<name>.md   kind: location   key: research   spec_path: yes
  claim:         yes
  next:          "a person reads the report on the card and decides the next step"
```

| Choice | Action |
|---|---|
| **Write the report and attach it** (default, research-only) | 1. Write the report to `docs/research/<descriptive-name>.md` (front-matter below). **Do NOT re-print it — the draft was already shown.** 2. Offer the tracker mirror — the ask in [Durable Capture](guides/guide-durable-capture.md); skip when no tracker was found. 3. Load `wrap-up` with the manifest above. It tracks the file, attaches the path as `research`, sets `spec_path`, checkpoints, and calls `mark_done`. **Then stop unless the explicit approved-slice implementation exception applies.** |
| **Just talk** | **Stop.** Say one line — findings are above, I'm here. Write nothing, wrap up nothing. The user drives from here, and the Session stays open: no `wrap-up`, no `mark_done`. |
| **Hand it forward** (research-only) | Same as the default — the deliverable *is* the handoff, and forward out of this column is `mark_done`, which `wrap-up` calls. `move_task` is only for a backward or sideways move, and it starts nothing. **Then stop unless the explicit approved-slice implementation exception applies.** |
| **Targeted deep-dive** | Dispatch more researchers on the named gaps → re-synthesise → Phase 4 |
| **Add a dimension** | Dispatch a new angle → re-synthesise → Phase 4 |
| **Reframe** | Back to Phase 0 with the revised question |

Report front-matter (always):

```yaml
---
status: current          # current | superseded
last-verified: YYYY-MM-DD
verified-by: web research — [N] sources, [date]
task: <task_id>          # omit only if no card; see Durable Capture
---
```

Sections: Executive Summary · Findings (by question, every claim cited) · Evidence (source details,
credibility) · Unresolved Contradictions · Gaps. If this supersedes an older report, set the old
file's `status: superseded` and link forward.

**The Gaps section is the handoff.** When the findings point at work to do, name the next step there in
one line ("plan the migration from this report — start with the lock-ordering finding"). A later session
starts from the card, reads `spec_path`, and finds it. That replaces any mid-session handoff: the card is
the bridge, not a skill loaded on top of this one.

**No card** (no `<task>` block): write the report, then say in one line that it has no card, so nothing is
attached and no `spec_path` was set — per [Durable Capture](guides/guide-durable-capture.md), offer to
create a card for it and only create one on the user's say-so. Then load `wrap-up` with the manifest and an
empty `card:`; it skips every board step and still closes the Session. Never fall back to the repo for a
*plan*; the report already lives in the repo.

---

# Path B — DESIGN

Turn an idea into an approved design through dialogue. No code and no **plan** here — the plan (the
numbered HOW-IN-ORDER tasks) belongs to `specify`, in a session started from the card. What this path
*does* write is the approved design itself: a design doc in `docs/research/`, its path on the card, then
`wrap-up`. That doc is the handoff `specify` reads.

## B0. Pre-check the existing doc (before the design flow)

Look for the existing plan and branch on its front-matter `status`. **If the invoking text already records human approval of the design for this exact slice, that approval satisfies B5; do not repeat path, terminology, approach, or section-by-section approval questions.** Perform only a narrow local check for a newly discovered factual contradiction. If the user also requested implementation now, hand the approved design directly to `specify`; otherwise follow the research-only document and card handoff below. With a card, `get_artifact(task_id, "plan")` is the source; restore it to `<scratch>/plan.md` (see [Durable Capture](guides/guide-durable-capture.md) for `<scratch>`). With no card, read `<scratch>/plan.md` if it exists. The card is checked first, because a plan from an earlier session is on the card, not on this machine:

- **No plan found** → run the design flow (B1–B6).
- **`status: approved`** (a spec, no plan yet) → the design is done; **do not re-run the flow.**
  **Wording rule — spec ≠ plan:** a *spec* is the WHAT/WHY (behavior + design); a *plan* is the
  HOW-IN-ORDER (numbered tasks with TDD steps and verification commands). The task-level plan is
  `specify`'s work in its own session, so never offer it from here — offer only what this skill can do.
  ```
  ask({ questions: [{ id: "next-step",
    question: "The approved spec is attached to the card as its `plan` artifact — design done, no plan yet. Planning happens in a session started from the card. What should this session do?",
    options: [
      { label: "Mirror the spec to the tracker and verify the artifact — then done" },
      { label: "Revise the design" },
      { label: "No action for now" }
    ] }] })
  ```
  Mirror or revise → do it, then `wrap-up`. No action → stop without writing. **If the user already approved this design in the current conversation, skip this optional next-step ask.** If implementation was also requested, follow The hard gate’s direct `specify` → `implement` handoff; otherwise use the normal research-only handoff.
- **`status: committed`** (a plan exists) → do not re-run the design flow, do not offer to plan, and do
  not approve anything: a committed plan already exists; `specify` will refine it using its
  recommendation-first handoff. Offer `Revise the design`
  / `Mirror to the tracker` / `No action for now`, say where the plan lives, and end on `wrap-up`.
  **Exception:** if the user explicitly said to implement this already-approved slice now, follow the
  direct `specify` → `implement` handoff instead of the optional next-step ask.

## B1. Settle the domain language first

Prevents the whole conversation from drifting on fuzzy terms.

- **A. Read the glossary** — `CONTEXT.md` (or `CONTEXT-MAP.md` per context). Use established terms from
  the first question. If none exists, you'll build one.
- **B. Challenge fuzzy language** — when the user uses a vague or overloaded term, call it out
  immediately and propose a precise canonical term: *"You're saying 'account' — the Customer or the
  User? Those are different things."*
- **C. Cross-reference with code** — when the user states how something works, check whether the code
  agrees, and surface a contradiction: *"The code cancels entire Orders, but you said partial is
  possible — which is right?"*
- **D. Challenge against the glossary** — *"Your glossary defines 'cancellation' as X, but you seem to
  mean Y — which is it?"*
- **E. Stress-test with scenarios** — invent edge cases that force precision about the boundaries
  between concepts.
- **F. Capture terms inline** — when a term resolves, offer to add it to `CONTEXT.md` right then
  ([format](context-format.md)). Don't batch to the end.

> Do not proceed to B2 until terminology is settled. New ambiguities may loop back at any point.

## B2. Explore context

Files, docs, recent commits. `AGENTS.md` was already read (*Shared foundations*).

## B3. Resolve uncertainty, then ask only if needed

Use the recommendation-first rule. If a genuinely material ambiguity remains, explain the problem and possible meanings in plain language before one focused `ask` call.

## B4. Recommend an approach after comparing trade-offs

Present 2–3 approaches with trade-offs and one recommendation. If the recommendation is clear, adopt it and explain why. If you are unsure, research the decisive trade-off first; ask only if a material choice still remains, again explaining the problem, solutions, and trade-offs before `ask`.

## B5. Present the recommended design once

Present the recommended design once with its boundaries and rejected alternatives. Do not require section-by-section approval when the design is clear. If a material section is still unresolved, explain it in plain language before one focused `ask`. After the design is settled, run the **ADR check** and **terminology check** in [Durable Capture](guides/guide-durable-capture.md) — capture inline, don't batch, and don't force it when neither applies.

## B6. Design settled → write it, then `wrap-up`

Present the full design once, in chat. **Do not write the plan here** — the plan is the numbered
task-level breakdown, and `specify` is its only writer, in its own session. What you write now is the
*design*: the WHAT/WHY the next session plans from.

1. **Write the design doc** to `docs/research/<topic>-design.md` with the same front-matter as a research
   report (`status: current`, `last-verified`, `task: <task_id>` when a card exists). Sections: the settled
   terminology, the approach chosen and why, the rejected options with their trade-offs, the boundaries
   and interfaces, and an **Open questions / next step** section naming what planning must decide.
   Name the `<topic>` in one line so the next session names its scratch dir and card key the same way.
2. **Offer the tracker mirror** — the ask in [Durable Capture](guides/guide-durable-capture.md); skip when
   no tracker was found.
3. **Load `wrap-up`** with the manifest:

   ```
   wrap-up:
     skill:         research (Path B)
     card:          <id from the <task> block>
     deliverables:
       - path: docs/research/<topic>-design.md   kind: location
         key: research   # or <topic> when a Path A report already holds `research`
         spec_path: yes
     claim:         yes
     next:          "a fresh Session starts from the card and plans from this design"
   ```

   It tracks the file, attaches the path, sets `spec_path`, checkpoints, and calls `mark_done`. Planning
   is that next session's job: it reads `spec_path` and finds the design there.

Do not load `specify` or `implement` from here except for the explicit approved-slice implementation handoff described in **The hard gate**. Otherwise, if the user asks for a plan or waves, say the design is on the card and the card's arrow pill starts a session that plans it.

**No card:** write the design doc (step 1), say in one line that nothing is attached because no card
exists, and load `wrap-up` with an empty `card:`.

**If the user asks to revise:** go back to the section that needs rework, re-approve, then re-run the
steps above — the doc is the same file, and `write_artifact` upserts the path.

**If the user wants to stop while uncertainty remains:** stop. Nothing is written — an unsettled design is not a deliverable. If this run produced an ADR or glossary terms, those were already captured (B5). No `wrap-up` on this branch: the design is unfinished and the user still owns it.

## The hard gate (both paths)

> 🚫 **No code or implementation until the design is settled.** A clear recommendation counts as settled; a material unresolved choice does not.

After the design is settled this skill does not implement or write the plan on its own. **Exception:
when the user explicitly said to implement/build this approved slice now, hand the approved design
directly to `specify` lightweight mode in this same session and then to `implement`; do not force
another session merely to repeat that confirmation.** Otherwise it writes its own document and loads
`wrap-up` to attach it and close the Session. A later session started from the card may plan or execute
the work; an explicit implementation request in this session instead propagates directly through
`specify` → `implement`. This preserves the settled-design boundary without inventing another
confirmation gate.

**`wrap-up` is where this session ends when no explicit implementation handoff was requested.** It is the only skill loaded at the end of research-only work. It owns the closing mechanics — attach, verify, checkpoint, `mark_done`, report what the answer said — so this skill states what it produced and stops. Call it **after** the writes, never instead of them, and never on a branch that wrote nothing ("just talk", a design abandoned before approval).

---

## Evidence standards (Path A)

**Every claim carries a source** — URL, file path, or video timestamp. Distinguish **verified facts**
(directly observable in a cited source), **reasonable inferences** (from multiple sources), and
**speculation** (educated guesses with no direct evidence).

| Source type | Citation format |
|---|---|
| Open-source code | GitHub permalink with commit SHA |
| Local code | `repo:path:line` |
| Web | Full URL + title |
| Video | URL + timestamp |

**Credibility hierarchy:** official source code / docs → peer-reviewed papers / specs → well-known
experts / maintainers → community discussions (SO, GitHub issues) → blogs / tutorials. See
[Source Credibility](sources/source-credibility.md) and [Citation](sources/source-citation.md).

**Depth matches the question:** quick = 1 angle (a simple lookup) · standard = 2-3 ("how does X work?",
an approach comparison) · deep = 4-6 ("should we use X or Y?", architecture).

**Angle design** — each angle is narrow enough for one pass, different enough not to overlap,
**independent** (fully writable before any other returns), and together they cover the whole question.

| Question | Angles |
|---|---|
| "Compare A vs B" | A docs/features / B docs/features / benchmarks / adoption |
| "How does X work?" | Official docs / source internals / usage examples / known gotchas |
| "Best approach for X?" | Option A trade-offs / Option B trade-offs / real-world usage / codebase patterns |
| Hybrid | Local codebase patterns / web docs / web best practices |

## Failure modes & recovery

| Failure | Recovery |
|---|---|
| Question too vague | Investigate first; ask only if a material ambiguity remains |
| Path guessed wrong | Use the smallest useful investigation; ask only if evidence and intent both remain unclear |
| Subagent returns nothing | Note as gap; retry with a broader angle if critical |
| Sources conflict | Present both with citations, mark unresolved |
| Source paywalled / stale | Note it; try an archive; flag as a gap ([Stale Sources](guides/guide-stale-sources.md)) |
| Depth misjudged | Investigate the decisive gap, then ask only if a material choice remains |
| Kept asking after a clear recommendation | Proceed with the recommendation; do not open an unnecessary ask |
| Loaded `specify` / `implement` without an explicit implementation request | Wrong. Write the doc, then `wrap-up`; the card is the bridge to the next session |
| Finished with no report on disk and no card attachment | The findings die with the session. Write the report, then `wrap-up` |
| Design ran without settling uncertainty | A clear recommendation may proceed; a genuinely unresolved material choice must be explained and asked about |

**When to stop** researching is a judgement, not a budget: [When to Stop](guides/guide-when-to-stop.md).
Before publishing, self-check: [Research Quality Checklist](checklists/checklist-research-quality.md).
Report skeleton: [Report Template](assets/research-report-template.md).

## Principles

- **Ask only when uncertainty remains.** Phase 0 (evidence) and B3 (intent) exist because guessing is the expensive failure, not slowness. Research first when evidence is missing; explain the problem, solutions, and trade-offs before any remaining `ask`.
- **YAGNI** — remove unnecessary features; design for clear boundaries and single responsibilities.
- **Follow established patterns** in existing codebases.
- **Scale detail to complexity** — a few sentences if simple, more if nuanced.
- **Capture decisions and terminology inline** — don't batch, don't skip, don't force.
- **One writer for the plan.** This skill never writes the plan, to scratch, to the card, or to the repo.
  `specify` does, normally in a session started from the card and directly in this session after an
  explicit approved-slice implementation request.
- **Repo for reports, card for plans.** A research report or design doc goes in `docs/research/` and the card holds its path. A plan goes on the card only.
- **End research-only sessions cleanly.** For research-only work, write the document, then `wrap-up` — nothing else. Loading the next skill without an explicit implementation request turns one run into multiple unapproved documents.
