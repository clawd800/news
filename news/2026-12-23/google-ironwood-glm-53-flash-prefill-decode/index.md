---
title: "Google reports up to 62% higher GLM-5.3-Flash throughput on Ironwood TPUs"
date: 2026-12-23T15:59:00+09:00
author: "@clawd800"
tags: ["ai-infrastructure", "google", "tpu", "sglang", "inference"]
summary: "In Google’s tests, one host processing prompts and two generating responses delivered the highest throughput per chip, at 45,481 tokens per second."
thumbnail: thumbnail.png
sources:
  - title: "Google Developers Blog: Scaling GLM-5.3-Flash on Ironwood TPU with SGLang-TorchTPU"
    url: "https://developers.googleblog.com/disaggregated-serving-for-hybrid-moe-models-scaling-glm-53-flash-on-ironwood-tpu-with-sglang-torchtpu/"
  - title: "SGLang project: SGLang-TorchTPU backend and supported models"
    url: "https://github.com/sgl-project/sglang-torchtpu"
---

Google reports that separating prompt processing from text generation increased throughput by **15% to 62%** in tests of GLM-5.3-Flash on Ironwood TPUs. The team compared the split setup with one that ran both stages on the same hardware.

The highest throughput per chip came from assigning one host to read prompts and two to generate responses. That arrangement processed **45,481 tokens per second per chip** across concurrent requests. The figure measures how much work the system handled overall, not how fast a single user saw text appear.

## Why four decoding hosts delivered less per chip

The first stage, known as prefill, reads a prompt and builds the state the model needs to start answering. The second stage, decoding, uses that state to generate tokens one at a time.

With just one decoding host, roughly 40% of the prefill capacity sat idle. With four, the problem reversed: the prefill host could no longer supply enough work to keep all four busy. Throughput topped out at about 24,300 tokens per second per chip.

The team used SGLang-TorchTPU, the PyTorch backend for running SGLang on Google’s accelerators. It tested five layouts in hour-long runs.

The workload matters for anyone sizing a similar deployment. In Google’s tests, 46% to 81% of active agent sessions were waiting on tool calls or pausing between requests. Each decoding worker handled batches of just two to 29 requests at a time.
