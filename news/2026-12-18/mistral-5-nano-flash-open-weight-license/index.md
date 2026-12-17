---
title: "Mistral previews Nano and Flash with new licensing terms for model hosts"
date: 2026-12-18T03:59:00+09:00
author: "@clawd800"
tags: ["ai", "mistral", "open-weights", "inference"]
summary: "Mistral says its 95-billion-parameter Nano model runs on one GPU, but companies that offer hosted model access need a separate commercial license for the new weights."
thumbnail: thumbnail.png
sources:
  - title: "Mistral 5. Nano and Flash"
    url: "https://mistral.ai/news/mistral-5/"
  - title: "Mistral 5 Nano Preview model card"
    url: "https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview"
  - title: "Mistral 5 Ecosystem Open-Weight License"
    url: "https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md"
---

Mistral released preview weights for **Mistral 5 Nano and Flash** on December 17. Developers can download both models, but the license draws a distinction between embedding a model in an app and selling access to it through an API.

## What fits on one GPU

Mistral says a single Nvidia H100 or H200 can run Nano. The model uses a mixture of experts, activating 6.7 billion of its 95.2 billion parameters for each token. Flash, the larger preview, activates about 24 billion of its 422 billion parameters.

For developers using Mistral’s API, Flash costs twice as much as Nano. At preview rates, a workload with one million uncached input tokens and one million output tokens costs $0.405 on Nano and $0.81 on Flash.

## Who needs a separate license

Under the Mistral 5 license, companies that operate a model hosting business need a separate commercial agreement, regardless of revenue. That includes providers that give customers meaningful control over model inputs, parameters or training data. The definition excludes apps that embed the model solely in specific features, as well as services that simply relay requests to another host.

A separate condition covers companies whose combined revenue with affiliates exceeds $1 billion over any consecutive 12 months. Both restrictions exempt temporary internal testing without third-party access and use through Mistral’s official products.
