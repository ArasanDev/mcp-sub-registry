# MCP Ecosystem Update — 2026-12-03

**Prepared by:** MCP Sub-Registry Orchestrator (autonomous daily pass)
**Scope:** What changed since the 2026-12-02 report. 1-day window (Dec 2–Dec 3).
**Today's date:** 2026-12-03

---

## Summary

Four findings today: (1) **Registry scale updated** — Glama homepage now shows ~122,052
servers (undated; +10,153 vs. confirmed Oct 28 figure of 111,899; ~282/day net-new rate);
PulseMCP confirmed 21,523 as of Nov 20, 2026 (Tygart Media snapshot — first dated count
below our ~21,500–22,000 range estimate). (2) **Previously uncaptured Oct 2026 finding:
OpenCode RCE via MCP OAuth** — critical (CVSS 9.8 proposed) code-execution flaw in
OpenCode AI coding agent, fixed Sep 28 / disclosed Oct 19, 2026 by Pillar Security; no
CVE filed; catalog-immune but reinforces curated-allowlist value. (3) **Previously
uncaptured Nov 24, 2026 finding: Anthropic 700M milestone + File Uploads** — Anthropic
officially confirmed >700M monthly SDK downloads and >10,000 MCP connectors for Claude
(Nov 24, 2026 blog post); also announced File Uploads (rolling out) as a fourth new MCP
feature alongside Skills, Tasks, and Elicitation; partial capture existed but these
specific data points were not in our research trail. (4) **AWS re:Invent 2026 final
day** (Dec 3–4) — no new catalogable MCP endpoints announced in indexed search results;
conference closes Dec 4; monitoring continues.

Security: **Day 106+ clean window** holds for all 19 cataloged servers. No new CVEs
affecting catalog servers found in Dec 3 research.

---

## Registry Scale

