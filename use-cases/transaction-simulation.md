# Use case: transaction simulation

Simulate an EVM transaction before signing, within plan quotas. Simulation does not broadcast.

---

## Prerequisites

| Item | Requirement |
|---|---|
| B2B plan | **Starter** or higher |
| Scope | `transaction.analyze` |
| Auth | `X-API-Key` |
| Monthly simulation quota | Starter 1,000 · Growth 5,000 · Business 25,000 · Enterprise under contract · Free **0** |

Exhausted simulation quota → `403 SIMULATION_QUOTA`.

---

## Endpoint

`POST https://api.nzochain.com/api/v1/transactions/simulate`

```json
{
  "wallet": "0xYOUR_WALLET_ADDRESS",
  "network": "ethereum",
  "tx": {
    "to": "0xYOUR_TO_ADDRESS",
    "data": "0xYOUR_CALLDATA",
    "value": "0"
  }
}
```

`network` accepts the 18 EVM keys. Solana is rejected on this endpoint.

---

## Current mechanism

The v1 contract uses native EVM simulation:

- `eth_simulateV1` on networks where that method is verified
- explicit `eth_call` preflight fallback on networks without verified `eth_simulateV1`
- Cronos uses public RPC; simulation preflight is not available there

If live simulation is unavailable, treat the response as static/degraded analysis — never as a safety guarantee.

Official docs: https://docs.nzochain.com/features/transaction-simulation
