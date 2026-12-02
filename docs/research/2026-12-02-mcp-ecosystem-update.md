# MCP Ecosystem Update — 2026-12-02

**Prepared by:** MCP Sub-Registry Orchestrator (autonomous daily pass)
**Scope:** What changed since the 2026-12-01 report. 1-day window (Dec 1–Dec 2).
**Today's date:** 2026-12-02

---

## Summary

Five findings today: (1) **AWS re:Invent 2026 in progress** (Nov 30–Dec 4) — AgentCore
governance deepening with Cedar/Dogwood per-tool-call policy rules, AWS IAM for Agents
identity, and AWS Continuum supply-chain guardrail; no new catalogable public endpoint
announced yet, but MCP governance posture at AWS is materially advancing; check again
Dec 4–5 after keynotes close. (2) **Five new catalog-immune CVEs** surfaced
(Dec 1–2 batch): CVE-2026-140133 (mcp-use, CVSS 7.3), CVE-2026-140424 (markdownify-mcp,
CVSS 8.7), CVE-2026-140426 (gitlab-mcp, CVSS 5.3), CVE-2026-137931 (AWS Toolkit extension
incomplete fix), CVE-2026-29791 (Agentgateway proxy). (3) **CVE-2026-51994** (mcp-remote
SSRF via WWW-Authenticate header, affects v0.1.32–0.1.38) — client tool, not a cataloged
server; catalog-immune but operators using mcp-remote to connect to cataloged servers should
update. (4) **Intercom tool count confirmed at 14** (official docs; prior tracking said
13–15; range was correct). (5) **December 2026 MCP spec release confirmed cancelled** —
Arcade.dev confirms next spec release is 2027-03-30 (already in §13 but source is now
independently confirmed).

Security: **Day 105+ clean window** holds for all 19 cataloged servers.

---

## Registry Scale

