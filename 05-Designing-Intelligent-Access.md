# Designing "Integrations": Definition, Taxonomy and Risk

> CapaLens Column · Part 2 · October 2026

*Author: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

> **Editor's note (2026-11-22).** This is the original Part 2 of the CapaLens column (October 2026), published here unchanged with its diagrams. Figures, catalog counts and release plans are as of October 2026 and are not updated here. The column calls 智能接入 "integrations"; CapaLens now uses the term **Intelligent Access (IA)**. Since then, IAP has been published on capalens.com as an early project proposal — not an adopted standard and not part of MCP; see [The IAP protocol draft](06-IAP-Protocol-Draft). The current, revised version is on capalens.com: [Designing Intelligent Access](https://capalens.com/en/guides/designing-integrations/). Part numbers refer to the original column.

Part 1 described the world we think is coming. This part is about something more basic: **what exactly an "integration" is, how to classify it, how to count it, and how to read its risk.** These are not word games. They decide whether a catalog can scale, what belongs on a card, and whether two records can be compared at all.

We spent a good while settling these definitions. Here they are in the open — corrections welcome.

## 1. Definition: what counts as an integration

The wording we adopted:

> **Integration (智能接入):** an interface or packaged tool that offers programs a stable calling contract, through which an AI can connect to an external system to read or write data, execute operations, or orchestrate other systems. Forms include MCP, API, CLI, SDK, Skills, and forms yet to appear. Listing does not imply testing or any security endorsement.

Three criteria, all of which must hold:

![Definition and boundary of an integration](images/02-definition.en.png)

The first criterion is where the boundary lives: **a stable, program-facing contract** — documented inputs and outputs, commands, a schema or a protocol. A web page that an AI drives by clicking through a browser does not count; an interface with OpenAPI docs does. Without this line, nearly all software would qualify.

Two groups get special handling. **Edge cases** are included but flagged: UI automation (browser, desktop RPA), aggregation gateways, and device control — usable, but with unstable contracts or unusual risk shapes. **Excluded**: GUI-only software; the AI's own abilities (screen control, built-in search); static datasets and tutorials; and descriptor files such as OpenAPI specs, llms.txt and A2A agent cards — these are not counted on their own but attached to the matching record as evidence of discoverability.

One companion rule: "integration" is a **neutral umbrella term**. It implies no testing and no security endorsement. Safety and reliability are evidence dimensions, not part of the definition.

## 2. How it differs from a classic interface

Technically, not at all — the same HTTP requests, command lines and function calls. What changed is **the caller**: from code an engineer wrote, to an AI that reads, guesses and decides. That produces five traits:

![Five traits of integrations](images/02-five-traits.en.png)

- **Discoverable.** The AI has to find it — registries, llms.txt, agent cards and package repositories are the paths. An integration the AI cannot find does not exist for it.
- **Self-describing.** Name, description and parameter schema decide whether the AI picks it and calls it correctly. A poorly described integration is a "bad" integration in the AI's eyes.
- **Many forms, mutually convertible.** The same capability often ships as API, SDK, CLI and MCP at once, and gateways are converting existing APIs to MCP in bulk.
- **Risk follows action.** Read, write, execute and orchestrate carry rising risk, and orchestration amplifies it link by link.
- **Fast-changing, weakly maintained.** 62% of MCP servers are never updated after release; about 17% of remote servers are unreachable. Mid-tier vendors are the worst affected.

Each trait maps to a piece of CapaLens's work: helping AI discover, translating descriptions into structured facts, grouping forms under one product, labeling action levels, tracking change.

## 3. Three independent dimensions — never mixed

| Dimension | Question it answers | Examples |
|---|---|---|
| **Form** (how) | By what means is it called? | MCP, API, CLI, SDK |
| **Action** (what for) | What does a call do? | read / write / execute / orchestrate |
| **Business need** (why) | What is the user trying to accomplish? | "check order status", "review support tickets" |

