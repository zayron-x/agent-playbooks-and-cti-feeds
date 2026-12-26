# ZAYRON-X — Servidor MCP de Inteligência de Ameaças Cibernéticas & Playbooks SOC (Português - Brasil)

**Idiomas:** [English](../../README.md) | **Português (Brasil)** | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [简体中文](./README.zh-CN.md)

Servidor **remote Streamable HTTP MCP** (`https://mcp.zayron-x.co/mcp`) e ponte stdio sem dependências (`npx -y @zayron-x/mcp`) para **cybersecurity MCP server**, **AI agent security**, triagem determinística de vulnerabilidades (**CISA BOD 26-04 SSVC triage** / **CISA KEV action gate**), **fake GitHub PoC detector** (**trojanized PoC verification** / **ChocoPoC defense**), **silent CVE advisory mutation tracker** e **static malware autopsy YARA-X**.

- **Portal Oficial:** https://zayron-x.co
- **Endpoint MCP Remoto (Streamable HTTP):** `https://mcp.zayron-x.co/mcp`
- **Registro Oficial MCP:** `co.zayron-x/mcp` (`v1.1.0`)
- **Documentação & Chaves API:** https://zayron-x.co/developers
- **Preços (Release v3.9.1):** https://zayron-x.co/pricing

## Casos de Uso no Brasil e LATAM (LGPD, CERT.br, Wazuh, n8n)

- **Brazil LGPD CERT.br SOC automation:** priorização auditável de CVEs com recibos de proveniência (`sources[]`, `retrieved_at`, `unknowns[]`) para evidência de diligência técnica em incidentes sob a LGPD e diretrizes do CERT.br.
- **Wazuh CVE enrichment & n8n threat intelligence workflow:** enriquecimento determinístico de alertas do Wazuh e automação no n8n usando webhooks HMAC-SHA256 assinados (`Ops`).
- **Prompt-injection-safe threat intelligence:** todos os textos externos não confiáveis são isolados em marcadores `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]` (StateFence) antes de chegarem ao agente de IA (Claude Code, Cursor, Cline, Roo Code).

## Instalação Rápida (Claude Code, Cursor, Cline, Roo Code)

```sh
# Claude Code (Streamable HTTP nativo)
claude mcp add --transport http zayron-x https://mcp.zayron-x.co/mcp \
  --header "Authorization: Bearer zx_live_..."

# Ou via ponte stdio npm
ZAYRON_API_KEY=zx_live_... npx -y @zayron-x/mcp
```

## Planos e Limites (Release v3.9.1) — SOC Vulnerability Triage Under `$50/month`

| Plano | Preço | Projetos / Plataformas | Créditos / Limite | Histórico & Recursos |
|---|---:|---|---|---|
| **Discovery** | `$0` | `1` projeto / `5` plataformas | `100` créditos/mês · `30 req/min` | `7d` · `1` chave API revogável · vereditos centrais |
| **Pro** | `$19/mo` | `3` projetos / `25` plataformas | `3,000` créditos/mês · `300 req/min` | `90d` · Email + Telegram + Slack + Discord em tempo real · Fake-PoC completo + YARA-X/C2 |
| **Ops** | `$39/mo` | `15` projetos / `150` plataformas | `15,000` créditos/mês · `1,200 req/min` | `365d` · Webhooks HMAC assinados · Firewall EDL + Bulk 25 + Licença Comercial MSSP |

> O esgotamento mensal de créditos retorna **`HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`**. Chamadas `tools/list` funcionam sem autenticação (`HTTP 200`).

## Fontes Comerciais Seguras

Correlação estrita de fontes comerciais limpas: **CISA KEV**, **CVE List v5**, **GHSA**, **OpenSSF Malicious Packages**, **MSRC**, **CERT-EU**, **Red Hat** e **ZAYRON-X 0052 Fake-PoC**. Atribuições completas: https://zayron-x.co/legal/attributions.

## Playbooks Relacionados

- [Playbook LATAM LGPD / CERT.br + n8n + Wazuh](../../playbooks/compliance/latam-lgpd-and-global-soc.md)
- [Regras para Agentes (`.cursorrules`, `CLAUDE.md`, `AGENTS.md`)](../../agent-rules/AGENTS.md)
