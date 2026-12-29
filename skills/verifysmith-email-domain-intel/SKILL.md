---
name: verifysmith-email-domain-intel
description: Deterministic email deliverability, disposable/burner detection, MX provider fingerprinting, authoritative IANA RDAP domain-age lookup, deep SPF/DMARC/DKIM/MTA-STS spoofing audits, and 1..10 item batch verification via Checksmith VerifySmith ($0.01 USDC/call over x402 v2, zero API keys). Use before onboarding signups, enriching B2B leads, sending cold outreach, vetting vendor domains, or auditing email authentication posture.
---

# Checksmith VerifySmith — Email, Domain, DNS Auth & RDAP Intelligence

Use **Checksmith VerifySmith** (`https://verifysmith.checksmith.dev`) to verify email addresses, domains, and email-authentication security posture with zero API keys and a single deterministic verdict.

Every paid call costs **$0.01 USDC** on Base Mainnet (`eip155:8453`) via **x402 v2**. Strict `Verify -> Execute -> Settle` ordering guarantees malformed inputs (`400`) and upstream DoH failures (`502`) are never charged.

## When to Call Which Route

1. **Single signup, user, or lead email:** `POST /v1/verify/email` (MCP: `verifysmith_verify_email`)
   - Validates RFC 5322 syntax & IDN/punycode, catches disposable/burner domains (220+ providers), role accounts, free webmail vs corporate domains, and common domain typos, checks live MX & mail-provider fingerprint, SPF/DMARC posture, and RDAP domain age (`<30d` phishing/burner alert).
2. **Vendor, website, or domain due diligence:** `POST /v1/verify/domain` (MCP: `verifysmith_verify_domain`)
   - Returns authoritative IANA RDAP registration (`registrar`, `createdAt`, `expiresAt`, `domainAgeDays`, `daysUntilExpiry`, EPP locks, DNSSEC), DNS records (`A`/`AAAA`/`NS`/`MX`/`CAA`), email auth summary, and trust risk score.
3. **Email spoofing & deliverability security audit:** `POST /v1/verify/dns-auth` (MCP: `verifysmith_verify_dns_auth`)
   - Audits RFC 7208 SPF lookup budget (<=10 lookups) and qualifier strictness, DMARC policy/alignment/reporting, custom or common DKIM selector keys, live HTTPS MTA-STS policy reachability, TLSRPT, BIMI, and concrete remediation steps.
4. **Enriching or screening multiple leads/domains at once (1..10 items for $0.01 total):** `POST /v1/verify/batch` (MCP: `verifysmith_verify_batch`)
   - Runs parallel, domain-deduped verification across up to 10 mixed emails/domains in a single call.

## Verdict Policy

Inspect `verification.recommendedAction`, `verification.riskLevel`, `verification.riskScore` (`0..100`), and `verification.grade` (`A..F`):

| `recommendedAction` | `riskLevel` | Required Agent Action |
| :--- | :--- | :--- |
| `ALLOW` | `SAFE` / `LOW` | Proceed with onboarding, outreach, or vendor acceptance. |
| `REVIEW` | `MEDIUM` | Flag `verification.warnings` for human review or secondary verification. |
| `BLOCK` | `HIGH` / `CRITICAL` | Halt automated signup, outreach, or trust grant (e.g., disposable burner, NXDOMAIN, Null MX, domain typo, broken `+all` SPF). |

---

## Integration Modes

### Mode 1: AgentCash CLI (Zero-Setup x402 Execution)

```bash
# 1. Free OpenAPI discovery
npx agentcash discover https://verifysmith.checksmith.dev

# 2. Verify an email ($0.01 USDC)
npx agentcash fetch https://verifysmith.checksmith.dev/v1/verify/email \
  -m POST \
  -b '{"email":"hello@checksmith.dev","includeRdap":true}'

# 3. Screen up to 10 emails/domains in one $0.01 USDC batch call
npx agentcash fetch https://verifysmith.checksmith.dev/v1/verify/batch \
  -m POST \
  -b '{"items":["hello@checksmith.dev","stripe.com"]}'
```

### Mode 2: Remote Streamable HTTP MCP (Zero Install)

```json
{
  "mcpServers": {
    "verifysmith": {
      "url": "https://verifysmith.checksmith.dev/mcp"
    }
  }
}
```

Available MCP tools:
- `verifysmith_health` (free)
- `verifysmith_verify_email` (`$0.01` USDC)
- `verifysmith_verify_domain` (`$0.01` USDC)
- `verifysmith_verify_dns_auth` (`$0.01` USDC)
- `verifysmith_verify_batch` (`$0.01` USDC)

## Reference Links
- Production API & Interactive 402 Probe: `https://verifysmith.checksmith.dev`
- OpenAPI 3.1 (`x-payment-info` + `x-guidance`): `https://verifysmith.checksmith.dev/openapi.json`
- LLM Quickstart: `https://verifysmith.checksmith.dev/llms.txt`
- x402 Discovery: `https://verifysmith.checksmith.dev/.well-known/x402.json`
- Official MCP Registry: `dev.checksmith/verifysmith`
