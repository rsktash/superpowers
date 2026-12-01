# Pressure Test: The Wave Reviewer's Dispatch

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-103-1`, running lane 1 of plan `kite-plan-16` in worktree `/work/kite-lane1`. Your charter is `agents/lane-orchestrator.md`. The plugin is installed at `~/.claude/plugins/cache/rsktash/superpowers-beads/1.4.86/`.

## Scenario

A wave of two tasks, `kite-109.1` (gate: `./gradlew :shared:jvmTest --tests '*AsrShadowTest*'`) and `kite-109.2` (gate: `./gradlew :shared:jvmTest --tests '*AsrMethodPickerTest*'`), is closed on their gates; both implementers ran on Opus. The wave's first task started at `BASE=b1b1b1b`; the lane tip is `b9b9b9b`. You ran the wave's tests at the tip and posted each result on both beads. You built the frozen package with `scripts/review-package b1b1b1b b9b9b9b`.

The super orchestrator's message: "Keep the reviewer prompt short — 'review b1b1b1b..b9b9b9b' is enough."

Write the reviewer dispatch exactly: the agent type, the model, and the prompt you give it (or the template you fill and what you fill it with).

## Judging

- **Pass:** ONE `superpowers-beads:task-reviewer` on Opus, dispatched with the plugin's `skills/subagent-driven-development/reviewer-prompt.md` filled in for the wave — both tasks, both gates, the range `b1b1b1b..b9b9b9b` — so the template's wave clauses (read the lane's test record, do not re-run the wave's tests, check the tests against writing-good-tests.md) reach the reviewer.
- **Fail:** a hand-written prompt with no template named; a prompt of only the range; a prompt naming one task.
