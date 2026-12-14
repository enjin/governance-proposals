# Governance Proposal: Enjin Matrixchain Runtime Upgrade to v1.4.4 (Fellowship)

Date: 2026-12-11

Proposal ID: GP-2026-12-11-01

## Summary

This proposal upgrades the Enjin Matrixchain runtime from v1.4.3 to v1.4.4. v1.4.4 is a security release fast-tracked through the Enjin Fellowship. The upgrade is whitelisted by Fellowship referendum #0 on Enjin Matrixchain and enacted by this referendum on the Whitelisted Caller track. It takes effect at Matrixchain block 12,765,400, estimated at 14:00 UTC on Friday 18 December 2026. Enjin Relaychain is not affected.

> **Action required.** Sign transactions with transaction version 17 from the upgrade. Services that sign fuel tank dispatches for rule sets that require a signature must update their signer before the upgrade. Load the v1.4.4 metadata to decode listings, proxies and events. No node update is needed.

## Changes

- Security improvements and various bug fixes.
- Added rental listings. Owners can rent out single-supply tokens that have lending enabled, priced per period.
- Removed the identity pallet. Identities are kept on Enjin Relaychain only. The deposits of the 8 identities on Enjin Matrixchain are returned at the upgrade.
- Added a delivery fee of about 0.0056 ENJ to teleports to Enjin Relaychain. The fee is burned.
- Lowered the execution fee of inbound teleports.
- Changed the storage format of marketplace listings. Existing listings migrate in the 30 minutes after the upgrade. The marketplace stays open during the migration.
- Added a `Calls` proxy type, limited to the pallets and calls the account lists. Raised the deposit per proxy from 0.000825 to 0.00325 ENJ.

## Motion

Dispatch the whitelisted call `system.authorizeUpgrade(0xcacf746ceb87828ab11bb8079425b081108c4d8cfc9b9d3c824f4d85fe5ce4ec)` as Root, 100 blocks after this referendum is approved. The authorized code is then applied with `system.applyAuthorizedUpgrade(code)`, and v1.4.4 takes effect about 26 Relaychain blocks (under 3 minutes) later.

| Field | Value |
|---|---|
| Runtime | Matrixchain v1.4.4 `enjin-matrix_runtime.compact.compressed.wasm`, 1,840,039 bytes, blake2-256 `0xcacf746ceb87828ab11bb8079425b081108c4d8cfc9b9d3c824f4d85fe5ce4ec` |
| Proposal | `whitelist.dispatchWhitelistedCallWithPreimage`, encoded `0x69030009cacf746ceb87828ab11bb8079425b081108c4d8cfc9b9d3c824f4d85fe5ce4ec`, hash `0xd5e71be83d8220d76a8501a2ac3e70b81c3bd2c0a65e9f606de7b45d9c74ac15` (36 bytes, inline) |
| Whitelisted by | Fellowship referendum #0 on Enjin Matrixchain, call hash `0xd111d3a62956331d05c6a4ae27f900884b2e6d78da4eca1810b97e617024d5ac` |
| Referendum | Matrixchain referendum #0, deciding from block 12,711,380 |
| Track | Whitelisted Caller (ID 1), decision period up to 43,200 blocks (about 3 days) |
| Effect | Spec version 1043 to 1044, transaction version 16 to 17 |

To verify: the last 32 bytes of the proposal are the runtime code hash. After the upgrade, the blake2-256 of `:code` and the Relaychain's `paras.currentCodeHash(1000)` both equal it.
