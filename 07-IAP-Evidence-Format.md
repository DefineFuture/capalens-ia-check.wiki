# IAP: Designing an Evidence Format for Integrations

> CapaLens Column · Part 3 · October 2026

*Author: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

> **Editor's note (2026-11-22).** This is the original Part 3 of the CapaLens column (October 2026), published here unchanged with its diagrams. Figures, catalog counts and release plans are as of October 2026 and are not updated here. The column calls 智能接入 "integrations"; CapaLens now uses the term **Intelligent Access (IA)**. Since then, IAP has been published on capalens.com as an early project proposal — not an adopted standard and not part of MCP; see [The IAP protocol draft](06-IAP-Protocol-Draft). The current, revised version is on capalens.com: [IAP: an Evidence Format for Intelligent Access](https://capalens.com/en/guides/iap-evidence-format/). Part numbers refer to the original column.

Parts 1 and 2 covered the landscape and the definition of an integration. This part is about **evidence**: when a person or an AI is about to connect to a tool, what format should "here is what this integration looks like right now, and here is the proof" take? We call that format **IAP**.

One thing up front. IAP began as a much larger idea — an "intelligent access protocol standard." After several rounds of internal review we **narrowed** it to "a format for evidence and test proofs about one integration," and decided to **use it inside CapaLens first and only consider publishing it after accumulating more than 100 real test records.** This article explains the design and the trade-offs. It is not a public specification.

## 1. Where the gap is: four links in the security chain

To see where IAP fits, follow an integration from publication to invocation and count the security checkpoints:

![The four links of the security chain and where IAP sits](images/03-security-chain.en.png)

- **Identity** — who published it. Registries handle this link, but they verify namespace ownership, not content.
- **Definition** — what the tool actually does, what permissions it needs, how this version differs from the last.
- **Runtime** — permissions and isolation at call time. Gateways, clients and security vendors handle this.
- **Audit** — accountability after the fact. Enterprise logging handles this.

"Definition" is the emptiest link. Who continuously records each integration's tool definition, permission scope and version changes? The industry's recommended defenses — pinned definition hashes, signatures bound to publisher identity, least privilege — all depend on such records. Yet signing proposals have not entered the MCP specification, the official registry does not verify content, and every gateway does its own thing.

IAP is built for that link. It is **not another calling protocol**; it does not replace MCP or the registry. It is a uniform format for evidence about one integration: version, conditions, permissions, test results, check date, evidence source. The registry answers "what exists." IAP answers "can it be relied on." A complement, not a competitor.

## 2. What one evidence record looks like

A guiding principle: **the report the probe engine produces should itself be the evidence record** — no translation layer, no drifting fields. Here is an illustrative internal format 0.1:

![Anatomy of an IAP evidence record](images/03-evidence-record.en.png)

The key design choices:

**Applicable version plus check date.** Evidence holds only for this version on this date. When an integration ships a new version or widens its permissions, old evidence is automatically downgraded to "re-test pending," and freshness is displayed. Evidence carries a validity window (for example 90 days) and expires visibly.

**Evidence levels are labeled separately, never blended.** Machine checks, human confirmation and AI self-reports are three different grades of trustworthiness. A card may show all three, but each is labeled; there is no composite score.

**Three-state conditions: met / unmet / unknown.** Unknown is written as unknown — no guessing, no defaults. A missing field is always "unknown." Each condition points to an evidence id that resolves to raw exchanges.

**Definition and attribution fields.** Action level (read / write / execute / orchestrate), publisher identity (official / vendor-hosted / community / bulk publisher), and a tool-definition hash. The hash covers name, description, input and output schema and annotations together — because the classic rug pull changes the description or annotations and leaves the schema alone. A changed hash raises an alert.

**Raw, replayable reports.** Redacted requests and responses are published with the report. Anyone outside should be able to re-run the check within thirty minutes and get the same result. That is how "the claim equals the test" becomes an engineering property rather than a promise.

## 3. How evidence is produced: a four-rung ladder

![The evidence ladder](images/03-evidence-ladder.en.png)

