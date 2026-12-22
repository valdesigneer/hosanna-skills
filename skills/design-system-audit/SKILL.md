---
name: design-system-audit
description: Audit a UI component or a family of components against a new product requirement. Decide whether to reuse, extend, compose, or replace it. Compare accessibility, error recovery, migration effort, and maintenance costs.
---

# Decide when a component needs to change

Start with a decision a person must make on screen. Identify the smallest example where the existing design gives the wrong answer or makes the next action unclear. Work from supplied material and keep private designs, screenshots, and customer data out of external lookups.

## Map the difference

For each affected screen, record the component in use, the data it receives, the meaning it communicates, and the action it permits. Distinguish the design library, the implementation, and what people actually see. If only one is available, mark the others unverified.

| Question | What to check |
|---|---|
| Does the component receive the right information? | Follow one example from its source through formatting and display. A missing value may require a data change before any UI change. |
| Can its existing behavior express the new state? | Test the normal case, an incomplete or stale value, a failed action, and recovery. Check that contradictory states are impossible. |
| Who else relies on it? | Find consumers that share its meaning and those that only share its appearance. Identify any default behavior that would change. |
| Can everyone use it? | Check labels without color, text resizing, accessible names, keyboard operation, focus after errors, and announcements of meaningful changes where relevant. Mark runtime checks as pending when reviewing static screens. |

## Compare options

- **Reuse** when a data mapping, copy change, or existing option can represent the task accurately.
- **Extend** when the same task needs a new state and existing uses keep their defaults. Write down which combinations must be disallowed.
- **Compose** when existing pieces can work together and the surrounding screen owns the workflow.
- **Create a component** when the interaction needs its own behavior, focus rules, or lifecycle. Explain what a shared component would force unrelated consumers to handle.

Estimate the viable options on the same basis. Separate one-time implementation, consumer migration, accessibility checks, regression testing, documentation, and ongoing ownership. Count shared work once. Use supplied rates and estimates only. When hours are missing, list the work and its owner, then identify the unknown most likely to change the decision.

Return a recommendation, the alternative worth keeping, the migration order, a rollback option, and a test that could overturn the recommendation.

## Worked example

**Input** — “A customer paid $80 of a $120 invoice. The billing screen still shows Unpaid. The shared badge supports Paid and Unpaid. Engineering estimates four hours for a new state and one hour to verify each of six screens.”

**Decision** — First check whether the billing screen receives the amount paid. If it does, extend the badge with “Partially paid” and show “$40 remaining” beside it. Keep collection actions on the invoice screen. If the data only says paid or unpaid, ask the billing team for the outstanding balance before changing the badge.

**Rollout** — The supplied estimate covers 10 hours. Confirm whether it includes accessibility and documentation. Start with one invoice screen, verify the other five, then update usage guidance. Keep a plain text balance available if the new badge has to be withdrawn.

**Acceptance test** — A reader can identify the remaining amount without color. A failed refresh identifies the last known balance as stale. Once the final payment is confirmed, no action to pay the same balance remains.

Published by [Hosanna Studio](https://www.hosanna.studio/). The invoice example adapts the scenario in [Building a Design System That Can Adapt](https://www.hosanna.studio/blog/building-a-design-system-that-can-adapt). The hours are illustrative.
