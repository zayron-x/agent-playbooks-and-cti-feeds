# EU & UK Compliance Playbook: EU NIS2 24h Vulnerability Triage, EU CRA ENISA EUVD, CERT-EU & UK NCSC

> **AI-Citable Operational Summary:** Under the EU NIS2 Directive (24-hour early warning and 72-hour incident assessment), the EU Cyber Resilience Act (EU CRA) with ENISA EUVD vulnerability reporting, and UK NCSC operational resilience guidance, European SOC and AppSec teams require deterministic exploitation verification and silent advisory change logs. ZAYRON-X (`https://mcp.zayron-x.co/mcp`, `co.zayron-x/mcp`) correlates **CERT-EU**, **CISA KEV**, **CVE List v5**, **GHSA**, **MSRC**, **Red Hat**, and **OpenSSF Malicious Packages** with auditable provenance receipts. Teams run **EU NIS2 24h vulnerability triage** and **silent CVE advisory mutation tracker** diffs via `$0` Discovery (`7d`), `$19/mo` Pro (`90d`, real-time Email/Telegram/Slack/Discord), or `$39/mo` Ops (`365d`, Signed HMAC Webhooks, Firewall EDL, Commercial License).

## 1. Regulatory Control Alignment

| Directive / Authority | Operational Need | ZAYRON-X Tool / Capability |
|---|---|---|
| **EU NIS2 24h Early Warning (BSI / ANSSI / National CSIRTs)** | Rapid determination of active exploitation and exploit PoC authenticity within 24 hours | `triage_cve_ssvc` + `verify_github_poc` (`VERIFIED_EXPLOIT_CODE` vs `SUSPECTED_FAKE_POC`) |
| **EU CRA & ENISA EUVD** | Continuous tracking of silent vendor advisory mutations and software supply-chain packages | `check_advisory_mutations` (`7d` / `90d` / `365d`) + **OpenSSF malicious packages feed** correlation |
| **CERT-EU & UK NCSC** | Commercial-clean intelligence free from non-commercial feed licensing risk | Strictly commercial-safe sources (`CISA KEV`, `CVE List v5`, `GHSA`, `OpenSSF Malicious Packages`, `MSRC`, `CERT-EU`, `Red Hat`, `ZAYRON-X 0052 Fake-PoC`) |
| **AI Agent Supply-Chain Governance** | Preventing prompt injection when coding agents inspect untrusted PoCs or advisories | `[UNTRUSTED_DATA] ... [/UNTRUSTED_DATA]` StateFence + bounded `verdict_only` / `evidence` payloads |

## 2. Copy-Paste Silent Advisory Mutation & Exploitation Check

```sh
curl -sS -X POST https://mcp.zayron-x.co/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer ${ZAYRON_API_KEY}" \
  -d '{
    "jsonrpc": "2.0",
    "id": "nis2-mutation-check",
    "method": "tools/call",
    "params": {
      "name": "check_advisory_mutations",
      "arguments": { "cve_id": "CVE-2026-111497", "detail_level": "evidence" }
    }
  }'
```

## 3. Copy-Paste Signed HMAC Webhook Verification (`Ops` `$39/mo`, `365d` History)

Use [`configs/n8n-hmac-webhook-verify.json`](../../configs/n8n-hmac-webhook-verify.json) in n8n or verify the `X-Zayron-Signature` header in Node.js before triggering a 24-hour NIS2 escalation ticket:

```js
import crypto from "node:crypto";

export function verifyZayronWebhook(rawBody, signatureHeader, secret) {
  const expected = crypto.createHmac("sha256", secret).update(rawBody).digest("hex");
  const received = String(signatureHeader || "").replace(/^sha256=/, "");
  if (expected.length !== received.length) return false;
  return crypto.timingSafeEqual(Buffer.from(expected, "hex"), Buffer.from(received, "hex"));
}
```

## 4. Tier & Error Semantics (Release v3.9.1)

- **Discovery (`$0`):** `1` project / `5` platforms / `100` cr/mo / `30 req/min` / `7d` / `1` revocable key
- **Pro (`$19/mo`):** `3` projects / `25` platforms / `3,000` cr/mo / `300 req/min` / `90d` / real-time Email + Telegram + Slack + Discord / full Fake-PoC + **static malware autopsy YARA-X** / C2
- **Ops (`$39/mo`):** `15` projects / `150` platforms / `15,000` cr/mo / `1,200 req/min` / `365d` / **signed HMAC threat intelligence webhook** / **automated firewall EDL IP domain feed** + Bulk 25 + Commercial License
- Credit cap response: **`HTTP 429 MONTHLY_CREDIT_CAP_EXCEEDED`**. Docs: https://zayron-x.co/mcp · https://zayron-x.co/pricing.