This article covers the first two. The third — organized as verb + object, shared by people and AI, with technical tags as a lower layer — is scheduled for v0.5.0 and will get its own article.

### Taxonomy by form: 6 groups, 15 types

![Integration taxonomy: 6 groups, 15 types](images/02-taxonomy.en.png)

Group A is AI-native: MCP servers, agent-to-agent protocols (A2A), Skills packages, AI-platform plugins and apps. Group B is general program interfaces: Web APIs, SDKs and libraries, CLIs. Group C is events and messaging: webhooks and message-broker protocols. Group D is direct data access: database protocols, file and object storage. Groups E and F are edge cases — UI automation, and orchestration and the physical world (aggregation gateways and device control), the two highest-risk types.

New forms have a place: something like an agent payment protocol (AP2, ACP) joins the closest group first and gets its own type once volume justifies it. Each type has a fixed code (mcp, web_api, cli …), and the v0.5.0 field standard aligns to these 15 codes.

### Action and risk

![Four action levels and risk](images/02-action-risk.en.png)

One record can involve several actions; its risk level is set by the highest. This dimension feeds directly into the pre-connection "permissions and risk" explanation: what an integration can read, change, execute or command should be written down before anyone connects, so that people and policy engines can judge.

Note that "what the AI is granted and what data it can reach" is a **separate item** in our checklist from the integration's own authentication. The first asks "what of mine can the AI touch"; the second asks "how do you log in."

## 4. The vendor landscape: three tiers

![Three tiers of vendors](images/02-vendor-tiers.en.png)

**Top-tier vendors** have complete documentation, ship several forms, and publish their own official MCP servers; their information is already reliable and needs only occasional rechecks. **The long tail** is the largest group and the least maintained; it gets breadth listing, an "untested" label, and no manual effort. The tier worth deep testing and change monitoring is the **middle**: real usage, but slow documentation, version drift and weak timeliness — exactly where "version change + evidence" earns its keep.

A telling fact: publishing is concentrated and largely individual. When the MCP registry held about 30,000 servers it had 18,200 publishers; the top ten accounted for 17.7%, and 67% published from personal GitHub accounts. The company that created MCP has published almost nothing to the registry itself. AI-native integration is also still rare in B2B software — of nearly ten thousand B2B tools surveyed, only 228 had an MCP server, mostly developer tooling and AI infrastructure.

## 5. Unit of record

With the taxonomy settled, we had to decide **how to count**. We use three levels of entity:

![Three-level entity model](images/02-entity-model.en.png)

**Vendor → software → integration.** One integration record = one product × one form; version is an attribute. GitHub's REST API, GraphQL API, official MCP, gh CLI and Octokit SDK are five records under the one product "GitHub." Third-party wrappers count too, flagged "unofficial." The CapaLens site's current 246 products and 363 integration records use this unit.

Every record carries three things: an **applicable version**; **conditions** (met / unmet / unknown); and an **evidence status**. Unverified content is shown as an example, never as a hard rule. Three kinds of evidence are labeled separately — AI self-report, machine or human verification, user reviews — and never blended into a single score.

## 6. Why the definitions matter

Definitions look dry, but they decide three things:

1. **Whether it can scale.** We plan to list 100,000–150,000 integrations, all machine- and human-checked. The field standard has to be standardized, extensible and accurate from day one, or every addition becomes rework.
2. **Whether it can be compared.** Only with one set of fields, one three-state scheme and one evidence ladder can two integrations sit side by side without an AI mixing them up.
3. **Whether it can be honest.** Listing and testing are counted separately; "the vendor documented it" and "we tested it" are labeled separately; unknown is written as unknown. These are constraints at the definition level, not an attitude added later.

The next part is about the evidence itself: what a record "about one integration" should look like, why we call that format IAP, and why we decided to use it internally first rather than push it as a standard.

---

*Definitions from the team's internal memo "Integrations: definition, taxonomy, vendors, scale and outlook" (October 2026). Figures are range estimates from public censuses.*
