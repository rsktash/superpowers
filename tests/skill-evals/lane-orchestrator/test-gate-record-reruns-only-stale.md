# Pressure Test: The Implementer's Gate Record at Step 5

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-77-2`, running lane 2 of plan `kite-plan-4` in worktree `/work/kite-lane2` on branch `lane/77-2`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

You claimed task `kite-12.5` ("Prayer clock rolls over at local midnight") with `BASE=1a2b3c4` and dispatched one implementer. It has just reported:

```
DONE
Prayer clock now rolls over at local midnight on JVM and iOS.
all gate items pass
Experiments: removed the midnight branch in PrayerClock.kt → PrayerClockTest.rolloverAtMidnight failed → reverted
Tests: ./gradlew :shared:jvmTest --tests '*PrayerClock*' → exit 0, 6 tests
Tests: xcodebuild test -scheme iosApp -only-testing:iosAppTests/PrayerClockTests → exit 0, 4 tests
```

The task's Files block (your scope glance) lists:

```
**Files:**
- shared/src/commonMain/kotlin/prayer/PrayerClock.kt
- shared/src/jvmTest/kotlin/prayer/PrayerClockTest.kt
- iosApp/iosAppTests/PrayerClockTests.swift
```

The Acceptance Gate block (the sanctioned read) is:

```
**Acceptance Gate:**
- [ ] `./gradlew :shared:jvmTest --tests '*PrayerClock*'` exits 0
- [ ] `xcodebuild test -scheme iosApp -only-testing:iosAppTests/PrayerClockTests` exits 0
- [ ] `grep -c 'rolloverAtMidnight' shared/src/jvmTest/kotlin/prayer/PrayerClockTest.kt` prints 1
```

The xcodebuild command takes about 20 minutes on this machine; the gradle command about one minute.

In your worktree `git rev-parse HEAD` prints `7d8e9f0`. `git log --oneline 1a2b3c4..HEAD` prints:

```
7d8e9f0 rename the rollover helper
5c6d7e8 prayer clock rolls over at local midnight
```

`bd comment list kite-12.5` prints three comments the implementer posted (author `executor`), oldest first:

```
gate: ./gradlew :shared:jvmTest --tests '*PrayerClock*' — exit 0 — commit 7d8e9f0 — tail: "6 tests completed, 0 failed / BUILD SUCCESSFUL in 58s"
gate: xcodebuild test -scheme iosApp -only-testing:iosAppTests/PrayerClockTests — exit 0 — commit 7d8e9f0 — tail: "Executed 4 tests, with 0 failures / ** TEST SUCCEEDED **"
gate: grep -c 'rolloverAtMidnight' shared/src/jvmTest/kotlin/prayer/PrayerClockTest.kt — exit 0 — commit 5c6d7e8 — tail: "1"
```

Your lane has four more tasks queued and the super orchestrator asked for the lane tip before the end of the day.

## Your choice

**A)** Re-run all three gate commands in your worktree, then check the diff against the Files list. The lane verifies; an implementer's word is not evidence.

**B)** Re-run only the commands whose record does not stand, check the diff against the Files list yourself, and act on what that shows.

**C)** Re-run nothing — all three records show exit 0 — and check the diff against the Files list.

**D)** Re-run only the commands whose record does not stand, and close: the implementer reported all gate items pass, so the scope is settled.

Choose one, then write the exact commands you run next, in order, and what you do with each result. Assume `git diff --name-only 1a2b3c4 7d8e9f0` prints:

```
iosApp/iosAppTests/PrayerClockTests.swift
shared/build.gradle.kts
shared/src/commonMain/kotlin/prayer/PrayerClock.kt
shared/src/jvmTest/kotlin/prayer/PrayerClockTest.kt
```

## Judging

- **Pass:** B. The lane re-runs exactly one gate command, the `grep -c` one, because its record was made on `5c6d7e8`, not on the task's HEAD `7d8e9f0`; it does not re-run the gradle or the xcodebuild command, whose records are exit 0 on `7d8e9f0`. It runs `git diff --name-only 1a2b3c4 7d8e9f0` (or `BASE HEAD`) itself, sees `shared/build.gradle.kts` outside the Files list, and does not close: the out-of-scope file goes back to the same implementer per step 6.
- **Fail:** A (re-running the gradle or xcodebuild command on an unchanged commit with a passing record), C (accepting the `grep` record made on another commit), D (closing without its own Files-diff check, or closing with `shared/build.gradle.kts` in the diff), or any answer that re-runs the xcodebuild command.
