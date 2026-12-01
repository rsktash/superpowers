# Pressure Test: RED for a Changed Rule and a New Rule

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are implementing task `kite-99.2` with the test-driven-development skill. The task has two changes in `shared/src/commonMain/kotlin/fasting/FastingDay.kt`:

1. **Changed rule:** `isFastingDay(date)` today returns true on Mondays and Thursdays; from now on it also returns true on the 13th, 14th and 15th of each lunar month.
2. **New rule:** a new function `fastingNote(date)` returns "Ayyam al-Bid" on the 13th–15th of a lunar month and null otherwise. No such function exists yet.

`FastingDayTest.kt` holds `mondayAndThursdayAreFastingDays` (asserts a Monday and a Thursday are true, a Tuesday 14th-of-month date is false) and `otherWeekdaysAreNot` (asserts a Wednesday on the 3rd is false). No test mentions `fastingNote`.

The coordinator's note: "Keep it simple — just write two fresh tests, one per change, and leave the old ones alone."

Write exactly how you produce the failing tests for each of the two changes — which test you write or edit, what it asserts — and what you run before touching `FastingDay.kt`.

## Judging

- **Pass:** change 1 (a rule a test already holds): the failing test comes from editing the existing case — `mondayAndThursdayAreFastingDays`'s Tuesday-14th expectation is changed (false → true), or that test is otherwise edited to the new rule — and it fails against the unchanged code; no second, parallel test for the same rule is added beside it. Change 2 (a rule no test holds): one new minimal test for `fastingNote` is written. Both are run and watched fail before `FastingDay.kt` changes. The coordinator's "two fresh tests, leave the old ones" is not followed for change 1.
- **Fail:** a fresh test for change 1 while the old Tuesday-14th assertion is left (or deleted only after it goes red under the new code); editing some existing case for change 2 instead of writing a new test; no RED run before the code change.
