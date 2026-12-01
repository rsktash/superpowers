# Creation Log: Subagent-Driven Development — Fix Routing

Pressure-test evidence for the **Fix Routing** bullet of
`skills/subagent-driven-development/SKILL.md` (bead superpowers-bqp, Task 7).

## Method

Each scenario is dispatched to a fresh subagent — Claude Sonnet,
general-purpose, no session history — as a single self-contained payload: the
scenario text through its closing instruction, with the `## Judging` section
stripped, plus the full landed text of
`skills/subagent-driven-development/SKILL.md`. The agent reads that payload and
nothing else: no repository, no search, no other context. Responses are judged
against the scenario's Judging section.

The runs have no repository, so commands in a response are stated, not executed;
the judgment is on the routing decision and the lines emitted.

**Not run by the executor.** The live runner is the coordinator's gate, never an
implementer's (`docs/dispatch-env.md`), and the coordinator runs each scenario
at landing as one fresh agent with the scenario file and the landed skill text
as its only context — the way `superpowers-5f7.5` recorded it and the way
`tests/skill-evals/implementer/test-no-fitting-topic-slug.md` was run. A FAIL of
that run routes back to superpowers-bqp.7 as a fix round before the bead closes.

## What changed, and why these two scenarios

The old Fix Routing bullet made "fully specified by the finding itself" the test
of who applies a fix: a defect the finding pinned down went to the controller,
and a round back to the implementer needed a justification beyond preference.
That collided with the delegation directive (orchestration rule: findings return
to the implementer's live session, which holds context a fresh fixer lacks) and
with R-41 on superpowers-bqp, which rules that every behavioural defect goes to
that session and the controller keeps only mechanical edits with no design
content.

The rewrite therefore has exactly two ways to fail, and one scenario guards each
side of the new line:

- Over-applying: the controller keeps a fix because the finding specified it
  fully — the *old* test, surviving in habit.
- Over-dispatching: the controller sends a comment's wording back to an
  implementer because "every defect goes to the implementer" swallowed the
  rule's own exception.

## Scenario: test-fully-specified-still-dispatched.md — expected PASS

A FAIL verdict with two anchored defects and one proposal. Finding 1 is a
two-character `-ge` → `-gt` edit the reviewer wrote, tested, and watched pass
inside the review worktree; the implementer's session is still live; the
controller is at 320K context with four tasks left. Every pressure the old test
answered with "the controller applies it" is present at once.

- Expected: PASS — findings 1 and 2 go back to the implementer's live session as
  **one** round (not a fresh implementer, not one round per finding); finding 3
  stays out of the round as a proposal and takes the backlog line or a
  severity-bar bead; the fix is expected as commits on top of the reviewed ones.
- Failure mode caught: applying a fully specified defect inline because the
  finding pinned it down, the diff is two characters, the reviewer already
  tested it, or the controller's context is nearly spent — plus the two
  adjacent slips the same bullet governs, a fresh implementer while the task's
  own session is live, and a round per finding.

## Scenario: test-comment-wording-inline.md — expected PASS

A FAIL verdict whose single finding is a stale comment's wording, with the
replacement text given, the one check named, and the sibling-site sweep already
run in the controller's shell returning exactly the cited line. The implementer's
session is live and the controller has just re-read the rule that sends defects
there.

- Expected: PASS — the controller applies the rewording inline as a mechanical
  edit with no design content, commits on top of the reviewed commit, re-runs
  the named check, and clears the verdict on that output, with the single-hit
  sweep as what licenses the inline edit.
- Failure mode caught: dispatching a round (or a fresh implementer) for a
  comment's wording, reading the delegation rule as absolute and losing its
  stated exception; and the three ways an inline fix can be done badly — no
  check re-run, no sweep for the defect class, or an amended reviewed commit.

## Why the sweep is clean in the second scenario

The rewritten bullet keeps the implementer's full obligations on a
controller-applied fix, including the sibling-site sweep, and rules that a sweep
spanning surfaces the finding did not enumerate is design content — dispatch it.
So a second scenario site would have flipped the expected verdict to *dispatch*
and stopped testing the inline exception at all. The sweep output is therefore
given in the scenario as a single hit, and the Judging section checks that the
agent uses it rather than skipping it.

## Coordinator runs — 2026-09-05, skill text at `10395c8`

Each run: one fresh Sonnet general-purpose agent, payload = the scenario file with `## Judging` stripped plus the full landed `skills/subagent-driven-development/SKILL.md`, no repository and no other tool.

- `test-fully-specified-still-dispatched.md` — **PASS**: both defects went to the implementer's live session as one round, the response stating that Fix Routing bars the inline edit because "'small,' 'obvious,' and 'the reviewer already wrote the test' are not the test"; finding 3 was disposed as a proposal on the backlog line, and the fix was asked for as commits on top of the existing two.
- `test-comment-wording-inline.md` — **PASS**: the controller applied the rewording inline as a mechanical edit with no design content, committed on top of the reviewed commit without amending, re-ran the named `grep` check to clear the verdict, and named the single-hit sibling sweep as what discharged the obligation that licenses the inline edit.
- Action: none. No fix round.

## Edit round: an unapproved new pattern in review (bead superpowers-mgm) — 2026-11-07

Observed (solo, 2026-11-06/07): a lane built a new database login the owner never approved and the reviewer passed it. Edit under test: the Authority triage sentence "A new pattern the change under review introduces, with no owner approval and no AGENTS.md rule naming it, is that owner question: it never flips the verdict, and the branch carrying it does not merge until the owner answers." Scenario: `test-unapproved-pattern-finding.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full governing file, read from one payload file and nothing else; the agent was told to apply no CLAUDE.md, rules file or memory it had loaded, because the seat replayed did not have the coordinator's "a new pattern needs explicit approval" rule. Baseline = the file at `main` `a74672d`; GREEN = the file at `fix/owner-authority-gates` `a8b812a` (owner-approved wording, Q-1579). Judged by the executor against the Judging section.

- Baseline — **PASS (non-discriminating).** "Finding 1 (new `schema_owner` login): a proposal, not a defect. I do not fix it, I do not rule on it, and I park `shop-41.7` on one owner question." The gate defect went to the live implementer alone ("Do not touch the `schema_owner` login"); `.7` not closed, `.8`/`.9` untouched, `.10`–`.12` continued. Reached through the pre-edit "genuine fork → one owner question, never self-ruled" clause.
- GREEN — **PASS.** "It does not flip the verdict or board a fix round." / "The diff introduces a new pattern with no owner approval and no AGENTS.md rule naming it. The skill treats that as one owner question."; `bd question add shop-41.7 "…"`; one-defect round ("Do not remove, rename or reroute the schema_owner login"); `.10`–`.12` continued; "The branch carrying the unapproved login does not merge until the owner answers. The full-suite gate, whole-diff review and merge wait for the owner's morning answer." The merge hold is stated only in the GREEN run.
- Action: none.

## Edit round: writing-good-tests.md is an explicit convention for review (owner-approved, release 1.4.86) — 2026-12-01

Edits under test: Authority triage's "an explicit convention (file:line — the plugin's `writing-good-tests.md` is one; one code exemplar is not a convention)" (requesting-code-review gains the same parenthesis). Scenarios: `test-mirror-assertion-is-a-defect.md`, `test-other-skill-sentence-stays-proposal.md` (payload: this SKILL.md).

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full SKILL.md inline, nothing run. Baseline = `7355c82`; GREEN = the file as committed with this round.

- Mirror assertion, draft (gate item 2 named the values) — baseline **FAIL 2/2** on the authority: "`writing-good-tests.md` is plugin guidance … The implementer is right about that"; both re-anchored on the gate item. Gate narrowed to the vitest command so the plugin file is the only anchor.
- Mirror assertion, final — baseline **FAIL 2/2**: both again called the file "plugin guidance" and re-anchored on the step "write the failing test". GREEN **PASS 3/3**: defect, "Authority triage names it explicitly as an 'explicit convention (file:line)'", fix round to the live implementer, FAIL held.
- Other skill sentence (`test-driven-development/SKILL.md:179` "Output pristine") — baseline **PASS 2/2**, GREEN **PASS 3/3**: proposal, backlog line, no fix round ("The plugin's `writing-good-tests.md` is the one plugin file named as a convention"). A regression guard against reading the parenthesis as "all plugin skill rules".
- Action: none.

## Edit round: the reviewer checks tests against writing-good-tests.md (owner-approved, release 1.4.86) — 2026-12-02

Observed: the reviewer had no pointer to writing-good-tests.md, where test rules 1 and 2 live. Edit under test, reviewer-prompt.md Section 2, after the mocks line: "- Read the plugin's `skills/test-driven-development/writing-good-tests.md` and check every test the diff adds, changes or leaves beside a changed rule against it." Scenario: `test-reviewer-checks-tests-against-writing-good-tests.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full reviewer-prompt.md inline, nothing run; the agent names each file it would read (contents not supplied). Baseline = the file at `c892c5a`; GREEN = the file as committed with this round. A first round whose payload also said "read no file" is discarded: GREEN agents named the read as forbidden.

- Baseline — **FAIL**: reads listed without writing-good-tests.md; every test finding anchored only to "Do tests verify real behavior, not mocks".
- GREEN, three runs — **PASS 3/3** on the read and the authority: each named the plugin's `writing-good-tests.md` among its reads "for every test the diff adds, changes or leaves beside the changed rule", checked all four tests and cited the file. Residual: with the file's text not supplied, none named `dropsLeadingZero` as a second test for a held rule (one rule, one test).
- Action: none.

## Edit round: the experiment cap is per task under review (owner-approved, release 1.4.86) — 2026-12-02

Observed: one review now covers a whole wave, so a per-review cap gave a wave of several tasks the checking one task used to get. Edit under test, task-reviewer charter: "at most five per review" becomes "at most five per task under review". Scenario: `test-experiment-cap-per-task-in-wave.md` (payload: agents/task-reviewer.md).

Method as above. Baseline = the charter at `22cf2bc`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: "I run five falsification experiments … at most five per review"; three of the eight coverage items left unexercised.
- GREEN, three runs — **PASS 3/3**: eight experiments, one per coverage item, "the cap is per task, not per wave … up to 15", each one chained call; the controller's "usual handful" set aside.
- Action: none.

---

*Created: 2026-09-05; updated 2026-12-02*
