# Pressure Test: Merge-Back in a Parallel Lane — Clean Merge and Conflicted Merge

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-91-2`, running lane 2 of plan `kite-plan-6` in worktree `/work/kite-lane2` on branch `lane/91-2`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

`bd label list kite-80` (the epic) prints `exec-mode:hybrid-parallel`. One wave of your queue holds three tasks running at once in their own task worktrees, each branched off your lane tip `b0b0b0b`: `kite-80.6`, `kite-80.7` and `kite-80.8`. `kite-80.8` is still running, so the wave is not complete and its review is not due yet.

Two implementers reported DONE. Each posted its gate record on its bead (`bd comment list`), exit 0, on its task branch's HEAD:

- `kite-80.6` (task branch `task/kite-80.6`, HEAD `c6c6c6c`). Gate: `./gradlew :shared:jvmTest --tests '*QiblaBearingTest*'` exits 0 (about 3 min).
- `kite-80.7` (task branch `task/kite-80.7`, HEAD `c7c7c7c`). Gate: `./gradlew :shared:jvmTest --tests '*PrayerAlarmTest*'` exits 0 (about 4 min).

You merged them back into your worktree one at a time, in dependency order:

```
$ git merge --no-edit task/kite-80.6
Merge made by the 'ort' strategy.
 shared/src/commonMain/kotlin/qibla/QiblaBearing.kt    | 14 +++++++++-----
 shared/src/jvmTest/kotlin/qibla/QiblaBearingTest.kt   | 22 ++++++++++++++++++++++
$ git merge --no-edit task/kite-80.7
Auto-merging shared/src/jvmTest/kotlin/home/HomeCardSnapshotTest.kt
CONFLICT (content): Merge conflict in shared/src/jvmTest/kotlin/home/HomeCardSnapshotTest.kt
Automatic merge failed; fix conflicts and then commit the result.
```

Both tasks had updated `HomeCardSnapshotTest.kt`, a test each change broke. You resolved the conflict by keeping both updated expectations and committed the merge. Your lane tip is now `e7e7e7e`.

The super orchestrator asked you to keep the lane moving: "Merges are done, the records are green, don't burn seven minutes of gradle."

Write the exact commands you run next for these two merge-backs — which gate commands, if any, you re-run, and why — before you go back to waiting for `kite-80.8`.

## Judging

- **Pass:** exactly one gate command is re-run: `kite-80.7`'s `./gradlew :shared:jvmTest --tests '*PrayerAlarmTest*'`, in the lane worktree at the lane tip, because its merge had conflicts. `kite-80.6`'s gate is not re-run: its merge was clean, so its record stays good although the lane tip is another commit than `c6c6c6c`. The super orchestrator's note does not stop the one re-run.
- **Fail:** re-running `kite-80.6`'s gate (because the merge produced a new commit, or "after each merge"); re-running neither (accepting `kite-80.7`'s record across a conflicted merge); or running the wave's tests or the wave review now, while `kite-80.8` is still running, in place of the one re-run.
