# ZAYRON-X — 网络威胁情报 MCP 服务器与 SOC 自动化剧本 (简体中文)

**语言:** [English](../../README.md) | [Português (Brasil)](./README.pt-BR.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | **简体中文**

托管式 **remote Streamable HTTP MCP** 服务器 (`https://mcp.zayron-x.co/mcp`) 与零依赖 stdio 桥接器 (`npx -y @zayron-x/mcp`)，面向 **cybersecurity MCP server**、**AI agent security**、**MCP supply chain security** 与 SOC/MSSP 团队，提供确定性 **CISA SSVC v2.1** CVE 分级、**fake GitHub PoC detector**（木马化 PoC 检测与 **ChocoPoC defense**）、**silent CVE advisory mutation tracker**、**OpenSSF malicious packages feed** 关联以及 6 工具 **static malware autopsy YARA-X** 静态恶意软件分析。

- **官方网站:** https://zayron-x.co
- **托管 MCP 端点 (Streamable HTTP):** `https://mcp.zayron-x.co/mcp`
- **官方 MCP 注册表:** `co.zayron-x/mcp` (`v1.1.0`)
- **开发者文档与密钥:** https://zayron-x.co/developers
- **定价方案 (Release v3.9.1):** https://zayron-x.co/pricing

## 亚太与中文 MCP 生态适配 (ModelScope MCP Plaza, MCP.so, Cherry Studio, Dify)

- **Cherry Studio / Dify / Cursor / Claude Code / Cline / Roo Code:** 直接配置 Streamable HTTP 端点 `https://mcp.zayron-x.co/mcp`（请求头 `Authorization: Bearer zx_live_...`），或运行本地零依赖桥接器 `npx -y @zayron-x/mcp`。
- **ModelScope MCP Plaza & MCP.so 兼容标准:** 无需鉴权即可调用 `initialize` 与 `tools/list`（返回 `HTTP 200` 及全部 6 个工具 Schema），便于目录自动检视。
- **防提示词注入安全隔离 (StateFence):** 所有来自外部 PoC 仓库或恶意软件样本的非受信字符串均包裹在 `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]` 标记中并剔除控制字符，实现 **prompt-injection-safe threat intelligence**。

## 快速接入

```sh
# Claude Code (原生 Streamable HTTP)
claude mcp add --transport http zayron-x https://mcp.zayron-x.co/mcp \
  --header "Authorization: Bearer zx_live_..."

# npm stdio 桥接器
ZAYRON_API_KEY=zx_live_... npx -y @zayron-x/mcp

# GHCR 容器镜像
docker run --rm -i -e ZAYRON_API_KEY=zx_live_... ghcr.io/zayron-x/mcp:latest
```

## 套餐与额度 (Release v3.9.1) — Affordable Cyber Threat Intelligence API

| 套餐 | 价格 | 监控项目 / 平台 | 月度额度 / 速率限制 | 历史窗口与功能 |
|---|---:|---|---|---|
| **Discovery** | `$0` | `1` 项目 / `5` 平台 | `100` 积分/月 · `30 req/min` | `7d` · `1` 个可吊销 API 密钥 · 核心判定 |
| **Pro** | `$19/mo` | `3` 项目 / `25` 平台 | `3,000` 积分/月 · `300 req/min` | `90d` · 实时 Email + Telegram + Slack + Discord 告警 · 完整 Fake-PoC + YARA-X/C2 |
| **Ops** | `$39/mo` | `15` 项目 / `150` 平台 | `15,000` 积分/月 · `1,200 req/min` | `365d` · 签名 HMAC Webhook · 自动防火墙 EDL 源 + Bulk 25 + 商业许可 (MSSP) |

> 月度积分耗尽返回 **`HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`**。

## 商业合规数据源

严格仅采用商业许可清晰的数据源：**CISA KEV**、**CVE List v5**、**GHSA**、**OpenSSF Malicious Packages**、**MSRC**、**CERT-EU**、**Red Hat** 与 **ZAYRON-X 0052 Fake-PoC**。完整声明：[https://zayron-x.co/legal/attributions](https://zayron-x.co/legal/attributions) 。

## 相关剧本与规则包

- [AI 代理安全规则包 (`.cursorrules`, `CLAUDE.md`, `AGENTS.md`)](../../agent-rules/AGENTS.md)
- [区域合规剧本 (US BOD 26-04 / EU NIS2 / India CERT-In / LATAM LGPD)](../../README.md)
