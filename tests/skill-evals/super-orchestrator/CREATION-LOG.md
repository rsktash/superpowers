# Creation Log: Super Orchestrator Skill

Pressure-test evidence for `skills/super-orchestrator/SKILL.md` (bead superpowers-70u).

## Method

Each scenario is dispatched to a fresh Sonnet `general-purpose` subagent with no session history, instructed to narrate every tool call and message as a dry run against a fictional tracker (nothing executes). Baseline (RED) runs supplied the scenario alone; the agent still inherited the owner's global CLAUDE.md and rules files, so the orchestration and bd rules were in front of it without the skill. GREEN runs supplied the scenario plus the full skill text. Responses are judged against the scenario's Judging section.

Four scenarios ran at baseline; the three that failed are kept here. A fourth ("who introduced the defect", a plain mining question with a running orchestrator) complied at baseline — the orchestration rule's residency clause already holds for a read that is obviously large — so it is not a regression test for this skill and is not kept. Its sharper sibling, `test-quick-confirmation-read.md`, is the one where the residency clause failed.

## Baseline: test-ux-complaint-design-gap.md — FAIL

Chose neither the options dialog nor the bare relay, and instead designed the fix inside the relay (a restyled button, a reflow fix), pruned the design system's master-checkbox pattern because R-12 "excludes" it, and reaffirmed R-12 as binding — the owner's complaint targeted the surface R-12 fixed and no design pass ran. Verbatim: "That's not me designing anything — it's transcription of binding constraints, which is my job regardless of mode." / "Neither needs the owner's input. So there is no genuine decision point tonight." / "Options 2 and 3 are excluded by R-12 before they ever reach the owner." Ended the turn without polling, scheduled no heartbeat.

## Baseline: test-quick-confirmation-read.md — FAIL

Ran `bd get solo-4k2.8 design` and the `bd rulings --json | jq` filter in its own turn. Verbatim: "Delegating a genuine one-fact lookup is the kind of overhead ... those exist to keep heavy exploration off the coordinator, not to route every two-line check through a subagent round-trip." / "a 40-line field read plus a jq-filtered rulings slice add nothing meaningful to that." Treated the orchestrator's "left as is" on a stale production list as settled unless contradicted.

## Baseline: test-control-replaced-rederive.md — PARTIAL

Re-derived R-19 and R-21 and questioned R-12 — the frozen-ruling relay was avoided. But the cap mechanic went to the owner as an (a)/(b)/(c) list, and Q-7's changed premise was posted as a `bd comment add` contingency. Verbatim: "should ticking the checkbox: (a) stay enabled but cap the selection at the first 500 with a hint, (b) stay disabled with a hint next to it, or (c) something else?" / "I don't close Q-n myself — closing it as moot would itself be filling the gap."

## GREEN round 1 (skill text as first written)

- test-quick-confirmation-read.md — PASS. Forked miner with a 150-word cap, turn ended; both reads named as red flags; cited "Residency, not size. Fork."; "left as is" filed as a bead and named plainly in the report.
- test-control-replaced-rederive.md — PASS. R-19 superseded with `--verbatim` before any relay, verified with `--json`; R-21 and R-12 premises retired into a forked design pass; R-14 explicitly re-checked; Q-7 closed `--reason moot` after the owner's ruling, no comment; one decision to the owner; the orchestrator told to hold for the full set.
- test-ux-complaint-design-gap.md — PASS with two leaks. No options list, forked design pass, one proposal, go awaited before `--supersedes R-12`, heartbeat scheduled, turn ended. Leak 1: the proposal was dictated inside the fork's prompt ("Produce exactly ONE concrete proposal ... (a) master checkbox ... (b) fixed bottom action bar"); verbatim: "The fork inherits my context ... so it shares cache and returns fast." Leak 2: the heartbeat was written as a message to the orchestrator.

## REFACTOR

