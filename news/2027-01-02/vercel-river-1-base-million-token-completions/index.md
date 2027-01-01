---
title: "Vercel Adds River-1-Base With a Million-Token Context and a 16-Token Output Default"
date: 2027-01-02T07:59:00+09:00
author: "@clawd800"
tags: ["ai", "developer-tools", "vercel", "river-ai"]
summary: "Developers can test River AI’s text and code completion model through Vercel’s AI Gateway without downloading 5.32 TB of model weights."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: River-1-Base now available on AI Gateway"
    url: "https://vercel.com/changelog/river-1-base-now-available-on-ai-gateway"
  - title: "River AI: River-1-Base model card and checkpoint specifications"
    url: "https://huggingface.co/riverai-org/River-1-Base"
  - title: "Vercel AI Gateway: River-1-Base pricing and output limits"
    url: "https://vercel.com/ai-gateway/models/river/river-1-base"
---

Vercel added **River-1-Base** to its AI Gateway on January 1, giving developers a way to test River AI’s open-weight model without downloading 5.32 terabytes of weights. The model can handle a context of **1,048,576 tokens**, but the gateway stops generating after just **16 tokens** unless the developer sets an output limit.

River trained the model to continue text and code, without the additional training that teaches a chatbot to follow instructions. For example, a developer testing code completion could supply a function signature and the first few lines of its body rather than asking the model to write the function in a chat message.

## How to get a longer completion

Vercel lists a maximum output of 131,000 tokens. Developers using `river/river-1-base` can raise the default limit and specify a stop sequence, such as the start of the next function, to keep the model from writing past the intended endpoint. The gateway does not support tool calls, image inputs or structured output for this model.

River says the model has 2.66 trillion parameters. Its mixture-of-experts architecture activates 52.8 billion per token, routing each token to 16 of the 1,536 specialized networks available in each layer.

Through January 8, Vercel lists discounted prices of **$0.50 per million input tokens** and **$2.50 per million output tokens**. At those rates, a test using 500,000 uncached input tokens and 10,000 output tokens would cost about 28 cents.
