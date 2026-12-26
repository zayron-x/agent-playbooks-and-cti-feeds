# ZAYRON-X — Serveur MCP de Cyber Threat Intelligence & Playbooks SOC (Français)

**Langues :** [English](../../README.md) | [Português (Brasil)](./README.pt-BR.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | **Français** | [简体中文](./README.zh-CN.md)

Serveur **remote Streamable HTTP MCP** (`https://mcp.zayron-x.co/mcp`) et pont stdio sans dépendance (`npx -y @zayron-x/mcp`) pour **cybersecurity MCP server**, **AI agent security**, **EU NIS2 24h vulnerability triage**, **EU CRA ENISA EUVD**, **fake GitHub PoC detector** (**trojanized PoC verification** / **ChocoPoC defense**), **silent CVE advisory mutation tracker** et **static malware autopsy YARA-X**.

- **Plateforme Officielle :** https://zayron-x.co
- **Point de terminaison MCP distant (Streamable HTTP) :** `https://mcp.zayron-x.co/mcp`
- **Registre Officiel MCP :** `co.zayron-x/mcp` (`v1.1.0`)
- **Portail Développeurs :** https://zayron-x.co/developers
- **Tarifs (Release v3.9.1) :** https://zayron-x.co/pricing

## Conformité France & Europe (NIS2 24h, ANSSI, CERT-EU, EU CRA)

- **Alerte précoce NIS2 24h & suivi ANSSI / CERT-EU :** triage déterministe CISA SSVC v2.1 (`PATCH_NOW / DEFER`) avec preuve de provenance (`sources[]`, `retrieved_at`, `unknowns[]`) pour les équipes SOC et MSSP.
- **Chaîne d'approvisionnement & OpenSSF :** corrélation des paquets malveillants (**OpenSSF malicious packages feed**) et détection des dépôts PoC piégés (`verify_github_poc`) avec protection anti-injection de prompt `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]` (StateFence).
- **Intégration SOC & MSSP :** enrichissement Wazuh, workflows n8n avec webhooks **signed HMAC threat intelligence webhook** et listes **automated firewall EDL IP domain feed**.

## Installation Rapide (Claude Code, Cursor, Cline, Roo Code)

```sh
# Claude Code (Streamable HTTP natif)
claude mcp add --transport http zayron-x https://mcp.zayron-x.co/mcp \
  --header "Authorization: Bearer zx_live_..."

# Pont stdio npm
ZAYRON_API_KEY=zx_live_... npx -y @zayron-x/mcp
```

## Offres et Limites (Release v3.9.1) — MSSP Threat Intelligence with Commercial License

| Offre | Prix | Projets / Plateformes | Crédits / Débit | Historique & Fonctions |
|---|---:|---|---|---|
| **Discovery** | `$0` | `1` projet / `5` plateformes | `100` crédits/mois · `30 req/min` | `7d` · `1` clé API révocable · verdicts essentiels |
| **Pro** | `$19/mo` | `3` projets / `25` plateformes | `3,000` crédits/mois · `300 req/min` | `90d` · Alertes temps réel Email + Telegram + Slack + Discord · Fake-PoC complet + YARA-X/C2 |
| **Ops** | `$39/mo` | `15` projets / `150` plateformes | `15,000` crédits/mois · `1,200 req/min` | `365d` · Webhooks HMAC signés · Firewall EDL + Bulk 25 + Licence Commerciale MSSP |

> Le dépassement du quota mensuel renvoie **`HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`**.

## Sources à Licence Commerciale Propre

Corrélation stricte de sources commercialement exploitables : **CISA KEV**, **CVE List v5**, **GHSA**, **OpenSSF Malicious Packages**, **MSRC**, **CERT-EU**, **Red Hat** et **ZAYRON-X 0052 Fake-PoC**. Attributions : https://zayron-x.co/legal/attributions.

## Playbooks Associés

- [Playbook EU NIS2 24h / EU CRA / ENISA EUVD](../../playbooks/compliance/eu-nis2-24h-triage.md)
- [Règles pour Agents IA (`.cursorrules`, `CLAUDE.md`, `AGENTS.md`)](../../agent-rules/AGENTS.md)
