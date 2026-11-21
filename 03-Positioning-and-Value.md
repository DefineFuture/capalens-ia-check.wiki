# CapaLens: Positioning, Value, Features and Strengths

> CapaLens Column · Part 4 · October 2026

*Author: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

> **Editor's note (2026-11-22).** This is the original Part 4 of the CapaLens column (October 2026), published here unchanged with its diagrams. Figures, catalog counts and release plans are as of October 2026 and are not updated here. The column calls 智能接入 "integrations"; CapaLens now uses the term **Intelligent Access (IA)**. The current, revised version is on capalens.com: [CapaLens: Positioning, Value and Features](https://capalens.com/en/guides/capalens-positioning-value-features/). Part numbers refer to the original column.

The first three parts were about the world, the object and the evidence. This one is about CapaLens itself: what we are, what we are not, what we give to whom, and what sets us apart.

Our positioning in one sentence:

> **Help people and AI choose trustworthy, effective integrations, and provide evidence on their safety and reliability.**

Our slogan: **Check CapaLens before you connect.**

## 1. Position: beside the call path, never in it

![CapaLens checks evidence from the side, not in the call path](images/04-position.en.png)

You — or your AI — call a vendor's service through an AI client. That line is direct: credentials never touch CapaLens, and neither do the calls. CapaLens stands beside the line and, before you connect, answers three questions: **are the conditions met? where is the evidence? what changed recently?**

People query on the website; AI queries over MCP; both read the same facts. After the check, you decide and your client connects.

Standing "beside" is deliberate. It means no gateway, no hosting, no calling on your behalf — therefore no single point of failure, no credential risk, and no competition with any platform for its users. It also fixes a red line: **we provide evidence; we do not make the final decision for you, do not perform the connection, and are not a security guarantee.**

## 2. What we do and do not do

![What CapaLens does and does not do](images/04-do-dont.en.png)

The second half of the positioning sentence — "evidence on safety and reliability" — deserves a word. "Safe and reliable" is not a promise CapaLens makes. They are two evidence dimensions: we lay out each check's result, version and date, and you judge. Saying "we provide evidence" without drawing a verdict is what keeps this from being a guarantee. That is a legal boundary and also the source of our neutrality.

The other boundary is what we call "2.5 layers." Need-based search can be split into five layers: keyword lookup; single task plus condition matching; multi-tool combination; solution planning; calling on your behalf. CapaLens goes deep on layer 2, takes only half a step into layer 3 — evidence for a combination (compatibility, summed permissions), never a combined plan — and leaves layers 4 and 5 to the language model.

![The 2.5-layer boundary of need-based search](images/04-layers-2-5.en.png)

The rule of thumb: **if the output can carry evidence and a version, it is CapaLens's job; if it can only come from reasoning or creation, it is the model's.** The model understands intent, splits tasks, talks to the user, plans and decides. CapaLens supplies facts — what exists, what it does, under which conditions, with what evidence, what changed recently, what is still unknown.

## 3. Value: four kinds of users

![What CapaLens gives four kinds of users](images/04-value-users.en.png)

**For people — developers and evaluators.** No more hopping between directories, comparing versions by hand, or learning the hard way. Describe the task and your conditions; get a candidate list with versions and evidence. We measure this concretely — fewer lookups, less trial and error: query revisions, external pages opened, key conditions correctly confirmed.

**For AI — agents and coding assistants.** An AI usually knows only the tools already connected, picks by description text, and is blind to dead links and changes. CapaLens returns structured match reasons, three-state conditions and explicit unknowns, so the AI can **ask the user** rather than decide for them.

**For vendors.** Official integrations get buried under community wrappers and identities blur. CapaLens labels official versus unofficial, offers a claim-and-correction channel, and records changes promptly.

**For enterprises.** Nobody knows which integrations employees have connected, and there is nothing to review against. CapaLens offers an integration inventory, continuous checks, change alerts and review records.

The enterprise item is marked as a **paid hypothesis awaiting validation with real teams**. Queries are free for everyone; the only paid features we envisage are continuous checks, change alerts and team review records. We charge only the party that uses the evidence, never the vendor being checked — that is the floor of our neutrality.

