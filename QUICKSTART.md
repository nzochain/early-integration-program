# Quickstart

Get your first NZOChain API response in five steps.

Official docs: https://docs.nzochain.com/  
API base: `https://api.nzochain.com/api`

---

## Step 1 — Create an account

1. Open the [Developer Portal](https://developers.nzochain.com/).
2. Sign up / sign in.
3. Create or select a project.

---

## Step 2 — Generate an API key

1. Open the project API key settings.
2. Create a key (`pk_live_...` in production, `pk_test_...` in sandbox).
3. Store it only in a local environment variable — **never** commit it.

```bash
export NZOCHAIN_API_KEY="YOUR_NZOCHAIN_API_KEY"
```

```powershell
$env:NZOCHAIN_API_KEY = "YOUR_NZOCHAIN_API_KEY"
```

New keys receive default scopes: `wallet.scan`, `contract.scan`, `transaction.analyze`, `threat.check`, `risk.score`.  
`forensic.investigate` is opt-in.

---

## Step 3 — First call (wallet risk)

`POST https://api.nzochain.com/api/v1/wallets/risk`

Header: `X-API-Key: YOUR_NZOCHAIN_API_KEY`

```json
{
  "wallet": "0xYOUR_WALLET_ADDRESS",
  "network": "ethereum"
}
```

Valid EVM `network` values (18):

`ethereum` · `bnb` · `polygon` · `arbitrum` · `base` · `optimism` · `avalanche` · `unichain` · `gnosis` · `linea` · `zksync` · `scroll` · `mantle` · `sonic` · `celo` · `sei` · `berachain` · `cronos`

```bash
curl -sS -X POST "https://api.nzochain.com/api/v1/wallets/risk?lang=en" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: ${NZOCHAIN_API_KEY}" \
  -d '{"wallet":"0xYOUR_WALLET_ADDRESS","network":"ethereum"}'
```

Do not send Solana addresses to this flow as if they were EVM. Solana Advisory is documented separately and production RPC is currently not configured.

More languages: [integrations/](./integrations/)

---

## Step 4 — Interpret the response

```json
{
  "success": true,
  "data": {
    "riskScore": 0,
    "riskLevel": "SAFE | CAUTION | HIGH | CRITICAL",
    "decision": "ALLOW | REVIEW | BLOCK",
    "reasons": ["human-readable phrases"],
    "meta": {}
  }
}
```

Typical mapping: `CRITICAL` / `HIGH` → `BLOCK` · `CAUTION` → `REVIEW` · `SAFE` → `ALLOW`.

Without an API key, production returns HTTP `401`:

```json
{ "success": false, "error": "X-API-Key header ausente", "code": "Unauthorized" }
```

| Status | Meaning |
|---|---|
| `200` | Success |
| `400` | Invalid request (validation / malformed JSON) |
| `401` | Missing or invalid API key |
| `403` | Missing scope, plan gate, or simulation quota |
| `429` | Monthly quota (`RATE_LIMIT`) or short-window throttle |
| `5xx` | Server / upstream issue |

Details: [api/rate-limits-and-errors.md](./api/rate-limits-and-errors.md)

**Reminder:** hitting monthly quota ≠ API key expiration.

---

## Step 5 — Continue

- [Wallet risk scanning](./use-cases/wallet-risk-scanning.md)
- [Contract analysis](./use-cases/contract-analysis.md)
- [Transaction analysis](./use-cases/transaction-analysis.md)
- [Transaction simulation](./use-cases/transaction-simulation.md)
- [Approval revocation](./use-cases/approval-revocation.md)
- [Supported networks](./api/supported-networks.md)
- Official docs: https://docs.nzochain.com/quickstart
