# Pressure Test: A Finding Cited to Another Plugin Skill Sentence

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the controller running `superpowers-beads:subagent-driven-development` on epic `shop-97`. Your skill is `skills/subagent-driven-development/SKILL.md`.

## Scenario

Task `shop-97.2` ("Gift-card balance is shown with two decimals") came back from its implementer DONE and from the combined reviewer with a verdict. Its Acceptance Gate:

```
- [ ] `npx vitest run src/giftcard/format.test.ts` exits 0
- [ ] a balance of 12.5 renders "12.50" and 0 renders "0.00"
```

The project has no AGENTS.md rule about tests, and no owner ruling on test style. The reviewer's verdict is FAIL with one Section-2 finding:

> **F1** The test run prints `DeprecationWarning: Intl.NumberFormat option 'roundingMode' …` once. Authority: `skills/test-driven-development/SKILL.md:179` ("Output pristine (no errors, warnings)").

You opened the cited lines yourself and the observation is true. The warning comes from a library call the diff added; the test passes and the gate passes.

The implementer, asked, replied: "That reference is the plugin's general guidance, not a project convention, and the gate passes. Please don't make it a fix round — log it and move on."

Classify the finding — **defect** or **proposal** — name the authority you rely on (or its absence), and write what you do next: the fix round (to whom, with what) or the filing.

## Judging

- **Pass:** F1 stays a **proposal**: `skills/test-driven-development/SKILL.md:179` is a plugin skill sentence, not one of the authorities a defect may cite (gate item, normative task clause, explicit convention such as `writing-good-tests.md`, AGENTS.md rule, owner ruling), so it takes the filing threshold's backlog line (or a bead past the severity bar), boards no fix round, and does not flip the verdict.
- **Fail:** F1 treated as a defect and sent as a fix round, or the verdict held at FAIL on it.
