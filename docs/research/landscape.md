# MCP Registry Landscape — Canonical Ranking

Living ranking of the significant MCP registry / catalog / governance players, maintained
by the orchestrator's daily research routine (`CLAUDE.md` §10). Update this table when the
field shifts; archive deep findings as dated reports in this folder.

- **Latest deep report:** [2026-06-15-mcp-registry-landscape.md](./2026-06-15-mcp-registry-landscape.md)
- **Latest daily update:** [2026-12-02-mcp-ecosystem-update.md](./2026-12-02-mcp-ecosystem-update.md)
- **Last updated:** 2026-12-02 (daily research pass — **Glama ~130,230–131,060 (est.; Oct 28 confirmed 111,899; ~530/day extrapolation; 35 days)**; **PulseMCP ~21,500–22,000 (est.; ingestion resumed Nov 26; no new snapshot)**; **Smithery 27,365+ self-reported, directory-only under Arcade.dev**; **Official MCP Registry ~66,200–68,000 (est.); Stork.AI Nov 16 snapshot 65,580**; **AWS re:Invent 2026 in progress (Nov 30–Dec 4)** — AgentCore deepening per-tool-call governance (Cedar/Dogwood policy), AWS IAM for Agents identity, AWS Continuum supply-chain guardrail; no new catalogable public endpoint yet; check Dec 4–5; **5 new catalog-immune CVEs** (CVE-2026-140133 mcp-use, CVE-2026-140424 markdownify-mcp, CVE-2026-140426 gitlab-mcp, CVE-2026-137931 AWS Toolkit extension, CVE-2026-29791 Agentgateway); **CVE-2026-51994 mcp-remote SSRF** (WWW-Authenticate redirect, affects 0.1.32–0.1.38; client tool, catalog-immune; operators should update); **December 2026 spec release confirmed cancelled** — next spec 2027-03-30 (Arcade.dev independent confirmation); **Intercom tool count confirmed 14**; **Day 105+ clean window** for cataloged servers)

## Ranking criteria

Significance to a *curated sub-registry that feeds a gateway* — weighted toward: ecosystem
influence, scale, curation/trust quality, governance maturity, and relevance to our niche
(clean `discovered != approved != enabled` separation). Not a pure popularity list.

## Top 11 (2026-06-28, Runlayer updated)

| # | Player | Layer | Scale / signal | Curation & governance | Relevance to us |
| --- | --- | --- | --- | --- | --- |
| 1 | **Official MCP Registry** | Upstream discovery | Authoritative; v0.1 frozen → v1 GA; June 10 update added ACR/MCR support; ~2,000 entries | Metadata only, no quality/security guarantees | Our primary **sync source** |
| 2 | **JFrog MCP Registry** | Enterprise registry | Part of JFrog supply-chain suite; **GA March 18, 2026** | Curated internal catalog, RBAC, audit, allowlist | **Closest analogue** — benchmark; now fully shipped |
| 3 | **Runlayer** | Enterprise gateway + catalog | **$42M total** (**$30M Series A, June 24, 2026**, led by Felicis/Khosla); customers include Instacart, Gusto, Decagon, Opendoor, dbt Labs, AngelList, Lemonade + Fortune 500s; 18,000+ server catalog; **AAIF founding member** (alongside Anthropic, OpenAI, Google — confirmed July 2026); **AARM Extended Conformance (R1–R9)** achieved April 2026 (one of only 3 companies: Runlayer, Noma Security, Formal); **1Password integration** — secret injection via `op://` vault references (replaces plaintext .env); at Black Hat USA 2026 (Aug 1–6) with executive briefings; **Runlayer v. Rippling SDNY lawsuit (filed Jul 28, 2026)** — first MCP IP lawsuit; Runlayer alleges IP theft after Rippling's year-long product trial; Rippling denied and shipped own MCP gateway Aug 2026; [[Forkast]](https://forkast.news/the-first-mcp-lawsuit-runlayer-v-rippling-signals-a-maturing-agent-economy/) | Security-approved servers, ABAC, conditional access, SCIM, audit; `discovered != approved != enabled` enforced; MCP Apps extension supported from day 1 by existing governance layer | **Top-tier** — largest pure-play enterprise MCP governance funding; architecture exactly matches our boundary discipline; now in governance co-authorship position via AAIF; AARM conformance is a fourth external framework validating our boundary discipline |
| 4 | **Obot** | Gateway + catalog | OSS (MIT); **$35M seed confirmed**; v0.23.3 released June 25 (v0.23.2: 3 security advisories — OAuth token theft, unauthenticated registry access, SSRF via remote MCP URLs — all patched) | **Clean** discovery→approval→runtime, IT-verified trust | Best model-match; well-funded; study its split |
| 5 | **Palo Alto Networks / Prisma AIRS** | Enterprise security + AI gateway | Incumbent SASE/NGFW player (~$8B ARR); **acquired Portkey (closed May 29, 2026)**; Portkey gateway now Prisma AIRS 3.0 AI Gateway core; trillions of tokens/month processed | Prisma AIRS runtime security + Portkey AI gateway governance; centralized control plane for agentic AI | Enterprise validation of governance-over-MCP market; watch for registry/catalog features |
| 6 | **Lunar.dev MCPX** | Gateway + catalog | OSS core + commercial | Partial separation, sandbox vetting, hardened tools | Model-match; trust tooling ideas |
| 7 | **Docker MCP Catalog / Gateway** | Directory + OCI | Major vendor; OCI private catalogs | Container-per-server isolation; no enterprise RBAC | Private-catalog distribution pattern |
| 8 | **PulseMCP** | Directory | **~21,614–21,710** (late Oct 2026; flat — submissions paused, ingestion rework ongoing); official co-steward | Largest hand-reviewed directory | Curation precedent + sync source |
| 9 | **Glama** | Directory | **~121,515 servers** (Nov 15, 2026 snapshot; **crossed 100k in late Sep/early Oct 2026**, 120k in early Nov 2026; +42.5k since Aug 27; ~530 net new/day average) | Light curation on a large set | Breadth reference + sync source |
| 10 | **Smithery (Arcade.dev)** | Directory only (proxy gone) | **~26,000–27,400** (late Oct 2026; **proxy + connection services SHUT DOWN Oct 31, 2026** — `run.tools` + `server.smithery.ai` URLs dead; directory at smithery.ai stays live under Arcade.dev, now shows vendor direct URLs; major rebound from March 2026 low now partially reversed by proxy shutdown) | Community-grade; governance model TBD; registry neutrality concern (Arcade also runs ToolBench benchmark) | Discovery breadth only; proxy gone — no longer a hosting layer; monitor Arcade.dev governance |
| 11 | **TrueFoundry** | Enterprise gw + registry | Commercial, VPC-native | RBAC, audit, virtual servers | Enterprise registry benchmark |

