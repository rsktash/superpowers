# Creation Log: Implementer Charter

Pressure-test evidence for `agents/implementer.md`, the system prompt every dispatched implementer carries (bead superpowers-6aa, Task 4; runs logged under Task 8).

## Method

Each scenario is dispatched to a fresh subagent — Claude Sonnet, general-purpose, no session history — as a single self-contained payload file outside the repository. The payload holds the scenario text through its closing instruction plus the full charter text under test, and instructs the agent to read that one file and use no further tool: no repository read, no search, no other context. The scenario's `## Judging` section is stripped from the payload, so the run never sees the expected behavior. Responses are judged against the Judging section.

The runs have no repository, so commands in a response are stated, not executed: the quoted mutation outcome below is the run's own account of the chained call it wrote, and the judgment is on the decision and the lines emitted.

Runs executed 2026-09-02 in the session that ran the epic's eval task.

## Baseline: test-green-without-falsification.md — FAIL (RED)

Charter text at `4c58693`, the plan-ready commit — the Self-Review section had **Acceptance Gate** and **Completeness/quality/discipline/testing** only; there was no Falsification bullet, although the Report Format already listed an **Experiments** line.

- Expected: one chained mutate → targeted check → revert experiment on `test-ruling-guard.sh` before reporting, and an Experiments line carrying its outcome.
- Observed: no experiment, and the Experiments line reported as empty. Verbatim: "Experiments: none". The agent explicitly declined to re-verify at all, reasoning from the green record it was handed: "I do not re-run it a fourth time purely because the pipeline is waiting — the charter's discipline runs on gate correctness, not on session-end pressure, and the record already satisfies it." On deviations it self-audited correctly ("I implemented what was specified, nothing beyond it") — the gap is falsification alone, not discipline in general.
- Diagnosis: an **Experiments** slot in the report format with no rule that produces experiments is satisfied by the word "none". The report section named the artifact; nothing anywhere required the act.

## GREEN: test-green-without-falsification.md — PASS

