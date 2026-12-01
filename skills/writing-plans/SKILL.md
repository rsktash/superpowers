---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code. The coordinator reaches it by dispatching `superpowers-beads:planner`, never through a hand-written wrapper subagent.
context: fork
model: opus
disable-model-invocation: true
---

# Writing Plans — budget 3077 words

## Overview

Write implementation plans assuming a skilled engineer with zero context for our codebase: which files each task touches, what each change is for, how to verify it. Bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

A plan is a contract of intent, not a transcript of the code to come. The planner owns the decomposition, the file map, the gates, and the scope fences. The executor stands in the live tree and owns the specifics — names, signatures, wiring, which tests break — and logs deviations on the bead.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Your input for this invocation:**

$ARGUMENTS

Plan it now. That input has two shapes. A root epic bead id alone selects full mode for the spec held by that epic. A root epic id followed by one or more child ids selects amend mode for those named children. Both modes run in the planning venue (see Venue) with no conversation history, so read the epic, the named children when present, and the repo rather than a caller's context. Full mode creates tasks as child beads: `bd create "Task N: <name>" -p 1 --parent <root-id> --body-file .bd/.scratch/task-N.md -l "exec:<mode>" -l "review:trivial-deterministic" --json` — hierarchical IDs, sequential deps via `bd dep add <task-2> <task-1>`; `-l` is repeatable, and the second label is added only when the task earns it (Execution Annotation). Use `--parent`, never `--type related`. Read `skills/shared/bd-defaults.md`.

**Mandatory step:** writing-plans is the step between an epic and ANY execution skill.

**Venue: you are the planning agent** — the dispatched `superpowers-beads:planner`, or the owner's slash command. Never dispatch a further planner. Verify citations freely. Return a **receipt** and nothing else: bead ids, per-task Files lists, `exec:` labels, `plan-ready` marker.

**`NEEDS_RULING` is a successful, partial return:** task beads for the unforked region, decision beads over the rest. Never resolve an owner-level fork to avoid returning empty. Persist the draft to the beads and `.bd/.scratch` before returning.

## Checklist

Complete in order:

1. **Scope check** — one coherent project, no unresolved design fork
2. **Map file structure** — what is created/modified, each file's responsibility; then the clean-up check, before any task is written
3. **Decompose into task beads** — thin directive bodies per Task Structure
4. **Lint every body** — `node <skill-dir>/scripts/lint-citations.mjs <body-file> --repo <root>` must exit 0 before its `bd create`. A body that fails the lint is not created; fix or delete the claim.
5. **Write the exploration map** — symbol and seam rows per **Exploration Map**, into `docs/beads/<epic-id>.map.md` in the target repo
6. **Attention Map** onto the root epic body
7. **Write the `plan-ready` marker and STOP** — `bd label rm <root-id> plan-ready:<prior-sha>` if re-planning, then `bd label add <root-id> plan-ready:<short-sha>` (`bd children` is the task record). Return the receipt.

Full mode runs steps 1–7. Amend mode runs steps 3–7 for the named children only, applying the Amend Mode rules during decomposition.

**Terminal step:** planning ends at the marker. Do NOT invoke an execution skill.

## Scope Check

If the spec covers multiple independent subsystems, it should have been split during brainstorming. If it wasn't, suggest separate plans — each producing working, testable software on its own.

## File Structure

Before defining tasks, map which files are created or modified and what each is responsible for — this locks in the decomposition. Clear boundaries, one responsibility per file; prefer focused files you can hold in context; files that change together live together; follow the codebase's existing patterns.

