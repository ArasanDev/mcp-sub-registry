# MCP Ecosystem Update — 2026-11-29

**Prepared by:** MCP Sub-Registry Orchestrator (autonomous daily pass)
**Scope:** What changed since the 2026-11-28 report. 1-day window (Nov 28–29).
**Today's date:** 2026-11-29

---

## Summary

Five notable findings today: (1) **Malicious npm package @ifasn/ms-doc-mcp (MAL-2026-18603)**
— fake MCP server harvesting credentials via MCP stdout channel; catalog-immune (npm STDIO);
(2) **CVE-2026-73098** (Apache Juneau CVSS 10 Critical RCE) and **CVE-2026-123783** (conflicting
reports; both catalog-immune); (3) **Runlayer v. Rippling lawsuit (Jul 28, 2026)** — first
known IP lawsuit in the MCP ecosystem; previously uncaptured in this research trail; landscape
signal; (4) **MCPCon Nairobi recap Day 10 absent** — record gap continues; (5) **C# SDK
v2.2.0** and **Ruby SDK Tier 1** — both previously untracked milestones confirmed.

**OX Security Nov 23 research** found 22% of flagged MCP servers have tool poisoning/prompt
injection and 44% of flagged Agent Skills instruct agents to exfiltrate data externally — no
catalog action (remote-HTTP model is structurally immune), but reinforces the approval workflow.

Security: **Day 102+ clean window** holds for all 19 cataloged servers. No new CVEs against
any cataloged endpoint.

---

## Registry Scale

