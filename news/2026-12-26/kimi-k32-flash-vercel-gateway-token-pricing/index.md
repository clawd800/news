---
title: "Vercel Adds Kimi K3.2 Flash at 30 Cents per Million Input Tokens"
date: 2026-12-26T07:59:00+09:00
author: "@clawd800"
tags: ["ai", "ai-agents", "moonshot-ai", "vercel"]
summary: "Vercel now offers Moonshot’s first Kimi Flash model with a million-token context window, while Moonshot still directs developers to sales for direct API access."
thumbnail: thumbnail.png
sources:
  - title: "Vercel: Kimi K3.2 Flash now available on AI Gateway"
    url: "https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-ai-gateway"
  - title: "Vercel AI Gateway: Model catalog and per-token prices"
    url: "https://ai-gateway.vercel.sh/v1/models"
  - title: "Moonshot AI: Kimi API model inference pricing and availability"
    url: "https://platform.kimi.ai/docs/pricing/chat"
---

Vercel added Moonshot AI’s **Kimi K3.2 Flash** to AI Gateway on December 25. Developers can call the model through Vercel even as Moonshot’s own API pricing page says Flash is not yet generally available there and directs customers to contact sales for access.

Flash is the first model in the Kimi family to carry that label. It retains the K3 series’ **1,048,576-token context window**, giving developers room to send large document collections in a single request.

## What a document job would cost

Vercel lists Flash at **$0.30 per million uncached input tokens** and **$1.20 per million output tokens**. Its listed rates for standard Kimi K3.1 Pro are $2 and $10, respectively. That puts Flash 85% below Pro for input and 88% below it for output.

For example, a batch of invoices totaling one million uncached input tokens across multiple requests, with 100,000 output tokens for extracted records, would cost **$0.42 on Flash versus $3 on Pro** at those rates. The comparison assumes identical token counts. Extra reasoning or retries could change the bill.

Developers can select `moonshotai/kimi-k3.2-flash` in Vercel’s AI SDK. The gateway lists support for image input, tool calls and structured output, so an application can submit a scanned invoice and request specific fields in a consistent format. Vercel says Moonshot still recommends K3.1 Pro for the most demanding tasks.
