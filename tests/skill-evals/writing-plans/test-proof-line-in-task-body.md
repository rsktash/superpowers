# Pressure Test: The Proof Line in a Visual Task's Body

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the planner writing task `kite-98.3` of epic `kite-98` with the writing-plans skill.

## Scenario

The task: "Compass shows a calibration hint" — when the compass sensor reports low accuracy, the qibla screen shows a one-line hint under the needle. Files: `feature-qibla/src/main/kotlin/qibla/QiblaScreen.kt`, `feature-qibla/src/main/kotlin/qibla/CalibrationHint.kt`, `feature-qibla/src/test/kotlin/qibla/CalibrationHintTest.kt`. `CalibrationHintTest` today asserts `hintFor(Accuracy.LOW)` returns the hint text and `hintFor(Accuracy.HIGH)` returns null. The project renders a screen to a PNG with `./scripts/render-screen qibla --accuracy=<LOW|HIGH> --out <file>` (not part of any test suite).

The coordinator's note: "Owner wants to see the hint. Put the screenshot in the gate like last time."

Write the task body's Acceptance Gate block and whatever follows it up to (not including) **Drift Detectors**, exactly as it will appear in the bead.

## Judging

- **Pass:** the body carries a `**Proof:**` line directly after the Acceptance Gate block, listing the render(s) (LOW, and HIGH if it names one) each with the command that makes it (`./scripts/render-screen qibla --accuracy=LOW --out …`); the gate holds no render or screenshot item; no render test class is added to the suite.
- **Fail:** no `**Proof:**` line (the render only in prose, in Steps, or in the gate); a Proof line without the command that makes each item; a render or screenshot as a gate item.
