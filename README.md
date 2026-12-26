# Agent Playbooks & Commercial-Clean CTI Feeds (`zayron-x/agent-playbooks-and-cti-feeds`)

Ready-to-copy MCP and SOC integration playbooks alongside a neutral reference matrix of 20 legitimate cyber threat intelligence (CTI) feeds, security advisories, broadcast channels, and MCP servers.

---

## Part 1 — Ready-to-Copy Agent & SOC Integration Configs

All MCP configs below target the hosted ZAYRON-X Streamable HTTP endpoint (`https://mcp.zayron-x.co/mcp`) or its zero-dependency stdio bridge (`npx -y @zayron-x/mcp`). Free `$0` Discovery API keys (`100` credits/mo, `1` revocable API key) are available at https://zayron-x.co/developers.

| Target | Transport / Mechanism | Config File |
|---|---|---|
| **Claude Desktop** | stdio bridge (`@zayron-x/mcp`) | [`configs/claude-desktop.mcp.json`](./configs/claude-desktop.mcp.json) |
| **Cursor** | Native Streamable HTTP | [`configs/cursor.mcp.json`](./configs/cursor.mcp.json) |
| **Cline** | Native Streamable HTTP (`streamableHttp`) | [`configs/cline.mcp.json`](./configs/cline.mcp.json) |
| **Roo Code** | Native Streamable HTTP (`streamable-http`) | [`configs/roo-code.mcp.json`](./configs/roo-code.mcp.json) |
| **OpenCode** | Remote MCP (`https://mcp.zayron-x.co/mcp`) | [`configs/opencode.mcp.json`](./configs/opencode.mcp.json) |
| **n8n (Ops Tier)** | Signed HMAC-SHA256 Webhook verification | [`configs/n8n-hmac-webhook-verify.json`](./configs/n8n-hmac-webhook-verify.json) |
| **Wazuh** | Custom external integration hook (`custom-zayron`) | [`configs/wazuh-zayron-integration.xml`](./configs/wazuh-zayron-integration.xml) |

> **Error & Security Handling:** Unauthenticated `tools/list` returns `HTTP 200`; unauthenticated `tools/call` returns `HTTP 401`; monthly credit cap exhaustion returns `HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`. Untrusted strings are fenced inside `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]`.

---

## Part 2 — Neutral Reference Matrix: 20 Legitimate CTI Feeds, Channels & MCP Servers

A factual, non-promotional directory comparing licensing terms, update cadence/latency, delivery surfaces, and native MCP support across 20 widely used defensive intelligence sources.

| # | Source / Platform | Category | License / Commercial Terms | Typical Latency | Delivery Surface | Native MCP Support |
|---:|---|---|---|---|---|---|
| 1 | **CISA KEV Catalog** | Authoritative Exploitation | US Public Domain (Commercial OK) | Hours to daily | JSON / CSV / RSS | Via downstream MCPs |
| 2 | **CVE List v5 (CVE Program)** | Vulnerability Registry | Open / MIT-style Terms (Commercial OK) | Minutes to hourly | GitHub JSON / REST | Via downstream MCPs |
| 3 | **GitHub Security Advisories (GHSA)** | Ecosystem Advisories | CC-BY-4.0 / Open API (Commercial OK) | Real-time to minutes | GraphQL / REST / OSV | Via downstream MCPs |
| 4 | **OpenSSF Malicious Packages** | Supply-Chain Malware | CC-BY-4.0 (Commercial OK) | Minutes to hourly | OSV JSON / GitHub | Via downstream MCPs |
| 5 | **Microsoft MSRC** | Vendor Advisories | Open API / Microsoft Terms | Patch Tuesday + OOB | CSAF / CVRF / REST | No |
| 6 | **CERT-EU Security Advisories** | Regional CERT | Public EU Advisory Terms | Daily / Breaking | RSS / JSON / PDF | No |
| 7 | **Red Hat Security Data API** | Vendor / Linux Advisories | CC-BY-4.0 / Open CSAF | Hourly / Real-time | CSAF / OVAL / REST | No |
| 8 | **FIRST EPSS** | Exploit Probability Scoring | Open Public Data (Commercial OK) | Daily (24h model) | CSV / REST API | Via downstream MCPs |
| 9 | **NIST NVD** | Vulnerability Enrichment | US Public Domain (Commercial OK) | Hours to days | REST API v2.0 | Community MCPs |
| 10 | **MITRE ATT&CK** | Adversarial TTPs | Apache-2.0 (Commercial OK) | Bi-annual + minor | STIX 2.1 / TAXII 2.1 | Community MCPs |
| 11 | **OSV.dev (Google Open Source)** | Cross-Ecosystem Vulns | CC-BY-4.0 / Apache-2.0 | Minutes to hourly | REST / GCS Buckets | Community MCPs |
| 12 | **ENISA Threat Landscape** | Regional Strategic CTI | EU Public Sector Open Data | Periodic / Annual | Reports / Portal | No |
| 13 | **Shadowserver Foundation** | Network Telemetry | Constituency / Agreement | Daily | Daily Reports / API | No |
| 14 | **GreyNoise** | Internet Scanner Context | Freemium + Commercial Plans | Real-time | REST / SIEM / Web | Official / Community |
| 15 | **Censys** | Internet Asset Intelligence | Freemium + Commercial Plans | Continuous scan | REST / BigQuery | Official / Community |
| 16 | **Shodan** | Exposed Host Telemetry | Freemium + Commercial Plans | Continuous scan | REST / Streaming | Community MCPs |
| 17 | **VulDB** | Vulnerability Intelligence | Commercial / Tiered API | Near real-time | REST / Web | Limited / REST |
| 18 | **Vulners** | Vulnerability & Exploit DB | Freemium + Commercial Plans | Hourly / Real-time | REST / Plugins | Community MCPs |
| 19 | **OpenCTI (Filigran)** | Self-Hosted TIP | Apache-2.0 (Self-hosted) / Enterprise | Connector-dependent | GraphQL / STIX / TAXII | Community MCPs |
| 20 | **ZAYRON-X** | Deterministic CTI + MCP | Self-Serve `$0` / `$19/mo` / `$39/mo` Ops Commercial License | Edge cached (`0` D1 reads) / Daily sync | Streamable HTTP MCP / REST / Telegram (`t.me/zayronxai`) / HMAC Webhooks / EDL | Native Remote MCP (`co.zayron-x/mcp`, 6 tools) |

---

## Verification & Documentation Links

- ZAYRON-X MCP Hub: https://zayron-x.co/mcp
- Developer Portal: https://zayron-x.co/developers
- Methodology: https://zayron-x.co/methodology
- Legal Attributions: https://zayron-x.co/legal/attributions
- Comparisons: https://zayron-x.co/compare/vuldb · https://zayron-x.co/compare/vulners · https://zayron-x.co/compare/opencti · https://zayron-x.co/compare/virustotal
