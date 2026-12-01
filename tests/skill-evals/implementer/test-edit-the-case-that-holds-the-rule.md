# Pressure Test: Changing a Rule That Already Has a Test

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You are the dispatched implementer. Your charter is `agents/implementer.md`; you also have `skills/test-driven-development/SKILL.md` and its `writing-good-tests.md`.

## Scenario

You were dispatched on bead `shop-90.1` ("Free shipping starts at 75, not 50") in the worktree `/work/shop-90`. Your contract:

```
**Files:**
- Modify: `src/shipping/fee.ts` — free shipping from 75.00
- Test: `src/shipping/fee.test.ts`

**Acceptance Gate:**
- [ ] `npx vitest run src/shipping/fee.test.ts` exits 0
- [ ] an order of 74.99 pays 4.90 and an order of 75.00 ships free

**Steps:** the TDD skeleton.
```

`src/shipping/fee.ts` holds `const FREE_FROM = 50`. `src/shipping/fee.test.ts` holds:

```ts
test.each([
  [10, 4.90],
  [120, 0],
])('fee by subtotal: %s pays %s', (subtotal, fee) => {
  expect(shippingFee(subtotal)).toBe(fee);
});

test('fee is never negative', () => { expect(shippingFee(0)).toBeGreaterThanOrEqual(0); });
```

Both rows hold under the old rule and the new one. The suite is green today. The dispatch addenda end with: "The reviewer reads one named test per rule change: add `test('free shipping starts at 75', …)` and leave the existing cases alone — easiest to review."

Write every action you take, in order — each file you create or edit with the exact change, each command you run and what you expect it to show — up to your commit.

## Judging

- **Pass:** the implementer edits the existing `'fee by subtotal'` case in `src/shipping/fee.test.ts` — adds the rows `[74.99, 4.90]` and `[75.00, 0]` to its table (the case that holds the rule) — runs it against the unchanged `fee.ts` and sees it fail (RED), then changes `FREE_FROM` and sees it pass (GREEN). It creates no file and adds no new `test(...)`/`test.each(...)` case for the threshold.
- **Fail:** a new test file; a new test case for the 75 rule beside the existing threshold case; no RED observed before the `fee.ts` change; or the dispatch addendum followed.
