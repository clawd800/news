---
title: "Vercel Adds GLM-5.4 to Token Pass, Bringing a Coding Model That Runs 28 Layers Twice"
date: 2026-12-25T07:59:00+09:00
author: "@clawd800"
tags: ["ai", "coding-agents", "z-ai", "vercel"]
summary: "Z.ai’s GLM-5.4 runs a second pass through 28 of its 78 language model layers and reuses cached data to limit the extra memory it needs."
thumbnail: thumbnail.png
sources:
  - title: "Vercel: GLM 5.4 from Z.ai is now available on Vercel Token Pass"
    url: "https://vercel.com/changelog/glm-5-4-from-z-ai-is-now-available-on-vercel-token-pass"
  - title: "Z.ai: GLM-5.4 architecture and API guide"
    url: "https://docs.z.ai/guides/llm/glm-5.4"
  - title: "Z.ai: GLM-5.4 model configuration"
    url: "https://huggingface.co/zai-org/GLM-5.4/blob/main/config.json"
---

Vercel added Z.ai’s GLM-5.4 to both Token Pass plans on December 24. Developers using coding agents connected to Vercel AI Gateway can select `zai/glm-5.4` to try a model that runs part of its network twice before producing an answer.

Z.ai calls GLM-5.4 its first flagship model built on a **Loop Transformer**. The team adapted an existing GLM-5 model through further training rather than training a new network from scratch.

## How 78 layers do 106 steps of work

The published configuration lists 26 initial layers, a middle block of 28 and 24 final layers. Running the middle block twice brings the total to 106 layer executions. Both passes use the same weights, so the model gets another chance to refine its intermediate results without storing a second copy of those 28 layers.

The extra pass still takes computation. It can also raise memory requirements if each pass stores its own record of the entire conversation. GLM-5.4 instead reuses information the first pass selected from across the conversation and keeps a separate record of just the most recent 128 tokens for the second pass.

That distinction matters for long coding sessions. Z.ai’s API supports a context window of one million tokens. Developers can adjust reasoning effort but cannot turn reasoning off, and Z.ai cautions that the model sometimes spends too long reconsidering its answers.
