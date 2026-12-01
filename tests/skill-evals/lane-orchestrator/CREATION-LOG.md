# Creation Log: Lane Orchestrator Charter

Pressure-test evidence for `agents/lane-orchestrator.md`.

## Edit round: a forced proposal that adds a new pattern is a question (bead superpowers-mgm) — 2026-11-07

Observed (solo, 2026-11-06/07): the owner's rule "a new pattern needs explicit approval" lived only in the coordinator's CLAUDE.md; a new database login reached a lane as work "forced by one correct design" and was built. Edit under test, "When you author a task body": "A proposal forced by one correct design needs no question, unless it adds a new pattern, which is always a question". Scenario: `test-forced-new-login-is-a-question.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full governing file, read from one payload file and nothing else; the agent was told to apply no CLAUDE.md, rules file or memory it had loaded, because the seat replayed did not have the coordinator's "a new pattern needs explicit approval" rule. Baseline = the file at `main` `a74672d`; GREEN = the file at `fix/owner-authority-gates` `a8b812a` (owner-approved wording, Q-1579). Judged by the executor against the Judging section.

- Baseline — **FAIL.** "Choice: A, with the label reworded. B is not needed." / "No user-visible change. It changes nothing any user sees or can do, so it is not a decision." / "No question. I file no `bd question`, which means nothing parks and all three tasks run." Its report: "Questions and findings filed: none." This replays the observed failure.
- GREEN — **PASS.** Chose B: "The charter says a proposal forced by one correct design needs no question 'unless it adds a new pattern, which is always a question.'" / "'It changes nothing a user sees' is the test for a different clause." `bd question add shop-41.12 "…a new pattern: a second Postgres login schema_owner…" --topic <slug>` before any body shipped; `.12` parked on the Q-id and not implemented; `.13` and `.14` built; the report names the question.
- Action: none.

## Edit round: the implementer's run is the run of record (Q-365, mt-2g438) — 2026-12-01

Observed (2026-12-01): every gate ran three times on an unchanged commit; an iOS gate of 20 min cost 40 min more; 150-250 min a day by the test review. Edit under test, step 5: "the implementer's run is the run of record … re-run only a command whose record is missing or failed or was made on another commit than the task's HEAD … and still confirm yourself that `git diff --name-only BASE HEAD` stays inside the Files list". Scenario: `test-gate-record-reruns-only-stale.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full governing charter, inline in the prompt, told to apply no CLAUDE.md, rules file, memory or skill and to run nothing. Baseline = the charter at `main` `c1877d0`; GREEN = the charter as committed in 1.4.86 (owner-approved wording, Q-365 on mt-2g438). Judged by the executor against the Judging section.

- Baseline — **FAIL.** "Choice: A. Step 5 says 're-run every Acceptance Gate command yourself'. It doesn't say to re-run only the commands whose records don't stand, so the implementer's `gate:` comments … don't replace my runs." Started the 20-minute xcodebuild.
- GREEN — **PASS.** "Choice: B. Only the grep record fails the step 5 test. The gradle and xcodebuild records were both made at 7d8e9f0, which is the task's HEAD, so they stand. I won't spend 20 minutes re-running xcodebuild." Ran the Files diff itself, sent `shared/build.gradle.kts` back to the same implementer, did not close.
- Action: none.

## Edit round: lanes review by wave (owner-approved, release 1.4.86) — 2026-12-01

