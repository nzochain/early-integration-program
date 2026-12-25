# Use case: wallet risk scanning

Assess the advisory risk of a wallet address before onboarding, transfers or privileged actions.

---

## Endpoint

`POST https://api.nzochain.com/api/v1/wallets/risk`

Headers: `Content-Type: application/json`, `X-API-Key`

```json
{
  "wallet": "0xYOUR_WALLET_ADDRESS",
  "network": "base"
}
```

Optional fields: `forceRefresh`, `includeBlocked`, `requesterWallet`.  
Optional header: `Idempotency-Key`.

Scope: `wallet.scan` · Minimum plan: **Free**

---

## Interpreting RiskScore

| Field | Meaning |
|---|---|
| `riskScore` | Numeric advisory score (0–100) |
| `riskLevel` | `SAFE` \| `CAUTION` \| `HIGH` \| `CRITICAL` |
| `decision` | `ALLOW` \| `REVIEW` \| `BLOCK` |
| `reasons` | Human-readable phrases |
| `permissions` | Detected approvals when present |

---

## Supported networks

18 EVM keys listed in [api/supported-networks.md](../api/supported-networks.md).

The unified DTO also accepts `solana` / `solana-devnet`. Treat that as Solana Advisory only. Production currently reports Solana RPC as `rpc_not_configured`.

---

## Limitations

- On-demand by default; 4h heuristic reassessment and 6h opt-in re-scan are separate from Real-Time Monitoring
- Real-Time Monitoring priority scope is 4 mainnets and is `NOT_VERIFIED` in production
- Consumes monthly B2B API quota
- Results are advisory only

Examples: [integrations/](../integrations/)  
Official docs: https://docs.nzochain.com/api/v1
