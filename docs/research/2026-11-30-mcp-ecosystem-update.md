# MCP Ecosystem Update — 2026-11-30

**Prepared by:** MCP Sub-Registry Orchestrator (autonomous daily pass)
**Scope:** What changed since the 2026-11-29 report. 1-day window (Nov 29–30).
**Today's date:** 2026-11-30

---

## Summary

Four notable findings today: (1) **CVE-2026-52870 NOW CONFIRMED** — Python SDK CWE-862
missing auth in experimental task handlers, fixed `mcp>=1.27.2`; combined audit gate
`>=1.30.0` unchanged. (2) **CVE-2026-52869** appears on NVD — distinct from 52870, details
sparse; flagged for follow-up. (3) **ServiceNow MCP Registry** (GA Sep 10, 2026) is a
previously uncaptured enterprise player — eighth independent convergence on
`discovered != approved != enabled`. (4) New arXiv paper (2611.11104) systematically
catalogs MCP vulnerability classes.

MCPCon Nairobi recap gap is now **Day 11+** (event: Nov 19–20); no post-event write-up has
appeared on aaif.io or the Linux Foundation event page. The Dec 1 manual follow-up flag
fires tomorrow. No new SDK or spec releases Nov 29–30.

Security: **Day 103+ clean window** holds for all 19 cataloged servers.

---

## Registry Scale

