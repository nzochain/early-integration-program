# Rate limits and errors

Official reference: https://docs.nzochain.com/api/errors

---

## Authentication

| HTTP | When |
|---|---|
| `401` | `X-API-Key` missing, invalid or revoked |

Production example without a key:

```json
{ "success": false, "error": "X-API-Key header ausente", "code": "Unauthorized" }
```

---

## Plan and feature gates (v1)

| HTTP | `code` | When |
|---|---|---|
| `403` | `SCOPE_REQUIRED` | Key lacks required scope |
| `403` | `PLAN_UPGRADE_REQUIRED` | Feature above plan |
| `403` | `SIMULATION_QUOTA` | Monthly simulate quota exhausted |

---

## Monthly API call volume

| Plan | Behaviour at contracted quota |
|---|---|
| Free (4,000) | `429 RATE_LIMIT` |
| Starter (100,000) | `429 RATE_LIMIT` |
| Growth (300,000) | `429 RATE_LIMIT` |
| Business (1,000,000) | `429 RATE_LIMIT` |
| Enterprise | Contracted limits; unset quota is fail-closed |

There is no automatic 3× paid overage and no `HARD_CEILING` in the current catalog enforcement.

`resetAt` is the start of the next UTC month.

**Quota exhaustion does not expire the API key.**

---

## Other

| HTTP | Typical use |
|---|---|
| `400` | Invalid JSON, address, network or calldata |
| `429` | Also short-window infrastructure / per-key throttles |
| `500` | Internal failure; production message is generic |
