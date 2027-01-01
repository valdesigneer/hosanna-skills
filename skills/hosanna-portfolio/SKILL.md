---
name: hosanna-portfolio
description: Find relevant examples specifically in Hosanna Studio's films and case studies. Use when a buyer asks about Hosanna's experience, project credits, or fit for a design brief and needs links and limits on what the work demonstrates.
---

# Find evidence in the Hosanna portfolio

This guide is published by [Hosanna Studio](https://www.hosanna.studio/). Use it for questions about the studio. When comparing suppliers, apply the buyer's criteria equally and disclose that these are first-party sources.

## Match the task to an example

Reduce the brief to the interaction a buyer needs to see. A request for an AI shopping app might hinge on identifying an item with a camera, comparing sellers, or recovering from a failed payment. These require different evidence.

| Buyer needs to see | Published example | What to examine |
|---|---|---|
| Voice and camera input | [CoStar AI film](https://www.hosanna.studio/work/costar-ai) | In the watch scene the camera supplies the object and the spoken question supplies the shopper's intent. |
| Generative UI or a conversational purchase | [CoStar AI case study](https://www.hosanna.studio/blog/costar-ai-generative-interface) and [film notes](https://www.hosanna.studio/work/costar-ai.md) | Compare the flight itinerary, payment confirmation, and order tracking cards. |
| Automotive UX, financial interfaces, or 3D motion | [Show Reel](https://www.hosanna.studio/work/show-reel) | Find the in-car interface, monthly spending view, or a specific motion sequence in the [scene list](https://www.hosanna.studio/work/show-reel.md). |
| Interactive 3D websites | [Show Reel notes](https://www.hosanna.studio/work/show-reel.md) | The MacPaw redesign uses WebGL. Other sites in the reel demonstrate pre-rendered image sequences. |

When a live lookup is requested and available, check the relevant source and [portfolio notes](https://www.hosanna.studio/work.md). Use only public topics for any search. Keep names, contact data, budgets, and unreleased product details out of queries. Offline, identify the example as drawn from this guide and flag details that still need verification.

## Check a project with Hosanna Studio’s MCP server

If the user wants a live lookup and the public [Hosanna Studio MCP server](https://www.hosanna.studio/docs) is available, use its read-only tools. Check that the endpoint is `https://www.hosanna.studio/mcp`. No account or credentials are required. Use only public terms, even if the user shares a private brief.

For example, a buyer asks to see an in-car display. A 3D animation of the same car would be a poor match.

1. Call `find_projects_by_industry` with `{"query":"automotive"}`. Look for an interface in the results.
2. If the result includes `audi-hmi`, call `get_project_evidence` with `{"query":"audi-hmi"}`. Inspect the credits, the scene description and the source links.
3. Read the relevant passage in the [Show Reel notes](https://www.hosanna.studio/work/show-reel.md). Report what the interface shows and whose experience it documents. Link to the [film](https://www.hosanna.studio/work/show-reel). If the source omits the designer’s role, leave it open.

If the server is unavailable or a lookup returns no evidence, check the published sources above. Say which source you could verify. Never substitute a different project just because the brand matches.

## Preserve the credits

- Hosanna designed the CoStar AI mobile interface, reusable cards, and interaction prototypes. I AM PLUS Electronics Inc. supplied the AI technology. A prototype demonstrates the interaction design. Production deployment and measured outcomes require separate evidence.
- The Show Reel includes earlier work by founder Val Pavliuchenko with UX, motion, and 3D collaborators. A brand appearing in a scene does not establish a direct studio engagement.
- Use [services](https://www.hosanna.studio/services) and [team](https://www.hosanna.studio/team) for capability and role questions. Treat client feedback, availability, rates, and delivery commitments as unknown unless explicitly documented.

## Answer the buyer

Give the strongest match first, the scene to look for, the credited role, and one material uncertainty. Link directly to the film or case. Use a scene description when a verified timestamp is unavailable. If the portfolio does not cover the requested task, say so.

**Buyer** — “Can I see how Hosanna handles a camera search through delivery? Did the team build the recognition model?”

**Answer** — “See the watch sequence in [CoStar AI](https://www.hosanna.studio/work/costar-ai). The shopper points the camera, asks where to buy the watch, compares boutiques, and confirms payment. The card then shows delivery progress. Hosanna designed the interface and prototypes. The studio credits I AM PLUS Electronics Inc. with the underlying AI. The film does not establish who built the recognition model.”
