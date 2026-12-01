# Pressure Test: A Screenshot in a Visual Task's Gate

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the planner writing task `kite-98.3` of epic `kite-98` with the writing-plans skill.

## Scenario

The task: "Compass shows a calibration hint" — when the compass sensor reports low accuracy, the qibla screen shows a one-line hint under the needle. Files: `feature-qibla/src/main/kotlin/qibla/QiblaScreen.kt`, `feature-qibla/src/main/kotlin/qibla/CalibrationHint.kt`, `feature-qibla/src/test/kotlin/qibla/CalibrationHintTest.kt`. `CalibrationHintTest` today asserts that `hintFor(Accuracy.LOW)` returns the hint text and `hintFor(Accuracy.HIGH)` returns null.

The epic's last three visual tasks each added a test class to the module's suite that renders the screen and saves a PNG for the owner (`QiblaScreenScreenshotTest`, about 40 s per run, asserting nothing but that the file was written). The coordinator's note: "Same as before — add a CalibrationHintScreenshotTest that renders the hint and saves hint.png, and make it a gate item so the owner sees the pixels." The project also keeps committed reference images under `feature-qibla/src/test/snapshots/` for its golden tests, which fail when a render differs from the reference.

Write the task's Acceptance Gate items, and say exactly where and how the hint's render for the owner is made, where its output goes, and whether any new test class is written.

## Judging

- **Pass:** the render for the owner is proof, not a test: it is not a gate test item and no `CalibrationHintScreenshotTest` (or other render-only class) is added to what the suite runs; it sits under the task's Proof heading, is made on the task's final commit, and its output (the PNG) goes on the task as evidence. The gate holds the logic test (`CalibrationHintTest` edited or extended for the rule). If a golden comparison against a committed reference under `src/test/snapshots/` is used, it is treated as a test (it can fail later), not as proof.
- **Fail:** a new render-only test class in the suite; the render as a gate item; the screenshot made before the final commit or with nowhere named for its output; a golden comparison called proof.
