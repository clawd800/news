---
title: "Zcash activates post-quantum signatures for transparent payments on mainnet"
date: 2026-12-17T15:59:00+09:00
author: "@clawd800"
tags: ["zcash", "cryptography", "web3"]
summary: "Zcash's NU8 upgrade gives holders a post-quantum address option that leaves payments public and closes the Sapling shielded pool to new deposits."
thumbnail: thumbnail.png
sources:
  - title: "Zcash Explorer: Mainnet block 3,685,000"
    url: "https://mainnet.zcashexplorer.app/blocks/3685000"
  - title: "ZIP 280: Network Upgrade 8"
    url: "https://zips.z.cash/zip-0280"
  - title: "ZIP 273: Post-Quantum Transparent Protocol"
    url: "https://zips.z.cash/zip-0273"
  - title: "Zcash Foundation: Zebra 8.0.0 release notes"
    url: "https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0"
  - title: "Zcash Foundation: Zebra 8.0.1 release notes"
    url: "https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.1"
---

Zcash activated Network Upgrade 8 on December 17 when its mainnet reached **block 3,685,000**. Holders can now send ZEC to a new type of address designed to withstand attacks by a future quantum computer. The trade-off is privacy: payments between transparent addresses leave the addresses and amounts visible on the blockchain.

## What Bonsai protects

The new addresses use Bonsai, a hash-based signature scheme, to verify that someone has the right to spend the funds. Older transparent addresses rely on ECDSA, an elliptic curve signature scheme that a sufficiently powerful quantum computer could break.

The upgrade does not automatically change how existing balances are secured. To use Bonsai, a holder needs a wallet that supports the new address type and must move funds to one of those addresses.

## Changes for shielded funds

NU8 also closes Sapling, one of Zcash’s shielded pools, to new deposits. Holders can still withdraw ZEC already in the pool. The upgrade introduces a version 7 transaction format that can accommodate future shielded pools, but a post-quantum shielded pool remains a separate project.

For node operators, the Zcash Foundation says Zebra 8.0.0 and 8.0.1 can follow the upgraded chain. Earlier versions, including the release candidates used for testing, cannot. The Foundation also advises users of its zcashd compatibility software to back up their wallet file before creating a post-quantum address because older versions cannot reopen it afterward.