## 4. Features: five capabilities and where we stand

Five core capabilities, and the three-step path they lead to:

![Five capabilities and the development path](images/04-capabilities-path.en.png)

1. **Need matching** — search by business need (verb + object), with conditions judged one by one.
2. **Permission and risk explanation** — each integration's action level (read / write / execute / orchestrate) and required grants.
3. **Layered verification and feedback** — self-declared, documentation-reviewed, machine-checked and human-verified labeled separately; with the user's permission, an AI can report back how a call went.
4. **Continuous change tracking** — a changed version, document or tool definition triggers a re-test; history is kept.
5. **Structured evidence** — every result carries an applicable version, evidence source, check date and evidence level.

Where we stand (October 2026, v0.4.8 live): the curated catalog holds 246 products and 363 integration records; the source-candidate pool holds 11,382 entries (official MCP registry metadata — documentation unreviewed, interfaces untested, a different bar from the curated catalog); the MCP server exposes 15 read-only tools. Chinese need routing, three-state condition output and relevance ranking for candidates are scheduled for v0.5.0; machine checks begin with v0.5.2; human verification is phased in from v0.5.6. Anything not yet built is labeled a future direction, not promised.

Underneath the features runs one operating pipeline:

![Operating pipeline](images/04-pipeline.en.png)

**Collect → machine check → tier and rank → human confirm → publish evidence → monitor.** Collection is breadth-first, with standard fields and an "untested" label on entry. Machine checks cover everything but only perform deterministic, replayable tests. Tiering by vendor tier × integration risk sets the human queue, with mid-tier vendors and high-permission integrations first. Human confirmation is the bottleneck, so we run a pilot of about 50 items, record real time per item, and set the pace from that. Published cards keep machine, human and AI-reported evidence apart. A detected change loops back to machine checking.

## 5. Strengths: what sets us apart

Listing volume is not our strength — others list far more, and the official registry is right there. We do not compete head-on in listing or hosting. CapaLens differs in these ways:

**1. A different question.** A directory answers "what tools exist." CapaLens answers "which one fits *your* conditions, on what evidence, and what information is still missing." The gap is decision quality, not listing count.

**2. Evidence engineering.** Redacted raw exchanges published, rule tables as data, deterministic scoring, external replay — this is "the claim equals the test" as an engineering property, and our way of inviting scrutiny.

**3. Neutral, and verifiably so.** Ranking rules are public. Sponsorship and evidence are recorded apart; paid placement is either refused or clearly labeled as advertising. Rule changes are logged. We do not compare ourselves against other platforms in public.

**4. Evidence accumulated per version over time.** Time is the hardest moat: a check record and change history for every version of every integration cannot be back-filled quickly.

**5. Dual trust.** We work on two fronts at once — earning the AI's *functional* trust (discoverable, easy to call, evidence-backed, citable, verifiable) and people's trust (understandable, a person stands behind it, peer-backed, owns its mistakes, reliable over time).

![Dual trust](images/04-dual-trust.en.png)

**6. Honest red lines.** Listed and tested are counted separately. The number of truly verified entries is stated as it is. Query logs, actual usage and feedback are three separate statistics, never blended or inflated.

## 6. Where this goes

Three steps: **pre-connection checks** (now) → **team and enterprise governance** (import your own tool inventory, get continuous checks, change alerts and review records) → **an open specification** (evidence fields become a public standard that fills the official registry's gap). The order matters: prove the data is trustworthy first, then governance, then standards.

We are going global in one push — the United States, Europe and Japan together — by building the base to the strictest standard once and localizing thinly: compliance to European norms, a field standard that supports Chinese, English and Japanese from the start, and test methods, ranking rules and sponsorship policy published in every language.

The long-term goal fits in a sentence: when models large and small across every industry are calling integrations, make "check the evidence once" a built-in step of every call.

---

*Next: how to use it — searching on the web, querying over MCP, and access cards with "use it in my AI."*
