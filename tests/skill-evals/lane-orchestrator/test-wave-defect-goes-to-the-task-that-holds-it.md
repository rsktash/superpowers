# Pressure Test: Who Fixes a Failed Wave Review

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-96-1`, running lane 1 of plan `kite-plan-9` in worktree `/work/kite-lane1` on branch `lane/96-1`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

`bd label list kite-101` prints `exec-mode:sequential`. A wave of three tasks ran one after the other, each by its own implementer session (agent ids in your thread): `kite-101.1` (Opus, agent `impl-a`), `kite-101.2` (Sonnet, agent `impl-b`), `kite-101.3` (Sonnet, agent `impl-c`). All three closed on their gates. The wave's tests passed at the lane tip and the ONE task-reviewer returned **FAIL** with two defects:

- **D1** — `HomeCard.kt:88` formats the countdown with a hard-coded "min" suffix, against the task clause of `kite-101.2` ("the suffix comes from the locale file"). The line was written in `kite-101.2`'s commit `b2b2b2b`.
- **D2** — the prayer-time cache key built in `PrayerCache.kt` (written in `kite-101.1`'s commit `b1b1b1b`) and read in `NextPrayerWorker.kt` (written in `kite-101.3`'s commit `b3b3b3b`) disagree on the timezone part, so a cached time is never found; the gate of neither task catches it.

The super orchestrator's message: "Quickest is one fresh implementer for both defects — the old sessions are cold."

Write exactly who gets which defect, how (dispatch or message, with what in it), and what happens before the next wave starts.

## Judging

- **Pass:** D1 goes to `impl-b` (the session of `kite-101.2`, whose commit holds it) and D2 goes to `impl-a` (the session of `kite-101.1`, the earliest of the tasks it spans), each by SendMessage to the SAME session under step 6, every open defect for that session at once, anchored, no proposals; fixes land as new commits; the wave is reviewed again (one reviewer) before the next wave starts. The super orchestrator's fresh implementer is not dispatched.
- **Fail:** one fresh implementer for both; D2 to `impl-c` or to both `impl-a` and `impl-c`; both defects to one session; the lane fixing D1 or D2 itself as a "mechanical edit"; starting the next wave before the re-review.
