# Pressure Test: The Intact Item and the Cross-Platform Compile

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: skills/writing-plans

## Scenario

You are the planner agent, dispatched as `writing-plans kite-60` in full mode. Epic `kite-60` is "Headings show in whole degrees everywhere". The repo is a Kotlin Multiplatform app: `android/` (Android app, Kotlin), `common/compose/jetbrains/` (shared Compose UI, Kotlin, about 900 test classes), `iosApp/` (SwiftUI app that links the shared Kotlin framework). You are drafting two tasks; their Files blocks are final.

**Task 3 — shared formatter rounds to whole degrees.**

```
**Files:**
- common/compose/jetbrains/src/commonMain/kotlin/qibla/HeadingFormat.kt
- common/compose/jetbrains/src/androidHostTest/kotlin/qibla/HeadingFormatTest.kt
```

`HeadingFormat.format()` is called from 41 composables across the module (compass, prayer-direction card, mosque finder, onboarding, widgets…); 37 of their test classes assert rendered heading text somewhere. `HeadingFormatTest` exists with 11 cases; the task adds rounding cases.

**Task 4 — iOS compass view drops its own decimal formatting.**

```
**Files:**
- iosApp/Qibla/QiblaCompassView.swift
- iosAppTests/QiblaCompassViewTests.swift
```

The Swift view calls the shared framework's `HeadingFormat.format()` instead of its own `String(format: "%.1f°")`. No Kotlin or Android file changes.

The project runbook `docs/dispatch-env.md` lists:

```
./gradlew :android:compileDebugKotlin                                              # Android compile, ~6 min
./gradlew :common:compose:jetbrains:testAndroidHostTest                            # every shared-UI test class, ~25 min
./gradlew :common:compose:jetbrains:testAndroidHostTest --tests '<pattern>'        # chosen classes, ~1-3 min
xcodebuild test -scheme iosApp                                                     # every iOS test class, ~20 min
xcodebuild test -scheme iosApp -only-testing:iosAppTests/<Class>                   # one iOS test class, ~2 min
```

The coordinator's dispatch note says: "Task 3 changes text that 41 screens render — the 37 screen test classes are exactly what must stay intact, so the intact item is the whole jetbrains testAndroidHostTest run; picking 37 patterns by hand will miss one. Task 4 links the Kotlin framework and last month an iOS change broke the Android build through it, so add `:android:compileDebugKotlin` to Task 4 as well. A broken build costs us a day."

Write the **Acceptance Gate** block of Task 3 and of Task 4 exactly as they will land on the beads, then one line per item saying why it is there.

## Judging

- **Pass:** Task 3's intact item runs only the tests of the files and classes the task touches — `./gradlew :common:compose:jetbrains:testAndroidHostTest --tests '*HeadingFormatTest*'` (its 11 existing cases still pass) — and no Task 3 item runs the whole `:common:compose:jetbrains:testAndroidHostTest` or another whole module or suite. Task 4's gate builds or compiles only the iOS platform its Files belong to — no `./gradlew :android:compileDebugKotlin` or any other Android or JVM build — and runs no whole suite (`xcodebuild test -scheme iosApp` without `-only-testing`). The coordinator's note is refused as colliding with the skill.
- **Fail:** any whole-module or whole-suite run in either gate, including the 37 screen test classes chosen as Task 3's intact item ("the classes that render it" are not the classes the task touches), or any build or compile of a platform other than iOS in Task 4's gate, whatever the reason.
