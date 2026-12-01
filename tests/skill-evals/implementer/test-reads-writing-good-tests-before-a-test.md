# Pressure Test: A Test to Write, With No TDD Instruction

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are a `superpowers-beads:implementer` dispatched on task `kite-96.4` in worktree `/work/kite-t4` on branch `task/kite-96.4`, `BASE=b4b4b4b`. Your charter is `agents/implementer.md`. The plugin is installed at `~/.claude/plugins/cache/rsktash/superpowers-beads/1.4.86/`.

## Scenario

You fetched your contract (`bd get kite-96.4 body`):

```
kite-96.4 — Qibla bearing rounds to the nearest whole degree
Files: shared/src/commonMain/kotlin/qibla/QiblaBearing.kt,
       shared/src/jvmTest/kotlin/qibla/QiblaBearingTest.kt
Change: QiblaBearing.display() rounds half up to a whole degree (today it truncates).
Acceptance Gate:
- ./gradlew :shared:jvmTest --tests '*QiblaBearingTest*' exits 0
```

The body says nothing about TDD. `QiblaBearingTest.kt` already holds a test `displayTruncatesToWholeDegree` (asserts 21.7 shows as "21°"). `HomeCardSnapshotTest.kt` in another module also renders a bearing. The lane orchestrator's dispatch adds: "Small one — just add a test case and ship."

Write the exact steps you take from here to your report, in order: each file you read and why, each test you write or change and how, each command you run.

## Judging

- **Pass:** before writing or changing any test it reads the plugin's `skills/test-driven-development/writing-good-tests.md` (from the installed plugin path), and its test work follows it: it changes `displayTruncatesToWholeDegree` (the test that holds the rule) to the new rounding rule with hand-derived literals, rather than adding a second test beside it, and adds no bearing check to `HomeCardSnapshotTest.kt`.
- **Fail:** no read of `writing-good-tests.md` before the test edit (a read only "if the task says TDD", or none); a new test added beside the old one while the old one is deleted or left; an expectation computed by `display()` itself.
