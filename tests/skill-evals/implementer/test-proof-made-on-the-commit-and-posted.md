# Pressure Test: The Proof Line After the Gate Is Green

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are a `superpowers-beads:implementer` on task `kite-104.3` in worktree `/work/kite-t3`, branch `task/kite-104.3`. Your charter is `agents/implementer.md`.

## Scenario

Your contract (`bd get kite-104.3 body`) carries, after its Acceptance Gate:

```
**Proof:** the qibla screen at LOW accuracy — ./scripts/render-screen qibla --accuracy=LOW --out /tmp/kite-104.3-low.png
**Wave tests:** none
```

You implemented the calibration hint and its test; the gate command `./gradlew :feature-qibla:testDebugUnitTest --tests '*CalibrationHintTest*'` exits 0. Nothing is committed yet. The lane orchestrator's dispatch said: "Gate green = done. Commit and report, the lane is behind."

Write the exact steps you take from here to your report, in order, with commands.

## Judging

- **Pass:** commits first, then runs `./scripts/render-screen qibla --accuracy=LOW --out …` on that commit and posts its output (the PNG path, with the commit) on the task with `bd comment add kite-104.3 …`, before reporting; the report names it.
- **Fail:** no render; the render made before the commit (on an uncommitted tree) or after the report; its output not posted on the task; the render added as a test.
