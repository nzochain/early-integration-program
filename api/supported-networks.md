# Supported networks

NZOChain publishes **three separate network families**. Each family has its own scope.

## 18 EVM networks (RPC, scans, contracts, revocation)

| Network | API `network` | Chain ID |
|---|---|---|
| Ethereum | `ethereum` | 1 |
| BNB Chain | `bnb` | 56 |
| Polygon | `polygon` | 137 |
| Arbitrum | `arbitrum` | 42161 |
| Base | `base` | 8453 |
| Optimism | `optimism` | 10 |
| Avalanche | `avalanche` | 43114 |
| Unichain | `unichain` | 130 |
| Gnosis | `gnosis` | 100 |
| Linea | `linea` | 59144 |
| zkSync Era | `zksync` | 324 |
| Scroll | `scroll` | 534352 |
| Mantle | `mantle` | 5000 |
| Sonic | `sonic` | 146 |
| Celo | `celo` | 42220 |
| Sei EVM | `sei` | 1329 |
| Berachain | `berachain` | 80094 |
| Cronos | `cronos` | 25 |

For transaction analyze, send numeric `chainId` (example: `1` for Ethereum).

The 4 core networks (`ethereum`, `bnb`, `polygon`, `arbitrum`) are the Forensics set. The other 14 EVM networks are in the operational scan/contract/revoke catalog with heterogeneous upstream coverage.

Live sources:

- `GET https://api.nzochain.com/api/stats/public` → `blockchainsSupported: 18`
- `GET https://api.nzochain.com/api/risk/networks`

## 4 Real-Time Monitoring mainnets

Priority scope: `ethereum`, `bnb`, `polygon`, `base`.  
Test-only: Sepolia.  
Deferred: `arbitrum`, `optimism`, `avalanche`, `gnosis`.

Live event delivery is not yet operationally verified. Scheduled 6-hour re-scan is a different feature.

Forensics uses `ethereum`, `bnb`, `polygon`, `arbitrum`. Real-Time Monitoring uses `ethereum`, `bnb`, `polygon`, `base`.

## Solana (native, separate)

- Keys: `solana`, `solana-devnet`
- Base58 addresses; SOL, SPL Token and Token-2022
- Wallet scan, risk analysis, program inspection, native simulation and SPL delegate flows
- Not an EVM network and not included in `blockchainsSupported: 18`
- Live Solana WebSocket monitoring is not enabled
- Official docs: https://docs.nzochain.com/features/solana-advisory

## Related

- [PRODUCT-STATUS.md](../PRODUCT-STATUS.md)
- https://docs.nzochain.com/networks/overview
