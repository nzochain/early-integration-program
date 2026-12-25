# Use case: contract and token analysis

Evaluate advisory risk for a smart contract or token address on a supported EVM network.

---

## Contract security

`POST https://api.nzochain.com/api/v1/contracts/risk`

```json
{
  "address": "0xYOUR_CONTRACT_ADDRESS",
  "network": "ethereum"
}
```

## Token security

`POST https://api.nzochain.com/api/v1/contracts/token`

Same body shape. This endpoint separates native ERC-20 metadata/controls from complementary token intelligence and fails closed when that intelligence is unavailable.

| Item | Value |
|---|---|
| Scope | `contract.scan` |
| Minimum B2B plan | Free |
| Auth | `X-API-Key` |
| Networks | 18 EVM keys |

---

## Operational notes

- Missing scope → `403 SCOPE_REQUIRED`
- Consumes monthly API call quota
- Coverage of GoPlus/explorer enrichment is not identical on every EVM network
- Treat output as advisory — contract analysis does not replace audits
- Solana program inspection is a separate Advisory surface, not this EVM endpoint

Official docs: https://docs.nzochain.com/features/contract-analysis