Evidence comes in four levels, from lowest to highest: **self-declared** (what the vendor or publisher says; AI self-reports belong here) → **documentation review** (checked line by line against official docs, with source links and dates) → **machine-checked** (deterministic, replayable checks) → **human-verified** (a person confirms that documentation matches behavior and signs off).

The ladder lights only as far as the evidence actually reaches. "The vendor documented it" is not "we tested it," and live call tests are listed on their own. The current state, plainly: most entries today sit at "documentation review." Machine checks begin with v0.5.2; human verification is phased in from v0.5.6. Our public wording is that the validation framework has passed local tests and a real-data pilot has begun — not "accepted," not "at scale."

Machine checking is itself layered. The lightest layer is a "liveness probe": endpoint reachable, protocol answers, capability list retrievable, definition hash, last-updated time, authentication gate — at most five requests and ten seconds per integration. The 62% of servers abandoned after release and the 17% that never answer can be identified without dozens of protocol checks. Deep checks (protocol conformance, function, the security-definition layer) run by priority, alongside the official conformance suite; wherever the two disagree, the item goes to a calibration queue.

**Language models flag suspicions; they never conclude.** Possible poisoning in a tool description, gaps between documentation and behavior — a rule vocabulary plus a model produce candidates, and a person decides. Only reproduced and confirmed findings count.

## 4. Baking the check into every call

Evidence is only useful if it reaches the moment of use. Our long-term goal is to make "check the evidence once" a built-in step of every AI call to an integration.

The governing principle: **calls should not pass *through* CapaLens; they should *carry* CapaLens's result.** We do not build a gateway proxy — it would be slow, costly, a single point of failure, and at odds with staying off the call path.

![Baking the check into every call](images/03-bake-in.en.png)

Four routes:

1. **Offline-verifiable signed proofs** — issued per integration and per version, bound to the tested version and definition hash, verified locally without calling home.
2. **Embedded in the toolchain** — agent frameworks, SDKs and MCP client plugins check before connecting by default; when a proof is missing or the version does not match, the user is warned and keeps the decision.
3. **Written into specifications** — pushing registries and standards to add trust-and-evidence fields.
4. **Into enterprise policy** — helping organizations write "no unverified integrations" into their AI governance rules.

On cryptography, the review's advice was not to invent: canonical JSON per RFC 8785, and credentials on W3C Verifiable Credentials 2.0 with status lists for revocation.

## 5. What we dropped, and why

An honest design note should show the trade-offs. Our own review struck a fair amount from the early IAP draft:

| Early idea | Review finding | What we do now |
|---|---|---|
| Trust tiers, trust credentials, "trust as a service" | Amounts to certification; conflicts with "not a security guarantee"; certification in China also requires licensing | Issue only "test proofs" or "check records"; no composite grade |
| A standalone calling-protocol standard | Capability description and discovery are already covered by MCP and national standards such as GB/Z 185; a single-company standard is unlikely to be adopted | Narrow to an evidence format layered on existing manifests |
| Active security testing against any URL | Legal exposure | Passive checks by default; active tests only with authorization; open-source servers are deployed to our own sandbox and tested there |
| Special appendices by entity type | Unstable categories | Appendices by data category: health, finance, minors, location |
| "Call-chain auditing" | Conflicts with not being a gateway | "Provide the standard and evidence fields for call-chain auditing" |

One hard constraint: vulnerability disclosure follows applicable regulation — no publication of details before the vendor has a fix; publicly we show only pass / fail / fixed status per check item and version, and unfixed details go to the vendor alone.

## 6. The road

![IAP roadmap](images/03-roadmap.en.png)

Now: the probe engine's evidence.json is IAP internal format 0.1, with fields aligned to the v0.5.0 field standard. Next: accumulate more than 100 real records that are machine-checked and human-confirmed. Only then a public draft, aligned with the official registry and existing standards — not a rival camp.

A standard's value is not in who writes it first, but in how many real records are produced in it and how many platforms choose to cite it. So IAP's path is records before format, filling the gap before claiming a standard.

---

*Based on the team's internal reviews and memos (October 2026). The format shown is an internal draft; field names may change; nothing here is a public specification or a commitment.*