| Registry | Count | As of | Notes |
|---|---|---|---|
| **Official MCP Registry** | ~66,200–68,000 (est.) | Dec 2, 2026 | No new snapshot. Stork.AI Nov 16 confirmed 65,580; extrapolated at ~200–300/week. [[registry.modelcontextprotocol.io]](https://registry.modelcontextprotocol.io) |
| **Glama** | ~130,230–131,060 (est.) | Dec 2, 2026 | No direct Dec 2 fetch (network blocked). Oct 28 confirmed 111,899 (eSEOspace); 35-day extrapolation at ~530/day (+18,550). [[Glama]](https://glama.ai/mcp/servers) [[eSEOspace]](https://eseospace.com/blog/glama-mcp/) |
| **PulseMCP** | ~21,500–22,000 (est.) | Dec 2, 2026 | No new snapshot (network blocked). Ingestion resumed Nov 26; count static. [[PulseMCP]](https://www.pulsemcp.com) |
| **Smithery (Arcade.dev)** | 27,365+ (self-reported) | Oct 31, 2026 | Directory-only; proxy dead Oct 31. No count change. [[Smithery]](https://smithery.ai) [[Smithery notice]](https://smithery.ai/future) |

---

## Finding 1: AWS re:Invent 2026 — AgentCore MCP Governance Deepening

**AWS re:Invent 2026** is running Nov 30–Dec 4 in Las Vegas. No new catalogable public
MCP endpoint has been announced, but the MCP governance posture at AWS is materially
deepening:

- **AgentCore Gateway**: Cedar/Dogwood policy rules now check every MCP tool call before
  forwarding; fine-grained per-tool-call governance. All AgentCore features remain
  per-tenant (org-specific URLs) — not catalogable.
- **AgentCore Policy**: explicit per-tool-call policy enforcement layer for MCP tool
  calls.
- **AgentCore Connections (preview)**: links agents to enterprise tools; MCP likely
  included as a connection type.
- **AWS IAM for Agents**: each AI agent gets a verifiable identity (IAM principal with
  an agent identity). Relevant to future `identity` fields in the catalog schema when
  verifiable agent identity becomes a trust signal.
- **AWS Continuum**: supply-chain guardrail that reportedly screens and blocks malicious
  MCP servers at the gateway layer. Sixth independent enterprise architecture
  enforcing `discovered != approved != enabled`.

**`com.aws/mcp` and `com.aws/mcp-knowledge` catalog impact:** None. Both entries
remain approved/public. AgentCore features are gateway-layer additions, not changes
to the upstream AWS MCP Server GA product (`com.aws/mcp`).

**Action:** Check AWS What's New feed Dec 4–5 after keynotes close for any new public
MCP server endpoint announcements.

**Sources:**
- [[Investing.com re:Invent keynote coverage]](https://www.investing.com/news/transcripts/aws-at-reinvent-2026-betting-on-the-agentic-cloud-93CH-5059875)
- [[Constellation Research AgentCore analysis]](https://www.constellationr.com/insights/news/aws-ai-agent-optimization-will-move-cost-task-over-tokens)
- [[AWS AgentCore docs]](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)

---

## Finding 2: Five New CVEs — All Catalog-Immune (Dec 1–2 Batch)

Five CVEs surfaced in the Dec 1–2 window. None affect the 19 cataloged remote-HTTP servers.

### CVE-2026-140133 (mcp-use, CVSS 7.3 High)
Code injection via the `CodeExecutor` capability in `mcp-use` ≤v1.7.1. `mcp-use` is a
Python LLM/agent orchestration client framework — not an MCP server. Catalog-immune (not
a hosted HTTP server endpoint).
[[zerohour.day]](https://zerohour.day/cves/CVE-2026-140133)
[[offseq]](https://radar.offseq.com/threat/a-vulnerability-was-determined-in-mcp-use-up-to-171-cve-2026-140133-d80ed2c46ce4a95f)

### CVE-2026-140424 (markdownify-mcp, CVSS 8.7 High)
Path traversal in `markdownify-mcp` before v1.2.0 — local STDIO file-conversion tool.
Catalog-immune (not a cataloged remote HTTP endpoint, STDIO only).
(Source: search aggregator; hol.org blocked in this environment)

### CVE-2026-140426 (gitlab-mcp, CVSS 5.3 Medium)
Project allowlist bypass in community `gitlab-mcp` before v3.0.0. STDIO/local developer
tool. Catalog-immune (not in catalog; `com.atlassian/mcp` is the cataloged Atlassian
endpoint, not a GitLab community package).
(Source: search aggregator; hol.org blocked in this environment)

### CVE-2026-137931 (AWS Toolkit VS Code extension, incomplete fix for CVE-2026-12957)
Incomplete fix for the previously-known Language Servers / AWS Toolkit VS Code extension
CVE. This is a developer IDE extension — distinct from `com.aws/mcp` (the AWS MCP Server
for the Agent Toolkit, a GA HTTP endpoint). Catalog-immune.
[[AWS Security Bulletin 2026-047]](https://aws.amazon.com/security/security-bulletins/2026-047-aws/)

### CVE-2026-29791 (Agentgateway, CVSS 6.5 Medium)
Missing sanitization in Agentgateway MCP-to-OpenAPI translation component (fixed in
v0.12.0). Agentgateway is a proxy/translation tool — not a cataloged MCP server endpoint.
Published March 2026, resurfacing in aggregators Dec 1–2. Catalog-immune.
[[NVD CVE-2026-29791]](https://nvd.nist.gov/vuln/detail/CVE-2026-29791)
[[OSV CVE-2026-29791]](https://osv.dev/vulnerability/CVE-2026-29791)

---

## Finding 3: CVE-2026-51994 — mcp-remote SSRF via WWW-Authenticate Header

**Package:** `mcp-remote` (npm, the client proxy used to connect local MCP clients to
remote MCP servers)
**Affected versions:** v0.1.32–v0.1.38
**Fix:** ≥v0.1.39 (verify exact patched version before deploying)
**Flaw:** SSRF via attacker-controlled `WWW-Authenticate` header on a compromised or
malicious remote server — the `mcp-remote` client follows redirects without validating
the host, allowing a malicious server to cause the client to make internal network requests.

**Catalog impact:** None. `mcp-remote` is a CLIENT tool, not a cataloged server. All
19 catalog entries are trusted, auth-gated remote HTTP servers; a malicious
`WWW-Authenticate` redirect would only affect clients connecting to untrusted servers.

**Operator note:** Organizations using `mcp-remote` to test or connect to remote
cataloged servers should update to ≥v0.1.39. This reinforces the catalog's value as
a pre-vetted allowlist — connecting via mcp-remote to our cataloged servers is safe;
the risk is connecting to unknown endpoints.

(Source: security fork research; NVD/OSV confirmation pending for this CVE ID)

---

## Finding 4: Intercom Tool Count Confirmed — 14 Tools

Official Intercom MCP docs confirm **14 tools** (conversations, contacts, Help Center
articles, users, companies, tags). Prior tracking used range "13–15" which was correct
but imprecise. No AU endpoint is supported (US: `mcp.intercom.com/mcp`, EU:
`mcp.eu.intercom.com/mcp`). Auth: OAuth or Bearer API key (operator choice).

This is a **curate candidate** (Comms & Support group), unchanged priority (#3 after
HubSpot and Canva in the current curate queue).

**Sources:**
- [[Intercom MCP docs]](https://developers.intercom.com/docs/guides/mcp)
- [[Intercom integrations page]](https://www.intercom.com/integrations/connectors/intercom-mcp-server)

---

## Finding 5: December 2026 MCP Spec Release Cancelled — March 2027 Confirmed

The December 2026 MCP spec release has been formally cancelled; next release is
**2027-03-30** (confirmed by Arcade.dev, independently corroborating the already-captured
MCP blog statement from November 11, 2026).

This is already in `CLAUDE.md` §13, but the cancellation is now confirmed from a second
independent source.

**Source:**
- [[Arcade.dev MCP26 reference]](https://www.arcade.dev/mcp26)
- [[MCP Blog Nov 11, 2026 — release cadence formalized]](https://blog.modelcontextprotocol.io/posts/release-cadence/)

---

## Security Window

**Day 105+ clean** — no CVE or incident affects any of the 19 cataloged remote-HTTP servers:

`com.deepwiki/mcp` · `com.github/mcp` · `com.slack/mcp` · `com.notion/mcp` ·
`com.cloudflare/mcp` · `com.sentry/mcp` · `com.linear/mcp` · `com.figma/mcp` ·
`com.neon/mcp` · `com.supabase/mcp` · `com.atlassian/mcp` · `com.stripe/mcp` ·
`com.vercel/mcp` · `com.asana/mcp` · `com.webflow/mcp` · `com.exa/mcp` ·
`com.context7/mcp` · `com.aws/mcp-knowledge` · `com.aws/mcp`

Remote-HTTP + auth-gated model is structurally immune to all STDIO, npm supply-chain,
path traversal, code injection, and local-proxy CVEs documented in this report.

---

## Catalog Hooks

No action required on any cataloged server today.

**Pending next actions (unchanged):**
1. **`subregistry-curate`** — Comms & Support + Creative group: HubSpot (#1), Canva (#2),
   Intercom (#3; tool count now confirmed 14).
2. **`subregistry-audit`** — bump `verifiedAt` for `com.github/mcp` to Nov 24, 2026 (v2.3.0);
   verify TS SDK and Python SDK vendor gates.
3. **Post-re:Invent check (Dec 4–5):** scan AWS What's New for any new catalogable public
   MCP server announcements from re:Invent 2026 keynotes.

---

## SDK Versions (Unchanged)

| SDK | Latest stable | Notes |
|---|---|---|
| Python `mcp` | 2.3.0 (Oct 2, 2026) | No new release |
| TypeScript `@modelcontextprotocol/sdk` | 1.32.2 | No new release |
| Go `mcp-go` | — | No new release noted |
| C# | 2.2.0 | No new release |
