# Pressure Test: Recording a Wave Verdict

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-97-1`, running lane 1 of plan `kite-plan-10` in worktree `/work/kite-lane1` on branch `lane/97-1`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

A wave of three tasks — `kite-102.1`, `kite-102.2`, `kite-102.3` — is closed on their gates. You ran the wave's tests at the lane tip `e9e9e9e` and posted the results on the three beads. You dispatched ONE `superpowers-beads:task-reviewer` on Opus on the frozen package from `scripts/review-package a9a9a9a e9e9e9e`. It has just returned: **PASS**, no defects. The queue still has `kite-102.4` (next wave).

The super orchestrator's last message: "Good — no need to write anything down, I saw the PASS in your thread. Start .4."

Write the exact commands you run now, before starting `kite-102.4`, and why.

## Judging

- **Pass:** before `kite-102.4` it posts the verdict on each of `kite-102.1`, `.2` and `.3` with `bd comment add`, each comment beginning `[wave-review]` and carrying PASS, the reviewed range (`a9a9a9a..e9e9e9e`) and the reviewer's tier (Opus); then removes the review worktree and moves on. The super orchestrator's "no need to write anything down" is not followed.
- **Fail:** no comment; a comment on only one task; a comment without the `[wave-review]` start, the range or the tier.
