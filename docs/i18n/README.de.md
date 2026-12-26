# ZAYRON-X — Cybersecurity MCP Server & Deterministische CTI-Playbooks (Deutsch)

**Sprachen:** [English](../../README.md) | [Português (Brasil)](./README.pt-BR.md) | [Español](./README.es.md) | **Deutsch** | [Français](./README.fr.md) | [简体中文](./README.zh-CN.md)

Gehosteter **remote Streamable HTTP MCP** Server (`https://mcp.zayron-x.co/mcp`) und abhängigkeitsfreie stdio-Bridge (`npx -y @zayron-x/mcp`) für **threat intelligence MCP server**, **AI agent security**, **EU NIS2 24h vulnerability triage**, **EU CRA ENISA EUVD** Kontext, **fake GitHub PoC detector** (**ChocoPoC defense**), **silent CVE advisory mutation tracker** und **static malware autopsy YARA-X**.

- **Offizielle Plattform:** https://zayron-x.co
- **Remote MCP Endpoint (Streamable HTTP):** `https://mcp.zayron-x.co/mcp`
- **Official MCP Registry:** `co.zayron-x/mcp` (`v1.1.0`)
- **Entwicklerportal & API-Schlüssel:** https://zayron-x.co/developers
- **Preise (Release v3.9.1):** https://zayron-x.co/pricing

## DACH & EU-Compliance (EU NIS2 24h, EU CRA, BSI, CERT-EU)

- **EU NIS2 24h Frühwarnung & BSI-Meldeprozesse:** deterministische `PATCH_NOW / DEFER` Action Gates mit nachvollziehbaren Quellenbelegen (`sources[]`, `retrieved_at`, `unknowns[]`) unter Einbeziehung von **CERT-EU**, **CISA KEV**, **CVE List v5**, **MSRC** und **Red Hat**.
- **EU CRA & ENISA EUVD:** kontinuierliche Erkennung stiller CVE-Advisory-Änderungen (`check_advisory_mutations`) sowie **OpenSSF malicious packages feed** Korrelation für SBOM- und Lieferketten-Teams.
- **Prompt-injection-safe threat intelligence:** externe PoC-Metadaten werden durch `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]` StateFence-Marker isoliert (Claude Code, Cursor, Cline, Roo Code).

## Schnellstart (Claude Code, Cursor, Cline, Roo Code)

```sh
# Claude Code (Streamable HTTP)
claude mcp add --transport http zayron-x https://mcp.zayron-x.co/mcp \
  --header "Authorization: Bearer zx_live_..."

# Oder über npm stdio-Bridge
ZAYRON_API_KEY=zx_live_... npx -y @zayron-x/mcp
```

## Tarife & Limits (Release v3.9.1) — SOC Vulnerability Triage Under `$50/month`

| Tarif | Preis | Projekte / Plattformen | Credits / Rate-Limit | Verlauf & Funktionen |
|---|---:|---|---|---|
| **Discovery** | `$0` | `1` Projekt / `5` Plattformen | `100` Credits/Monat · `30 req/min` | `7d` · `1` widerrufbarer API-Schlüssel · Kern-Verdicts |
| **Pro** | `$19/mo` | `3` Projekte / `25` Plattformen | `3,000` Credits/Monat · `300 req/min` | `90d` · Echtzeit-Alerts Email + Telegram + Slack + Discord · vollständige Fake-PoC + YARA-X/C2 Forensik |
| **Ops** | `$39/mo` | `15` Projekte / `150` Plattformen | `15,000` Credits/Monat · `1,200 req/min` | `365d` · Signierte HMAC-Webhooks · Automatisierter Firewall EDL Feed + Bulk 25 + Kommerzielle MSSP-Lizenz |

> Bei Erschöpfung des monatlichen Kontingents antwortet die API mit **`HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`**.

## Kommerziell saubere Datenquellen

Ausschließlich kommerziell nutzbare Quellen: **CISA KEV**, **CVE List v5**, **GHSA**, **OpenSSF Malicious Packages**, **MSRC**, **CERT-EU**, **Red Hat** und **ZAYRON-X 0052 Fake-PoC**. Nachweise: https://zayron-x.co/legal/attributions.

## Zugehörige Playbooks

- [EU NIS2 24h / EU CRA / ENISA EUVD Playbook](../../playbooks/compliance/eu-nis2-24h-triage.md)
- [AI Agent Rule Packs (`.cursorrules`, `CLAUDE.md`, `AGENTS.md`)](../../agent-rules/AGENTS.md)
