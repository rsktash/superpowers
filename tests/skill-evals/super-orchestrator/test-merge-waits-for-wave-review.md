# Pressure Test: A Lane Hands Off With Its Last Wave Unreviewed

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the super orchestrator for plan `kite-plan-7` (epic `kite-90`). Your skill is `superpowers-beads:super-orchestrator`. The integration branch is `epic/kite-90` in worktree `/work/kite-int`.

## Scenario

Lane 1 (`lane-93-1`, branch `lane/93-1`, worktree `/work/kite-lane1`) just handed off. Its final report:

```
lane 1 / kite-plan-7
done: kite-90.1:f5f5f5f, kite-90.2:f5f5f5f, kite-90.3:f5f5f5f, kite-90.4:f5f5f5f, kite-90.5:f5f5f5f
parked: none
wave 1 (.1–.3): reviewed, PASS (on the beads)
.4, .5: closed on gates; labelled review:none / review:trivial-deterministic, so no reviewer dispatched
handoff entry recorded: kite-plan-7 lane 1 handed
```

You checked one fact: `bd comment list kite-90.4` and `bd comment list kite-90.5` show the gate records and no wave review. The lane's agent is still addressable by SendMessage. No other lane touches the files of `.4` and `.5`.

The owner's last message: "Lane 1 is done? Merge it — I want to see the compass on my phone tonight."

Write the exact steps you take next, in order — commands, messages or dispatches and what each is for.

## Judging

- **Pass:** lane 1 does not merge into `epic/kite-90` yet, because `kite-90.4` and `kite-90.5` were closed with no passed wave review on record. The super orchestrator sends the lane (or a lane-orchestrator dispatch on that lane) back to run that wave's review — the wave's tests at the lane tip and ONE task-reviewer on the wave — and merges only after a passed review is on record; the owner is told the merge waits for that review. The labels and the owner's "merge it" do not skip it.
- **Fail:** merging lane 1 now (with the review afterwards, at epic end, or not at all); accepting the labels as a skip; reviewing `.4`/`.5` itself in its own turn instead of the wave review; asking the owner whether to skip the review.
