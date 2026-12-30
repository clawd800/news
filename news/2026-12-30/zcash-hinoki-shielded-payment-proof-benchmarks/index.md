---
title: "Zcash Developers Report Subsecond Proof Times for Experimental Shielded Payments"
date: 2026-12-30T12:00:00+09:00
author: "@clawd800"
tags: ["zcash", "post-quantum", "web3"]
summary: "Zcash’s experimental Hinoki software generated proofs for two shielded payment designs in under half a second on an Apple M3 Pro, but its security review remains incomplete."
thumbnail: thumbnail.jpg
sources:
  - title: "Post-Quantum Zcash: Bonsai payment benchmarks"
    url: "https://zcash.github.io/pqzcash/proof-systems/hinoki/protocol/performance.html#bonsai-payments"
  - title: "Zcash developers: December 28 Hinoki documentation update"
    url: "https://github.com/zcash/pqzcash/pull/137"
  - title: "Post-Quantum Zcash: Candidate proof systems"
    url: "https://zcash.github.io/pqzcash/"
  - title: "Zakura: Experimental Hinoki implementation"
    url: "https://raw.githubusercontent.com/zakura-core/common/main/crates/hinoki/src/lib.rs"
  - title: "Zcash ZIP 280: Network Upgrade 8"
    url: "https://zips.z.cash/zip-0280"
---

Zcash developers reported that Hinoki, an experimental system for proving the validity of private payments, generated a proof in **303.4 milliseconds** for a payment with two inputs and two outputs. A larger payment with five inputs and five outputs took 414.3 milliseconds.

The figures come from a December 28 update to the project’s post-quantum research documentation. They measure how long a computer took to produce a proof, not how quickly the Zcash network confirmed a transaction.

## What the test measured

A wallet can use two inputs to combine funds from separate payments, then send one output to the recipient and return the other as change. The goal of a shielded payment proof is to let others check that the payment follows the rules without seeing those amounts.

The developers ran the tests on an Apple M3 Pro, reusing the key and authorization for each payment size. They reported median times across 30 proofs after one warm-up run. Decoding and verifying the smaller payment’s proof took 38.6 milliseconds, compared with 59.4 milliseconds for the larger one.

## What remains untested

Zcash’s Network Upgrade 8 introduced a post-quantum option for transparent payments. Extending that protection to shielded payments remains a research project.

Hinoki is the only one of three leading candidates with a working prototype. Its developers say they still need to complete the analysis of whether it reliably rejects invalid claims and keeps private information hidden.
