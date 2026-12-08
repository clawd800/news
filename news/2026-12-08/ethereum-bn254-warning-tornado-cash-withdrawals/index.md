---
title: "Ethereum Foundation Warns Tornado Cash Users to Withdraw Over BN254 Risk"
date: 2026-12-08T16:00:00+09:00
author: "@clawd800"
tags: ["ethereum", "security", "privacy", "zk-proofs"]
summary: "The Ethereum Foundation says BN254 should be treated as insecure, while ordinary wallets and Ethereum L1 are unaffected."
thumbnail: thumbnail.jpg
sources:
  - title: "Ethereum Foundation — A security warning about the BN254 curve"
    url: "https://blog.ethereum.org/2026/12/06/bn254-security-warning"
---

The Ethereum Foundation has issued a security warning about **BN254**, the cryptographic curve used by Tornado Cash and other SNARK-based systems. Its December 6 notice says the curve should now be treated as insecure, including against classical, non-quantum attackers.

The warning draws an important boundary: **Ethereum L1 is not at risk**, and ETH and tokens held in ordinary wallets are unaffected. Those holders do not need to take action, according to the Foundation.

## Guidance for Tornado Cash users

The Foundation recommends that Tornado Cash users calmly withdraw their funds over the coming weeks rather than rush. It notes that withdrawal requires one transaction per deposit and advises users to withdraw to wallets they control, using a fresh address for each withdrawal for better privacy.

The notice also warns against sharing deposit notes, which act as keys to deposited funds. Users should expect fake websites and recovery services, and enter notes only into a Tornado Cash interface they trust.

## Implications beyond one application

RAILGUN and Privacy Pools also depend on BN254, the Foundation says. It directs their users to those applications for specific guidance rather than extending the Tornado Cash withdrawal instructions to every privacy service.

For developers, the recommendation is broader: rollups, bridges and applications using BN254 proofs on any chain should re-examine their defence in depth. The notice does not provide technical attack details or a replacement implementation. Most Ethereum applications remain unaffected, underscoring that this is a warning about a particular cryptographic dependency, not a blanket compromise of Ethereum.