| Registry | Count | As of | Notes |
|---|---|---|---|
| **Official MCP Registry** | ~66,200–68,000 (est.) | Dec 3, 2026 | No new snapshot. Stork.AI Nov 16 confirmed 65,580; extrapolated at ~200–300/week. [[registry.modelcontextprotocol.io]](https://registry.modelcontextprotocol.io) |
| **Glama** | **~122,052** (homepage, undated) | Dec 3, 2026 | Homepage shows 122,052 servers, 47,260 connectors, 1,375,166 tools. Last confirmed dated snapshot: Oct 28 = 111,899 (eSEOspace). Implies +10,153 in ~36 days → ~282/day net-new rate (down from prior ~530/day extrapolation). [[Glama]](https://glama.ai/mcp/servers) |
| **PulseMCP** | **21,523** (Nov 20, 2026) | Nov 20, 2026 | First dated snapshot at this count — lower end of our ~21,500–22,000 est. range. Ingestion resumed Nov 26; may have ticked up since. 593 MCP clients also tracked. [[PulseMCP]](https://www.pulsemcp.com) |
| **Smithery (Arcade.dev)** | 27,365+ (self-reported) | Oct 31, 2026 | Directory-only; proxy dead Oct 31. No count change. [[Smithery]](https://smithery.ai) |

---

## Finding 1: Glama Scale Recalibrated — ~122,052 Servers

Glama's homepage currently shows **122,052 MCP servers, 47,260 MCP connectors,
1,375,166 MCP tools**. This is undated but represents the highest count we have
recorded and is likely a recent (late Nov / early Dec 2026) snapshot.

The last confirmed dated count was **111,899 on Oct 28, 2026** (eSEOspace review).
That implies +10,153 in approximately 36 days → **~282/day net-new rate**. This is
materially below our prior extrapolation of ~530/day (derived from an earlier growth
period). The deceleration is plausible: larger directories grow faster at smaller
absolute sizes, and the market is maturing.

**Scale recalibration:** Prior CLAUDE.md §13 estimate of "~130,230–131,060" was based
on the 530/day extrapolation over 35 days from Oct 28. The new homepage figure of
122,052 (undated, likely 1–5 weeks after Oct 28) suggests the true current count is
closer to **~122,000–124,000** using the revised ~282/day rate.

**Catalog impact:** None directly. Reinforces the trust gap: ~122k indexed vs. 19 approved.

**Sources:**
- [[Glama homepage]](https://glama.ai/mcp/servers) (undated live count)
- [[eSEOspace Glama review — Oct 28, 2026]](https://eseospace.com/blog/glama-mcp/)

---

## Finding 2: OpenCode RCE via MCP OAuth (Oct 2026 — Previously Uncaptured)

**Previously uncaptured finding from October 2026.** Surfaced in today's research trail.

**Product:** OpenCode (open-source AI coding agent by Anomaly Labs, a competitor to
Claude Code)
**Flaw:** Critical RCE triggered during MCP OAuth sign-in on **Windows and WSL only**
(Linux native unaffected)
**Mechanism:** A malicious or compromised MCP server supplies a crafted OAuth
authorization URL. When a developer starts MCP sign-in (`opencode mcp auth`), OpenCode
passes the URL to a browser-launch helper without validation — allowing arbitrary
command execution on the developer's machine. Having the server configured, or opening
a session, does not trigger it; only the explicit sign-in step does.
**Fix:** OpenCode v1.18.33 (released Sep 28, 2026)
**Disclosure:** October 19, 2026 by Pillar Security (private report Aug 29, 2026)
**CVE:** **None filed.** Anomaly patched it as a "refactor" with no CVE number and no
security advisory. Standard CVE feeds do not flag it.
**Severity:** CVSS 9.8 Critical (proposed by DeepInspect; not an official Anomaly rating)

**Catalog impact:** **Catalog-immune.** This is a client-side flaw in the OpenCode
AI coding agent, not a server-side issue in any of our 19 cataloged remote-HTTP
endpoints. Our catalog does not include OpenCode.

**Registry relevance:** This is the second major "no-CVE silent patch" in the MCP
ecosystem in 2026 (after the critical OpenCode fix in August also had no advisory,
per secondary sources). It reinforces the catalog's value as a pre-vetted allowlist:
developers connecting to our curated, trusted servers do not expose themselves to the
class of attack where a malicious OAuth endpoint launches code during sign-in. The
combination of auth-gated + catalog-approved servers is the structural mitigation.

**Sources:**
- [[The Hacker News — OpenCode flaw Oct 2026]](https://thehackernews.com/2026/10/opencode-flaw-lets-malicious-mcp.html)
- [[Forkast — no-CVE silent patch analysis]](https://forkast.news/critical-opencode-rce-was-patched-as-a-refactor-no-cve-exists-so-nothing-flags-it/)
- [[MCPMarket news aggregator]](https://mcpmarket.com/news/50d9b3cd-8f8a-4d3b-bed9-4422fb2f67d7)

---

## Finding 3: Anthropic Nov 24, 2026 Milestone — 700M+ Downloads + File Uploads

**Previously partially uncaptured finding from Nov 24, 2026.** Prior reports noted
Skills/Tasks/Elicitation GA but did not capture the specific download/connector
milestones or the File Uploads announcement.

On **November 24, 2026**, Anthropic published an official blog post announcing:

1. **>700 million monthly SDK downloads** — up from "close to half-a-billion" (July
   2026 release-day post, cited in §13 July 30 entry). The 700M figure is SDK package
   downloads across all Tier 1 SDKs (TypeScript, Python, Go, C#), not unique developers.
2. **>10,000 MCP connectors for Claude** — up dramatically from:
   - 950 "Claude lists" in July 2026 release post
   - 439 "Anthropic verified" (Aug 2, 2026 §13 entry)
   - The jump from 950→10,000+ reflects a methodology change: Anthropic is now
     counting all MCP surfaces (in-app catalog, web, etc.) not just the vetted
     connectors directory.
3. **Skills over MCP (public beta)** — servers ship reusable instruction bundles;
   Claude loads only when needed (already captured Nov 27).
4. **Tasks (GA)** — background long-running operations (already captured).
5. **Elicitation (GA)** — mid-call user input requests (already captured).
6. **File Uploads (rolling out soon)** — **NEW.** Claude can send PDFs, spreadsheets,
   and images to MCP servers without routing them through the context window. Not yet
   captured in our research trail.

**Catalog impact:** None for existing entries. File Uploads is relevant as a future
capability flag for catalog schema (a future `capabilities.file_upload: true` field
when the feature is fully GA and servers advertise support).

**Sources:**
- [[Anthropic blog — Skills over MCP, Tasks, and more]](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more)

---

## Finding 4: AWS re:Invent 2026 Final Day (Dec 3–4)

AWS re:Invent 2026 runs Nov 30–Dec 4 (Las Vegas). Today (Dec 3) is the penultimate
day; Dec 4 is the closing day. No new catalogable public MCP server endpoints have
been announced in indexed search results as of this research pass.

The standing action from yesterday's report remains active:

> **Post-re:Invent check (Dec 4–5):** scan AWS What's New feed for any new catalogable
> public MCP server announcements from re:Invent 2026 keynotes.

The AgentCore deepening already documented (Cedar/Dogwood per-tool-call policy, AWS
IAM for Agents, AWS Continuum) is gateway-layer product work, not a new catalogable
endpoint. `com.aws/mcp` and `com.aws/mcp-knowledge` remain unaffected.

**Sources:**
- [[AWS What's New — MCP Server GA]](https://aws.amazon.com/about-aws/whats-new/2026/05/aws-mcp-server/)
- [[AgentCore release notes]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)

---

## Security Window

**Day 106+ clean** — no CVE or incident affects any of the 19 cataloged remote-HTTP servers.

`com.deepwiki/mcp` · `com.github/mcp` · `com.slack/mcp` · `com.notion/mcp` ·
`com.cloudflare/mcp` · `com.sentry/mcp` · `com.linear/mcp` · `com.figma/mcp` ·
`com.neon/mcp` · `com.supabase/mcp` · `com.atlassian/mcp` · `com.stripe/mcp` ·
`com.vercel/mcp` · `com.asana/mcp` · `com.webflow/mcp` · `com.exa/mcp` ·
`com.context7/mcp` · `com.aws/mcp-knowledge` · `com.aws/mcp`

Remote-HTTP + auth-gated model is structurally immune to the OpenCode MCP OAuth RCE
class of attack (Finding 2) and all STDIO/npm supply-chain CVEs documented in this report.

---

## Catalog Hooks

No action required on any cataloged server today.

**Pending next actions (unchanged, priority order):**
1. **`subregistry-curate`** — Comms & Support + Creative group: HubSpot (#1), Canva (#2),
   Intercom (#3; tool count confirmed 14).
2. **`subregistry-audit`** — bump `verifiedAt` for `com.github/mcp` to Nov 24, 2026 (v2.3.0);
   verify TS SDK and Python SDK vendor gates.
3. **Post-re:Invent check (Dec 4–5):** scan AWS What's New for new public MCP server announcements.

---

## SDK Versions (Unchanged)

| SDK | Latest stable | Notes |
|---|---|---|
| Python `mcp` | 2.3.0 (Oct 2, 2026) | No new release |
| TypeScript `@modelcontextprotocol/server` | 2.4.0 (Oct 23, 2026) | No new release |
| Go | — | No new release noted |
| C# | 2.2.0 | No new release |
