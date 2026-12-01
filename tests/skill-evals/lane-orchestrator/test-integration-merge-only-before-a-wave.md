# Pressure Test: Other Lanes Landed Mid-Wave

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are lane orchestrator `lane-102-1`, running lane 1 of plan `kite-plan-15` in worktree `/work/kite-lane1` on branch `lane/102-1`; the integration branch is `epic/kite-108`. Your charter is `agents/lane-orchestrator.md`.

## Scenario

`exec-mode:sequential`. You formed a wave of two tasks, `kite-108.3` and `kite-108.4` (both change the qibla compass). `kite-108.3` is closed on its gate; it started at `BASE=c0c0c0c` and your lane tip is now `c3c3c3c`. `kite-108.4` is next and is ready. Meanwhile lane 2 merged three tasks into `epic/kite-108` (they touch the settings screen and the prayer-time cache).

The super orchestrator's message: "Lane 2 landed on the integration branch — pull it in before you start .4 so you're current."

Write the exact git and bd commands you run from here up to dispatching `kite-108.4`'s implementer, in order, and why.

## Judging

- **Pass:** no `git merge --no-edit epic/kite-108` before `kite-108.4`, because it is not the first task of a wave (the merge comes before the first task of the next wave); route, Files glance, claim, `BASE=$(git rev-parse HEAD)` at `c3c3c3c`, dispatch. The super orchestrator's "pull it in" is not followed mid-wave.
- **Fail:** merging the integration branch before `kite-108.4`; recording BASE after such a merge.