**Clean-up check.** In the mapped files, look for code the tasks must touch that breaks an AGENTS.md rule or the approved target and that the spec does not cover. Found → write no task that touches it; return `NEEDS_RULING` with one decision bead, "Decide: clean-up on the way", whose question carries one row per item: what is not clean, the line it breaks, the fix, its cost, and whether the fix is obvious (the cited line says where the code goes and there is one reasonable way there) or needs brainstorming (more than one way, a silent target, a new mechanism, or a change to a shape other code depends on — a shared type or contract, a module's public function, a table, a screen or text, a rule). The owner answers each row: do it, brainstorm it, or not now — one backlog line. Tasks touching that code are written after the answer.

## Vertical Slices

Default task shape: a **tracer bullet** — a narrow, complete path through every layer the feature touches (schema → logic → surface → tests), verifiable on its own. Horizontal layer-slices entangle: every seam needs refereeing and nothing is verifiable until the last slice lands. A preparation step is a task, placed first, that reshapes the code a later task must touch so that task's change becomes simple; every body names its preparation step or says none is needed. It is planned only for a rework the spec approved or a clean-up row the owner answered "do it". Its gate proves it changes nothing a person or a caller can observe — code with no tests first gets tests that pin what it does today — and it is its own commit. It reshapes only the code its task needs; other bad code seen in passing is one backlog line.

The exception — wide mechanical refactors — sequence as **expand–contract**: add the new form beside the old; migrate call sites in batches sized by blast radius, each batch a task, CI green throughout; delete the old form last.

## Task Granularity

**The TDD skeleton is mandatory and never collapses:** write or edit the failing test → run it and observe RED → implement → run GREEN → commit. The one exception: a task that only removes a rule deletes the test with the code and runs what remains; that is its whole test step.

**Size:** one coherent concern. Tripwires — more than ~5 non-test files, or an expected diff beyond ~500 LOC, or an executor context estimate past ~150K tokens — presume a split along the file map. Titles must not contain "and": two concerns, two tasks.

## Decision Beads

A plan is never written over an unresolved design fork. Triage before parking: a line colliding with an AGENTS.md rule, a binding ruling, code, or spec is a defect to rewrite; repo-answered questions and one-safe-answer defaults pruned — never a new pattern: a login, role, store, vendor, process or mechanism the tree does not have survives as a decision bead whatever rule it seems to follow from, never a pin or a labelled proposal; unverified claims researched, not asked. Export `BD_ACTOR=planner` before your first bd write, all run: Reuse a slug `bd topics` prints; mint if none fits. One command per survivor: `bd create "Decide: <fork>" -p 1 --parent <root> --question "<fork>" --topic <slug>`; `bd dep add <task> <decide-id>` for every task it blocks — still created, bodies naming the decision as an input, never picking sides. On an already-created task: `bd question add <task-id> "<fork>" --topic <slug>`. Each is settled separately: `bd question close <Q-id> --commit <sha>` when the owner recorded a rule, else `--reason moot --note "<answer>"` and the answer, Q-id cited, written into every dependent task's body (`--body-file`) — a dependent never sees the note; then `bd close <decide-id>`. Forks outnumbering tasks → superpowers-beads:wayfinder.

## What a Task Body May Claim

The section the linter enforces. A body carries intent, Files, the gate, and scope fences — and as few verbatim facts as those need.

**Every verbatim fact is machine-verified or absent.** A cited path, symbol, quoted string, locale key, or commit claim goes into the body's fenced ```citations block (`file:`, `symbol: <name> @ <path>`, `string: "<text>" @ <path>`, `key: <dot.path> @ <file.json>`, `commit-contains: <sha> <text>`, `new: <path>` for files this task creates), and the lint proves each against the tree before `bd create`. A fact you cannot write as a passing citation line does not go in the body — name the file and the intent, and let the executor resolve the specifics. Prefer symbols over line numbers; line pins rot.

**Reuse is cited, never re-implemented.** A symbol the task reuses gets a `symbol:` citation, and while confirming it, confirm its visibility: a private symbol means the export is prefactoring — its own task, first — or a BLOCKED report, never a second copy.

**Rendered truth is not plannable.** For visual work the planner writes what to verify in a real browser — never what the page will look like, which DOM will exist, or how CSS will resolve.

**No placeholders.** "TBD", "add appropriate error handling", "write tests for the above", "similar to Task N" are plan failures. Every step is executable without guessing. **The fork test decides how much detail:** if two competent implementers could satisfy the gate with observably different behavior, the step hides a decision — pin it with a verified citation, state "either is acceptable", or extract a decision bead. Behavior the gate already pins fully is the executor's job — no block needed. A decision settled upstream (spec, AGENTS.md rule) that this task implements appears in this body — cited by bead and section, not reproduced.

**Each behavior is stated once** — as the pin, the gate item, or the step — and referenced elsewhere, never restated.

## Task Structure

Write each body to `.bd/.scratch/task-N.md`, lint it, create the bead, delete the scratch file. Carry image references from the spec into task beads that need them.

````markdown
### Task N: [Name]

**Context Anchor:**
Parent: [epic title] — [one-line purpose of the feature]
This task: [what it does and WHY it matters to the plan]
Depends on: [what prior tasks produced that this consumes, or "—"]
Preparation: [Task M | none needed — why]

**Execution:** [inline | subagent/cheap | subagent/standard | subagent/capable] — [one-line reason; if `review:trivial-deterministic` applies, name the executing task]

**Acceptance Gate — ONE turn, DONE when ALL pass:**
All gate commands run together and report together in this turn — the verification batch.
- [ ] [observable outcome]
- [ ] [the same outcome on the regime that can fail it]
- [ ] [what the change must leave intact]
- [ ] Only Files modified, plus any test this change broke

**Proof:** [each thing that shows the task done but cannot fail later, with the command that makes it | none]

**Wave tests:** [exact commands for the tests of the callers of the task's Files | none — the search that found no caller's test]

**Drift Detectors:**
- DO NOT [specific thing a named sibling task handles]
- Editing a file not in Files → STOP — unless it is a test this change broke

**Files:**
- Create: `exact/path`
- Modify: `exact/path` — [the intent of the change]
- Test: `exact/path` — the file holding the rule

**Before you start — ONE turn (discovery batch):**
- Read: this task's map rows and seam rows, and every symbol they name, found by grep
- Run: [the searches this task names — `grep -rnw '<name>' <dirs>`, each with what it is expected to find]
- A file this task creates or restructures is read whole and stated in the report
- All issued in a single turn; no other file is opened before the first edit
- Rules: [the `.claude/rules/` file governing this area, if one exists]

**Steps:** the TDD skeleton, one action each, naming every behavior each test asserts.

```citations
file: exact/path/that/must/exist.ts
symbol: reusedThing @ its/home.ts
```
````

## Writing the Gate

Every gate item is an outcome you observe, machine-verifiable — "test_validate_jwt_expired passes", never "works correctly" — and falsifiable against under-doing: write it so under-coverage fails ("every variant has its own assertion"). Gates collectively exercise the regime the artifact exists to survive — the second page, the full buffer — never only the one-of-everything case; and at least one item names what must stay intact, checked on that same regime. A task's intact item runs only the tests of the files and classes the task touches, never a whole module or suite. A task's gate builds or compiles only the platforms its Files belong to. The files and classes a task touches are those in its Files; the tests of their callers are not part of the intact item: the planner lists them on the task's Wave tests line. Mechanisms ("flag X is set", "Y is called") belong in steps, not gates. What shows a task is done but cannot fail later — a render, a screenshot, a before-and-after comparison, a search of the source — is proof, not a test: it sits under the task's Proof heading, is made on the task's final commit, its output goes on the task as evidence, and whatever makes it lives outside what the suite runs. A comparison against a committed reference can fail later and is a test. The planner names the searches the task's discovery batch runs and what each is expected to find.

**Grain.** A gate item names one behaviour, not one datum. Where a behaviour holds over N things of a kind, write ONE table-driven item whose table is derived at run time from the same source the code reads (a directory listing, a schema catalogue, an exported registry, a locale file) and whose expectation is the derived set plus its count — never a literal roster the next addition must extend, which is the change detector `writing-good-tests.md` bans. Where a command can observe the outcome, the gate item IS that command with its expected count; an assertion item is written only where no command can. A review finding is fixed on the case that already covers the behaviour, never by adding a round-specific case. Coarsening tasks coarsens their gates: a merged task's gate is the union of behaviours, not the concatenation of its sources' items. Read `writing-good-tests.md` before writing the Test line or any assertion item.

## Exploration Map

Write the map to `docs/beads/<epic-id>.map.md` in the target repo, rows `| Task | Symbol | File | Note |`, Task holding the task number. Every symbol a task cites in a `symbol:` citation, creates, or restructures gets a row; a symbol this plan creates says so in its Note. A seam between tasks earns its row — `N→M | seam: <what> | — | <one sentence>` — naming the interface the consumer reads from the tree. Callers and tests rows are never stored — the task's searches answer them. The map is never maintained after planning: in its discovery batch the executor re-resolves, by grep, every path and symbol its body cites, and logs one that moved or is missing as a finding before the first edit. Append one pointer line to the epic body — `Exploration map: docs/beads/<epic-id>.map.md`. Commit the map with the plan.

## Attention Map

After creating all task beads, append to the root epic body a table telling each executor its concern and its non-concern:

```markdown
| Task | Primary Concern | Consumes From | NOT Your Concern |
|------|-----------------|---------------|------------------|
| 1: Create slice | Create path end-to-end | — | Do NOT touch edit/delete flows |
| 2: Edit slice | Edit path end-to-end | Task 1 schema | Do NOT restructure the create form |
```

Each "NOT Your Concern" names the specific sibling that owns it — never generic advice.

## Execution Annotation

Every body carries one `**Execution:**` line, mirrored as the create-time `exec:<mode>` label.

- `inline` — 1 file, complete spec, gate verifiable in one command, no judgment
- `subagent/cheap` — 1–2 files, complete spec, real implementation work
- `subagent/standard` — multi-file integration
- `subagent/capable` — design judgment or broad codebase understanding

Default to `subagent/*`; `inline` only when dispatch overhead clearly exceeds the work. Tiers are abstract — never name a concrete model. A task whose steps leave a genuine fork to the executor is `subagent/capable` regardless of file count. Tier measures the judgment the task demands, nothing else: scheduling never moves it. A reason that says "mechanical" or "follows a template" argues for `standard` at most — fix the tier, not the reason.

A second, independent label is emitted alongside it at create time: `review:trivial-deterministic`, when every gate item is a command, or when a later plan task executes the artifact — and in that second case the Execution line's one-line reason names the executing task. No second label means the combined reviewer runs. A skill-edit epic — its tasks change `skills/`, `agents/` or `hooks/` text, not code — gets `review:none` on the root when you create or first plan it (`bd label add <root-id> review:none`); the execution skills then dispatch no per-task reviewer.

## Multi-Phase Epics

When later phases depend on what earlier phases actually land, the last task of phase N is "Plan phase N+1" — written at the END of phase N, gated on "phase N+1 task beads exist and are dep-linked". That planning session starts from `bd children <epic-id>` plus the epic body. Fully-decomposed single-phase plans skip this.

## Amend Mode

Amend mode's input is the root epic id plus one or more child ids: an unlabeled child, a `needs-plan` bead, or a task a second review FAIL must split.
Rewrite each named child's body to the Task Structure template.
Lint each named child's rewritten body with the citation lint before updating the child.
Label each named child `exec:<mode>` and also `review:trivial-deterministic` when it earns that label.
Add each named child to the epic body's `## Attention Map` table as its own row.
Append the named child's rows to the epic's map file.
Re-mint `plan-ready` on the root epic after all named children are planned.
When a named child is too big for one task, create replacement sibling tasks under the root epic, dep-link them, and close the original as superseded.
A task never gets children.

## Plan Review Lenses (conditional)

If any task changes schema, persisted data, rollout order, cross-layer contracts, or a public type's shape, read `references/plan-review-lenses.md` and apply its three lenses to those tasks. Otherwise skip the file.

## Handoff

Return the receipt, one line per *Proposal:* the bodies carry, the exploration map path `docs/beads/<epic-id>.map.md` among its items, plus any open decision beads and `NEEDS_RULING` if so.