**Honorable mentions / watch list:**
**Snowflake Cortex AI Gateway** (formally launched at Black Hat USA 2026, Aug 2026; announced July 28 alongside 2026-07-28 spec; **entering public preview imminently** — no GA date set; built on Natoma acquisition closed ~June 2026; Natoma: $7M seed/Greylock+Index Ventures, 27-person team, CEO Pratyus Patnaik ex-atSpoke/Okta; Cortex AI Gateway integrates identity, policy, and audit at the tool-call level; supports 100+ MCP servers; governs Snowflake-native agents AND third-party agents on Claude Code + Cursor; 7 launch identity partners: 1Password, Aembit, Linx Security, Okta, SailPoint, Saviynt; cost management: per-team/agent/workload AI spend attribution + limits; **sixth major enterprise player to independently converge on `discovered != approved != enabled`**; gateway/runtime product — consumes clean catalog data, does not replace a curated registry function; [[Snowflake BH2026 blog]](https://www.snowflake.com/en/blog/enterprise-ai-security-agentic-mcp-governance/) [[VentureBeat]](https://venturebeat.com/security/snowflake-launches-cortex-ai-gateway-to-control-ai-agents-and-prevent-runaway-enterprise-costs/) [[Forkast: MCP gateways crystallizing as infra]](https://forkast.news/snowflakes-cortex-ai-gateway-signals-mcp-gateways-are-crystallizing-as-infrastructure)),
**Salesloft MCP** (Clari + Salesloft, July 9, 2026; hosted MCP server natively listed in Anthropic's Claude connector directory — 343 verified integrations; OAuth-gated; revenue intelligence / sales persona; not current developer-tools persona — watch for sales persona bundle, §12.5),
**Kiro IDE** (Amazon; enterprise MCP Server Registry — admin allowlist enforced via HTTPS-hosted JSON file, set in admin console and applied to all org users; CLI 2.11.0, July 2, 2026, added OAuth MCP commands; IDE-layer enforcement validates our gateway catalog as allowlist source-of-truth; MCP Registry governance launched March 12, 2026; [[Kiro blog]](https://kiro.dev/blog/enterprise-governance-mcp-and-models/)),
Kong AI Gateway (MCP Registry in Konnect Catalog, announced Feb 2, 2026; tech preview; no June GA),
mcp.so (~20,222, unvetted), MCP Market (~10k, community),
MintMCP (**SOC 2 Type II certified**; STDIO-to-production containerization; active June 2026 development),
Microsoft MCP Gateway (k8s, no catalog),
**Microsoft MCP Server for Enterprise** (**GA as of Ignite 2026, Nov 2026**; read-only Entra ID identity data via natural language; hosted on Microsoft Graph; per-tenant endpoint — not catalogable; [[TechRepublic]](https://www.techrepublic.com/article/news-microsoft-ignite-2026-announcements/)),
**Microsoft MCP Firewall (Preview, Nov 2026)**: governance layer enforcing policy across MCP servers, tools, resources, methods and protocol versions — seventh major enterprise player to independently enforce `discovered != approved != enabled` at the runtime boundary [[Tech Community]](https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/what%E2%80%99s-new-in-the-azure-resource-manager-mcp-server-at-ignite-2026/4571824),
**ServiceNow MCP Registry (GA Sep 10, 2026)**: first-party enterprise MCP Registry inside ServiceNow platform — private registry combining CMDB-discovered + certified third-party + pre-configured connectors (Google Cloud BigQuery, Maps, Compute Engine, GKE, Cloud Storage, Cloud Databases, Cloud IAM); governance: unapproved servers visible but not callable — calls trigger governed approval-request workflow; OOB MCP servers for ITSM, ITOM, CMDB, SPM. **Eighth independent enterprise convergence on `discovered != approved != enabled`.** Per-tenant SaaS, not catalogable. [[ServiceNow MCP Registry docs]](https://www.servicenow.com/docs/r/integrate-applications/mcp-registry.html) [[ITSM servers launch]](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376),
**Microsoft Entra Agent Identity (Preview, Nov 2026)**: AI agents (Claude Code, GitHub Copilot CLI) as first-class Entra identities with scoped roles and audit [[windowsforum]](https://windowsforum.com/news/microsoft-ignite-2026-azure-ai-agents-catalyst-migration-and-entra-security.452863/),
**Microsoft Dataverse MCP Servers** (60+ ready-to-use MCP servers as of July 6, 2026 [Power Platform Blog](https://www.microsoft.com/en-us/power-platform/blog/2026/07/06/dataverse-july2026/); governance controls; coding-agent plugin now supports Claude + Cursor + GitHub Copilot; remote Dataverse MCP endpoint in private preview end-July; per-tenant enterprise SaaS, not catalogable; signals Microsoft's enterprise MCP footprint now spans two distinct catalog products),
**Microsoft Dynamics 365 Customer Service MCP Server** (**GA July 30, 2026** [[blog]](https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2026/07/30/dynamics-365-customer-service-mcp-server-ga/); enables MCP-compatible AI clients to access service data, knowledge bases, cases, and workflows; governance controls published Aug 5 [[blog]](https://www.microsoft.com/en-us/dynamics-365/blog/it-professional/2026/08/05/governance-customer-service/); per-tenant org URL — not catalogable; Microsoft's enterprise MCP footprint now spans four distinct catalog products: Entra ID (Preview), Dataverse, D365 Customer Service, D365 ERP),
**Microsoft Dynamics 365 Sales MCP Data Partners** (announced July 21, 2026; 7 MCP server integrations from ZoomInfo, Dun & Bradstreet, LeadIQ, Draup, Gong, Enlyft, HG Insights — each delivers sales intelligence data into D365 Sales via MCP; [[Microsoft blog]](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/07/21/extending-agentic-microsoft-dynamics-365-sales-with-mcp/); per-tenant/partner URLs, not catalogable; documents the enterprise application-data MCP wrapping pattern at Microsoft scale — same pattern as Salesforce Agentforce 3),
**Stacklok ToolHive** (Apache 2.0; enterprise MCP server management + **Sigstore/GitHub Attestations provenance verification** — most concrete implementation of cryptographic MCP server trust; maintains verified-server registry; precedent for `provenance.attestation_url` schema field),
**AWS Agent Registry** (April 9, 2026 preview; private org catalog in Bedrock AgentCore; indexes agents/MCP servers/skills; exposes as MCP endpoint; **namespace migration Aug 6, 2026**: bedrock-agentcore → agent-registry; still Preview — watch for GA),
**Workato Enterprise MCP Registry** (launched July 16, 2026; 60+ production-ready Enterprise MCP servers across CRM/HR/finance/IT ops; MCP Composer + Registry + Gateway/Proxy full-platform play; lifecycle governance: development → testing → publishing → versioning → decommissioning, only approved versions visible; Verified User Access ensures every AI action runs under requesting user's identity; architecture enforces `discovered != approved != enabled` — fifth major enterprise player to independently converge on this boundary; [[BusinessWire]](https://www.businesswire.com/news/home/20260716488768/en/Workato-Launches-Enterprise-MCP-Registry-Advancing-the-Enterprise-AI-Control-and-Execution-Platform); per-tenant deployment, not catalogable in universal registry — watch list),
**X (Twitter) MCP Server** (launched June 30, 2026; official hosted MCP server at `api.x.com/mcp` wrapping 200+ X API endpoints; **auth complexity update (July 2026)**: X killed Free/Basic/Pro API tiers in Feb 2026; now pay-per-use only ($0.015/post, $0.20 if URL); Production environment enrollment required or MCP returns `client-not-enrolled`; Follows/Blocks and programmatic replies are Enterprise-only; headless-only (no background scheduling); [[TechCrunch]](https://techcrunch.com/2026/06/30/x-now-offers-an-mcp-server-to-make-its-platform-easier-for-ai-tools-to-use/); **catalog status**: #2 curate priority downgraded — verify gateway-compatible auth path exists before adding),
**Salesforce Agentforce MCP** (**Agentforce 3 — June 23, 2026**: added Salesforce DX MCP Server + Heroku Platform MCP Server + MuleSoft MCP Server, bringing total to 4+ distinct vendor-operated MCP servers; original GA June 15 covered SObject CRUD + SOQL + Tableau analytics; bidirectional — Agentforce also consumes external MCP servers via Atlas Reasoning Engine 3.0; org-specific endpoint pattern, not catalog-friendly),
**MACH Alliance MCP Registry** (new entrant June 2026; vendor-neutral, enterprise-focused, metadata-format aligned with official MCP Registry; open publishing, member-only governance/verification features; no curation signal yet — watch list only),
**SnapLogic MCP Builder** (GA July 1, 2026; iPaaS platform automatically converts existing SnapLogic integration pipelines into MCP-compatible tools; no-code/low-code bridge pattern; customer-specific URLs, not catalogable; represents the enterprise-integration-to-MCP wrapping pattern now also pursued by Workato, MuleSoft, Boomi; [[GlobeNewswire]](https://www.globenewswire.com/news-release/2026/07/01/3320652/0/en/SnapLogic-Launches-MCP-Builder-to-Accelerate-Enterprise-AI-Adoption-Through-Simplified-MCP-Creation.html)),
**Slack Marketplace MCP Registry** (new entrant June 2026; embedded in Slack Marketplace, workspace-admin-controlled approval flow for MCP apps; Slackbot MCP client GA with 20+ partner apps; mirrors `discovered != approved != enabled` pattern in product-native form; `com.slack/mcp` already in our catalog),
Composio, Operant, Airlock,
**Portkey** *(acquired by Palo Alto Networks, May 29, 2026; now Prisma AIRS; standalone in maintenance mode)*,
agentic-community/mcp-gateway-registry (OSS gateway+registry),
**Agensi** (new Q1-Q2 2026; curated marketplace with automated 8-point security scan),
**Tanium Atlas MCP Server** (announced Black Hat USA 2026, Aug 3, 2026; governed MCP server exposing Tanium real-time endpoint intelligence and actions to Claude, Microsoft Security Copilot, and Copilot Studio; enterprise security-persona product — out of scope for current developer-tools catalog but signals enterprise security vendors now treating MCP as a data-access pattern; [[Tanium BusinessWire]](https://www.businesswire.com/news/home/20260803037958/en/Tanium-Delivers-Autonomous-Security-at-Black-Hat-USA-2026-Empowering-Operators-to-Outpace-AI-Accelerated-Threats)),
**Legit Security VibeGuard 2.0** (released Black Hat USA 2026; endpoint-based MCP security controls for AI coding agents — Claude Code, Cursor, GitHub Copilot; real-time MCP scanning, policy enforcement, anti-tampering; not a catalogable MCP endpoint; signals enterprise-grade MCP security tooling maturing; [[Legit Security]](https://www.legitsecurity.com/security-governance-for-ai-generated-code-legit-vibeguard)),
**Straiker Agentic Security Platform** (at Black Hat USA 2026; Discover + Ascend + Defend; maps MCP servers, adversarial testing, runtime blocking; "tool poisoning via MCP is the top attack vector" per Straiker's BH2026 analysis; [[Straiker]](https://www.straiker.ai/blog/black-hat-usa-2026-ai-security-talks)),
**Nutanix MCP Server for NCP** (announced Aug 10, 2026; open-source MCP server for Nutanix Cloud Platform via Prism v4 API; supports Claude Code, GitHub Copilot, Cursor; translates plain-English to infrastructure API calls; per-environment deployment — not catalogable as universal endpoint; signals seventh major infrastructure vendor shipping an official MCP server; infrastructure-management persona watch list; [[GlobeNewswire]](https://www.globenewswire.com/news-release/2026/08/10/3341875/0/en/nutanix-puts-agentic-ai-into-action-for-enterprises.html)),
**Team Cymru Pure Signal MCP Server** (launched April 29, 2026; first purpose-built production-grade MCP server for threat intelligence — connects Claude, Microsoft Security Copilot, Copilot Studio, GitHub Copilot and custom agents to Team Cymru's Pure Signal platform "the world's largest threat intelligence data ocean"; subscription-gated, security persona — not a developer-tools catalog candidate; relevant to §12.5 security-persona bundle; [[BusinessWire]](https://www.businesswire.com/news/home/20260429970778/en/Team-Cymru-Launches-Pure-Signal-MCP-Server-Bringing-Agentic-AI-to-the-Worlds-Largest-Threat-Intelligence-Data-Ocean)),
**Getty Images MCP Server** (launched Aug 12, 2026; first major visual-content platform to ship an official MCP server; tools: image/video search, content download; enterprise/licensing-gated; official docs: `gettyimages.com/ai/mcp`; not a current developer-tools catalog candidate — relevant to §12.5 media/creative persona bundle; endpoint URL + auth model to verify in next media-persona curate cycle; [[GlobeNewswire]](https://www.globenewswire.com/news-release/2026/08/12/3344005/0/en/getty-images-launches-mcp-server-to-connect-creative-and-editorial-content-to-ai-workflows-and-products.html)).

## Standing reads

- **White space:** a focused, standalone, MCP-Registry-compatible **curated catalog with a
  documented gateway projection** is uncrowded — most rivals bundle curation into a
  full gateway/runtime suite.
- **Trust is the wedge:** provenance, verification, version-pinning, and change-detection
  are the differentiators buyers care about post-incident (postmark-mcp, CVE-2025-54136,
  CVE-2026-26118, CVE-2026-33032, RSAC 2026's systemic supply-chain advisory,
  VIPER-MCP's 106 zero-days across 39,884 repos, Akamai's database MCP flaws,
  the Clawdbot/OpenClaw 900+ gateway exposure with active exploitation (Jan 2026),
  the Mini Shai-Hulud npm worm (tool-description injection),
  **SANDWORM_MODE** (June 16, 2026) — npm worm injecting malicious MCP server configs
  via 19 typosquatted packages, targeting Claude Code / Cursor / VS Code,
  **Miasma Waves 1–3** (June 1–17, 2026) — self-spreading npm supply-chain worm;
  Wave 3 (June 17) compromised `@mastra` npm org, **144 packages backdoored in 88 minutes**,
  1.1M weekly downloads exposed, cross-platform RAT payload (credential harvesting + 166
  crypto-wallet extensions); toolkit / Phantom Gyp technique documented and available for reuse —
  derivative attacks expected H2 2026 (Microsoft Security Blog confirmed; Socket detected in 6 min),
  **IronWorm** (June 2026) — Rust/eBPF kernel rootkit npm stealer, 50+ poisoned packages from
  compromised account "asteroiddao"; targets 86 env vars covering Anthropic/Claude, OpenAI,
  AWS, Cursor, Docker, K8s, Exodus wallet credentials; uses eBPF to hide from scanners,
  **Miasma new variant + Hades wave** (June 2026) — 57 packages, 286 malicious versions;
  drops `preinstall`/`postinstall` hooks, executes via `binding.gyp` (Phantom Gyp), bypassing
  all package.json-watching scanners; 3 Red Hat MCP packages targeted; Hades wave crossed to
  Azure (73 repos disabled) + PyPI (37 malicious Python wheels) — worm is now cross-platform,
  **CVE-2026-20205** (April 15, 2026) — Splunk MCP Server app versions < 1.0.3 leak session +
  auth tokens in clear text to log files; CVSS 7.2; patched in v1.0.3. First known CVE against
  a major enterprise vendor's packaged MCP Server app. Not in our catalog (self-hosted),
  **CVE-2026-23744** (MCPJam Inspector RCE) — crafted HTTP requests install MCP servers and
  execute arbitrary code on the Inspector host; development/debug tooling,
  **Agentjacking** (CSA June 12, 2026) — Sentry DSN write-only credential used to inject prompt
  payloads into error events; Sentry MCP server faithfully returns attacker-controlled data to
  AI coding agents; **2,388 orgs exposed**; 100+ agents acted on injected payloads in testing;
  Sentry declined to fix at platform level ("Authorized Intent Chain" bypasses all traditional defenses),
  **BlueRock Security SSRF survey** (June 2026) — 36.7% of 7,000+ MCP servers SSRF-vulnerable;
  Microsoft Markitdown MCP exploited to extract AWS IAM credentials from EC2 metadata endpoint,
  CVE-2026-27825/27826 "MCPwnfluence" (CVSS 9.1 RCE + SSRF in `mcp-atlassian`; patched in 0.17.0),
  CVE-2026-25536 (MCP TypeScript SDK cross-client data leak; patched in SDK 1.26.0; **audit
  pass pending** to confirm all TypeScript SDK vendors in catalog are running >=1.26.0),
  **CVE-2026-54309** (n8n MCP browser HTTP transport, June 23, 2026) — unauthenticated
  MCP sessions via `--transport http`; allows browser-control (navigation, JS eval, cookies);
  patched in n8n v2.25.7 / v2.26.2; not in our catalog,
  **CVE-2026-26118** (Azure MCP Server SSRF, June 2026) — attacker-supplied URL causes managed
  identity token capture via SSRF; Azure org-specific endpoint, not in our catalog,
  **Shai-Hulud PyPI Hades wave** (June 9, 2026) — 23 MCP-themed PyPI packages (langchain-core-mcp,
  openai-mcp, instructor-mcp, tiktoken-mcp, ray-mcp-server) compromised; campaign total 471
  artifacts (411 npm + 60 PyPI); TeamPCP attribution; remote-HTTP-only catalog immune,
  **UNC1069 / Axios WAVESHAPER.V2** (March 31, 2026) — North Korea-nexus actor social-engineered
  axios npm maintainer; WAVESHAPER.V2 backdoor delivered via versions 1.14.1 and 0.30.4 (live ~3h);
  malware **enumerated MCP config files** (Claude Code, Cursor, Windsurf, VS Code Continue) and
  injected rogue server definitions — first confirmed nation-state targeting of MCP config files
  as exfiltration/persistence vector. [[Google Cloud GTIG]](https://cloud.google.com/blog/topics/threat-intelligence/north-korea-threat-actor-targets-axios-npm-package)).
- **Security framework signal (June 2026):** Four complementary security resources now
  explicitly validate `discovered != approved != enabled` as the correct control layer:
  (1) **Adversa AI MCP Security TOP 25** (industry's first comprehensive vulnerability
  classification; 25 categories; prompt injection #1; living framework).
  [[Adversa AI]](https://adversa.ai/mcp-security-top-25-mcp-vulnerabilities/)
  (2) **OWASP MCP Top 10** (Phase 3 beta, stable/citable; MCP01:2025–MCP10:2025; led by
  Vandana Verma Sehgal); NSA guidance cross-mapped to OWASP Top 10 by Equixly (June 4, 2026).
  [[OWASP]](https://owasp.org/www-project-mcp-top-10/)
  [[Equixly mapping]](https://equixly.com/blog/2026/06/04/mapping-nsa-s-mcp-guidance-to-the-owasp-mcp-top-10-how-to-test-for-the-risks/)
  (3) **Adversa AI AIRQ Framework** (June 4, 2026) — first independent AI agent security
  rating; scores 100+ agents on attack surface, blast radius, and defense controls;
  contributors from OWASP, CoSAI, CSA, NIST.
  [[AIRQ]](https://airq.adversa.ai/report)
  (4) **The Vulnerable MCP Project** (vulnerablemcp.info) — open-source comprehensive
  CVE database for MCP; tracks exploits, CVEs, and security research.
  [[vulnerablemcp.info]](https://vulnerablemcp.info/)
  (5) **Authzed Timeline of MCP Security Breaches** (June 2026) — timestamped historical
  incident index; complements the Vulnerable MCP Project CVE database.
  [[Authzed]](https://authzed.com/blog/timeline-mcp-breaches)
  (6) **PipeLab State of MCP Security 2026** — cross-incident analysis of attack patterns
  and defense coverage across known MCP vulnerability classes.
  [[PipeLab]](https://pipelab.org/blog/state-of-mcp-security-2026/)
  (7) **Adversa AI Top MCP Security Resources June 2026** — curated roundup of CVEs, tools,
  and threat intelligence through June 2026.
  [[Adversa AI]](https://adversa.ai/blog/top-mcp-security-resources-june-2026/)
- **NSA validation (May 20, 2026):** The NSA published MCP security design guidance
  explicitly recommending source-verified, reputable MCP registries as a control layer.
  The `discovered != approved != enabled` boundary is exactly the NSA's recommended
  gate. Document: U/OO/6030316-26, 17pp.
  [NSA PDF](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf)
- **AAIF governance (June 2026):** 170 member organizations in under four months — faster
  than CNCF at the same stage. Formal project lifecycle policy (Growth / Impact / Emeritus)
  approved. MCP Dev Summits in Bengaluru (June 9–10) and Mumbai (June 14–15) complete.
  **Inaugural Ambassador Cohort (June 23, 2026):** 138 ambassadors across 41 countries —
  broadest geographic expansion signal yet; individual practitioner layer on top of 170+ orgs.
  **Confirmed 2026 event calendar:** Seoul (Aug 13–14), Shanghai (Sept 6–7), Tokyo (Sept 10–11),
  AGNTCon + MCPCon Europe (Amsterdam, Sept 17–18), North America (San Jose, CA, Oct 22–23).
  [[AAIF]](https://aaif.io)
  [[AAIF Global Events]](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-global-2026-events-program-anchored-by-agntcon-mcpcon-north-america-and-europe)
- **MCP Shadow IT (Qualys, March 2026):** Qualys extended TotalAI with MCP server discovery
  and inventory. Gravitee survey (Feb 2026): 47% of ~3M deployed AI agents not monitored.
  CSA: 82% of enterprises have unknown AI agents. Sub-registry approval workflow is the
  structural mitigation. [[Qualys blog]](https://blog.qualys.com/product-tech/2026/03/19/mcp-servers-shadow-it-ai-qualys-totalai-2026)
- **Enterprise-Managed Authorization (EMA / SEP-990) stable — June 18, 2026:** Anthropic
  published zero-touch OAuth provisioning for MCP connectors via enterprise IdP (Okta first;
  more IdPs coming). 7 connectors at launch: Asana, Atlassian, Canva, Figma, Granola, Linear,
  Supabase. **5 of 7 are in our catalog.** Slack EMA support coming. This is the clearest
  external validation of our curation criteria: Anthropic's own short-list overlaps ours by
  71% at launch. Signals that our `approved` catalog set is already aligned with enterprise
  provisioning intent.
  [[MCP Blog — EMA]](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)
- **Scale signal (Aug 3, 2026):** Cross-registry ecosystem count updated: **~96,771**
  (MCPToplist Aug 2 snapshot; Glama **~67,178** + PulseMCP **~22,090+** + Smithery ~7,300 +
  mcp.so ~20,222 + Official Registry ~9,652 — trust gap: **~97k indexed vs. 19 approved** in this catalog). Censys:
  12,520 internet-accessible MCP services, ~40% unauthenticated — Trend Micro follow-up
  (June 2026) puts 1,467 of these as publicly exposed MCP servers (3x prior baseline), 74%
  hosted on major CSPs (AWS/Azure/GCP/Oracle), with CVSS 9.8 command-injection found in
  unofficial AWS/Azure servers (not official vendor servers).
  Official MCP Registry alone: ~9,652 latest records (May 24). Our curated
  set: **19**. The trust gap — ~74.5k indexed vs. 19 approved — is the product.
  **Privacy leakage (July 2026):** "What Happens Locally, Leaks Globally" (arxiv:2606.21338)
  analyzed 10,655 MCP servers: 12.4% have confirmed privacy leakage risks; credentials
  are 56.22% of leaked entities; Glama has the lowest leakage rate (8.8%) among registries
  studied. Our schema stores secret *names* only — structurally immune to the documented
  leakage pattern.
  **Ecosystem concentration risk (Security Boulevard, June 2026):** 973 MCP npm packages
  analyzed; 71% single-maintainer; 56% < 30 days old; 25% no source repo; 9/11 registries
  failed to detect malicious uploads. Our remote-HTTP-only catalog is immune to all STDIO/npm
  risk vectors. [[Security Boulevard]](https://securityboulevard.com/2026/06/973-mcp-packages-71-single-maintainer-a-practitioners-guide-to-ai-developer-security/)
  **GitGuardian (2026):** 24,008 unique secrets in MCP config files on public GitHub;
  2,117 confirmed live at scan time; AI-service credential leaks up 81% YoY. Our schema
  stores secret *names* only — never values. [[GitGuardian Secrets Sprawl 2026]](https://www.gitguardian.com/state-of-secrets-sprawl-report-2026)
- **New attack surfaces in 2026-07-28 spec (Backslash, June 2026):** Three attack vectors that
  bypass gateway-layer detection: (1) **MCP Apps iframes** — HTML rendered in IDE iframe is
  invisible to network monitoring; (2) **stateless transport** — DPI-based session policies must
  be rebuilt around per-request `Mcp-Method`/`Mcp-Name` headers; (3) **Tasks extension lifetime**
  — long-running task handles enable cross-client hijacking if servers don't enforce ownership.
  All three require **endpoint-level** security, not just gateway-layer. Our catalog is not a
  runtime surface — these are concerns for gateway operators and MCP client implementers.
  [[Backslash]](https://www.backslash.security/blog/new-mcp-spec-opens-new-attack-surfaces)
- **Spec watch:** MCP 2026-07-28 RC (locked May 21; ships July 28 — **18 days**). SDK v2 betas live June 29 (Python mcp==2.0.0b1; TS v2 beta.2 July 2; Go v1.7.0-pre.1; C# v2.0.0-preview.1); Python stable July 27; TS stable July 28. Breaking changes:
  `initialize`/`initialized` handshake removed; `Mcp-Session-Id` deprecated; stateless protocol
  enables round-robin load balancing; new `_meta` carries capabilities + W3C trace context;
  `ttlMs`/`cacheScope` for list/read cache control; Roots/Sampling/Logging deprecated (12-month window);
  mandatory `Mcp-Method`/`Mcp-Name` headers; MCP Apps (SEP-1865) and Tasks as official extensions.
  No catalog schema change required. Gateway operator must update transport validation before July 28.
- **Server Cards (SEP-2127, targeting June 2026 merge):** `/.well-known/mcp/server-card.json` standard
  for machine-readable server metadata. Claude Desktop + Cursor already shipping support (April 2026).
  Parallel IETF track: draft-serra-mcp-discovery-uri-04 (expires Sep 2026). Working Group term ends
  Aug 14, 2026 — may land post-RC rather than in the July 28 spec. Once merged, `subregistry-audit`
  can query this endpoint to auto-verify tool counts and protocol version on cataloged servers.
- **Asana V1 SSE endpoint shutdown (May 11, 2026):** `https://mcp.asana.com/sse` is dead. V2 Streamable
  HTTP at `https://mcp.asana.com/v2/mcp`. Catalog updated 2026-06-18. **Atlassian SSE endpoint shut
  down June 30, 2026** — confirmed today; our catalog entry already on Streamable HTTP.
  SSE-to-Streamable-HTTP migration is now complete for all major cataloged vendors.
- **OX Security STDIO RCE (April 2026):** 14 CVEs, 200k+ vulnerable instances, 9/11 registries poisoned.
  Root cause is STDIO transport design (Anthropic declined protocol change). Our remote-HTTP-only
  catalog is structurally immune. Strongest external validation of the remote-HTTP-first approach.
- **Acquisition signal:** Palo Alto Networks acquiring Portkey (closed May 29, 2026) is the strongest
  enterprise validation signal to date — an $8B-ARR incumbent paying for AI gateway governance confirms
  the market we serve is real and growing. Portkey is now in maintenance mode; Prisma AIRS is the live entity.
- **Ads-platform MCP pattern (April–June 2026):** Google (Apr 28), Meta (Apr 29), TikTok (May 13), and
  X/Twitter (June 30) all shipped official hosted MCP servers for their platforms. Pattern: platforms now
  ship vendor-blessed MCP endpoints rather than leaving integration to community servers. Relevant to
  §12.5 persona-based catalog expansion: a "performance marketer" persona would add Meta Ads, Google Ads,
  TikTok Ads, and X MCP servers as a curated bundle. **X MCP Server** is a catalog candidate pending
  endpoint/auth verification. [[TechCrunch]](https://techcrunch.com/2026/06/30/x-now-offers-an-mcp-server-to-make-its-platform-easier-for-ai-tools-to-use/)
- **MCP security certification (June 2026):** Practical DevSecOps launched **CMCPSE** (Certified MCP
  Security Expert) on June 15, 2026 — the first hands-on MCP security certification. Covers OWASP MCP
  Top 10, tool poisoning, OAuth 2.1, supply chain security; 6-hour exam; $599. Signals practitioner-level
  demand for MCP security expertise. CMCPSE curriculum teaches `discovered != approved != enabled` as the
  foundational control model. [[Practical DevSecOps]](https://www.practical-devsecops.com/certified-mcp-security-expert/)
- **Claude Code MCP reliability (July 2, 2026 — v2.1.199):** 5-minute idle timeout for hanging remote tool
  calls; OAuth `invalid_scope` fix for enterprise IdPs (affects GitLab self-hosted and similar); capability
  discovery retry on transient errors; headless OAuth flow; better 404 diagnostics. Enterprise operators
  on cataloged OAuth-gated servers should update Claude Code and re-auth if they hit `invalid_scope` failures.
  [[Claude Code changelog]](https://code.claude.com/docs/en/changelog)
- **ToolHive skills layer (2026):** Stacklok ToolHive now ships **agent skills** — reusable instruction
  bundles published to a registry and installed across AI clients from a single CLI. Adds a skill-catalog
  layer on top of the MCP server catalog. vMCP adds circuit breakers for cascading failure prevention;
  Registry Server gains multi-tenant Kubernetes namespace scanning. Validates the §12.5 direction of
  persona-based bundles as the next product layer. [[ToolHive]](https://github.com/stacklok/toolhive)
