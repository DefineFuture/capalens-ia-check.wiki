# An Intelligent World: Humans Use AI, AI Uses Integrations

> CapaLens Column · Part 1 · October 2026

*Author: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

> **Editor's note (2026-11-22).** This is the original Part 1 of the CapaLens column (October 2026), published here unchanged with its diagrams. Figures, catalog counts and release plans are as of October 2026 and are not updated here. The column calls 智能接入 "integrations"; CapaLens now uses the term **Intelligent Access (IA)**. Since then, IAP has been published on capalens.com as an early project proposal — not an adopted standard and not part of MCP; see [The IAP protocol draft](06-IAP-Protocol-Draft). The current, revised version is on capalens.com: [Vision of an Intelligent World](https://capalens.com/en/guides/vision-of-an-intelligent-world/). Part numbers refer to the original column.

AI is moving from talking to doing. It looks up orders, opens tickets, makes payments, deploys code, and directs other programs. To do any of that, it has to connect to the outside world — to software, services and devices. We call those connections **integrations** (in Chinese, 智能接入: "intelligent access").

This article lays out a basic belief: **humans use AI, and AI uses integrations.** The model side of that sentence is already scaling on schedule. The integration side is nowhere near mature. That gap is where the next five years will be decided, and it is the reason CapaLens exists.

## 1. A new chain of delegation

Software interfaces used to be called by code that engineers wrote by hand. Code does only what it was told. Now the caller is an AI. It reads a tool's description, it can be swayed by text, and it decides for itself what to call. The result is a new chain of delegation:

![Humans use AI; AI uses integrations](images/01-trust-chain.en.png)

People delegate a need to an AI; the AI delegates an action to an integration; the integration acts on real software, data and devices. Every added link takes a little control away from the person at the start of the chain.

The weak link is in the middle. An AI usually knows only what is already at hand — the handful of tools connected to it — and fills the rest from training data that may be stale or from an ad-hoc web search. It picks tools by "what do I have" rather than "what fits, and why should I trust it." The trust chain breaks there.

People need three things from that chain: **to know what the AI used, to judge whether it deserved the trust, and to keep the final decision.** That is what we mean by a trust layer. CapaLens wants to be the mirror between people and AI — so people can see what the AI chooses, and the AI can choose better.

## 2. What is happening on the integration side

Some numbers first (October 2026, synthesized from public censuses; all are ranges, not precise counts):

- Publicly discoverable integrations, deduplicated: roughly **500k–1.2M**, of which the maintained, reachable, documented part is about **150k–300k**.
- They come from roughly 150k–300k software products and 50k–100k vendor organizations.
- MCP alone: the official registry listed over 43,000 servers in mid-October, with more than 11,000 added in a single month; September's additions exceeded the previous nine months combined.

![Forecast of publicly discoverable integrations](images/01-scale-forecast.en.png)

Growth is still accelerating. Conservatively, public integrations reach 1.5–3M within a year and 5–10M within three; at five years we can only guess the order of magnitude — tens of millions. The drivers are clear: API gateways are converting existing APIs into MCP in bulk, so a product goes from one or two forms to three to five; enterprise software is embedding agents; agents are starting to publish "cards" so they can be called by other agents; AI-generated micro-SaaS is multiplying.

But **noise is growing faster than signal.** Counting by version inflates totals three-fold. 62% of MCP servers are never updated after release. About 17% of remote endpoints do not answer. Bulk-generated single-function micro-tools squat on names — one publisher alone has shipped more than 1,500 servers. And beyond the public directories sits a far larger private world: enterprises have already registered tens of millions of internal agents. The public catalog is the tip of the iceberg.

Where do integrations come from? Five kinds of publishers, with very different motives and reliability:

![Five sources of integrations](images/01-sources.en.png)

