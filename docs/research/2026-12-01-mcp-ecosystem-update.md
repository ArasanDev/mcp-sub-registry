# MCP Ecosystem Update — 2026-12-01

**Prepared by:** MCP Sub-Registry Orchestrator (autonomous daily pass)
**Scope:** What changed since the 2026-11-30 report. 1-day window (Nov 30–Dec 1).
**Today's date:** 2026-12-01

---

## Summary

Five findings today: (1) **CVE-2026-52869 RESOLVED** — formerly "sparse details" NVD entry
is now fully documented: CWE-639 session injection in Python SDK's SSE/stateful Streamable
HTTP transports, CVSS 7.1 High, fixed `mcp>=1.27.2`; combined audit gate `>=1.30.0`
unchanged. (2) **Four new catalog-immune CVEs** surfaced (community/STDIO packages).
(3) **MCPCon Nairobi recap definitively absent** — Day 12 follow-up flag fires today;
no official AAIF or LF summary has appeared; flagging as permanently absent/unpublished.
(4) **AGNTCon + MCPCon North America recap previously uncaptured** — AAIF published a
recap November 2, 2026: 4 new AAIF projects donated, AAIF grows to 305 members and 10
projects, next events San Francisco (Apr 28–29, 2027) and London (Sep 15–16, 2027).
(5) No new SDK or spec releases Dec 1.

Security: **Day 104+ clean window** holds for all 19 cataloged servers.

---

## Registry Scale

