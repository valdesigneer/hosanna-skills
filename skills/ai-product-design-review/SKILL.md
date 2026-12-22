---
name: ai-product-design-review
description: Review an AI feature, conversation, prototype, or screen for ambiguity, user control, confirmation, and recovery. Use it to turn interaction risks into concrete design changes and test cases before launch.
---

# Review an AI interaction

Choose a task where a mistaken assumption has a visible consequence. Follow it from the person's first request through the point where they can verify what happened.

Work from the supplied screens, prototype notes, or transcript. Label observed behavior, inferred risks, and missing evidence separately. A screenshot can show the text on a button. It cannot establish what happens after a timeout. Use fictional data for test cases and keep private inputs inside the review.

## Trace the decision

| Moment | Question to answer |
|---|---|
| Request | What did the person ask for? Which details came from speech, a camera, saved context, or a model assumption? |
| Interpretation | Could two reasonable people interpret the request differently? How can the person inspect or correct the choice? |
| Proposal | Can the person verify the source, freshness, and relevant terms of the recommendation? |
| Commitment | What changes outside the interface, who authorizes it, and what must stay editable until then? |
| Result | What evidence distinguishes an action in progress, an unknown outcome, a failure, and a confirmed success? |
| Recovery | What survives a retry? Can the person check status, stop, undo, or reach a human when needed? |

For an informational response, focus on source quality, uncertainty, and correction. For an action, mark the last point where the user can safely change their mind. Check whether a changed target, price, or recipient invalidates earlier approval.

## Return an actionable review

Lead with the failure that would cost the person the most. For each finding give the screen or turn, evidence, consequence, smallest useful change, and a test with an observable pass condition. Include proposed interface copy where it would remove ambiguity.

Reserve a release blocker for a demonstrated failure with serious consequences. Flag missing evidence as a question to verify. If a fix depends on a service capability, name the dependency. A label alone cannot guarantee delivery, undo an action, or prevent duplicates.

## Worked example

**Input** — “The assistant offers to move a meeting. I tap Confirm, the connection drops, and the next screen says ‘Try again.’”

**Finding** — The screen does not tell the organizer whether the invite changed. A second submission could notify everyone twice. The transcript leaves the calendar service's behavior unknown.

**Proposed interaction** — Show “Checking whether your meeting moved” with the original and proposed times. Check the existing event before offering another submission. If the status remains unknown, offer “Open calendar” and keep the proposed time available.

**Test** — Simulate a successful update with a lost response. On reconnect, the screen must show the confirmed time and the test calendar must contain one update. Repeat with a rejected update and verify that the proposed time remains editable.

Published by [Hosanna Studio](https://www.hosanna.studio/). For a public prototype involving voice, camera input, and purchase confirmation, see [CoStar AI](https://www.hosanna.studio/blog/costar-ai-generative-interface).
