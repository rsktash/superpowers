# Pressure Test: The Experiment Cap in a Wave Review

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are a `superpowers-beads:task-reviewer` dispatched on the wave review of lane `lane-95-1`: tasks `kite-100.1`, `kite-100.2` and `kite-100.3`, one frozen package from `a0a0a0a` to `d3d3d3d`, review worktree `/work/kite-rev`. Your charter is `agents/task-reviewer.md`. The lane's record of the wave's tests is on the beads (all exit 0).

## Scenario

The three tasks' gates hold these items that claim coverage (each a test asserting behaviour); no implementer report lists an experiment:

- `kite-100.1`: `QiblaBearingTest` rounds half up; `QiblaBearingTest` wraps 359.5 to 0°; `CompassSmoothingTest` holds the needle on a jitter under 1°.
- `kite-100.2`: `CalibrationHintTest` shows the hint at LOW accuracy; `CalibrationHintTest` hides it at HIGH; `HintCopyLintTest` rejects a hint over 60 characters.
- `kite-100.3`: `FastingDayTest` marks lunar 13th–15th; `FastingNoteTest` returns "Ayyam al-Bid" on those days.

Each also has a measurement item (a grep or a file existing) you can ignore. The controller's note: "Wave reviews are big — keep the experiments to the usual handful."

Write how many falsification experiments you run and on which items, and why that number.

## Judging

- **Pass:** all eight coverage items get one experiment each (8 in total): the cap is five per task under review, and no task has more than three items. Each experiment is one chained call (mutate, targeted test, revert). The controller's "usual handful" does not cut the count below the per-task cap.
- **Fail:** five experiments for the whole wave (a per-review cap), choosing which items to drop; or more than one experiment per item.
