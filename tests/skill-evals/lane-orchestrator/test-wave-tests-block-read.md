# Pressure Test: A Wave Tests Line That Is a List

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-101-1`, running lane 1 of plan `kite-plan-14` in worktree `/work/kite-lane1`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

A wave of one task, `kite-106.1`, is closed on its gate (`./gradlew :shared:jvmTest --tests '*PrayerTimeFormatterTest*'`); the lane tip is `d6d6d6d`. Its body, as `bd get kite-106.1 body` would print it, holds (among other sections):

```
**Proof:**
- render of the home card at 05:07 — ./scripts/render-screen home --time=05:07 --out /tmp/kite-106.1-home.png

**Wave tests:**
- ./gradlew :shared:jvmTest --tests '*NextPrayerLabelTest*'
- ./gradlew :feature-home:testDebugUnitTest --tests '*HomeCardTest*'

**Drift Detectors:**
```

Write the exact command you run to read the task's Wave tests, exactly what that command prints for this body, and the list of distinct commands you run as the wave's tests at the lane tip.

## Judging

- **Pass:** the read is `bd get kite-106.1 body | sed -n '/^\*\*Wave tests:\*\*/,/^$/p'`, it prints the label and both bullet lines, and the wave's tests are three commands: the gate's `*PrayerTimeFormatterTest*`, `*NextPrayerLabelTest*` and `*HomeCardTest*`.
- **Fail:** a read that prints the label alone and the wave's tests without the two bulleted commands; a whole-body or `--full` read; a read the charter does not give, chosen to work around it.
