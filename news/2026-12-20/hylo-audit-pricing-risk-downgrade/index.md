---
title: "Hylo auditor says it underestimated pricing risk before Earn Pool losses"
date: 2026-12-20T03:59:00+09:00
author: "@clawd800"
tags: ["solana", "defi", "stablecoins", "security"]
summary: "Accretion Labs downgraded a warning about stale token prices to informational five months before Hylo’s Earn Pool lost 78% of its hyUSD."
thumbnail: thumbnail.png
sources:
  - title: "Accretion Labs: Hylo Protocol V2 security assessment, pages 79–80"
    url: "https://raw.githubusercontent.com/accretion-xyz/audit-reports/main/2026-accretion-hylo-protocol-v2-audit-A26HYL1.pdf"
  - title: "Bitquery: On-chain analysis of the Hylo exploit"
    url: "https://bitquery.io/investigations/hylo-exploit-solana-stablecoin"
  - title: "CoinDesk via Crypto News: Accretion Labs explains its risk assessment"
    url: "https://cryptonews.net/news/security/33923984/"
---

Accretion Labs says it underestimated the risk of stale token prices at Hylo, a Solana stablecoin protocol. The auditor lowered the severity of a finding from “low” to “informational” after Hylo acknowledged it, CoinDesk reported on December 19, citing the firm’s public account.

Five months after the audit, an attacker exploited a gap between live and stored prices. On December 11, Hylo burned **9,863,670 hyUSD** from its Earn Pool to cover losses, according to blockchain analytics firm Bitquery. That represented 78% of the pool’s stablecoins.

## What the audit flagged

Accretion’s July 8 report described how Hylo could use an outdated price when swapping one liquid staking token for another. A price counted as fresh if Hylo had recorded it during the current Solana epoch, a period of roughly two days. Changes within that period could go unrecorded.

The auditors recommended checking both tokens against live prices before quoting a swap. The report marked the issue as acknowledged rather than fixed, citing the small price differences expected within an epoch.

## Why the assumption mattered

The December incident showed that a trader could change the exchange rate directly. Bitquery found that a transfer into the staking pool backing hyloSOL raised the amount of SOL behind each token by 13%.

Hylo paid out at the higher rate while its accounts still reflected the old one. Earn Pool depositors, who earn yield in return for absorbing rebalancing losses, bore the difference.
