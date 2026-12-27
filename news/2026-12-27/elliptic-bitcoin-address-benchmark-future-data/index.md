---
title: "Future data inflated AI scores for flagging illicit Bitcoin addresses"
date: 2026-12-27T15:59:00+09:00
author: "@clawd800"
tags: ["ai", "bitcoin", "machine-learning", "benchmarks"]
summary: "A random forest’s F1 score fell from 0.846 to 0.291 when researchers limited training to earlier Bitcoin activity, erasing its advantage over logistic regression."
thumbnail: thumbnail.png
sources:
  - title: "Liang, Trimborn and van Giersbergen: Revisiting Elliptic++ for Bitcoin Forensics"
    url: "https://arxiv.org/html/2611.04000v1"
  - title: "Elliptic++ study: Feature reconstruction and evaluation code"
    url: "https://github.com/DukHaanYumCha/Leakage-Resistant-Elliptic_pp"
  - title: "Crypto Coin Show: Benchmark findings and Elliptic’s response"
    url: "https://cryptocoinshow.com/bitcoin-crime-detection-benchmark-leaked-future-data-amsterdam-paper-finds/"
---

A machine learning model lost its edge over a simpler statistical method when researchers asked it to flag illicit Bitcoin addresses using only earlier examples. The original test let the model learn from later transactions.

The finding comes from a November preprint by University of Amsterdam researchers who examined Elliptic++, an academic benchmark built on transaction data released by blockchain analytics firm Elliptic. In a response reported on December 26, Elliptic said it had no role in developing Elliptic++ and uses neither the datasets nor the models from its published research in its products.

## What the model could see

The original benchmark assigned Bitcoin addresses to training and test groups based on their position in a file. That meant a model could learn from activity that happened **after** the activity it was supposed to assess.

Runlin Liang, Simon Trimborn and Noud van Giersbergen instead grouped addresses by when they first appeared. They trained a random forest model on the earlier group and tested it on addresses that appeared later. Its F1 score for illicit addresses fell from **0.846 to 0.257**. F1 balances how many illicit addresses the model catches against how often its flags are correct.

The researchers also recalculated 55 measures, including transaction counts and amounts received, excluding activity after Bitcoin block 457,734 from training records. That adjustment brought the score to **0.291**, leaving the random forest without an advantage over a simpler logistic regression model.

The team published code for repeating the test. The study did not evaluate commercial screening tools.
