---
title: "Ethereum Validators Face January 7 Update Deadline Before Attester Slashings Pause"
date: 2026-12-30T03:59:00+09:00
author: "@clawd800"
tags: ["ethereum", "staking", "validators", "eip-8560"]
summary: "Ethereum validators must update both their beacon node and validator client before January 7 or risk proposing blocks that updated nodes will reject."
thumbnail: thumbnail.jpg
sources:
  - title: "Ethereum Foundation: Consensus Layer upgrade for January 7, 2027"
    url: "https://blog.ethereum.org/en/2026/12/29/cl-upgrade-jan727"
  - title: "EIP-8560: Temporary pause on attester slashings"
    url: "https://eips.ethereum.org/EIPS/eip-8560"
  - title: "Unchained: Ethereum Foundation Tells Validators to Update Before a Slashing Penalty Pause on Jan. 7"
    url: "https://unchainedcrypto.com/ethereum-foundation-tells-validators-to-update-before-a-slashing-penalty-pause-on-jan-7/"
---

Ethereum node operators have until **January 7, 2027, at 06:27:35 UTC** to update their consensus software before the network temporarily stops automatically penalizing validators for signing conflicting votes. The Ethereum Foundation said on December 29 that validator operators need to update both their beacon node and their validator client.

The deadline matters even for operators whose nodes appear to be running normally. An outdated beacon node can stay in sync with Ethereum but still include evidence of conflicting votes in a block it proposes. Starting at epoch 501248, updated nodes will reject the entire block, costing the validator that chance to add a block to the chain.

## Which penalties remain?

The change, specified in **EIP-8560**, applies only to attester slashings. Validators can still lose staked ETH for proposing two different blocks in the same time slot. The Foundation told operators to keep their local slashing protection enabled.

The Foundation described the pause as a precaution against the risk that forged evidence could trigger penalties for many honest validators at once. The trade-off is that validators temporarily lose a financial incentive to avoid conflicting votes. The amount of stake required to finalize blocks stays the same.

Validators representing a majority of staked ETH must adopt the rule for the change to work safely. Operators running a separate execution client do not need to update it for this change. ETH holders who do not run nodes or validators need take no action.
