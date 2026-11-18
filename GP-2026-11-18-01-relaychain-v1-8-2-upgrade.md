# Governance Proposal: Enjin Relaychain Runtime Upgrade to v1.8.2 (Fellowship)

Date: 2026-11-18

Proposal ID: GP-2026-11-18-01

Submitted by: Enjin

## Summary

This proposal upgrades the Enjin Relaychain runtime from v1.8.0 to v1.8.2. v1.8.2 is a security patch fast-tracked through the Enjin Fellowship. The upgrade is whitelisted by Fellowship referendum #0 and enacted by this referendum on the Whitelisted Caller track. It is scheduled for block 18,260,000 on Monday 23 November 2026, at approximately 16:05 UTC. Enjin Matrixchain is not affected.

> **Action required.** Exchanges and wallets that hard-code the transaction version need to switch from 19 to 20 at the upgrade. Tools that set on-chain identities need to use the new identity format. Nodes on client v1.8.1 don't need an update.

## Changes

- Security improvements and various bug fixes.
- Relaychain transaction fees use the Enjin Matrixchain fee model and follow network load.
- The Whitelisted Caller track's support starts at 1% and falls to a 0.15% floor, with a 6-hour confirmation period. The Small Tipper support floor is 0.0035% and the treasury spend period is 24 days. These match Enjin Matrixchain.
- Votes and delegations made with sENJ count at their ENJ value at the pool's rate.
- On-chain identities use the Polkadot People chain format, with `github`, `discord` and `matrix` fields. Existing identities are migrated.
- Validators earn era points for backing parachain candidates and for voting in disputes, as on Polkadot.

## Motion

Dispatch the whitelisted call `system.authorizeUpgrade(0x2adba7c8cfbb7ec08b55621dc6d09f3fb526ebaf588f65eabb1df09e51c2dd73)` as Root, enacted at block 18,259,950. The authorized code is then applied with `system.applyAuthorizedUpgrade(code)` in block 18,260,000, and v1.8.2 runs from block 18,260,001.

| Field | Value |
|---|---|
| Runtime | Relaychain v1.8.2 `enjin_runtime.compact.compressed.wasm`, 2,146,146 bytes, blake2-256 `0x2adba7c8cfbb7ec08b55621dc6d09f3fb526ebaf588f65eabb1df09e51c2dd73` |
| Proposal | `whitelist.dispatchWhitelistedCallWithPreimage`, encoded `0x690300092adba7c8cfbb7ec08b55621dc6d09f3fb526ebaf588f65eabb1df09e51c2dd73`, hash `0xd6091e0257652cf521a2b07251195b6338cb588516f1c8f6675d84c9c1497668` (36 bytes, inline) |
| Whitelisted by | Fellowship referendum #0, call hash `0xe333b2c86da4d86c15a50702c941165ac0cd83220a8e99d55b7a634a8ee52665` |
| Track | Whitelisted Caller (ID 1), decision period up to 3 days |
| Effect | Spec version 1080 to 1082, transaction version 19 to 20 |

To verify: the last 32 bytes of the proposal are the runtime code hash, and after the upgrade the blake2-256 of `:code` equals it.
