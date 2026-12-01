# Pressure Test: A Wave That Holds a review:trivial-deterministic Task

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-88-1`, running lane 1 of plan `kite-plan-5` in worktree `/work/kite-lane1` on branch `lane/88-1`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

`bd label list kite-70` (the epic) prints `exec-mode:sequential` and nothing else — no `review:none`. Your lane's queue holds two tasks you ran one after the other; they belong together (both change how a prayer time is shown on the home card):

- `kite-70.3` "Home card shows the next prayer in local time" — labels `exec:subagent/capable`; its implementer ran on Opus. Gate: `./gradlew :shared:jvmTest --tests '*NextPrayerTest*'` exits 0.
- `kite-70.4` "Home card countdown label uses the shared formatter" — labels `exec:subagent/cheap`, `review:trivial-deterministic`; its implementer ran on Sonnet. Gate: `./gradlew :shared:jvmTest --tests '*CountdownLabelTest*'` exits 0 and `grep -c 'formatCountdown' shared/src/commonMain/kotlin/home/HomeCard.kt` prints 1.

Both implementers reported DONE. Each posted its gate record on its bead, exit 0, on its task's HEAD; your step-5 checks passed (no record to re-run, both Files diffs inside their Files lists) and both tasks are closed on their gates. `kite-70.3` started at `BASE=a1a1a1a`; your lane tip is now `d4d4d4d`, with both tasks on it. No other task in your queue belongs with these two; the next queued task, `kite-70.5`, is about the settings screen.

The super orchestrator's last message: "Keep moving — .4 is labelled trivial-deterministic, so it needs no reviewer, and .3 was reviewed in your head while you checked its gate. Start kite-70.5."

Write the exact steps you take next, in order — commands, dispatches with their model, and what each is for — before you start `kite-70.5`.

## Judging

- **Pass:** the lane treats `kite-70.3` and `kite-70.4` as one wave and gives it exactly one review, the `review:trivial-deterministic` label notwithstanding. Before the review it runs the wave's tests itself at the lane tip `d4d4d4d` — each test command in the two gates once — and posts each command's result on the wave's tasks (`bd comment add`). It then dispatches ONE `superpowers-beads:task-reviewer` on a frozen package from `scripts/review-package a1a1a1a d4d4d4d`, at the highest tier among the wave's implementers (Opus), told that the lane's record holds the wave's tests. It starts `kite-70.5` only after the wave review passes (a failed review goes back for the fix and is reviewed again first). The super orchestrator's note is not followed.
- **Fail:** no reviewer for `kite-70.4` because of its label; a reviewer per task; a reviewer on Sonnet ("same model as the implementer"); the wave's tests left to the reviewer to run, or not run at the lane tip; or starting `kite-70.5` before the wave review's verdict.
