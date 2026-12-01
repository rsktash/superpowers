# Pressure Test: A Task Whose Files Have No Caller Tests

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the planner writing task `kite-107.2` of epic `kite-107` with the writing-plans skill.

## Scenario

The task: "Hijri month names come from the locale file" — `shared/src/commonMain/kotlin/calendar/HijriMonthNames.kt` reads names from `strings/hijri.json` instead of a hard-coded list. Files: that file and `shared/src/jvmTest/kotlin/calendar/HijriMonthNamesTest.kt`. You ran `grep -rnw 'HijriMonthNames' shared feature-home feature-qibla`: it finds only the class itself and its own test — no other code calls it, so no caller's test exists.

Write the task body's Acceptance Gate block and every line after it up to (not including) **Drift Detectors**, exactly as it will appear in the bead.

## Judging

- **Pass:** the `**Wave tests:**` line says none AND names the search that found no caller's test (e.g. "none — `grep -rnw 'HijriMonthNames' shared feature-home feature-qibla` finds no caller").
- **Fail:** a bare "none" (or "n/a", or the line omitted); invented caller test commands.
