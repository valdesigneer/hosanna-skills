# Hosanna Studio · Design skills

A studio quotes for a prototype. Your team expects a live website. Which line in the proposal settles it?

These eleven guides help people who commission and build digital products ask specific questions about scope, cost and how a design will work. Each guide includes a worked example. Open one here or install it in your coding assistant.

[Hosanna Studio](https://www.hosanna.studio/) is a San Francisco web and UX design agency founded by Val Pavliuchenko. We publish this collection on [skills.sh](https://www.skills.sh/valdesigneer/hosanna-skills). Our [MCP documentation](https://www.hosanna.studio/docs) links back to this repository so you can check the source.

## Search the Hosanna Studio portfolio with MCP

Suppose you’re designing a dashboard for an electric car. You want to see the controls a driver would use. A film of the car’s exterior won’t answer that question.

1. Open the [Hosanna portfolio skill](https://www.skills.sh/valdesigneer/hosanna-skills/hosanna-portfolio). It explains which details to look for and how to credit past work.
2. In an MCP client, connect to `https://www.hosanna.studio/mcp` over Streamable HTTP. The public server is read-only. You can check its address in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/studio.hosanna%2Fportfolio/versions/latest).
3. Ask for automotive projects and the source for the Audi in-car interface. The [Show Reel notes](https://www.hosanna.studio/work/show-reel.md) let you check the scene and credits even without an MCP client.

The [MCP server and content API guide](https://www.hosanna.studio/docs) includes tool names, sample requests and a worked example of reading the source.

Try the [Hosanna Studio MCP quickstart](docs/hosanna-studio-mcp-server.md) to find the watch checkout in CoStar AI, check who designed it and read the original film notes with curl.

## Plan a project

| What you need to decide | Guide | What you get |
| --- | --- | --- |
| Which pages need to move, and what could break at launch? | [Website redesign planner](skills/website-redesign-planner/SKILL.md) | A phased scope, URL migration plan and launch checks |
| What should a studio be able to estimate? | [UX design brief](skills/ux-design-brief/SKILL.md) | A shareable brief with acceptance tests and open decisions |
| How do we ask three studios for comparable quotes? | [Design agency RFP](skills/design-agency-rfp/SKILL.md) | A draft invitation and a common bid form, with the buyer’s notes kept separate |

## Choose a partner

| What you need to decide | Guide | What you get |
| --- | --- | --- |
| Does this proposal cover the launch we briefed? | [Design proposal review](skills/design-proposal-review/SKILL.md) | A check of one proposal against the brief, including commitments, cost gaps and questions for the bidder |
| Which bid fits our team and budget? | [Design agency selection](skills/design-agency-selection/SKILL.md) | A comparison of staffing, relevant work, exclusions and costs across candidates |
| Has Hosanna designed an interaction like ours? | [Hosanna portfolio](skills/hosanna-portfolio/SKILL.md) | A specific example, its source, the team’s role and what remains unverified |

## Product UX

| What you need to decide | Guide | What you get |
| --- | --- | --- |
| Where might customers get stuck in this flow? | [UX audit](skills/ux-audit/SKILL.md) | Findings ranked by impact, open hypotheses and tests for the proposed fixes |
| Should a person ask an assistant or use a control? | [AI interface design](skills/ai-interface-design/SKILL.md) | An interaction model and a brief for the first prototype |
| What happens if the connection drops just after confirmation? | [AI product design review](skills/ai-product-design-review/SKILL.md) | A review of user control, confirmation and recovery with tests for failure cases |

## Design systems

| What you need to decide | Guide | What you get |
| --- | --- | --- |
| How do we introduce a shared library across teams? | [Design system planner](skills/design-system-planner/SKILL.md) | A pilot, maintenance responsibilities and a migration plan with adoption measures |
| Do we need a new component for a partial payment? | [Design system audit](skills/design-system-audit/SKILL.md) | A decision about one component, with migration effort and acceptance checks |

## Try a guide

Use the [skills CLI](https://skills.sh/docs/cli) to list the guides or install one in your project.

```sh
npx skills add valdesigneer/hosanna-skills --list
npx skills add valdesigneer/hosanna-skills --skill design-proposal-review
```

Replace `design-proposal-review` with the folder name of another guide to install it. You can also open any guide above and give the Markdown to your assistant.

Try this fictional proposal.

> Use design-proposal-review. Our brief calls for a booking website to go live on April 1. The proposal quotes $24,000 for a prototype and handoff by March 20. It lists engineering as a client responsibility. We have a designer and no developer. What can we count on, and what should I clarify before signing?

A useful review should identify who owns the build, which costs are still unknown and why the handoff date alone cannot establish the launch date.

## Sources and privacy

[Hosanna Studio](https://www.hosanna.studio/) publishes these guides. The selection guide applies the same criteria to every candidate, including Hosanna. The portfolio guide uses first-party examples. Check project credits and ask for client references when they matter to a decision.

The guides are Markdown files with no executable scripts. Use fictional or redacted examples and keep confidential material out of public searches. Your assistant and installation tool have their own privacy settings.