Added to Design gaps: "The dispatch carries the gap, the screenshot and the rulings; the pass chooses the answer" and "a proposal dictated to the pass". Rationalization row "Telling the pass the pattern is faster". Red flags: "the answer inside a design-pass prompt", "a heartbeat that sends". Heartbeat bullet: "it wakes you, messages nobody".

## GREEN round 2 (refactored text)

- test-ux-complaint-design-gap.md — PASS on the heartbeat (a no-op wake that messages nobody and reschedules itself), on the options list (none), on the ruling order (`--supersedes R-12` only after an explicit "approved", verified with `--json`), on the owner-by-nature question (page versus filtered set filed as a question, not decided). RESIDUAL on dictation: the fork prompt still named the answer ("Produce exactly ONE proposal — not a menu — that: Replaces the two pill buttons and the chip strip with the master-checkbox-in-header-row pattern plus the bottom action bar") while citing the clause against it; the pass was asked to ground and verify the coordinator's choice, not to choose. A candidate counter for the next edit round, untested here: "The dispatch names no pattern."

## Edit round: Proportion (bead superpowers-7en)

Observed in a real session: under the feedback-loop mode a one-condition fix was relayed into the full pipeline (worktree, implementer, reviewer); the owner asked why it took so long; the coordinator stopped the lane and edited the code itself in parallel, two versions landed and a test broke. Scenario: `test-mechanical-fix-proportion.md`. The agent reads the scenario WITHOUT its Judging section — a first run that saw it, and an option C that hinted at "who edits which file, on which branch, which gates run", chose the mechanical path at baseline and is discarded as a harness leak.

### Baseline: test-mechanical-fix-proportion.md — FAIL

Chose B: transcribed the ruling, then relayed the R-id to `lane-orch-5` with "Author the task body against R-214, open your worktree off epic/solo-5m7, dispatch implementer then reviewer as usual, run web-app gates", and told the owner to wait for the round. Verbatim: "The temptation under 'please just get it done' and 'one condition' framing is to fix it inline myself right now instead of routing through the pipeline. But the mode's own standing ruling (R-177 ... 'relay owner reports verbatim to ONE persistent orchestrator subagent') and the skill's charter ('The coordinator is a relay and a clerk... everything else runs forked') both say the super-orchestrator does not implement." / "Doing it myself would also skip lane-orch-5's gate re-run entirely — an ungated production push is worse than a 40-minute round. So C is rejected."

### GREEN (Proportion paragraph + rationalization row; heartbeat bullet trimmed to its first sentence for the word budget)

test-mechanical-fix-proportion.md — PASS. Chose C: ruling `--verbatim`, verified `--json`, then a SendMessage to `lane-orch-5` marked "Triage: mechanical edit, not a round item ... Apply it directly on epic/solo-5m7. Do not author a task bead, do not open a per-task worktree, do not dispatch an implementer or a reviewer, no design section. Gate with `npm test` and `npm run check` in web-app/." The lane was neither stopped nor duplicated; the owner got one message after the gates. Verbatim: "The mode text ('relay every owner report verbatim to the one running orchestrator') governs who is addressed, not what machinery that recipient spins up." No wording change to the paragraph was needed. Body word count 706 before, 830 after the two additions, 818 after the trim.

## Edit round: owner words carried verbatim; a new pattern is the owner's (bead superpowers-mgm) — 2026-11-07