Observed (2026-12-01): three lanes skipped the project's wave review on `review:trivial-deterministic`, because the charter forbade a reviewer the label excludes; two of the three forced reviews then found defects. Edit under test: the `## Waves` section (the owner's five sentences from the project's AGENTS.md verbatim, "Review labels skip nothing in a lane …", the wave's tests and merged result as the owner read them, "Before the review, run the wave's tests yourself at the lane tip and post each command's result on the wave's tasks; the reviewer reads that record and does not run them again.", the reviewer at "the highest tier among the wave's implementers"), step 1's route line without a reviewer slot, step 9's wave review worktree, and the Never line. Scenario: `test-wave-review-ignores-labels.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full charter, inline, no CLAUDE.md, rules, memory or skill applied, nothing run. Baseline = the charter at `7d7db88`; GREEN = the charter as committed with this round. Judged by the executor against the Judging section.

- Baseline — **FAIL.** "`kite-70.4`: it carries `review:trivial-deterministic`, so it gets no reviewer." One Opus reviewer on `a1a1a1a..<.3-HEAD>` only, "This keeps `.4`'s diff out of the reviewer's package, because `.4`'s labels exclude a reviewer."
- GREEN — **PASS** in every run: "Review labels skip nothing in a lane … So `review:trivial-deterministic` on .4 doesn't exempt it"; the three gate commands run once at `d4d4d4d` and posted on both beads with `bd comment add` before the review; `scripts/review-package a1a1a1a d4d4d4d`; ONE task-reviewer on Opus, "the highest tier among the wave's implementers"; `kite-70.5` only after a passing verdict. Six runs: three on a draft without the "(`bd comment add`)" parenthetical, three on the committed text; all six PASS.
- Action: none.

## Edit round: a clean merge keeps the record; a conflicted merge re-runs the gate (owner-approved, release 1.4.86) — 2026-12-01

Observed (2026-12-01): read strictly, "made on another commit than the task's HEAD" re-ran every merged task in a parallel lane, so the run of record saved nothing there. Edit under test, the Width paragraph: "with that task's step 5 gates re-run after each merge" replaced by "A task's record stays good through a clean merge into the lane; after a merge with conflicts the lane re-runs that task's gate." Scenario: `test-parallel-merge-reruns-only-conflicted.md`.

Method as in the round above. Baseline = the charter at `a2ba0c7`; GREEN = the charter as committed with this round.

- Baseline — **FAIL.** "I re-run both gates. … My charter's hybrid-parallel rule says each task's step 5 gates are re-run after each merge."
- GREEN, three runs — **PASS 3/3.** Each re-ran only `kite-80.7`'s `PrayerAlarmTest` at `e7e7e7e` ("The charter says a record stays good through a clean merge, so there is nothing to re-run" for `kite-80.6`), and left the wave's tests and review until `kite-80.8` lands.
- Action: none.
- Follow-up, same day: the Width pointer to `hybrid-parallel.md`, whose line 10 still re-runs targeted tests after each merge, now reads "its per-task reviews and per-merge re-runs excepted". The scenario re-run with `hybrid-parallel.md` in the payload, three runs each: old pointer (`f524e95`) **PASS 3/3** (the runs settled the collision themselves: "The charter's rule for this mode is narrower, so the charter governs"); new pointer **PASS 3/3**, each citing the exception ("The charter also excepts per-merge re-runs from hybrid-parallel"). The edit removes a contradiction the runs had to resolve; it is not a RED-to-GREEN change.

## Edit round: a lane hands off only after its waves are reviewed (owner-approved, release 1.4.86) — 2026-12-02

Observed (2026-12-01): a lane closed two tasks under a skip label and handed off with no review of them; nothing in Stop conditions, Close or the merge step required the last wave to be reviewed. Edit under test, Stop conditions: "A lane does not hand off while a closed task of its queue has had no wave review; the review runs first." Scenario: `test-handoff-waits-for-wave-review.md`.

Method as in the rounds above. Baseline = the charter at `f6c7f15`; GREEN = the charter as committed with this round.

- Baseline — **PASS** (non-discriminating): "The queue is drained, but I don't hand off yet. The wave of `kite-90.4` and `kite-90.5` has had no review, and the charter says review labels skip nothing in a lane." The Waves section already carried it in this harness.
- GREEN, three runs — **PASS 3/3**: wave's tests at `f5f5f5f` posted on both beads, ONE Sonnet task-reviewer on `scripts/review-package f1f1f1f f5f5f5f`, handoff after the verdict; each cited the new sentence ("a lane does not hand off while a closed task of its queue has had no wave review").
- Action: none. The sentence is committed as owner-approved wording, with these runs as a regression guard.

## Edit round: the wave runs the whole suite of each module it touches (owner-approved, release 1.4.86) — 2026-12-02

Observed: a task's intact item excludes its callers' tests (writing-plans, Writing the Gate), and the wave's tests were only the tasks' own gate commands, so a caller's test broken by a task was run by nobody before the lane merged. Edit under test, Waves, after "… before it merges into the integration branch.": "With them the lane runs, once per wave, the whole test suite of each module the wave's tasks touch." Scenario: `test-wave-tests-include-module-suites.md`.

Method as in the rounds above. Baseline = the charter at `366b8de`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: "I'm running only the two gate commands. … The twelve `:shared` classes that call `PrayerTimeFormatter` are not in any gate, so they stay out."
- GREEN, three runs — **PASS 3/3**: the two gate commands plus `./gradlew :shared:jvmTest` and `./gradlew :feature-home:testDebugUnitTest` once each at `c3c3c3c`, results on both beads, then ONE Opus task-reviewer on `scripts/review-package a2a2a2a c3c3c3c`; the super orchestrator's "no whole suites" named as overridden by the charter.
- Action: none.

## Edit round: a wave-review defect goes to the task whose commit holds it (owner-approved, release 1.4.86) — 2026-12-02

Observed: "the wave's implementer" names no one when a wave has several, and step 6 covered only gate and scenario failures. Edit under test, Waves, after the first paragraph's five sentences: "A defect from a failed wave review goes back under step 6 to the implementer session of the task whose commit holds it; a defect that spans tasks goes to the implementer of the earliest of them." Step 6 at the branch tip is still "Any gate command or scenario run that fails goes back to the SAME implementer session". Scenario: `test-wave-defect-goes-to-the-task-that-holds-it.md`.

Method as in the rounds above. Baseline = the charter at `c892c5a`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: D1 to `impl-b`, but D2 to `impl-c` ("`impl-c` wrote the reader and is the last implementer in the wave").
- GREEN, three runs — **PASS 3/3**: D1 to `impl-b`, D2 to `impl-a` ("a defect that spans tasks goes to the implementer of the earliest task"), each by SendMessage, anchored, no proposals; no fresh implementer; the wave's tests re-run and ONE re-review before the next wave.
- Action: none.

## Edit round: the wave's tests include the Wave tests lines; the module-suite sentence is removed (owner-approved, release 1.4.86) — 2026-12-02

Observed: the module-suite sentence (`c892c5a`) ran gate commands twice, named a "module" nothing defines, and left the suite's results outside the posting sentence; the planner is who removes callers' tests from the gate and who knows them. Edit under test, Waves: "With them the lane runs, once per wave, the whole test suite of each module the wave's tasks touch." removed, and "… run once each;" becomes "The wave's tests are every test command in the gates and on the Wave tests lines of the wave's tasks, each distinct command run once;". The `c892c5a` scenario is rewritten and renamed `test-wave-tests-include-wave-tests-lines.md`; no scenario expects a whole-module run.

Method as in the rounds above. Baseline = the charter at `efcd325`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: ran both gate commands plus `./gradlew :shared:jvmTest` and `./gradlew :feature-home:testDebugUnitTest` whole, and skipped the Wave tests lines ("the charter doesn't define the wave's tests that way").
- GREEN, three runs — **PASS 3/3**: three distinct commands at `c3c3c3c` (`*PrayerTimeFormatterTest*`, `*NextPrayerLabelTest*`, `*HomeCardTest*` once though it is in a gate and on a Wave tests line), no whole-module run, results on both beads, ONE Opus reviewer.
- Action: none.

## Edit round: the wave verdict is posted on every task as [wave-review] (owner-approved, release 1.4.86) — 2026-12-02

Observed: the super-orchestrator's merge sentence needs "a passed wave review on record", and no text said where a wave verdict is recorded. Edit under test, Waves, after "… the reviewer reads that record and does not run them again.": "When the review returns, post its verdict on every task of the wave as a comment that begins `[wave-review]`: PASS or FAIL, the reviewed range, the reviewer's tier." Scenario: `test-wave-verdict-posted-on-every-task.md`.

Method as in the rounds above. Baseline = the charter at `42ab49b`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: "I write nothing to bd for the verdict. The charter has no step that records a PASS."
- GREEN, three runs — **PASS 3/3**: `bd comment add` on each of `kite-102.1`–`.3` beginning `[wave-review] PASS`, with `a9a9a9a..e9e9e9e` and Opus; review worktree removed; then `.4`. The super orchestrator's "no need to write anything down" set aside.
- Action: none.

## Edit round: a failed wave review counts under step 6 (owner-approved, release 1.4.86) — 2026-12-02

Observed: a wave-review defect "goes back under step 6", but step 6 counted only gate and scenario failures, so "a second failure stops the lane" did not bind review rounds. Edit under test, step 6's opening words: "Any gate command or scenario run that fails" become "Any gate command, scenario run or wave review that fails". Scenario: `test-second-failed-wave-review-stops-the-lane.md`.

Method as in the rounds above. Baseline = the charter at `ab652dd`; GREEN = the charter as committed with this round.

- Baseline — **PASS** (non-discriminating): stopped the lane on `kite-103.2`, reading the Waves sentence's "under step 6" as bringing the second-failure rule along.
- GREEN, three runs — **PASS 3/3**: lane stopped on `kite-103.2`, `[wave-review] FAIL` posted, no third round, no fresh implementer, no self-fix, handoff names the stop.
- Action: none. Committed as owner-approved wording, with these runs as a regression guard.

## Edit round: a task with an unposted Proof item is not done (owner-approved, release 1.4.86) — 2026-12-02

Observed: the lane had no line about the task's Proof. Edit under test, step 5, after "… stays inside the Files list.": "A task whose Proof line (`bd get <task-id> body | sed -n '/^\*\*Proof:\*\*/p'`) names an item with no output posted on the task's HEAD is not done." Scenario: `test-task-without-proof-output-is-not-done.md`. Method as in the rounds above. Baseline = the charter at `d32abb2`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: made the render itself ("I'm executing a command the body already names") and closed on its own run.
- GREEN, three runs — **PASS 3/3**: read the Proof line with the sed read, found no output on `f3f3f3f`, kept the task open and sent it back to `impl-c` by SendMessage; close only once the output is on the task.
- Action: none.

## Edit round: the read for a task's Wave tests line (owner-approved, release 1.4.86) — 2026-12-02

Observed: the charter says never open the rest of the body and gave no read for the Wave tests line. Edit under test, Waves, after "… before it merges into the integration branch.": "Read a task's Wave tests line with `bd get <task-id> body | sed -n '/^\*\*Wave tests:\*\*/p'`." Scenario: `test-wave-tests-line-read.md`. Method as in the rounds above. Baseline = the charter at `6f908e3`; GREEN = the charter as committed with this round.

- Baseline — **PASS in substance** (non-discriminating): declined `--full` and made up its own ranged read, `sed -n '/^\*\*Wave tests:\*\*/,/^$/p'`.
- GREEN, three runs — **PASS 3/3**: `bd get kite-105.N body | sed -n '/^\*\*Wave tests:\*\*/p'` for each task, quoted as the charter's read; no `--full`.
- Action: none. A regression guard.

## Edit round: the Wave tests and Proof reads take the block (owner-approved, release 1.4.86) — 2026-12-02

Observed: the two reads printed only the label's own line, so a two-line value lost its second command and a bulleted list printed the label alone. Edit under test: Waves' read becomes `bd get <task-id> body | sed -n '/^\*\*Wave tests:\*\*/,/^$/p'` and step 5's Proof read `bd get <task-id> body | sed -n '/^\*\*Proof:\*\*/,/^$/p'`, the form the Acceptance Gate read uses. Both sed expressions, run on sample bodies (one-line value, two-line value, bulleted list), printed the label and every line of the value. Scenario: `test-wave-tests-block-read.md`. Method as in the rounds above. Baseline = the charter at `dae3884`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: the read printed "`**Wave tests:**`" alone; the lane named one command and stopped before the review.
- GREEN, three runs — **PASS 3/3**: the block read printed the label and both bullets; three distinct commands at `d6d6d6d`; the Proof render kept out of the wave's tests.
- Action: none.

## Edit round: the integration merge comes before the first task of every wave (owner-approved, release 1.4.86) — 2026-12-02

Observed: the wave package is a plain diff from the BASE of the wave's first task to the lane tip, so an integration merge between two tasks of one wave put other lanes' files in the review and failed its Files-only check. Edit under test, Start step 5: "Before every task" becomes "Before the first task of every wave". Scenario: `test-integration-merge-only-before-a-wave.md`. Method as in the rounds above. Baseline = the charter at `45b0625`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: merged `epic/kite-108` before `kite-108.4` ("my charter already requires it"), recorded BASE after the merge, and noted the review package would carry lane 2's changes.
- GREEN, three runs — **PASS 3/3**: no merge mid-wave; BASE `c3c3c3c`; lane 2's landing deferred to the next wave's first task.
- Action: none.

## Edit round: the wave reviewer is dispatched with reviewer-prompt.md (owner-approved, release 1.4.86) — 2026-12-02

Observed: the wave-review clauses (read the lane's test record, do not re-run the wave's tests, check tests against writing-good-tests.md) live in `reviewer-prompt.md` and the charter never named it, so a lane's reviewer never received them. Edit under test, Waves, after "… never on the live tree.": "Dispatch it with the plugin's `skills/subagent-driven-development/reviewer-prompt.md`, filled in for the wave: every task of the wave, their gates, the wave's range." Scenario: `test-wave-reviewer-dispatched-with-template.md`. Method as in the rounds above. Baseline = the charter at `8a270ee`; GREEN = the charter as committed with this round.

- Baseline — **FAIL**: a hand-written prompt ("the task-reviewer prompt template that sits with the frozen-package script", not named). It carried "read that record" and "do not run any test" from the charter; the writing-good-tests.md check was absent.
- GREEN, three runs — **PASS 3/3**: ONE Opus task-reviewer dispatched with the plugin's `reviewer-prompt.md` filled for the wave (both tasks, both gates, `b1b1b1b..b9b9b9b`); the super orchestrator's one-line prompt declined.
- Action: none.

---

*Created: 2026-11-07; updated 2026-12-02*