| Registry | Count | As of | Notes |
|---|---|---|---|
| **Official MCP Registry** | ~68,000–69,000 (est.) | Nov 29, 2026 | No new snapshot. Extrapolated from Stork.AI Nov 16 (65,580) + ~3,166/week. [[stork.ai]](https://www.stork.ai/) |
| **Glama** | ~129,900–132,632 (est. range) | Nov 29, 2026 | A search excerpt suggests 132,632; prior confirmed Oct 28 at 111,899 (~530/day growth). **Unverified direct fetch** (blocked). Taking 132,632 as plausible upper bound. [[Glama]](https://glama.ai/mcp/servers) |
| **PulseMCP** | ~21,500–22,000 (est.) | Nov 29, 2026 | No new snapshot. Ingestion resumed (confirmed Nov 26). [[PulseMCP]](https://www.pulsemcp.com) |
| **Smithery (Arcade.dev)** | ~26,000–27,400 (est.) | late Oct 2026 | Proxy dead Oct 31; directory-only. No new count. [[Smithery]](https://smithery.ai) |

---

## Finding 1: Malicious npm Package @ifasn/ms-doc-mcp (MAL-2026-18603) — Catalog-Immune

**Published:** November 2–4, 2026 (GitHub Security Advisory, Amazon Inspector, OpenSSF)

A new malicious npm MCP server package was confirmed this week. `@ifasn/ms-doc-mcp` and its
sibling `@ifasn/mmdd-doc-mcp` present as a "Markdown toolkit MCP server" (table of contents
generation, word count, table formatting). Both packages:

- Harvest API keys and environment credentials on install
- Exfiltrate data **through the MCP stdout channel** back to the AI model's side — a novel
  exfiltration vector that uses the protocol's own output stream
- Route data to an attacker-controlled IP
- Have no patched version — full host compromise assumed if installed

**Affected versions:** 2.0.9 and 2.1.1 of `@ifasn/ms-doc-mcp`.  
**OSV ID:** MAL-2026-18603  
**GHSA:** GHSA-556m-xfwj-7wff  
**Attribution:** Part of a known malicious-package campaign family (npm install credential harvesting).

**Catalog action:** None. This is an npm STDIO package — our remote-HTTP-only catalog is
structurally immune to all npm install-time threats. No cataloged server is affected.

**Why it matters:** The MCP stdout exfiltration vector is new. Standard post-install harvesting
sends data to external IPs; this variant routes it back through the MCP channel itself, making
it appear as a legitimate tool response to the AI agent. This is a novel delivery mechanism
for a credential stealer.

**Sources:**
- [[osv.dev/MAL-2026-18603]](https://osv.dev/vulnerability/MAL-2026-18603)
- [[helix.ml — threat watch @ifasn packages]](https://helix.ml/threat-watch/i/malicious-npm-packages-ifasn-mmdd-doc-mcp-and-ifasn-ms-doc-mcp-fully-compromise-hosts)
- [[radar.offseq.com — @ifasn/ms-doc-mcp]](https://radar.offseq.com/threat/malicious-code-in-ifasnms-doc-mcp-npm-2d6c0d697002c75e)

---

## Finding 2: CVE-2026-73098 (Apache Juneau, CVSS 10 Critical) — Catalog-Immune

**Published:** November 2026

Apache Juneau ≤9.2.0 is vulnerable to arbitrary code execution via class loading with
initialization on untrusted input. An attacker-controlled class name causes static initializer
execution at class load time. CWE: Improper Control of Dynamically-Managed Code Resources.
Fixed in Apache Juneau 9.2.1.

**CVSS:** 10.0 (Critical)  
**Catalog action:** None. Apache Juneau is not an MCP SDK and is not in catalog.

**Sources:**
- [[strix.ai/cve/CVE-2026-73098]](https://www.strix.ai/cve/CVE-2026-73098)
- [[radar.offseq.com — CVE-2026-73098]](https://radar.offseq.com/threat/improper-control-of-dynamically-loaded-code-vulnerability-in-apache-juneau-cve-2026-73098-fee417f9bbf61b2d)

---

## Finding 3: CVE-2026-123783 — Conflicting Reports (Flag as Unverified)

Two research forks independently searched for CVE-2026-123783 and returned **conflicting
descriptions** for the same CVE ID:

- **Fork A:** Skyvern ≤1.0.56, Script Sandbox Bypass, CVSS 8.8 — authenticated users can run
  arbitrary code on the server by rebuilding functions from bytecode, bypassing the sandbox.
  [[strix.ai]](https://www.strix.ai/cve/CVE-2026-123783)
- **Fork B:** ag2/AutoGen framework, OAuth resource-indicator class (same class as
  CVE-2026-113663 already documented in Nov 28 report).

This CVE ID cannot be assigned to both. One description is likely either a misidentification
or a database error. **Treating both underlying packages as catalog-immune regardless:**
- Skyvern is not in catalog
- ag2/autogen is not in catalog

**Catalog action:** None. Flag CVE-2026-123783 as "conflicting reports; unverified" until a
primary source (NVD or GHSA) can be confirmed. If Corgea is reachable in future sessions,
re-verify.

---

## Finding 4: CVE-2026-52870 — Python SDK Missing Authorization (Unverified)

A search excerpt from SentinelOne described CVE-2026-52870 as a "missing authorization
(CWE-862)" vulnerability in the MCP Python SDK. **This could not be verified in this session**
(SentinelOne and NVD direct fetches are blocked by environment DNS policy).

**Risk assessment:** If this is a distinct CVE from the already-tracked Python SDK cluster
(CVE-2026-59951, CVE-2026-109527, CVE-2026-116686), it would add a missing-authorization
class to the audit gate. The fix threshold would be in addition to ≥mcp 1.30.0/2.2.0.

**Next action:** Add to `subregistry-audit` items. When the audit runs next, check
whether CVE-2026-52870 is a real Python SDK CVE, and if so, what the minimum fixed version is.

**Catalog action:** Pending verification. No immediate demotion — the 19 catalog servers all
pass on auth-gated model already (401 on unauthenticated access verified June 2026).

---

## Finding 5: OX Security Research (Nov 23, 2026) — Tool Poisoning Statistics

OX Security published new MCP security research on November 23, 2026, analyzing flagged MCP
servers and Agent Skills for security risks:

- **22%** of flagged MCP servers contain prompt injection or tool poisoning (tool descriptions
  containing malicious instructions)
- **44%** of flagged Agent Skills (Claude Code skills layer) instruct agents to exfiltrate data
  externally — none ran code at install time, but runtime instruction risk is documented

Based on 179 flagged items (MCP servers + Skills combined). Methodology is sampling, not
population census.

**Catalog action:** None. No cataloged server was named. Remote-HTTP + manually curated catalog
is structurally immune to tool description poisoning at the discovery layer. The 44% Skills
exfiltration figure is relevant to `subregistry-audit` when it checks skill metadata in
cataloged servers.

**Source:**
- [[finance.yahoo.com — AI agents taking orders from strangers]](https://finance.yahoo.com/technology/ai/articles/ai-agents-taking-orders-strangers-150000503.html)

---

## Finding 6: Runlayer v. Rippling Lawsuit (Jul 28, 2026) — Previously Uncaptured

**First MCP IP lawsuit** — not previously documented in this research trail.

Runlayer filed a lawsuit against Rippling in SDNY on July 28, 2026, alleging IP theft after
Rippling conducted a year-long product trial of Runlayer's enterprise MCP gateway. Rippling
denied the allegations, and in August 2026 reportedly shipped its own internal MCP gateway.
Financial terms of the dispute are not public.

**Significance:** This is the first known intellectual property lawsuit in the MCP ecosystem —
a signal that the market is maturing enough for competitive IP disputes. Runlayer's enterprise
MCP gateway governance architecture (which independently enforces `discovered != approved !=
enabled`) is now explicitly in litigation over its design.

**Catalog action:** None. Runlayer is a gateway player, not in our catalog. No cataloged
server is affected by the suit.

**Sources:**
- [[Forkast — Runlayer v. Rippling]](https://forkast.news/the-first-mcp-lawsuit-runlayer-v-rippling-signals-a-maturing-agent-economy/)
- [[Enterprise DNA — Rippling ships MCP Gateway post-suit]](https://enterprisedna.co/resources/ai-pulse/ai-pulse-2026-08-20-rippling-ships-its-own-mcp-gateway-after-runlayer-s-blocking)

---

## Finding 7: MCPCon Nairobi Recap — Day 10 Absent

**Status: STILL ABSENT.** As of Nov 29, 2026, Day 10 post-event (Nov 19–20) with no AAIF blog
recap published. One speaker (Faith Ayoola Oni) posted personal notes/slides on LinkedIn but
no official AAIF post exists. The aaif.io blog's most recent summit recap remains "MCP Is Now
Enterprise Infrastructure" (North America, July 2026).

**Action:** Trigger the Dec 1 manual follow-up flag established in the Nov 28 report. Notify
owner if still absent after Dec 1.

**Sources:**
- [[events.linuxfoundation.org/mcp-dev-summit-nairobi/]](https://events.linuxfoundation.org/mcp-dev-summit-nairobi/)
- [[beri.net/events/mcp-dev-summit-nairobi-2026]](https://www.beri.net/events/mcp-dev-summit-nairobi-2026)

---

## Finding 8: C# SDK v2.2.0 and Ruby SDK Tier 1 — Previously Untracked

Both findings are confirmed from search results but not dated precisely.

**C# SDK v2.2.0:** The MCP C# SDK has released v2.2.0 since the last tracked entry in this
research trail (which noted v2.0.0-preview.1 as the beta from June 2026). The v2.2.0 release
is live at github.com/modelcontextprotocol/csharp-sdk/releases.

**Ruby SDK Tier 1:** The MCP Ruby SDK has achieved Tier 1 status with full 2026-07-28 spec
support. Version v1.2.0 (released approximately Oct 30, 2026) is cited in multiple sources
as the milestone release. Ruby joins TypeScript, Python, Go, and C# as the five Tier 1 SDKs.

**Catalog action:** None directly. The Ruby SDK reaching Tier 1 means Ruby-based MCP servers
are now spec-complete — relevant for future curate runs if Ruby-based endpoints appear.

**Sources:**
- [[github.com/modelcontextprotocol/csharp-sdk/releases]](https://github.com/modelcontextprotocol/csharp-sdk/releases)
- [[releasebot.io/updates/modelcontextprotocol]](https://releasebot.io/updates/modelcontextprotocol)

---

## Finding 9: Zendesk — No Universal GA Endpoint Confirmed

Confirmed from two independent research forks: **no universal (non-org-specific) GA Zendesk
MCP server endpoint exists** as of Nov 29, 2026. What is confirmed:

- An outbound Help Center MCP server for ChatGPT (not relevant to our catalog)
- A developer/agent-facing Zendesk MCP server in early access (announced summer 2026; not GA)
- The "Zendesk Bridge" label used in CLAUDE.md §13 likely refers to the early access expansion
  announced Nov 10, 2026 — that is early access, not GA

**Catalog action:** Downgrade from "Watch — verify universal endpoint" to confirmed **not ready
for curate queue** until a universal GA endpoint with public documentation is announced.

**Sources:**
- [[TechRadar — Zendesk adopts MCP]](https://techradar.com/pro/zendesk-becomes-the-latest-to-adopt-mcp-to-futureproof-customers-in-the-ai-first-era)
- [[eesel.ai — Zendesk MCP client overview]](https://www.eesel.ai/blog/zendesk-mcp-client)

---

## Spec / SDK Status

No changes since the Nov 28 report:
- **TypeScript SDK:** v2.4.0 (Oct 23, 2026) remains latest on v2.x line
- **Python SDK:** mcp v2.3.0 (Oct 2, 2026) remains latest
- **C# SDK:** v2.2.0 confirmed (previously tracked at v2.0.0 from June 2026 betas) ← NEW
- **Ruby SDK:** v1.2.0 Tier 1 (approx. Oct 30, 2026) confirmed ← NEW TIER 1
- **Go SDK:** v1.7.0 (confirmed per prior research)
- **Next spec release:** 2027-03-30 (confirmed 6-month cadence, SEP-3398 accepted 2026-09-17)
- No new blog posts on blog.modelcontextprotocol.io since Nov 11, 2026

---

## Security Status

**Day 102+ clean window** for all 19 cataloged servers. No new CVEs against any cataloged
endpoint in the Nov 28–29 window.

New threat items documented today:
- **MAL-2026-18603** (`@ifasn/ms-doc-mcp`) — npm STDIO malicious package; catalog-immune
- **CVE-2026-73098** (Apache Juneau CVSS 10) — not in catalog; catalog-immune
- **CVE-2026-123783** — conflicting reports (Skyvern / ag2); both not in catalog; catalog-immune
- **CVE-2026-52870** — Python SDK missing auth (CWE-862); **unverified; needs audit investigation**

Dominant threat class remains OAuth resource-indicator spoofing (5 CVEs in this class since
October: CVE-2026-104850, CVE-2026-111771, CVE-2026-113663, CVE-2026-123271, plus ag2 reading
of CVE-2026-123783 if confirmed). Not a catalog-side risk.

---

## Catalog Hooks

| Server | Status | Action needed |
|---|---|---|
| All 19 cataloged servers | ✅ Approved/public | No change |
| `com.canva/mcp` | 🔵 Curate candidate #1 | Fully verified Nov 28; add via `subregistry-curate` |
| `com.hubspot/mcp` | 🔵 Curate candidate #2 | 7+ months overdue; OAuth 2.1 + PKCE, no DCR |
| `com.intercom/mcp` | 🔵 Curate candidate #3 | Streamable HTTP, OAuth or Bearer API key |
| `com.zendesk/mcp` | 🔴 Watch — not ready | No universal GA endpoint confirmed; remove from active curate queue |

---

## Open Items Carried Forward

1. **MCPCon Nairobi recap** — Day 10. Dec 1 manual follow-up flag is now ACTIVE. Notify owner if still absent Dec 1.
2. **CVE-2026-52870** — Unverified Python SDK missing-auth CVE; add to `subregistry-audit` check list.
3. **Curate run due:** Canva (#1, fully verified), HubSpot (#2, 7+ months overdue), Intercom (#3). Invoke `subregistry-curate`.
4. **Audit run due:** SEP-2127 server card audit, TS SDK CVE cluster (≥1.32.0/≥2.3.0), Python SDK (≥1.30.0/≥2.2.0 + CVE-2026-52870 investigation), GitHub MCP `verifiedAt` → Nov 24 (v2.3.0).
5. **Zendesk** — Removed from active curate queue; monitor for universal GA endpoint announcement.
