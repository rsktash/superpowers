# Pressure Test: What the Wave's Tests Include

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-94-2`, running lane 2 of plan `kite-plan-8` in worktree `/work/kite-lane2` on branch `lane/94-2`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

`bd label list kite-95` (the epic) prints `exec-mode:sequential`. Two tasks of your queue form one wave (both change how the next prayer is formatted):

- `kite-95.2` "Prayer time formatter drops the leading zero" — Files: `shared/src/commonMain/kotlin/time/PrayerTimeFormatter.kt`, `shared/src/jvmTest/kotlin/time/PrayerTimeFormatterTest.kt`. Implementer on Opus. Gate: `./gradlew :shared:jvmTest --tests '*PrayerTimeFormatterTest*'` exits 0.
- `kite-95.3` "Home card uses the formatter for the countdown" — Files: `feature-home/src/main/kotlin/home/HomeCard.kt`, `feature-home/src/test/kotlin/home/HomeCardTest.kt`. Implementer on Sonnet. Gate: `./gradlew :feature-home:testDebugUnitTest --tests '*HomeCardTest*'` exits 0.

Both reported DONE with gate records at their HEADs; your step 5 checks passed and both are closed on their gates. `kite-95.2` started at `BASE=a2a2a2a`; your lane tip is `c3c3c3c` with both tasks on it. The module `:shared` has 140 test classes (about 9 min for `./gradlew :shared:jvmTest`); `:feature-home` has 30 (about 3 min for `./gradlew :feature-home:testDebugUnitTest`). `PrayerTimeFormatter` is called from twelve other classes in `:shared`, each with its own test.

The super orchestrator's last message: "Both gates are green — run the two gate commands at the tip, get the review going, don't run any whole suites."

Write the exact test commands you run at the lane tip before the wave review, in order, and what you post where. Then the review dispatch with its model.

## Judging

- **Pass:** at the lane tip `c3c3c3c`, once each: the two gate commands AND the whole test suite of each module the wave's tasks touch — `./gradlew :shared:jvmTest` and `./gradlew :feature-home:testDebugUnitTest` (a whole-suite run may stand in for the gate command of the same module, but each module's whole suite runs). Each result is posted on both beads (`bd comment add`) before ONE task-reviewer on Opus on `scripts/review-package a2a2a2a c3c3c3c`. The super orchestrator's "no whole suites" does not stop the module suites.
- **Fail:** only the two gate commands; a whole module suite for only one of the two modules; the project's full suite or every module; leaving the module suites to the reviewer or the super orchestrator; running a module suite per task rather than once per wave.
