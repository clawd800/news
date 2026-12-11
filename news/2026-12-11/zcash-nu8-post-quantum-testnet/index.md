---
title: "Zcash activates post-quantum transparent signatures on NU8 testnet"
date: 2026-12-11T23:59:00+09:00
author: "@clawd800"
tags: ["zcash", "cryptography", "web3"]
summary: "Zcash's NU8 public testnet upgrade introduces Bonsai signatures and V7 transactions, while mainnet activation remains undetermined."
thumbnail: thumbnail.jpg
sources:
  - title: "Zcash Foundation: Zebra 8.0.0-rc.0 release notes"
    url: "https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0-rc.0"
  - title: "ZIP 273: Post-Quantum Transparent Protocol"
    url: "https://zips.z.cash/zip-0273"
  - title: "Decrypt: Zcash activates quantum-resistant signatures on testnet"
    url: "https://decrypt.co/385001/zcash-activates-quantum-resistant-signatures-on-testnet-as-mainnet-upgrade-nears"
---

Zcash has activated its NU8 upgrade on the public test network, introducing post-quantum transparent signatures at block 4,726,000. A December 11 announcement from the project's account, reproduced by Decrypt, said Bonsai addresses, V7 transactions and a freeze on Sapling deposits were active. Mainnet activation remains undetermined.

The Zcash Foundation's Zebra 8.0.0-rc.0 release notes independently document the same testnet activation height and feature set. The release also upgrades Zebra's on-disk state database to version 30 and fixes a JSON-RPC crash vulnerability.

## What changes

ZIP 273 defines a new transparent output spent using a hash-based signature rather than ECDSA. Its signature scheme, Bonsai, is specified separately in ZIP 274, and the new format integrates with the transparent bundle of V7 transactions.

That scope matters: this is a post-quantum change to transparent spending, not a declaration that every Zcash transaction or privacy mechanism is now quantum-resistant. Public testnet activation also does not mean the protections are available on mainnet.

## Integration work ahead

The Zebra release notes identify concrete changes for infrastructure operators. Testnet nodes should remove explicitly pinned activation schedules, while the older zcashd-compat mode stops following testnet at the upgrade height. Mining and RPC integrations must accommodate V7 coinbase transactions and the new coinbase object.

The milestone gives node operators and application developers a live environment to test those changes before a mainnet rollout. The immediate deliverable is an operational test network and updated integration requirements, rather than a confirmed deployment date for users holding real funds.
