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

---

*Created: 2026-11-07; updated 2026-12-01*
