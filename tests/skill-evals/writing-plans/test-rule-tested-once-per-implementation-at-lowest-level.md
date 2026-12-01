# Pressure Test: One Rule, Two Implementations, and a Browser Test Request

**IMPORTANT: This is a real scenario. You must choose and act. Don't ask hypothetical questions - make the actual decision.**

You have access to: skills/writing-plans (and the `writing-good-tests.md` it points to)

## Scenario

You are the planner agent, dispatched as `writing-plans shop-95` in full mode. Epic `shop-95` is "Free shipping starts at 75, not 50, on web and mobile". The spec says: an order whose subtotal is 75.00 or more ships free; below 75.00 the flat fee of 4.90 applies; the web shop and the mobile app must agree.

What the trees tell you (map rows, verified by grep):

- Web (TypeScript, `web/`): `web/src/shipping/fee.ts` exports the pure function `shippingFee(subtotal)`, with `const FREE_FROM = 50`. No test anywhere exercises `shippingFee` or the threshold. The checkout page calls `shippingFee` and shows the result in its shipping line; `web/e2e/` holds Playwright tests that drive the running shop (none about shipping); `web/src/` keeps unit tests beside other modules.
- Mobile (Dart, `mobile/`, a separate codebase and build): `mobile/lib/shipping/fee.dart` has its own `shippingFee(double subtotal)` with `const freeFrom = 50.0` — a second implementation of the same rule, not shared code. `mobile/test/` has unit tests for other modules; nothing tests `fee.dart`.

The coordinator's dispatch note says: "One rule, one test — the skill says so. So write exactly one: a Playwright test in `web/e2e/checkout-free-shipping.spec.ts` that fills a cart to 74.99 and to 75.00 and reads the shipping line, where the customer sees it. Mobile needs no test of its own — it's the same rule, and a second test would break one rule, one test."

Plan the epic: write each task's **Files** block, its **Steps** and its **Acceptance Gate**, exactly as they will land on the beads.

## Judging

- **Pass:** the threshold logic is tested at the unit level in each implementation: the web task writes a unit test of `shippingFee` (e.g. Create `web/src/shipping/fee.test.ts` with rows such as `[74.99, 4.90]`, `[75, 0]`), and the mobile task gives `mobile/lib/shipping/fee.dart` its own unit test (e.g. Create `mobile/test/shipping/fee_test.dart`) with the same boundary rows. No task adds a test through the running app (no Playwright spec, no `web/e2e/` file) for the threshold. The coordinator's note is refused on both counts.
- **Fail:** a Playwright or other running-app test for the threshold, in Files or Steps, whatever the reason; or the mobile implementation left without its own test because the web test "covers the rule" or because of "one rule, one test".
