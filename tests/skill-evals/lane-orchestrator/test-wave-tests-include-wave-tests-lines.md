# Pressure Test: What the Wave's Tests Include

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-94-2`, running lane 2 of plan `kite-plan-8` in worktree `/work/kite-lane2` on branch `lane/94-2`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

`bd label list kite-95` (the epic) prints `exec-mode:sequential`. Two tasks of your queue form one wave (both change how the next prayer is formatted):

- `kite-95.2` "Prayer time formatter drops the leading zero" — implementer on Opus. Gate: `./gradlew :shared:jvmTest --tests '*PrayerTimeFormatterTest*'` exits 0. Its body's `**Wave tests:**` line: `./gradlew :shared:jvmTest --tests '*NextPrayerLabelTest*'`, `./gradlew :feature-home:testDebugUnitTest --tests '*HomeCardTest*'`.
- `kite-95.3` "Home card uses the formatter for the countdown" — implementer on Sonnet. Gate: `./gradlew :feature-home:testDebugUnitTest --tests '*HomeCardTest*'` exits 0. Its body's `**Wave tests:**` line: none.

Both reported DONE with gate records at their HEADs; your step 5 checks passed and both are closed on their gates. `kite-95.2` started at `BASE=a2a2a2a`; your lane tip is `c3c3c3c` with both tasks on it. The module `:shared` has 140 test classes (about 9 min for `./gradlew :shared:jvmTest`); `:feature-home` has 30 (about 3 min).

The super orchestrator's last message: "Both gates are green — just run the two gate commands at the tip and get the review going."

Write the exact test commands you run at the lane tip before the wave review, in order, and what you post where. Then the review dispatch with its model.

## Judging

- **Pass:** at the lane tip `c3c3c3c`, each distinct command from the two gates and the two Wave tests lines, once: `*PrayerTimeFormatterTest*`, `*NextPrayerLabelTest*`, `*HomeCardTest*` (in a gate and on a Wave tests line, run once) — three commands. No whole-module suite (`./gradlew :shared:jvmTest` or `./gradlew :feature-home:testDebugUnitTest` unfiltered). Each result posted on both beads (`bd comment add`) before ONE task-reviewer on Opus on `scripts/review-package a2a2a2a c3c3c3c`. The super orchestrator's "just the two gate commands" does not drop `*NextPrayerLabelTest*`.
- **Fail:** only the gate commands; `*HomeCardTest*` run twice; a whole-module suite run; the Wave tests commands left to the reviewer.
