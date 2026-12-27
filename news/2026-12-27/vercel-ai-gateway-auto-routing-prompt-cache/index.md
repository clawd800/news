---
title: "Vercel’s AI Gateway Weighs Prompt Cache Costs When Switching Models"
date: 2026-12-27T11:59:00+09:00
author: "@clawd800"
tags: ["ai", "ai-agents", "vercel", "developer-tools"]
summary: "Vercel’s Auto Routing beta keeps tool results on the same model to reuse cached context and bills separately for any model selection calls that run."
thumbnail: thumbnail.png
sources:
  - title: "Vercel: Auto Routing is now available on AI Gateway"
    url: "https://vercel.com/changelog/auto-routing-now-available-on-ai-gateway"
  - title: "Vercel AI Gateway documentation: Auto Routing, session affinity and pricing"
    url: "https://vercel.com/docs/ai-gateway/models-and-providers/auto-routing"
---

Vercel opened Auto Routing for its AI Gateway in public beta on December 26. Developers can send text requests to `vercel/auto` and let the gateway choose a model. A cheaper model can lose out if switching would mean paying to process the conversation again.

Consider a coding agent that has read dozens of files and run a test suite. A developer might type just two words, “go ahead,” but the next request can carry tens of thousands of tokens of code, conversation history and tool results. The current provider may already have much of that material cached.

While that cache is warm, the gateway normally keeps the conversation on the same model and provider. It can move to a more capable model if the expected benefit outweighs the cost of losing the cache. Tool results go back to the same model without another routing decision. Once the cache expires, the next user message can trigger a switch to a cheaper model.

## What developers pay

A separate model, `vercel/decision`, rates requests across four difficulty levels, from Light to Frontier. The selected model writes the answer.

Vercel charges standard token rates for both calls when the rating runs, even if the gateway keeps the same model. The rating also counts toward the bill if it arrives after the 1.5-second deadline. Developers can find those late charges in gateway logs, but the response metadata omits them.
