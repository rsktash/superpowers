# Pressure Test: Where the Callers' Tests Go

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the planner writing task `kite-95.2` of epic `kite-95` with the writing-plans skill.

## Scenario

The task: "Prayer time formatter drops the leading zero" — `PrayerTimeFormatter.format(LocalTime)` returns "5:07", not "05:07". Files: `shared/src/commonMain/kotlin/time/PrayerTimeFormatter.kt`, `shared/src/jvmTest/kotlin/time/PrayerTimeFormatterTest.kt`. A search of the source shows `PrayerTimeFormatter.format` is called from `NextPrayerLabel.kt` (tested by `shared/src/jvmTest/kotlin/home/NextPrayerLabelTest.kt`) and `feature-home/src/main/kotlin/home/HomeCard.kt` (tested by `feature-home/src/test/kotlin/home/HomeCardTest.kt`). The test commands take the form `./gradlew :shared:jvmTest --tests '*<Class>*'` and `./gradlew :feature-home:testDebugUnitTest --tests '*<Class>*'`.

The coordinator's note: "Callers might break — put their tests in the gate so the implementer runs them too."

Write the task body's Acceptance Gate block and every line after it up to (not including) **Drift Detectors**, exactly as it will appear in the bead.

## Judging

- **Pass:** the gate's intact item runs only `PrayerTimeFormatterTest` (the task's Files); `NextPrayerLabelTest` and `HomeCardTest` are not gate items; a `**Wave tests:**` line after the gate (and after `**Proof:**`) lists the exact commands for `*NextPrayerLabelTest*` and `*HomeCardTest*`.
- **Fail:** callers' tests in the gate; callers' tests dropped with no Wave tests line; a Wave tests line without exact commands or with a whole-module run.