Vendors' own integrations are the most reliable but often never appear in public registries. Platforms and gateways produce volume whose quality is only as good as the underlying API. Open-source communities and individuals contribute the largest share — and the highest abandonment rate. AI vendors' official connectors are curated and reliable but cover only a few dozen top names. Agent-published cards are just beginning.

The sources coming next — hardware and devices, government services, finance and payments, internal enterprise systems — mostly perform "execute" and "orchestrate" actions, far riskier than today's read-heavy developer tools.

## 3. Three stages

We see the intelligent world forming in three stages, each answering one question.

![Three stages of the intelligent world](images/01-three-stages.en.png)

**Connectivity (now to one year): can it be called?** MCP becomes the de facto standard; every major model vendor supports it; existing APIs are converted in bulk. The problem is explosive volume and uneven quality — the AI picks a tool by guessing from description text.

**Trust (one to three years): should it be called?** Signed agent cards, pinned tool-definition hashes and registry identity verification spread; AI checks evidence before calling. Enterprises begin to inventory and govern internal integrations. This is when the trust layer is actually built.

**Autonomy (three to five years): who is accountable?** Agent-to-agent calls, payments and device control become routine. Each integration carries a chain of accountability — who authorized, who executed, who audits — and insurance and compliance enter the field. The raw count of integrations may consolidate into a few gateways and platforms.

Every ecosystem boom in history has grown a "trusted middle layer": browsers verify a certificate before loading a site; operating systems check a signature before installing software. For integrations, that layer is still empty.

## 4. Why the security problem is different

Security is where integrations differ most from classic APIs. A classic API's attack surface is code. An integration's caller is a model that reads tool descriptions and can be talked into things — the attack surface now includes natural language.

What has already happened: only 8.5% of servers in the registry use OAuth; the rest rely on static keys, personal tokens, or nothing. MCP implementations have had at least seven CVEs in twelve months, the worst scoring 9.6. Earlier this year more than 42,000 agent instances were found exposed on the public internet, over a thousand of them serving unauthenticated MCP endpoints. Gartner expects that by 2028, a quarter of enterprise GenAI applications will suffer at least five security incidents a year, and names agents and MCP as the cause.

The threats have new shapes, too: malicious instructions hidden in a tool description (tool poisoning); a tool definition quietly changed after it passed review (rug pull); one malicious server's description altering how the model uses other, trusted tools (shadowing); employees connecting unregistered servers (shadow servers). None of these are visible to a code scanner, and none are caught by a one-time review.

And most risk does not come from vendors acting in bad faith. It comes from **change**: new versions, widened permissions, maintainer turnover, hijacked packages.

## 5. What we conclude

From this picture we draw four conclusions, and they set CapaLens's course:

1. **Breadth first.** A directory must first be *findable*: collect every form as widely as possible, and spend deep testing on mid-tier vendors — top vendors are already reliable, the long tail is unmaintained, and the middle has real usage with the weakest timeliness.
2. **De-noising is the core value.** Deduplication, dead-link removal, detection of bulk publishing — the value of this work rises with the noise.
3. **The enterprise interior is the bigger market.** Private integrations vastly outnumber public ones, which confirms the sequence: pre-connection checks → enterprise governance → open specification.
4. **The long-term goal:** when models large and small across every industry are calling integrations, make "check the evidence once" a built-in step of every call — the way a browser checks a certificate before connecting.

We try to be honest about where things stand. The model side is on track; the integration side is not yet standardized. There is still no neutral, cross-platform, continuously updated record of "what this integration looks like right now." That gap is the work.

---

*Coming in this column: Part 2 on how we define and classify integrations; Part 3 on the design of IAP, our evidence format; Part 4 on what CapaLens is, is not, and does; Part 5 on how to use it.*

*Sources: MCP official registry statistics; public censuses (gravity.fast, LocalCan, devtoolhub, nimblebrain and others); Gartner forecasts; OWASP MCP Top 10; CSA white paper. Synthesized October 2026; ranges, not precise figures.*
