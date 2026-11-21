# capalens-ia-check Wiki: the ideas behind the tool

Website: [capalens.com](https://capalens.com) · Repository: [README](https://github.com/DefineFuture/capalens-ia-check#readme) ·
Chinese articles: [capalens.com/zh](https://capalens.com/zh/#view=learn)

This Wiki explains **why** capalens-ia-check works the way it does. It publishes the five articles of the
CapaLens column (October 2026, with their diagrams) and three guides from capalens.com. Each page links to the
current version of the article on the website.

*Author of the articles: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

## The ideas in one page

1. **A trust layer for a new chain of delegation.** People delegate tasks to AI; AI delegates actions to
   Intelligent Access (IA) — MCP servers, APIs, CLIs, SDKs, skills, agents. Each added link needs evidence the
   person at the start can read. *Check CapaLens before you connect.*
2. **Evidence, not guarantees.** CapaLens provides evidence; it does not decide for you, does not connect for
   you, and is not a safety guarantee. Safety and reliability are dimensions of evidence, not promises.
3. **Unknown stays unknown.** A condition is met, unmet or unknown. Missing evidence is never filled in, and
   "listed" is never read as "tested".
4. **Evidence levels are kept apart, never blended into a score.** Self-declarations, documentation review,
   machine checks and human verification answer different questions.
5. **Evidence belongs to a version and a date.** When a definition changes, earlier evidence needs re-checking —
   which is why tool definitions are hashed.
6. **Models and word lists flag suspicions; they never conclude.** Heuristic results are candidates for a human.
7. **Passive by default.** Checking what an integration declares differs from testing it actively; active tests
   need the owner's authorization.

## How the ideas map to the tool

| Idea | In capalens-ia-check |
| --- | --- |
| Trust layer, check before connecting | runs before you connect, in CI or on a schedule; reports what can be observed now |
| Evidence, not guarantees | every result carries evidence and the specification it was checked against; no badge or verdict |
| Unknown stays unknown | outcome `unknown` when something cannot be observed (authentication, no answer, request budget) |
| Levels apart, no score | every result is a machine check; there is no score field anywhere |
| Version and date | reports carry time, protocol version, server info and a SHA-256 per MCP tool definition; `--baseline` flags changes |
| Suspicions, not conclusions | the security screens only ever produce `review` |
| Passive by default | read-only metadata requests; never calls a tool |

## The articles

| # | Page | Kind | Current version on capalens.com |
| --- | --- | --- | --- |
| 1 | [An Intelligent World: Humans Use AI, AI Uses Integrations](01-Vision) | column, Part 1 | [Vision of an Intelligent World](https://capalens.com/en/guides/vision-of-an-intelligent-world/) |
| 2 | [What Is Intelligent Access](02-What-is-Intelligent-Access) | guide | [What Is Intelligent Access](https://capalens.com/en/guides/what-is-intelligent-access/) |
| 3 | [CapaLens: positioning, value and features](03-Positioning-and-Value) | column, Part 4 | [CapaLens: Positioning, Value and Features](https://capalens.com/en/guides/capalens-positioning-value-features/) |
| 4 | [How to use CapaLens](04-How-to-Use-CapaLens) | column, Part 5 | [How to Use CapaLens](https://capalens.com/en/guides/how-to-use-capalens/) |
| 5 | [Designing integrations](05-Designing-Intelligent-Access) | column, Part 2 | [Designing Intelligent Access](https://capalens.com/en/guides/designing-integrations/) |
| 6 | [The IAP protocol draft](06-IAP-Protocol-Draft) | guide | [Understanding the IAP Draft](https://capalens.com/en/guides/iap-protocol-draft/) |
| 7 | [IAP: designing an evidence format](07-IAP-Evidence-Format) | column, Part 3 | [IAP Evidence Format](https://capalens.com/en/guides/iap-evidence-format/) |
| 8 | [MCP Resources and Tools](08-MCP-Resources-and-Tools) | guide | [MCP Resource vs Tools](https://capalens.com/en/guides/mcp-resource-vs-tools/) |

The column articles are published unchanged from October 2026, with an editor's note on what has changed since:
figures and plans are as of that month, the column says "integrations" where CapaLens now says **Intelligent
Access (IA)**, and IAP has since been published as an early project proposal — not an adopted standard and not
part of MCP.