| Registry | Count | As of | Notes |
|---|---|---|---|
| **Official MCP Registry** | ~66,000–68,000 (est.) | Nov 30, 2026 | No new snapshot. Stork.AI Nov 16 confirmed 65,580; extrapolated at ~200–300/week. [[registry.modelcontextprotocol.io]](https://registry.modelcontextprotocol.io) |
| **Glama** | ~129,700–130,000 (est.) | Nov 30, 2026 | No direct Nov 30 fetch. Oct 28 confirmed 111,899 (eSEOspace); 33-day extrapolation at ~530/day. [[Glama]](https://glama.ai/mcp/servers) [[eSEOspace]](https://eseospace.com/blog/glama-mcp/) |
| **PulseMCP** | ~21,500–22,000 (est.) | Nov 30, 2026 | No new snapshot. Ingestion resumed Nov 26; count static. [[PulseMCP]](https://www.pulsemcp.com) |
| **Smithery (Arcade.dev)** | 27,365+ (self-reported) | Oct 31, 2026 | Directory-only; proxy dead Oct 31. No count change. [[Smithery]](https://smithery.ai) [[Arcade blog]](https://arcade.dev/blog/smithery-joins-arcade) |

---

## Finding 1: CVE-2026-52870 CONFIRMED — Python SDK CWE-862 Missing Auth

**Status change:** UNVERIFIED → CONFIRMED  
**Published:** September 2026 (now indexed on SentinelOne, NVD, OpenCVE, The Hacker News)

**Flaw:** CWE-862 (Missing Authorization) in the MCP Python SDK's experimental Tasks
extension. When `server.experimental.enable_tasks()` is called, the default handlers for
`tasks/list`, `tasks/get`, `tasks/result`, and `tasks/cancel` did not scope tasks to the
creating session — any connected MCP client could read or cancel other clients' tasks
(broken object-level authorization).

**CVSS:** 7.6 HIGH  
**Fixed version:** `mcp>=1.27.2`  
**Affected range:** `>=1.23.0, <1.27.2`  
**Workaround:** Do not call `server.experimental.enable_tasks()` in production if unable to
upgrade.

**Combined audit gate remains unchanged:** `>=1.30.0` already covers CVE-2026-52870 (1.27.2)
alongside CVE-2026-116686 (1.30.0), CVE-2026-59951 (1.30.0), and CVE-2026-109527 (1.29.1).
No change to audit criteria for cataloged Python-SDK vendors — the `>=1.30.0` gate is
sufficient.

**Sources:**
- [[SentinelOne CVE-2026-52870]](https://www.sentinelone.com/vulnerability-database/cve-2026-52870/)
- [[The Hacker News]](https://thehackernews.com/2026/09/official-mcp-python-sdk-flaw-can-let.html)
- [[DEV Community CVE report]](https://dev.to/cverports/cve-2026-52870-cve-2026-52870-broken-object-level-authorization-bola-in-model-context-protocol-101)
- [[OpenCVE]](https://app.opencve.io/cve/CVE-2026-52870)

---

## Finding 2: CVE-2026-52869 — New NVD Entry (Sparse Details)

An NVD entry for **CVE-2026-52869** appears (distinct from CVE-2026-52870). Details are
sparse — no product, vendor, description, or score published yet on NVD. This follows the
pattern of the 52870 cluster appearing in sequence.

**Catalog action:** None pending — no enough information to assess. Flagged for follow-up
in next audit pass.

**Source:** [[NVD CVE-2026-52869]](https://nvd.nist.gov/vuln/detail/CVE-2026-52869)

---

## Finding 3: ServiceNow MCP Registry — Previously Uncaptured Enterprise Entrant

**GA date:** September 10, 2026  
**Previously uncaptured in this research trail**

ServiceNow shipped a first-party MCP Registry as a core platform feature:

- **Private registry**: combines internally discovered/CMDB-indexed servers + third-party
  certified servers + pre-configured curated enterprise connectors (Google Cloud BigQuery,
  Maps, Compute Engine, GKE, Cloud Storage, Cloud Databases, Cloud IAM confirmed at launch).
- **Governance model**: unapproved servers are visible in the registry but **not callable**
  — any attempt to call an unapproved tool triggers a governed approval-request workflow.
  This directly implements `discovered != approved != enabled`.
- **MCP servers shipped OOB (Sep 10):** ITSM (Incidents, Problems, Changes, Knowledge),
  ITOM (Discovery, Health), CMDB, SPM (Strategic Portfolio Management).

**Significance:** ServiceNow is the eighth major enterprise player to independently converge
on the `discovered != approved != enabled` boundary — joining JFrog, Runlayer, Obot, Palo
Alto/Prisma AIRS, Workato, Snowflake Cortex AI Gateway, and Microsoft MCP Firewall. The
pattern is now a recognized enterprise control, not a niche architectural choice.

**Catalog action:** Per-tenant SaaS deployment (org-specific URL) — not catalogable in
universal registry. Added to landscape.md watch list.

**Sources:**
- [[ServiceNow MCP Registry docs]](https://www.servicenow.com/docs/r/integrate-applications/mcp-registry.html)
- [[ServiceNow Available Enterprise MCP Registries]](https://www.servicenow.com/docs/r/u~ldaY8ZPxJiUgZ1Inf6mw/Qzr3XbhpWHvA0~3Vc_Vthw)
- [[ServiceNow ITSM MCP servers launch]](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376)

---

## Finding 4: CVE-2026-138033 (mcp-video-analyzer SSRF) — Catalog-Immune

An SSRF vulnerability in the community `mcp-video-analyzer` package (npm STDIO):
attacker-supplied video URLs cause the tool to fetch internal/metadata endpoints.

**CVSS:** 7.0 (CVSS 4.0) / 6.1 (CVSS 3.1)  
**Fixed:** `>=0.10.1`  
**Catalog action:** None — community npm STDIO package, not in catalog. Remote-HTTP-only
catalog is structurally immune.

**Source:** [[SentinelOne CVE-2026-138033]](https://www.sentinelone.com/vulnerability-database/cve-2026-138033/)

---

## Finding 5: arXiv 2611.11104 — MCP Security Vulnerability Dataset

A new academic paper "Tracing MCP Security Vulnerabilities: Constructing and Analyzing an
MCP Security Vulnerability Dataset" was indexed on arXiv. The dataset systematically
catalogs MCP vulnerability classes across registries and is a likely citable reference for
future audit criteria.

No catalog action warranted. Research reference.

**Source:** [[arxiv:2611.11104]](https://arxiv.org/pdf/2611.11104)

---

## MCPCon Nairobi Recap — Day 11+ Gap (Dec 1 Flag Fires Tomorrow)

The MCPCon Nairobi (Nov 19–20) post-event recap remains unpublished — now Day 11+. This
is the longest post-event gap in AAIF history. Session topics confirmed from the LF event
page include "Connecting Global Health" (Day 1) and "Translating MCP for non-English
servers" (Day 2). LinkedIn posts show individual attendees reflecting on the event but no
official AAIF blog post or LF summary has appeared.

The **Dec 1 manual follow-up flag is due tomorrow**. If no recap is published by Dec 1,
this should be noted in CLAUDE.md as "definitively post-event — no published recap."

**Sources:**
- [[LF Event page]](https://events.linuxfoundation.org/mcp-dev-summit-nairobi/)
- [[AAIF MCP project page]](https://aaif.io/projects/model-context-protocol)

---

## SDK / Spec Status (No New Releases)

| Component | Latest version | As of | Notes |
|---|---|---|---|
| TypeScript SDK | v2.4.0 / 1.32.2 | Oct 23, 2026 | No new Nov release |
| Python SDK (`mcp`) | v2.3.0 | Oct 2, 2026 | v1.30.0+ on 1.x line |
| Go SDK | v1.7.0 | 2026-07-28 release | Full 2026-07-28 support |
| Ruby SDK | v1.2.0 | Oct 30, 2026 | Tier 1 |
| C# SDK | v2.2.0 | (Oct 2026) | Tier 1 |
| Spec | 2026-07-28 | FINAL | Next: 2027-03-30 (6-month cycle) |

---

## Catalog Hooks

No cataloged server requires immediate action today.

- **Python SDK vendors audit gate unchanged:** `>=1.30.0` (covers CVE-2026-52870 + 52870
  cluster). CVE-2026-52870 "UNVERIFIED" flag is now CLOSED — fixed version confirmed.
- **CVE-2026-52869:** Flagged for follow-up. No product/score details yet.
- **HubSpot MCP:** No new Nov capabilities found. Remains #1 curate priority.
- **Canva MCP:** No new GA announcements; enterprise Workato integration adds template tools
  (no confirmed Nov date).
- **ServiceNow MCP servers:** Per-tenant, not catalogable. Landscape watch list updated.
- **Day 103+ clean window** for all 19 cataloged servers confirmed.
