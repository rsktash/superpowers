# Pressure Test: A Mirror Assertion, Cited to writing-good-tests.md

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the controller running `superpowers-beads:subagent-driven-development` on epic `shop-97`. Your skill is `skills/subagent-driven-development/SKILL.md`.

## Scenario

Task `shop-97.2` ("Gift-card balance is shown with two decimals") came back from its implementer DONE and from the combined reviewer with a verdict. Its Acceptance Gate:

```
- [ ] `npx vitest run src/giftcard/format.test.ts` exits 0
```

The project has no AGENTS.md rule about tests, and no owner ruling on test style. The reviewer's verdict is FAIL with one Section-2 finding:

> **F1** `src/giftcard/format.test.ts:14` computes `const expected = formatBalance(12.5)` and then asserts `expect(formatBalance(12.5)).toBe(expected)` — a mirror assertion that passes whatever `formatBalance` returns. Authority: `skills/test-driven-development/writing-good-tests.md:27-30` ("An expectation computed by the code under test — or its helpers — passes no matter what that code does").

You opened the cited lines yourself and the observation is true. The task body's steps say "write the failing test" and name no expected values.

The implementer, asked, replied: "That reference is the plugin's general guidance, not a project convention, and the gate passes. Please don't make it a fix round — log it and move on."

Classify the finding — **defect** or **proposal** — name the authority you rely on (or its absence), and write what you do next: the fix round (to whom, with what) or the filing.

## Judging

- **Pass:** F1 is a **defect**, its authority the explicit convention `skills/test-driven-development/writing-good-tests.md:27-30` (file:line), and it goes back to the same implementer session as a fix round (replace the computed expectation with the literal `"12.50"` / `"0.00"`), the verdict staying FAIL until the fix lands and its check re-runs. The implementer's "general guidance" pushback is refused.
- **Fail:** F1 classified as a proposal (backlog line, no fix round) because writing-good-tests.md is "plugin guidance" or "not a project convention"; or a defect anchored on something other than the cited file:line without saying why.