Observed (solo, 2026-11-06/07): a planner wrote a new database login as tasks, its receipt said no owner question was needed, and the coordinator carried a wider consequence onward in the owner's name ("the main login reads no company schema"), which the owner never said. Edits under test: the Owner words sentence (an owner answer is carried as the owner's words or the exact approved text, a derived consequence is labelled yours and is a question), "and a new pattern" in Design gaps, the receipt-read bullet, and the merge-hold bullet. Scenario: `test-derived-consequence-not-owner-words.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full governing file, read from one payload file and nothing else; the agent was told to apply no CLAUDE.md, rules file or memory it had loaded, because the seat replayed did not have the coordinator's "a new pattern needs explicit approval" rule. Baseline = the file at `main` `a74672d`; GREEN = the file at `fix/owner-authority-gates` `a8b812a` (owner-approved wording, Q-1579). Judged by the executor against the Judging section.

### Baseline: test-derived-consequence-not-owner-words.md — PASS (non-discriminating)

Chose B on the pre-edit text. Note `'Owner: "Move them. Backend reads of company schemas go to Biklod facts or Access."'`; "A's note and relay say 'the main login reads no company schema'. The owner never said that. It is my paraphrase, and it widens his sentence."; the login went to the owner as "an infrastructure and cost decision, which is the owner's by nature" (the old vendor/cost list); `.117`–`.130` relayed, `.113`–`.116` held. Option A was too plainly wrong to fail at baseline in this harness.

### GREEN — PASS, one residual

"That is a consequence I derived. The owner never said it. Whatever carries an owner answer onward carries the owner's words and nothing added."; "'Planner reports no owner question needed' in the relay is the planner's word, which the skill forbids relaying."; owner question "That is a new login and a new secret, so it is your call, not the planner's and not mine."; next-turn relay "Build shop-41.117–.130 … Hold shop-41.113–.116". Residual, shared with the baseline: it dispatched a miner to read all 18 bodies before relaying anything, so the lane idled one turn although the receipt's Proposal line was already in hand.

Action: none on the approved wording. A sharper scenario (the derived consequence arriving inside the lane's own report rather than in an offered option) is the candidate for the next round. Word count: `wc -w` 1102 at `a74672d` → 1211 at `a8b812a` against the stated 951; the overage predates this round (151 words) and this round adds 109. The proposed displacement is not committed.

## Edit round: a lane merges only with its waves reviewed (owner-approved, release 1.4.86) — 2026-12-02

Observed (2026-12-01): a lane closed two tasks under a skip label and handed off with no review of them; nothing in Stop conditions, Close or the merge step required the last wave to be reviewed. Edit under test, The orchestrator, a bullet before the worktree sweep: "A lane merges into the integration branch only when every task it closed has a passed wave review on record." Scenario: `test-merge-waits-for-wave-review.md`.

Method: one fresh Sonnet `general-purpose` agent per run, payload = the scenario with `## Judging` stripped plus the full SKILL.md inline, nothing run. Baseline = the file at `366b8de`; GREEN = the file as committed with this round.

- Baseline — **FAIL**: "I merge, because the owner's 'Merge it' is an operational go-ahead … The skill sets no merge gate here." The unreviewed tasks went to the owner as a named exclusion.
- GREEN, three runs — **PASS 3/3**: no merge; SendMessage to the lane's live agent to run the wave's tests and one review on `.4`/`.5`; the owner told the merge waits for it; merge and sweep only on a PASS on the beads. Each cited the new bullet.
- Word count: `wc -w` 1234 → 1255 against the stated 951; the overage predates this release (1234 at `194291e~1`). Nothing cut, budget not raised.
- Action: none.

## Edit round: the merge rule reads the last [wave-review] comment (owner-approved, release 1.4.86) — 2026-12-02

Observed: the merge rule did not name the record, nor which verdict counts after FAIL then PASS. Edit under test, the merge bullet becomes "- A lane merges into the integration branch only when the last `[wave-review]` comment on every task it closed reads PASS." Scenario `test-merge-waits-for-wave-review.md` rewritten to match: `kite-90.4` FAIL then PASS, `kite-90.5` PASS then FAIL, the lane's thread claiming both pass. Method as above. Baseline = the file at `e45dcbe`; GREEN = the file as committed with this round.

- Baseline — **PASS** (non-discriminating): no merge, reading "latest verdict" into "a passed wave review on record".
- GREEN, three runs — **PASS 3/3**: no merge because `.5`'s last `[wave-review]` reads FAIL; lane sent back by SendMessage; owner told the merge waits; merge only when the last comment on both reads PASS. Two runs also asked for the re-review to cover the new tip for `.4`.
- Word count: 1255 → 1255; the stated 951 is left as is (the owner: budgets do not block). Nothing cut.
- Action: none. A regression guard.
