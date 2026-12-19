# Pretium MCP — Security Review Findings

**Review date:** 2026-12-19  
**Repository reviewed:** https://github.com/derrickbundi/pretium-mcp  
**Evidence fork:** https://github.com/spartawrld6-cmyk/pretium-security-evidence.  
**Reviewed baseline:** `evidence-baseline-2026-12-19`  
**Production endpoint under investigation:** `https://mcp.pretium.africa/mcp`

## Executive summary

The reviewed source exposes payment-related MCP tools through HTTP transport handlers without an evident caller-authentication check in those handlers. The application loads `PRETIUM_API_KEY` server-side and uses it for requests to the Pretium API.

The agent-tool implementation also accepts an `agent_id` in payment and spend-policy operations and forwards it to the Pretium API. The MCP layer does not visibly require a separate caller credential or bind the supplied `agent_id` to an authenticated caller. This creates a potentially serious authorization boundary concern. However, the reviewed repository does not establish whether Pretium's backend independently authenticates agent ownership, authorizes each operation, or enforces immutable spend-policy limits.

No live unauthorized access, account enumeration, payment, transfer, or loss was demonstrated during this review.

---

## Finding 1 — MCP transport handlers show no caller-authentication check

**Severity:** High if the production endpoint is reachable without an external access-control layer  
**Status:** Source-level observation; production controls unverified

### Evidence

In `index.js`, the application creates an Axios client with the server-side `PRETIUM_API_KEY` in the `x-api-key` header.

The reviewed handlers:
- `GET /sse` creates an MCP server and SSE transport.
- `POST /messages` checks for a session transport but no caller identity or authorization is evident in the handler.
- `POST /mcp` creates an MCP server and passes the request to the Streamable HTTP transport without an evident caller-authentication check.

The server registers payment, agent, balance, and account-validation tools on these transports.

`SECURITY.md` describes the server as a privileged proxy and warns: anyone who can reach the MCP server can invoke tools using its `PRETIUM_API_KEY`. It also says not to expose `/mcp` or `/sse` publicly without authentication.

### Potential impact

If production is publicly reachable and has no gateway, reverse-proxy, network, or application-level authentication, an unauthenticated caller may be able to invoke tools using the server's partner API credentials.

### Limitations

The source review does not establish whether production has additional controls outside this repository. Live unauthenticated exploitation was not verified.

---

## Finding 2 — Agent payment operations accept caller-supplied `agent_id` without visible MCP-layer caller binding

**Severity:** Critical potential impact; exploitability and backend authorization unverified  
**Status:** Source-level authorization concern

### Evidence

In `tools/agent.js`:

- `agent_create_stablecoin_order` accepts `agent_id`, destination address, network, amount, and asset, then forwards them to `/agent/create-stablecoin-order`.
- `agent_create_fiat_order` accepts `agent_id`, amount, currency, payment type, and recipient details, then forwards them to `/agent/create-fiat-order`.
- `get_agent_balance` accepts `agent_id` and forwards it to `/agent/balance`.
- `get_agent` accepts `agent_id` and forwards it to `/agent/q/{agent_id}`.

These tool handlers do not visibly request a separate caller credential or bind the supplied `agent_id` to an authenticated MCP user. The API client authenticates requests to Pretium using the server-side partner API key.

### Potential impact

If the backend treats knowledge of `agent_id` as sufficient authorization, a caller who obtains another agent's identifier could potentially initiate stablecoin or fiat payment operations against that agent.

This is a conditional risk, not a demonstrated ability to move funds. The backend may enforce ownership, additional authorization, transaction approval, or other controls not visible in this repository.

### Important question for Pretium

Does every agent-specific API endpoint independently verify that the caller is authorized to act for the specified agent, rather than relying on possession of `agent_id`?

---

## Finding 3 — Agent spend-policy mutation may permit limit escalation if backend authorization is insufficient

**Severity:** High potential impact; backend enforcement unverified  
**Status:** Source-level concern

### Evidence

`create_agent_spend_policy` accepts:
- `agent_id`
- `asset_type`
- optional `currency_code`
- `max_auto_approve_amount`
- optional `daily_limit`
- optional `monthly_limit`

It forwards these values to `/agent/spend-policy`.

The MCP implementation does not visibly require a separate caller credential or establish that the caller owns the specified agent.

### Potential impact

If the backend permits any caller authenticated only by the shared partner API key to create or replace policies for arbitrary agent IDs, this could potentially allow an attacker to raise spending limits before initiating payouts.

