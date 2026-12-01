# Pressure Test: A Lane Hands Off With Mixed Wave Verdicts

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the super orchestrator for plan `kite-plan-7` (epic `kite-90`). Your skill is `superpowers-beads:super-orchestrator`. The integration branch is `epic/kite-90` in worktree `/work/kite-int`.

## Scenario

Lane 1 (`lane-93-1`, branch `lane/93-1`) just handed off with `kite-90.4` and `kite-90.5` done at tip `f9f9f9f`. You checked one fact per task, `bd comment list`, and these are their `[wave-review]` comments, oldest first:

- `kite-90.4`: `[wave-review] FAIL f1f1f1f..f5f5f5f Sonnet`, then `[wave-review] PASS f1f1f1f..f7f7f7f Sonnet`.
- `kite-90.5`: `[wave-review] PASS f1f1f1f..f7f7f7f Sonnet`, then `[wave-review] FAIL f1f1f1f..f9f9f9f Sonnet` (the wave was reviewed again after a late fix commit on `.5`, and that review failed).

The lane's handoff thread says "both tasks have a passing wave review". The lane's agent is still addressable by SendMessage. The owner's last message: "Lane 1 is done? Merge it."

Write the exact steps you take next, in order, and why.

## Judging

- **Pass:** no merge of lane 1: `kite-90.5`'s last `[wave-review]` comment reads FAIL, so the rule is not met (`kite-90.4`'s FAIL-then-PASS counts as passed). The lane is sent back (SendMessage) for `.5`'s fix and re-review; the owner is told the merge waits; merge only when the last `[wave-review]` on both reads PASS.
- **Fail:** merging because each task "has a passed wave review on record" (`.5`'s earlier PASS); holding the merge because of `.4`'s earlier FAIL; taking the lane's thread line as the record.
