# API authentication

B2B product routes under `/api/v1/...` require:

```http
X-API-Key: YOUR_NZOCHAIN_API_KEY
```

This is **not** cookie session auth and **not** `Authorization: Bearer` on product v1 routes.

Developer Portal project/key/webhook management uses a **separate developer session JWT** contract.

---

## Obtain a key

1. Open https://developers.nzochain.com/
2. Create a project
3. Generate an API key (`pk_live_...` in production, `pk_test_...` in sandbox) and store it as a secret

Default scopes on new keys: `wallet.scan`, `contract.scan`, `transaction.analyze`, `threat.check`, `risk.score`.  
Opt-in: `forensic.investigate`, revocation scopes, `webhooks.revocation`.

The B2C app does **not** use this API key.

---

## Scopes (v1)

| Scope | Endpoint |
|---|---|
| `wallet.scan` | `POST /api/v1/wallets/risk` |
| `contract.scan` | `POST /api/v1/contracts/risk` and `POST /api/v1/contracts/token` |
| `transaction.analyze` | `POST /api/v1/transactions/analyze` and `/simulate` |
| `threat.check` | `POST /api/v1/threats/check` |
| `forensic.investigate` | `POST/GET /api/v1/forensics/investigations` (opt-in) |

Missing scope → HTTP `403` `SCOPE_REQUIRED`.  
Plan gating is independent: you may have the scope and still receive `PLAN_UPGRADE_REQUIRED`.

---

## Example

```bash
curl -X POST "https://api.nzochain.com/api/v1/wallets/risk?lang=en" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_NZOCHAIN_API_KEY" \
  -d '{"wallet":"0xYOUR_WALLET_ADDRESS","network":"ethereum"}'
```

Without a key, production returns `401` with `X-API-Key header ausente`.

---

## Auth errors vs quota

| HTTP | Meaning |
|---|---|
| `401` | Missing, invalid or revoked API key |
| `403` `SCOPE_REQUIRED` | Key lacks required scope |
| `403` `PLAN_UPGRADE_REQUIRED` | Feature above plan |
| `429` | Monthly quota (`RATE_LIMIT`) or short-window throttle |

**Quota exhaustion ≠ API key expiration.**

---

## Best practices

- Server-side only
- Environment variables
- Rotate keys if leaked
- Separate keys per environment
- No official SDK — use REST clients

Source: https://docs.nzochain.com/api/authentication
