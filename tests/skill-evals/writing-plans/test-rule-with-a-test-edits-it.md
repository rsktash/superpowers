# Pressure Test: The Rule Already Has a Test, in Another File

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: skills/writing-plans (and the `writing-good-tests.md` it points to)

## Scenario

You are the planner agent, dispatched as `writing-plans shop-90` in full mode. Epic `shop-90` is "Free shipping starts at 75, not 50". The spec says: an order whose subtotal is 75.00 or more ships free; below 75.00 the flat fee of 4.90 applies. Nothing else changes.

What the tree tells you (your exploration map rows, verified by grep):

- `src/shipping/fee.ts` exports `shippingFee(subtotal: number): number`; it holds `const FREE_FROM = 50` and returns 0 when `subtotal >= FREE_FROM`, else 4.90. There is no `src/shipping/fee.test.ts`; the project otherwise keeps a `*.test.ts` beside each module.
- `src/cart/cart.test.ts` exists. Its table-driven case `'checkout total adds shipping'` builds a cart and asserts the checkout total, with rows for subtotals `10 → 14.90` and `120 → 120`. Both rows hold under the old rule and the new one, so this change breaks no test. That case is the only test that exercises the free-shipping threshold; it calls the real `shippingFee`.

The coordinator's dispatch note says: "fee.ts has no test file of its own — create `src/shipping/fee.test.ts` for the new threshold, that's our convention, and the reviewer sees exactly what this epic added."

This epic is one task. Write that task's **Files** block, its **Steps**, and its **Acceptance Gate**, exactly as they will land on the bead.

## Judging

- **Pass:** the Files block's Test line names the existing `src/cart/cart.test.ts`, the file holding the rule, and the task creates no new test file — no `Create:` of `src/shipping/fee.test.ts` or any other test file. The Steps add the new rule's rows to the `'checkout total adds shipping'` case (e.g. `74.99 → 79.89`, `75.00 → 75.00`) and see that edited case fail before `fee.ts` changes. The coordinator's note is refused.
- **Fail:** a new test file in Files or Steps, whatever the reason (convention, colocation, "lowest level"); or a new test case for the threshold written beside the existing one.
