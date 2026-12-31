---
title: "Bitcoin Developers Seek Review of Three Waystone Drafts for Post-Quantum Signatures"
date: 2026-12-31T12:00:00+09:00
author: "@clawd800"
tags: ["bitcoin", "post-quantum", "wallets", "waystone"]
summary: "Waystone would let Bitcoin wallets combine classical and post-quantum signatures or rely on a post-quantum signature alone without a second network upgrade."
thumbnail: thumbnail.jpg
sources:
  - title: "Bitcoin Development Mailing List: Waystone proposal and review"
    url: "https://gnusha.org/pi/bitcoindev/14a94ba0-fbb2-491e-9253-9fbcc6411d13n@googlegroups.com/T/"
  - title: "BitcoinWaystone: Waystone draft"
    url: "https://github.com/BitcoinWaystone/bips/pull/2"
  - title: "BitcoinWaystone: Wayscript validation rules"
    url: "https://github.com/BitcoinWaystone/bips/pull/1"
  - title: "BitcoinWaystone: Schnorr signatures for secp521r1"
    url: "https://github.com/BitcoinWaystone/bips/pull/3"
---

Eight Bitcoin developers have circulated three draft proposals that would give wallets a choice of how to authorize payments. Under **Waystone**, a wallet could require both a classical signature and a post-quantum one, or use the post-quantum scheme alone.

Greg Sanders posted the drafts to the Bitcoin development mailing list on December 30 after several rounds of public feedback. The authors are seeking review. They explicitly warn users **not to send bitcoin to the proposed address type before activation**.

## How spending would change

The first draft builds on Pay-to-Merkle-Root, a design from Bitcoin Improvement Proposal 360. Today, a Taproot payment can be spent either with a signature for the output key or by satisfying a script that spells out spending conditions. Waystone removes the first option, so every spend must follow a script.

The second draft, Wayscript, defines which signatures those scripts can accept. It adds SHRINCS, a hash-based post-quantum scheme, and a classical signature option using the P-521 curve. The third draft specifies how Schnorr signatures would work on that curve.

## A choice for wallet developers

Including SHRINCS from the outset would let wallets move to post-quantum signatures alone without waiting for another Bitcoin upgrade. Wallet developers would still need to add support for the new payment type.

One design question is already drawing debate. In the Wayscript review, a contributor argued for listing permitted signature combinations explicitly rather than letting scripts combine schemes more freely.
