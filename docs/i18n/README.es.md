# ZAYRON-X — Servidor MCP de Inteligencia de Amenazas Cibernéticas & Playbooks SOC (Español)

**Idiomas:** [English](../../README.md) | [Português (Brasil)](./README.pt-BR.md) | **Español** | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [简体中文](./README.zh-CN.md)

Servidor **remote Streamable HTTP MCP** (`https://mcp.zayron-x.co/mcp`) y puente stdio sin dependencias (`npx -y @zayron-x/mcp`) para **threat intelligence MCP server**, **AI agent security**, triaje determinista de vulnerabilidades (**CISA SSVC v2.1** / **CISA KEV action gate**), **fake GitHub PoC detector** (**trojanized PoC verification** / **ChocoPoC defense**), **silent CVE advisory mutation tracker** y **static malware autopsy YARA-X**.

- **Sitio Oficial:** https://zayron-x.co
- **Endpoint MCP Remoto (Streamable HTTP):** `https://mcp.zayron-x.co/mcp`
- **Registro Oficial MCP:** `co.zayron-x/mcp` (`v1.1.0`)
- **Portal para Desarrolladores:** https://zayron-x.co/developers
- **Precios (Release v3.9.1):** https://zayron-x.co/pricing

## Automatización SOC en España y LATAM (Wazuh, n8n, Triaje CVE)

- **Wazuh CVE enrichment:** integración directa mediante `custom-zayron` para adjuntar decisiones `PATCH_NOW / DEFER` y estado CISA KEV a alertas SIEM.
- **n8n threat intelligence workflow:** verificación criptográfica de webhooks **signed HMAC threat intelligence webhook** y alimentación de listas **automated firewall EDL IP domain feed** para clientes MSSP.
- **MCP supply chain security:** defensa contra repositorios PoC troyanizados y paquetes maliciosos (**OpenSSF malicious packages feed**) con aislamiento anti-inyección `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]` (StateFence).

## Configuración Rápida (Claude Code, Cursor, Cline, Roo Code)

```sh
# Claude Code (Streamable HTTP nativo)
claude mcp add --transport http zayron-x https://mcp.zayron-x.co/mcp \
  --header "Authorization: Bearer zx_live_..."

# Puente stdio npm
ZAYRON_API_KEY=zx_live_... npx -y @zayron-x/mcp
```

## Planes y Límites (Release v3.9.1) — Affordable Cyber Threat Intelligence API

| Plan | Precio | Proyectos / Plataformas | Créditos / Límite | Historial y Capacidades |
|---|---:|---|---|---|
| **Discovery** | `$0` | `1` proyecto / `5` plataformas | `100` créditos/mes · `30 req/min` | `7d` · `1` clave API revocable · veredictos principales |
| **Pro** | `$19/mo` | `3` proyectos / `25` plataformas | `3,000` créditos/mes · `300 req/min` | `90d` · Alertas en tiempo real Email + Telegram + Slack + Discord · Fake-PoC completo + YARA-X/C2 |
| **Ops** | `$39/mo` | `15` proyectos / `150` plataformas | `15,000` créditos/mes · `1,200 req/min` | `365d` · Webhooks HMAC firmados · Firewall EDL + Bulk 25 + Licencia Comercial MSSP |

> El agotamiento mensual de créditos devuelve **`HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`**. `tools/list` sin autenticación responde `HTTP 200`.

## Fuentes con Licencia Comercial Limpia

Correlación exclusiva de fuentes aptas para uso comercial: **CISA KEV**, **CVE List v5**, **GHSA**, **OpenSSF Malicious Packages**, **MSRC**, **CERT-EU**, **Red Hat** y **ZAYRON-X 0052 Fake-PoC**. Atribuciones: https://zayron-x.co/legal/attributions.

## Playbooks Relacionados

- [Playbook LATAM / SOC Global (Wazuh, n8n, LGPD)](../../playbooks/compliance/latam-lgpd-and-global-soc.md)
- [Playbook EU NIS2 24h & EU CRA](../../playbooks/compliance/eu-nis2-24h-triage.md)
