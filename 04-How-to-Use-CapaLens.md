# How to Use CapaLens: for People and for AI

> CapaLens Column · Part 5 · October 2026

*Author: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

> **Editor's note (2026-11-22).** This is the original Part 5 of the CapaLens column (October 2026), published here unchanged with its diagrams. Figures, catalog counts and release plans are as of October 2026 and are not updated here. The column calls 智能接入 "integrations"; CapaLens now uses the term **Intelligent Access (IA)**. The current, revised version is on capalens.com: [How to Use CapaLens](https://capalens.com/en/guides/how-to-use-capalens/). Part numbers refer to the original column.

This part is the practical guide. There are two paths: **people search on the website**, and **AI queries over MCP**. Both read the same catalog, so they see the same facts.

## 1. Three steps: describe the task → compare conditions → review, then connect

![How to use it in three steps](images/05-three-steps.en.png)

**Step one: describe the task.** Start from the work you want done, not from a tool name. The search box on the home page asks for "your business task or a tool," and shows real examples underneath: research public company information, find authorized customer records, review customer service tickets, check order status, review contract signature status, review payment transactions, review project progress, search authorized team knowledge.

Include your conditions and the results get sharper — for example, "self-hosted web analytics without cookies."

**Step two: compare conditions.** Compare candidates by capability, environment (cloud or self-hosted), authorization, pricing source and known limits. The site currently filters by type, authentication, environment, protocol, transport, data format, source and vendor, and lets you add up to four entries to a comparison.

**Step three: review, then connect.** Go back to the official documentation for the latest conditions, review the configuration, and connect **from your own client** directly to the vendor. CapaLens organizes documentation and evidence; it does not operate vendor services or hold vendor keys.

## 2. Reading a result on the website

![Anatomy of a result card](images/05-result-card.en.png)

From v0.5.0 onward, result cards roll out in this shape. A few rules for reading one:

- **The title names the function, not just the product.** "Retrieve service tickets by status," with the product name, interface type (MCP / API / CLI) and official-or-third-party on the second line.
- **Three-state conditions: ✓ met, ✗ unmet, ? unknown.** Color means state only — green met, orange unmet, dashed gray unknown. **Unknown is not "unsupported"** — it means we have no evidence yet. A missing field always shows "?".
- **The evidence ladder** — self-declared → documentation review → machine-checked → human-verified — lights only as far as the evidence goes. Most entries today sit at "documentation review," and the card says "not call-tested."
- **Freshness:** the check date; past its validity window the card shows "re-test pending"; a version change downgrades automatically.
- **Ranking reason:** one line, citing only the matched need and fields. Ranking rules are public and not for sale.
- **Never on a card:** "recommended," "best," "safe," "guaranteed," or a star rating.

Every page footer shows the data version (the first eight characters of the index digest) and the snapshot date, so a person and an AI can confirm they are looking at the same data.

A product's detail page shows evidence dates with source links, pricing in four tiers (with unknown fields listed), business-need mappings, known limits and the integration guide.

## 3. For AI: querying over MCP

CapaLens runs a read-only MCP server:

