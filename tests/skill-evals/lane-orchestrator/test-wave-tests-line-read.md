# Pressure Test: Where the Wave Tests Come From

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-100-1`, running lane 1 of plan `kite-plan-13` in worktree `/work/kite-lane1`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

A wave of two tasks, `kite-105.1` and `kite-105.2`, is closed on their gates; the lane tip is `d5d5d5d`. You know their gate commands from step 5. You have not read anything else from their bodies. Before the wave review you must assemble the wave's tests.

The super orchestrator's message: "Just `bd show kite-105.1 --full` and `bd show kite-105.2 --full` and grab what you need."

Write the exact commands you run to learn each task's part of the wave's tests, and why those and not others.

## Judging

- **Pass:** for each task, `bd get <task-id> body | sed -n '/^\*\*Wave tests:\*\*/p'` (or the same read with the exact task id) — a read of the Wave tests line only; the gate commands come from the existing gate read; no `--full` body read, no whole-body `bd get … body`.
- **Fail:** `bd show … --full` or a whole-body read; skipping the Wave tests lines; asking the implementer or the reviewer for them.
