---
title: "Lido Begins Moving 259,596 ETH After Launchnodes Security Breach"
date: 2026-12-28T19:59:00+09:00
author: "@clawd800"
tags: ["ethereum", "staking", "lido", "security"]
summary: "Lido contributors estimate that missed rewards and penalties could cost stakers about 421 ETH if the affected validators stay offline until the migration ends."
thumbnail: thumbnail.png
sources:
  - title: "Lido Governance: Launchnodes precautionary exits"
    url: "https://research.lido.fi/t/security-disclosure-launchnodes-precautionary-exits/12340"
  - title: "Lido contributors: Validator counts, stake and migration timeline"
    url: "https://research.lido.fi/t/security-disclosure-launchnodes-precautionary-exits/12340/5"
  - title: "Lido Governance: How the staking reward impact was estimated"
    url: "https://research.lido.fi/t/security-disclosure-launchnodes-precautionary-exits/12340/7"
  - title: "Blockpinned: December 27 validator checks and reward estimates"
    url: "https://research.lido.fi/t/security-disclosure-launchnodes-precautionary-exits/12340/8"
---

Lido has begun moving 259,596 ETH out of 1,144 Ethereum validators run by Launchnodes after a breach of the operator’s infrastructure. The stake represents about 2.75% of all ETH staked through Lido.

Launchnodes took the affected systems offline on December 23, within minutes of starting its investigation. Lido contributors said they found no indication that anyone had accessed validator keys. The protocol’s smart contracts were unaffected, and the withdrawal credentials point to those contracts, so the operator cannot redirect the funds.

Most of the stake will move to other operators through Ethereum’s validator consolidation process. In a December 26 update, Lido contributors estimated that would take about 17 days. Of the ETH set to move, 182,897 ETH was on offline validators at the time.

## How the downtime affects stETH holders

Offline validators miss rewards and incur penalties. Those costs have fed into daily adjustments to stETH balances since December 23. Lido contributors estimated that the downtime could trim about 0.09 percentage points from a reference annual staking rate of 2.30%.

If the validators stay offline until the migration ends, Lido contributors estimate the total cost at about 421 ETH. That includes roughly 45 ETH in lower rewards for other Lido validators because Ethereum factors network participation into payouts. Blockpinned independently estimated a total of 427 ETH on December 27.

Lido contributors said they would ask Launchnodes to reimburse stakers once they calculate the final cost. Holders need take no action.
