# Product Status

**As of:** 2026-12-26 · **Docs release:** 2.1.0  
**Backend source of truth:** `nzochain/nzochain-api` `master` · **App:** `nzochain/nzochain-app` `master`

This page describes the current product state. Unavailable capabilities are labelled as such.

---

## Product identity

NZOChain is non-custodial Web3 security infrastructure exposing risk intelligence through:

- a **REST API & Developer Portal** (B2B), and
- a **consumer application** (`app.nzochain.com`) (B2C).

Risk scores are advisory heuristic + multi-source signals — not an AI/ML guarantee.

---

## Scanning & monitoring model

| Mode | Status | Details |
|---|---|---|
| **On-demand scanning** | Available | `POST /api/v1/wallets/risk` or B2C dashboard |
| **Heuristic reassessment** | Available | Every 4 hours; does not consume full scan quota |
| **Opt-in scheduled re-scan (6h)** | Available (opt-in) | Distinct from Real-Time Monitoring |
| **Real-Time Monitoring** | Scope defined, **live coverage not verified** | Priority mainnets: ethereum, bnb, polygon, base. Distinct from Forensics core networks |

Cadence source: `GET /api/risk/monitoring-cadence`.

---

## Supported networks

Do not collapse these into one number:

- **18 EVM networks** for RPC, wallet scan, contracts/tokens and EVM revocation: `ethereum`, `bnb`, `polygon`, `arbitrum`, `base`, `optimism`, `avalanche`, `unichain`, `gnosis`, `linea`, `zksync`, `scroll`, `mantle`, `sonic`, `celo`, `sei`, `berachain`, `cronos`.
- **4 core EVM networks** remain the Forensics set: `ethereum`, `bnb`, `polygon`, `arbitrum`. Coverage on the other 14 EVM networks is heterogeneous (GoPlus, explorer, simulation method).
- **4 Real-Time Monitoring mainnets:** `ethereum`, `bnb`, `polygon`, `base`. Live coverage is not yet verified.
- **Solana:** native Base58 family (`solana`, `solana-devnet`) for SOL, SPL Token and Token-2022. Separate from the 18 EVM networks.

Public counter: `GET /api/stats/public` → `blockchainsSupported: 18`.  
Capability matrix: `GET /api/risk/networks`.

See [api/supported-networks.md](./api/supported-networks.md).

---

## Payments & billing

| Surface | Payment method | Status |
|---|---|---|
| **B2C** | Direct on-chain wallet payment (USDT/USDC) | Available |
| **B2C card checkout** | Stripe B2C | Disabled |
| **B2B** | Stripe B2B Checkout | Available |
| **NOWPayments** | Crypto invoice gateway | Disabled |

---

## Feature availability matrix

| Area | Status | Notes |
|---|---|---|
| Wallet risk (`POST /api/v1/wallets/risk`) | Available (quota-limited) | Free+ |
| Contract risk (`POST /api/v1/contracts/risk`) | Available | Free+; 18 EVM |
| Token security (`POST /api/v1/contracts/token`) | Available | Free+; 18 EVM |
| Transaction analysis | Available (plan-gated) | Starter+ |
| Transaction simulation | Available (quota-limited) | Starter+; EVM only |
| Threat intelligence | Available (plan-gated) | Growth standard / Business+ full |
| Forensics B2B | Available (plan + opt-in scope) | 4 core EVM; ~90-day advisory window |
| Approval review & user-signed revocation | Available | 18 EVM; effect only after on-chain confirmation |
| B2B outbound webhooks | Available | `revocation.completed` only |
| Official SDK | **Not published** | Integrate via REST |

---

## Honest limitations

- Incomplete analysis is never a safety guarantee.
- EVM revocation capability is **PARTIAL** (historical discovery window, Permit2 SignatureTransfer, zkSync Permit2 address, Cronos public RPC).
- Monthly quota exhaustion (`429 RATE_LIMIT`) does **not** expire the API key.
- Incomplete Solana analysis is never a safety guarantee; read `dataQuality`.
- Live Real-Time Monitoring must not be advertised as operational until event delivery is verified.

---

## Related documents

- [PRICING.md](./PRICING.md)
- [QUICKSTART.md](./QUICKSTART.md)
- https://docs.nzochain.com/
