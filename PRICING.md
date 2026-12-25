# Pricing

**As of:** 2026-12-25 · Aligned with backend catalog, `GET /api/plans`, and official docs.

Official B2C pricing UI: https://app.nzochain.com/pricing  
Developer Portal: https://developers.nzochain.com/  
Product docs: https://docs.nzochain.com/pricing/enterprise

---

## B2B pricing (API)

| Plan | Monthly price | API calls / month | Simulations / month |
|---|---:|---:|---:|
| Free | $0 | 4,000 | 0 |
| Starter | $49 | 100,000 | 1,000 |
| Growth | $149 | 300,000 | 5,000 |
| Business | $499 | 1,000,000 | 25,000 |
| Enterprise | Custom | Under contract | Under contract |

Catalog plans enforce the contracted monthly quota (`429 RATE_LIMIT`). There is **no** automatic 3× overage. Enterprise without a configured quota is fail-closed, not unlimited.

### Free — $0

- 4,000 API calls / month
- Wallet risk and contract/token risk
- No Transaction Firewall
- 0 simulations / month
- No Threat Intelligence

### Starter — $49 / month

- 100,000 API calls / month
- Transaction Firewall
- 1,000 simulations / month
- Forensics available with opt-in scope
- Webhook: `revocation.completed`

### Growth — $149 / month

- 300,000 API calls / month
- 5,000 simulations / month
- Threat Intelligence **standard**

### Business — $499 / month

- 1,000,000 API calls / month
- 25,000 simulations / month
- Threat Intelligence **full**

### Enterprise — Custom

- Quotas negotiated and configured by contract (pilot-grade)
- Contact: https://nzochain.com/contact

---

## Quotas and behaviour (B2B)

| Concept | Meaning |
|---|---|
| Monthly quota | Included API calls / simulations per UTC month |
| Reset | Beginning of the month in **UTC** |
| Rate limit | Short-window throttling, distinct from monthly quota |
| Hard cap | Catalog plans stop at the contracted quota (`RATE_LIMIT`) |
| API key expiration | Separate from quota exhaustion |

**Quota exhaustion does not mean the API key expired.**

Error reference: [api/rate-limits-and-errors.md](./api/rate-limits-and-errors.md)

Payments: Stripe B2B. NOWPayments disabled.

---

## B2C pricing (consumer app)

Values from production `GET /api/plans`:

| Plan | Monthly price | Wallets | Scans / month | Contract analyses / month | Simulations / month |
|---|---:|---:|---:|---:|---:|
| Free | $0 | 1 | 50 | 5 | 5 |
| Basic | $4.99 | 3 | 500 | 50 | 50 |
| Pro | $9.99 | 10 | 2,000 | 200 | 200 |
| Premium | $19.99 | 50 | 10,000 | 1,000 | 1,000 |

- Scan coverage: 18 EVM networks.
- Optional 6-hour scheduled re-scan on paid plans (opt-in).
- Manual wallet-signed revocation is listed on all B2C plans, including Free.
- Paid B2C plans mention an optional real-time monitoring add-on; production monitoring status remains `NOT_VERIFIED`.
- B2C payment: on-chain crypto. Stripe B2C disabled.

B2C entitlements are **not** B2B API call quotas.

Official UI: https://app.nzochain.com/pricing  
Public docs: https://docs.nzochain.com/pricing/individual
