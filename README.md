# Checksmith VerifySmith — Email, Domain, DNS Auth & RDAP Intelligence x402 API

> Deterministic email deliverability, disposable/burner & role-account detection, live MX mail-provider fingerprinting, authoritative IANA RDAP domain-age lookup, deep SPF/DMARC/DKIM/MTA-STS spoofing audits, and 1–10 item parallel batch verification on **Base Mainnet**. Pay-per-call (**$0.01 USDC** via x402 v2) — zero API keys, zero accounts, zero charge on invalid input (`400`) or upstream failure (`502`).

- **Production API:** `https://verifysmith.checksmith.dev`
- **Remote Streamable HTTP MCP:** `https://verifysmith.checksmith.dev/mcp`
- **LLM Guide:** `https://verifysmith.checksmith.dev/llms.txt`
- **Discovery:** [`/.well-known/x402.json`](https://verifysmith.checksmith.dev/.well-known/x402.json) · [`/.well-known/agent.json`](https://verifysmith.checksmith.dev/.well-known/agent.json) · [`/.well-known/mcp.json`](https://verifysmith.checksmith.dev/.well-known/mcp.json) · [`/openapi.json`](https://verifysmith.checksmith.dev/openapi.json)

---

## Why VerifySmith?
Autonomous outreach, lead-enrichment, signup-fraud, and KYB agents typically chain 3–4 separate paid APIs just to decide whether an email or domain is trustworthy.

VerifySmith combines live Cloudflare/Google DNS-over-HTTPS, authoritative IANA RDAP, and curated disposable/role/typo intelligence into a single **$0.01 USDC** call with one consistent verdict contract:
- `riskScore`: `0..100`
- `riskLevel`: `SAFE` | `LOW` | `MEDIUM` | `HIGH` | `CRITICAL`
- `grade`: `A` | `B` | `C` | `D` | `F`
- `recommendedAction`: `ALLOW` | `REVIEW` | `BLOCK`

---

## 4 Ways to Integrate

### 1. AgentCash CLI (Zero Setup)
```bash
npx agentcash discover https://verifysmith.checksmith.dev
npx agentcash fetch https://verifysmith.checksmith.dev/v1/verify/email \
  -m POST \
  -b '{"email":"hello@checksmith.dev","includeRdap":true}'
```

### 2. Remote Streamable HTTP MCP (Zero Install)
```json
{
  "mcpServers": {
    "verifysmith": {
      "url": "https://verifysmith.checksmith.dev/mcp"
    }
  }
}
```

### 3. Portable Agent Skill (`skills.sh` / OpenClaw / Claude Code / Cursor)
```bash
npx skills add checksmith-dev/verifysmith
```

### 4. Direct HTTP x402 v2 REST (`curl` / `@x402/fetch`)
```bash
# Free health probe
curl https://verifysmith.checksmith.dev/health

# Unpaid probe -> HTTP 402 with PAYMENT-REQUIRED challenge
curl -i -X POST https://verifysmith.checksmith.dev/v1/verify/domain \
  -H "Content-Type: application/json" \
  -d '{"domain":"checksmith.dev"}'
```

---

## Endpoints & Pricing
| Endpoint / MCP Tool | Price | Purpose |
| :--- | :--- | :--- |
| `GET /health` · `verifysmith_health` | **Free** | Service status, active network (`eip155:8453`), USDC contract, and pricing |
| `POST /v1/verify/email` · `verifysmith_verify_email` | **$0.01 USDC** | RFC 5322 syntax & IDN, disposable/role/webmail classification, typo suggestion, live MX provider fingerprint, SPF/DMARC, and RDAP domain age |
| `POST /v1/verify/domain` · `verifysmith_verify_domain` | **$0.01 USDC** | Authoritative IANA RDAP registration (registrar, age, expiry, EPP locks, DNSSEC), DNS records (`A`/`AAAA`/`NS`/`MX`/`CAA`), and trust flags |
| `POST /v1/verify/dns-auth` · `verifysmith_verify_dns_auth` | **$0.01 USDC** | Deep SPF (RFC 7208 lookup count), DMARC, DKIM selector probes, live HTTPS MTA-STS policy, TLSRPT, BIMI, and remediation fixes |
| `POST /v1/verify/batch` · `verifysmith_verify_batch` | **$0.01 USDC** | Parallel deduped verification of 1–10 emails or domains in a single call |

**Zero-Charge-on-Error Guarantee:** Strict `Verify -> Execute -> Settle` ordering ensures malformed requests (`400`) and upstream DoH errors (`502`) abort before settlement.

## Repository Layout
- `skills/verifysmith-email-domain-intel/` — Portable Agent Skill (`npx skills add checksmith-dev/verifysmith`)
- `server.json` — Official MCP Registry manifest (`dev.checksmith/verifysmith`)

## License
MIT © Checksmith