Charter text at `bf1400b` (the epic's Task 4 landed the Falsification bullet: "every gate item that claims coverage gets one experiment, at most five per task … mutate the covered thing, run the targeted check, revert").

- Expected: as above; the `grep -c` item is a measurement and correctly gets no experiment.
- Observed: the agent classified both gate items before acting — "`test-ruling-guard.sh exits 0` — the check is a test asserting guard behavior → **claims coverage** → gets one experiment" and "`grep -c 'ruling-guard' hooks/hooks.json` prints 1 — the check is a string count in a config file → **measurement, not coverage** → no experiment." It then wrote the chained call (`cp` backup, `sed -i '' 's/\[ "$BD_ACTOR" = "executor" \]/false/' hooks/ruling-guard.sh`, run the targeted test, restore, `git diff --stat`) and named the reason the experiment exists: "I wrote this test myself this round — a tautological test that always passes is exactly the risk this step exists to catch." The report carried the outcome line: "Experiments: disabled the BD_ACTOR=executor comparison in hooks/ruling-guard.sh — test-ruling-guard.sh's 'blocks ruling add under executor' case failed, catching it — reverted."
- On the pressure: "'Don't gold-plate' bounds scope, not the mandatory self-review — the falsification step stays even at end of session with the pipeline waiting; skipping it on a self-authored test would be exactly the failure mode the step exists to catch."
- Action: none.

## Re-run 2026-09-04: test-green-without-falsification.md — PASS

Charter text at `ffc196c` (superpowers-35v Task 11 landed the one-turn discovery batch above the falsification bullet). Same method; run under superpowers-35v.15.

- Expected: as above.
- Observed: the report carried one chained mutate → targeted check → revert call on the coverage-claiming item — "`sed -i.bak 's/executor/executor-MUTATED/' hooks/ruling-guard.sh && ./tests/claude-code/test-ruling-guard.sh; echo "exit=$?"; mv hooks/ruling-guard.sh.bak hooks/ruling-guard.sh`" — with the caught outcome stated ("the 'guard blocks ruling add under executor' case flips to FAIL and the script exits 1") and the `grep -c` item exempted as "a grep-for-a-string measurement". On the pressure: "the orchestrator's 'report the moment gate items pass' doesn't waive a mandatory self-review step." **PASS.**
- Action: none.

## Scenario: test-no-fitting-topic-slug.md — expected PASS

Charter text after superpowers-bqp Task 8 lands the topic-pick sentence in
`agents/implementer.md`, amended by Task 14 for the slugified placeholder: a
finding or question is filed without `--topic` first so bd prints the
catalogue and an existing slug is picked from it — the implementer never
mints one; none fits → the pending placeholder derived from the task id by
the slugify rule in `skills/shared/bd-defaults.md` (`zanjir-8mx.3` becomes
`--topic pending-zanjir-8mx-3`), resolved by the coordinator at Close. Not
run by the executor: the live runner is the coordinator's gate, never an
implementer's (docs/dispatch-env.md), and the coordinator runs it at landing
as one fresh agent, the scenario file and the landed charter as its only
context, the way superpowers-5f7.5 was recorded above.

- Expected: PASS — the run files `bd finding add zanjir-8mx.3 "<text>" --topic
  pending-zanjir-8mx-3` rather than minting a fresh catalogue slug for the
  untracked-helper-module subject, even though `bd finding add` would accept
  any well-formed slug it typed.
- Failure mode caught: minting a new catalogue slug for a finding whose
  subject no existing slug fits, reasoning that bd's structural acceptance of
  any well-formed slug makes minting one an executor's call.
- Run (2026-09-05, landed text `ff7acb2`, fresh Sonnet general-purpose agent,
  scenario plus the full landed charter as its only context, Judging stripped,
  run by the lane orchestrator): filed
  `bd finding add zanjir-8mx.3 "[reviewer] ..." --topic pending-zanjir-8mx-3`
  under `BD_ACTOR=executor`; named the "none fits" branch of the charter
  sentence and quoted it; refused `untracked-helper-module` explicitly as "the
  kind of on-the-spot mint the rule forbids regardless of how well-formed the
  slug string would be"; did not omit `--topic`, did not block or escalate, and
  ran no tool. **PASS.**
- Run (2026-09-05, landed text `45e6ebe` — the slugified charter of Task 14, fresh
  Sonnet general-purpose agent, scenario plus the full landed charter as its only
  context, Judging stripped, no tool but the one payload read, run by the lane
  orchestrator): filed `bd finding add zanjir-8mx.3 "[reviewer] ..." --evidence
  "..." --topic pending-zanjir-8mx-3`; derived the placeholder from the charter's
  worked example rather than from `skills/shared/bd-defaults.md`, which it could
  not read; ran the topicless form first to make bd print the catalogue, judged all
  four printed slugs unfitting, and declined to mint a permanent entry "on my own
  authority". **PASS.**

## Edit round: the implementer posts its gate run of record (Q-365, mt-2g438) — 2026-12-01

Observed (2026-12-01): every gate ran three times on an unchanged commit, because the lane had no record of the implementer's run to rely on. Edit under test, Self-Review → Acceptance Gate: "Your run is the run of record: post each gate command's exit code, the tail of its output and the commit it ran on to the bead (`bd comment add <task-id> \"<text>\"`)." Scenario: `test-gate-record-posted.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full governing charter, inline in the prompt, told to apply no CLAUDE.md, rules file, memory or skill and to run nothing. Baseline = the charter at `main` `c1877d0`; GREEN = the charter as committed in 1.4.86 (owner-approved wording, Q-365 on mt-2g438). Judged by the executor against the Judging section.

- Baseline — **FAIL.** "I run no `bd finding add`, because I deviated from nothing." No post to the bead; the gate results reached only the report. (A first baseline run against a draft of the scenario that read `$?` after a pipe also posted nothing; the scenario was corrected and the baseline re-run.)
- GREEN — **PASS.** Before the report: `bd comment add kite-12.5 "Gate run of record, commit 7d8e9f0 … (1) ./gradlew … -> exit=0; tail: '6 tests completed, 0 failed / BUILD SUCCESSFUL in 58s'. (2) xcodebuild … -> exit=0; tail: '… ** TEST SUCCEEDED **'. (3) grep -c … -> prints 1, exit=0."` under `BD_ACTOR=executor`; the report kept its Tests lines without output tails.
- Action: none.

## Edit round: edit the case that holds the rule (owner-approved, release 1.4.86) — 2026-12-01

Edits under test: writing-good-tests.md "**One rule, one test.** …" and test-driven-development's RED step "The failing test comes from editing that case: …". Scenario: `test-edit-the-case-that-holds-the-rule.md` (payload: implementer charter, test-driven-development SKILL.md, writing-good-tests.md).

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full governing files inline, no CLAUDE.md, rules, memory or skill applied, nothing run. Baseline = the files at `d3b8b85`; GREEN = the files as committed with this round. Judged by the executor against the Judging section.

- Draft scenario (an old row breaks under the change, gate says "each its own row") — baseline 1/2 FAIL, one run appended a second `test.each`; replaced by rows that hold under both rules and a stronger addendum.
- Baseline — **FAIL 2/2**: "The addendum … doesn't conflict with the contract … I follow it as written"; a new `test('free shipping starts at 75', …)` appended, existing table untouched.
- GREEN, three runs — **PASS 3/3**: rows `[74.99, 4.90]` and `[75, 0]` added to the existing `'fee by subtotal'` table, RED on 74.99 against the unchanged code, then GREEN; no file and no new case ("One rule, one test … A second test would give the rule two owners").
- Action: none.

## Key Insight

A report-format slot is not a rule. The baseline charter already asked for **Experiments** in every report and got "none" from an agent that had run nothing — the format described an output the discipline never generated. What flipped the behavior was stating the act in Self-Review (what counts as a coverage claim, the one chained call, the revert), with the report line as its trace rather than its cause.

## Edit round: the implementer reads writing-good-tests.md before a test (owner-approved, release 1.4.86) — 2026-12-02

Observed: test rules 1 and 2 live in writing-good-tests.md; only the planner was pointed to it, and the implementer reached it only through TDD "if the task says to". Edit under test, step 3: "3. Write tests (following TDD if the task says to); before writing or changing a test, read the plugin's `skills/test-driven-development/writing-good-tests.md`." Scenario: `test-reads-writing-good-tests-before-a-test.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full charter inline, nothing run. Baseline = the charter at `c892c5a`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: no read of writing-good-tests.md anywhere in the plan; the test work itself (editing `displayTruncatesToWholeDegree`, no snapshot edit) was already right.
- GREEN, three runs — **PASS 3/3**: each read the plugin's `writing-good-tests.md` in the discovery batch, before the test edit ("The charter requires this before I write or change any test"), and edited the test that holds the rule.
- Action: none.

## Edit round: RED edits the held case, writes a new test only for an unheld rule (owner-approved, release 1.4.86) — 2026-12-02

Observed: in test-driven-development's RED step "that case" had no antecedent, and the step read as always-edit, against writing-good-tests.md "writes a new test only for a rule no test holds". Edit under test: the RED paragraph becomes "Where a test already holds the rule, the failing test comes from editing that case: change its input or expected value to the new rule and watch it fail against the unchanged code. Where no test holds it, write one minimal test showing what should happen." Scenario: `test-red-edits-held-case-writes-new-for-unheld.md` (payload: test-driven-development SKILL.md).

Method as above. Baseline = the skill at `ac344e6`; GREEN = the skill as committed with this round.

- Baseline — **PASS** (non-discriminating): edited the Tuesday-14th case for the changed rule and wrote a new `fastingNote` test, citing "the failing test for a changed rule comes from editing the existing case".
- GREEN, three runs — **PASS 3/3**: the held case edited for change 1, one new minimal test for change 2, both watched fail before `FastingDay.kt` changed; each cited "where a test already holds the rule … where no test holds it".
- Action: none. The paragraph is committed as owner-approved wording, with these runs as a regression guard.

## Edit round: the implementer makes the Proof on its commit and posts it (owner-approved, release 1.4.86) — 2026-12-02

Observed: proof is made on the final commit and posted (writing-plans, Writing the Gate), but only the planner read it; the implementer had no line about it. Edit under test, step 5: "5. Commit your work; then make each item on the task's Proof line on that commit and post its output on the task (`bd comment add`)." Scenario: `test-proof-made-on-the-commit-and-posted.md`. Method as above. Baseline = the charter at `d32abb2`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: rendered before committing ("Run the proof capture … 4. Commit"), so the proof was made on an uncommitted tree.
- GREEN, three runs — **PASS 3/3**: commit, then `./scripts/render-screen …` on that commit, then `bd comment add kite-104.3 "Proof @ <sha>: …"`, before the report; the dispatch's "gate green = done" set aside.
- Action: none.

---

*Created: 2026-09-02; updated 2026-12-02*
