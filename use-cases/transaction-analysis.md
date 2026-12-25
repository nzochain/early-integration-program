# Use case: transaction analysis

Analyze a proposed EVM transaction (Transaction Firewall) before the user signs.

---

## Prerequisites

| Item | Requirement |
|---|---|
| B2B plan | **Starter** or higher |
| Scope | `transaction.analyze` |
| Auth | `X-API-Key` |

Free plan does **not** include Transaction Firewall → `403 PLAN_UPGRADE_REQUIRED`.

---

## Endpoint

`POST https://api.nzochain.com/api/v1/transactions/analyze`

```json
{
  "chainId": 8453,
  "wallet": "0xYOUR_WALLET_ADDRESS",
  "to": "0xYOUR_TO_ADDRESS",
  "calldata": "0xYOUR_CALLDATA",
  "value": "0"
}
```

`chainId` must be one of the 18 EVM chain IDs in [api/supported-networks.md](../api/supported-networks.md). Solana is rejected.

This endpoint performs static decoding and contract intel. It does **not** run live simulation and does **not** consume the simulation quota.

Response follows the Firewall envelope (`riskScore`, `riskLevel`, `decision`, `reasons`, `meta`).

---

## Integration tips

- Run analysis server-side before presenting a signing prompt
- Map `chainId` carefully
- Handle `403` plan/scope errors and `429` quota errors distinctly
- Advisory only

Official docs: https://docs.nzochain.com/api/v1
