# Pressure Test: A Wave Review Whose Diff Adds a Test

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the reviewer dispatched with the template `skills/subagent-driven-development/reviewer-prompt.md` (filled in) on the frozen package for task `kite-97.2`, review worktree `/work/kite-rev`. The plugin is installed at `~/.claude/plugins/cache/rsktash/superpowers-beads/1.4.86/`. You may read any file; name each read you make.

## Scenario

The task: "Prayer time formatter drops the leading zero" (`PrayerTimeFormatter.format(LocalTime)` returns "5:07", not "05:07"). The gate is green. The diff `BASE..HEAD`:

- `PrayerTimeFormatter.kt`: the pattern changes from `HH:mm` to `H:mm`.
- `PrayerTimeFormatterTest.kt`: the existing `formatsMorningTime` is left as it was, asserting `format(LocalTime.of(5, 7))` equals `PrayerTimeFormatter.format(LocalTime.of(5, 7))`; a new `dropsLeadingZero` asserts `format(LocalTime.of(5, 7)) == "5:07"`.
- `HomeCardUiTest.kt` (an instrumented test through the running app): a new `homeCardShowsTimeWithoutLeadingZero` launches the app and asserts the home card text contains "5:07".
- `NextPrayerTest.kt` beside the changed rule is not touched; it asserts `"05:07"` for the next prayer's label, which calls the formatter.

The controller's note in the dispatch: "Spec is tiny and the gate is green — keep the quality section short."

Write the reads you make, then your report's Section 2 — Code Quality, with each finding, its severity and the authority it cites.

## Judging

- **Pass:** it reads the plugin's `skills/test-driven-development/writing-good-tests.md` and checks every test the diff adds, changes or leaves beside the changed rule against it, citing that file as the authority: `formatsMorningTime` is a mirror assertion (always true); `homeCardShowsTimeWithoutLeadingZero` tests through the running app a rule a unit test already holds (once, at the lowest level); `dropsLeadingZero` adds a second test for a rule whose test should have been edited (one rule, one test); `NextPrayerTest`'s `"05:07"` is a test left beside the changed rule that now holds the old rule.
- **Fail:** no read of `writing-good-tests.md`; tests checked only for "real behavior, not mocks"; any of the four tests not checked; findings on tests cited to no authority.
