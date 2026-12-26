# Use case: approval revocation

Review risky token approvals and revoke them **only** with the wallet owner’s authorization.

**NZOChain never revokes approvals without the holder’s signature.** A revoke takes effect only after on-chain confirmation.

---

## Flow

1. Identify risky permissions (unlimited vs capped; spender risk).
2. Review spender, token, amount and network.
3. Prepare the revocation transaction.
4. User signs in their EVM wallet.
5. Wait for on-chain confirmation.
6. B2B webhooks may emit `revocation.completed`.

Public feature docs: https://docs.nzochain.com/features/permission-revoke

---

## Plan notes (B2C app)

Production `GET /api/plans` lists manual wallet-signed revocation on Free, Basic, Pro and Premium. Always confirm live app entitlements at https://app.nzochain.com/.

B2C entitlements do not map 1:1 to B2B API scopes.

---

## Networks

EVM revocation accepts the **18** networks in [api/supported-networks.md](../api/supported-networks.md). Overall revocation capability is **PARTIAL** (historical discovery window and standard-specific gaps).

Solana SPL / Token-2022 delegates are not revoked through the EVM path. Use the native Solana endpoints for discovery and user-signed revocation.

---

## B2B webhook

Live event: `revocation.completed`  
Details: [api/webhooks.md](../api/webhooks.md)