| Registry | Count | As of | Notes |
|---|---|---|---|
| **Official MCP Registry** | ~66,000–68,000 (est.) | Dec 1, 2026 | No new snapshot. API Tracker Nov 1 confirmed 53,075; Stork.AI Nov 16 confirmed 65,580; extrapolated at ~200–300/week. [[registry.modelcontextprotocol.io]](https://registry.modelcontextprotocol.io) [[API Tracker Nov 1]](https://apitracker.io/mcp-statistics/2026-11-01) |
| **Glama** | ~129,700–130,500 (est.) | Dec 1, 2026 | No direct Dec 1 fetch. Oct 28 confirmed 111,899 (eSEOspace); 34-day extrapolation at ~530/day. [[Glama]](https://glama.ai/mcp/servers) [[eSEOspace]](https://eseospace.com/blog/glama-mcp/) |
| **PulseMCP** | ~21,500–22,000 (est.) | Dec 1, 2026 | No new snapshot. Ingestion resumed Nov 26; count static. [[PulseMCP]](https://www.pulsemcp.com) |
| **Smithery (Arcade.dev)** | 27,365+ (self-reported) | Oct 31, 2026 | Directory-only; proxy dead Oct 31. No count change. [[Smithery]](https://smithery.ai) |

---

## Finding 1: CVE-2026-52869 RESOLVED — Python SDK Session Injection (CWE-639)

**Status change:** SPARSE / UNVERIFIED → FULLY DOCUMENTED

**Previously** logged as "new NVD entry — sparse details, distinct from CVE-2026-52870, flagged for follow-up."

**Flaw:** CWE-639 (Authorization Bypass Through User-Controlled Key) in the MCP Python
SDK's SSE transport and stateful Streamable HTTP transport. Sessions are not bound to the
authenticated principal that created them — a different bearer-token-authenticated client
knowing a session ID can inject JSON-RPC messages into it, calling tools and receiving
results intended for the legitimate client. This is a session-fixation / broken
object-level authorization class.

**CVSS:** 7.1 High (AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:L)
**Fixed version:** `mcp>=1.27.2` (same boundary as CVE-2026-52870)
**Affected range:** `>=1.23.0, <1.27.2`

**Combined audit gate remains unchanged:** `>=1.30.0` already covers CVE-2026-52869
(1.27.2) alongside CVE-2026-52870 (1.27.2), CVE-2026-116686 (1.30.0), CVE-2026-59951
(1.30.0), and CVE-2026-109527 (1.29.1). No change to audit criteria for cataloged
Python-SDK vendors.

**Sources:**
- [[NVD CVE-2026-52869]](https://nvd.nist.gov/vuln/detail/CVE-2026-52869)
- [[OSV CVE-2026-52869]](https://osv.dev/CVE-2026-52869)
- [[GitLab Advisory]](https://advisories.gitlab.com/pypi/mcp/CVE-2026-52869/)
- [[OpenCVE]](https://app.opencve.io/cve/CVE-2026-52869)
- [[SentinelOne]](https://www.sentinelone.com/vulnerability-database/cve-2026-52869/)

---

## Finding 2: Four New CVEs — All Catalog-Immune

Four new MCP CVEs surfaced (late November / early December disclosures). None affect the
19 cataloged remote-HTTP servers.

### CVE-2026-137184 (powershell-mcp, CVSS 7.8)
WinRM password exposed in process command-line args before v0.5.3. STDIO/Windows
desktop tool. Catalog-immune (not a cataloged remote endpoint, not an HTTP transport).
[[Strix.ai]](https://www.strix.ai/cve/CVE-2026-137184)

### CVE-2026-137189 (jupyter-mcp-server, CVSS 9.3 Critical)
Server binds to all network interfaces (`0.0.0.0`) by default; unauthenticated access
to Jupyter notebook execution from any host on the network. Fixed in v2.1.3. STDIO/local
tool. Catalog-immune.
[[Strix.ai]](https://www.strix.ai/cve/CVE-2026-137189)

### CVE-2026-102735 (mcp-server-kubernetes, CVSS 7.5)
SSE transport missing Host header validation — DNS rebinding allows cross-origin escalation.
Fixed in v4.0.8. Community package, not in catalog. Catalog-immune.
[[Strix.ai]](https://www.strix.ai/cve/CVE-2026-102735)

### CVE-2026-138026 (Crypto APIs MCP servers, CVSS 6.9)
Missing authentication on Streamable HTTP transport exposed API keys to unauthenticated
callers. Patched. Not in catalog; crypto-data persona, not developer-tools catalog.
[[TLDRDailyNews]](https://tldrdailynews.com/news/technology/technology/crypto-apis-mcp-servers-patch-missing-authentication-flaw-exposing-api-keys-2pjevb6ztx)

**Pattern:** CVE-2026-137184/137189 follow the `CVE-2026-13xxxx` numbering cluster;
likely same NVD batch intake as CVE-2026-138033 (mcp-video-analyzer) from Nov 30.

---

## Finding 3: MCPCon Nairobi Recap — Definitively Absent (Day 12)

The Dec 1 manual follow-up flag fires today. Comprehensive search confirms **no official
AAIF blog recap, Linux Foundation summary, or formal post-event write-up** has been
published for MCPCon Nairobi (Nov 19–20, 2026). Day 12 is the longest post-event gap
in AAIF history.

What is known from pre-event and attendee posts:
- **Venue:** Hyatt Regency Nairobi Westlands
- **Session topics (attendee-sourced):** uncertainty signaling in MCP tools ("what should
  an MCP tool say when it can't tell whether its action actually worked?"),
  internationalization / non-English server translation
- **No official attendance figures, keynote videos, or formal write-up published**

**Ruling:** Flagged as **permanently absent/unpublished**. No further follow-up warranted.
CLAUDE.md §13 updated to reflect this.

**Sources:**
- [[LF Event page]](https://events.linuxfoundation.org/mcp-dev-summit-nairobi/)
- [[AAIF MCP project page]](https://aaif.io/projects/model-context-protocol)
- [[ai-redteam.com preview]](https://www.ai-redteam.com/insights/mcp-dev-summit-nairobi-2026/)

---

## Finding 4: AGNTCon + MCPCon North America Recap — Previously Uncaptured

**Event:** San Jose, CA — October 22–23, 2026 (confirmed in prior research trail)
**Recap published:** November 2, 2026 (not previously captured)

AAIF published an official recap blog "Four cool things from AGNTCon + MCPCon" on
November 2, 2026. Key takeaways:

1. **4 new AAIF projects donated/launched:**
   - **Agent Skills** (Anthropic donation — previously captured in CLAUDE.md §13)
   - **Open Responses** (new)
   - **OpenEnv** (new)
   - **OpenSandbox** (new)
   AAIF grew from 3 founding projects to **10 total projects** in its first year.

2. **3 new governance committees** announced in Mazin Gilbert's keynote.

3. **AAIF membership: 305 members** as of the event (up from 247 at AAIF Seoul, Aug 2026).

4. **8 active working groups** at time of recap.

5. **Next events scheduled:**
   - San Francisco, April 28–29, 2027
   - London, September 15–16, 2027

**Catalog action:** None. These are governance milestones. CLAUDE.md §13 updated with
AAIF membership count (305) and confirmed project count (10).

**Sources:**
- [[AAIF blog — Four cool things from AGNTCon + MCPCon]](https://aaif.io/blog/four-cool-things-from-agntcon-mcpcon)
- [[InfoQ Oct 2026 recap]](https://www.infoq.com/news/2026/10/agntcon-mcpcon-2026/)
- [[Luca Berton day-one write-up]](https://lucaberton.com/blog/agntcon-mcpcon-north-america-2026/)
- [[Futurum Group analysis]](https://futurumgroup.com/insights/mcp-dev-summit-2026-aaif-sets-a-clear-direction-with-disciplined-guardrails/)

---

## SDK / Spec Status (No New Releases)

| Component | Latest version | As of | Notes |
|---|---|---|---|
| TypeScript SDK | v2.4.0 / 1.32.2 | Oct 23, 2026 | No new Nov/Dec release |
| Python SDK (`mcp`) | v2.3.0 | Oct 2, 2026 | v1.30.0+ on 1.x line |
| Go SDK | v1.7.0 | 2026-07-28 | Full 2026-07-28 support |
| Ruby SDK | v1.2.0 | Oct 30, 2026 | Tier 1 |
| C# SDK | v2.2.0 | Oct 2026 | Tier 1 |
| Spec | 2026-07-28 | FINAL | Next: 2027-03-30 (6-month cycle) |

Sources: [[releases.sh/mcp-typescript-sdk]](https://releases.sh/modelcontextprotocol/mcp-typescript-sdk),
[[releases.sh/mcp-python-sdk]](https://releases.sh/modelcontextprotocol/mcp-python-sdk)

---

## Catalog Hooks

No cataloged server requires immediate action today.

- **Python SDK vendors audit gate:** `>=1.30.0` unchanged. CVE-2026-52869 "UNVERIFIED/SPARSE"
  flag is now CLOSED — full details confirmed (CWE-639, CVSS 7.1, fixed 1.27.2; gate 1.30.0
  already covers it). Both 52869 and 52870 are now fully documented and tracked.
- **Day 104+ clean window** for all 19 cataloged servers confirmed.
- **HubSpot MCP:** Remains #1 curate priority; no Dec changes. `mcp.hubspot.com` GA, OAuth 2.1
  + PKCE confirmed.
- **Canva MCP:** `https://mcp.canva.com/mcp` confirmed current; EMA-listed; no Dec changes.
  #2 curate priority (Comms & Support + Creative group).
- **Intercom MCP:** `https://mcp.intercom.com/mcp` (US); 14 tools; no Dec changes. Active
  curate candidate for next curate run.