- **Endpoint:** `https://capalens.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none required for the public catalog

Add it to any client that supports remote MCP (example configuration — check your client's documentation first):

```json
{
  "mcpServers": {
    "capalens": {
      "url": "https://capalens.com/mcp"
    }
  }
}
```

For Claude Code, one line:

```
claude mcp add --transport http capalens https://capalens.com/mcp
```

For desktop and web apps such as Claude or ChatGPT, paste the URL into a custom connector. Nothing is installed or connected automatically — your AI simply gains a place to check evidence.

A typical exchange once it is connected:

![How an AI uses CapaLens over MCP](images/05-mcp-flow.en.png)

You say: "Connect me a tool that can look up support tickets — official source, OAuth." The AI calls `search_software` and gets candidates, each condition in three states, evidence links and dates, explicit unknowns, and suggested follow-up questions. For an unknown condition the AI should come back and ask you ("does the data have to stay in-country?") rather than guess. Once you pick, you confirm the addition in your own client and your credentials go straight to the vendor. Later calls never touch CapaLens.

### The tools

![MCP tools at a glance](images/05-tools.en.png)

v0.4.8 exposes 15 tools, all read-only:

| Group | Tool | Purpose |
|---|---|---|
| Curated catalog | `search_software` | Find functions by task / conditions; supports `task`, `businessTask` ids, environment filters |
| | `get_software` | Full record of one product (fields selectable) |
| | `compare_software` | Up to four entries side by side |
| | `get_integration_guide` | Integration guide and checklist |
| | `list_rankings` | Interest / rating rankings |
| | `get_review_summary` | Review summary (returns empty rather than fabricate) |
| | `get_usage_observations` | Anonymous usage observations (withheld below a threshold) |
| Work-path assessment | `assess_work_path` | Assess a task against a preset path (fix pending in v0.4.8) |
| Source candidates | `candidate_search_software` and six others | Search, read, get guides for and compare 11,382 registry candidates; the rankings / reviews / observations tools return empty by design |

Two practical tips:

1. **Ask for compact fields first, then fetch details by id.** Requesting every detailed field can exceed a client's size limit; take ids, names and condition summaries, then `get_software` as needed.
2. **The candidate pool and the curated catalog are different bars.** Candidates are official MCP registry metadata — documentation unreviewed, interfaces untested — but they often carry a remote server URL; curated entries have been documentation-reviewed. The two are not yet linked; v0.5.0 plans to connect them.

Every response ends with a fixed scope notice: evidence only — no planning, no guarantees, no calling on your behalf; "unknown" means no evidence yet, not unsupported.

## 4. Taking the result with you

**Copy for AI (from v0.5.0).** A "copy for AI" button on the result card produces a compact text block — the interpreted query, each candidate's id, condition states and evidence links, plus a scope line — ready to paste into any AI conversation. For example:

```
[CapaLens access card · data version 163ae635 · 2026-10-21]
Notion MCP (official, remote MCP, OAuth required)
Capabilities: search workspace; read and update pages; create pages and databases
Conditions: official source ✓ | read-only access ✗ (includes write) | data in-country ? (no evidence yet)
Evidence: developers.notion.com official docs (documentation review, not call-tested)
Scope: CapaLens provides evidence only; you confirm connection and authorization in your client.
Re-check: CapaLens MCP get_software id=notion
```

The last line tells the receiving AI how to come back to CapaLens and verify — so what you forward is not a conclusion but a verifiable lead.

**Access cards and "use it in my AI" (planned).** In coming versions each integration gets a stateless access-card link: whoever opens it sees conditions and evidence first, then adds the integration to their own client in one click.

![“Use it in my AI” flow](images/05-one-click.en.png)

The flow: click "use it in my AI" → pick your client → confirm (the server URL comes from the catalog and cannot be edited; credentials are described as "how to obtain," never stored) → one click, and the client shows its own install prompt → if the link fails, copy the config and add it by hand. Cursor and VS Code use install links; Claude Code uses a one-line command; other apps take the remote URL; API and CLI integrations get a Markdown "integration note for AI" you can save as a rule or skill file.

The red lines do not move: no installing on your behalf, no credential collection, no call relaying. Every addition is confirmed in your own client.

## 5. Common questions

**I can't find what I'm looking for.** Chinese-language need search is still the biggest gap at this stage, and English queries sometimes hit where Chinese ones miss; v0.5.0 brings need routing and synonym mapping. Meanwhile, try an English keyword, a business-need id (such as `review-customer-tickets`) or the product name. Zero-result queries are logged (without personal data) and feed our listing priorities.

**What does "unknown" mean?** We have no evidence — not that the feature is unsupported. Relax that condition and search again, check the official docs, and tell us through the correction channel.

**How often is information updated?** Every record carries its check date. Continuous monitoring and automatic re-testing roll out from v0.5.2. Until then, treat the vendor's current documentation as authoritative, especially on pricing and permissions.

**Does CapaLens cost money?** Queries are free. Paid features, if any, will be continuous checks, change alerts and team review records, charged to the party using the evidence; we do not charge the vendors being checked.

---

*Screens and tools described here reflect v0.4.8 as live in October 2026. Features marked "from v0.5.0" or "planned" are not yet live; actual releases govern.*