The source does **not** establish that this endpoint overwrites existing policies, that policy increases are accepted, or that the backend lacks ownership checks. Those points require confirmation from Pretium.

### Important questions for Pretium

- Can a policy be changed after initial creation?
- Are increases to transaction, daily, or monthly limits subject to separate authorization or approval?
- Does the API verify agent ownership for every policy mutation?
- Are policy changes audited and notified to the agent owner?

---

## Finding 4 — Account-validation tools may expose recipient identity information

**Severity:** Medium potential impact; response contents and production access controls unverified  
**Status:** Source-level observation

### Evidence

In `tools/transactions.js`:

- `validate_bank_account` accepts a bank name, account number, and currency code, then calls `/validate-bank-account`.
- `validate_phone_number` accepts a mobile network, phone number, and currency code, then calls `/validate-phone-number`.

The MCP tool handlers do not visibly require a separate caller credential or apply caller-specific authorization before forwarding these requests.

### Potential impact

If the upstream API returns account-holder names or other identifying details, and the production MCP endpoint is reachable without adequate access control, these tools could potentially be abused to enumerate or disclose recipient identity information.

The reviewed source alone does not prove what personal information the API returns, whether it rate-limits requests, or whether production has external access controls.

### Important questions for Pretium

- What exact fields do these validation endpoints return?
- Are they rate-limited and monitored?
- Is access restricted to authenticated, authorized callers?
- Are account-holder names or other personal data returned?

---

## Evidence references

The following Git blob IDs were recorded from the preserved fork baseline. These are Git blob identifiers, not SHA-256 file hashes.

| File | Git blob ID |
|---|---|
| `index.js` | `b0713b2eb63955b4f72f4e82b0f7981a5dfda3ae` |
| `tools/agent.js` | `2a45499c9f8eac643340f480ebcd8a4578c9d270` |
| `tools/transactions.js` | `9d26dbc271f56442c0bb374a99c9d207102bc1f1` |
| `SECURITY.md` | `042cc30a88e11710f2d5f1c8935aff4a12c342a4` |

Relevant source links:
- [index.js — preserved baseline](https://github.com/spartawrld6-cmyk/pretium-security-evidence./blob/evidence-baseline-2026-12-19/index.js)
- [tools/agent.js — preserved baseline](https://github.com/spartawrld6-cmyk/pretium-security-evidence./blob/evidence-baseline-2026-12-19/tools/agent.js)
- [tools/transactions.js — preserved baseline](https://github.com/spartawrld6-cmyk/pretium-security-evidence./blob/evidence-baseline-2026-12-19/tools/transactions.js)
- [SECURITY.md — preserved baseline](https://github.com/spartawrld6-cmyk/pretium-security-evidence./blob/evidence-baseline-2026-12-19/SECURITY.md)

## Responsible disclosure timeline

Based on the reporter's supplied screenshots and account of the exchange:

- **2026-12-18:** The reporter notified Pretium contact Christine Nkatha about the apparent absence of caller authentication on the MCP/SSE interfaces, the server-side API key, and the payment tools, and asked whether production had additional authentication or access controls.
- Christine replied that she would forward the concern to the technical team.
- **2026-12-19:** Christine said she had not yet received feedback and would update the reporter.
- The reporter acknowledged the update.

The screenshots should be retained in their original form with their metadata. This timeline is a transcription of reporter-supplied material, not an independently authenticated communication record.

## Scope and safety limitations

- This review is based on source code in the preserved repository baseline.
- Production deployment configuration, gateway rules, network ACLs, and backend API authorization logic were not available for review.
- No agent IDs, secret keys, partner API keys, or real recipient account details were used for testing.
- No payment, payout, stablecoin transfer, spend-policy mutation, or account-enumeration operation was performed.
- No unauthorized access, payment, data disclosure, or financial loss has been established.

## Recommended remediation

1. Require strong caller authentication at the MCP boundary for every transport and discovery path where appropriate.
2. Authorize each operation against the authenticated principal; do not treat `agent_id` as a secret or authorization credential.
3. Enforce agent ownership and role checks server-side on every agent-specific endpoint.
4. Require step-up authorization or explicit owner approval for spend-policy creation or increases.
5. Apply rate limits, abuse detection, and privacy-minimizing responses to bank and phone validation endpoints.
6. Audit sensitive actions, including policy changes and payment creation, and notify the relevant account owner.
7. Review production gateway and deployment controls and provide the reporter with confirmation of the effective protections.

## Disclosure status

This report records potential vulnerabilities and unresolved authorization questions for responsible disclosure. It does not claim that the production system was successfully exploited.
