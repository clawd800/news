---
title: "Vercel adds Meta’s Muse Glimmer 1.5 with video input and a million-token context window"
date: 2026-12-20T19:59:00+09:00
author: "@clawd800"
tags: ["meta", "vercel", "ai-agents", "multimodal-ai"]
summary: "Meta’s 30-billion-parameter model can take video and code in the same prompt, but its reported benchmark gains came with higher token use at a different reasoning setting."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: Muse Glimmer 1.5 now available on AI Gateway"
    url: "https://vercel.com/changelog/muse-glimmer-1-5-now-available-on-ai-gateway"
  - title: "Meta: Muse Glimmer 1.5 30B model card and evaluations"
    url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B"
---

Vercel added Meta’s Muse Glimmer 1.5 to its AI Gateway on December 19. The new model accepts video alongside text and images, and Vercel lists a context window of one million tokens, up from 131,000 for Glimmer 1.0.

For a coding agent, those two changes could help with bugs that are hard to describe in a ticket. A developer could supply a recording of a drag-and-drop operation that fails, along with the relevant source files and test logs. The model returns text, so it could suggest a regression test but would not produce an edited video.

Meta kept the model at 30 billion parameters and released the weights under the Apache 2.0 license. Developers using Vercel’s AI SDK can select `meta/muse-glimmer-1.5` for hosted inference. The gateway supports tool calls, structured outputs and prompt caching.

## How much reasoning does a task take?

Meta says Glimmer 1.5 can solve complex tasks with shorter reasoning traces and fewer tool calls. Its own benchmark table illustrates why that may not translate into fewer billed tokens.

On the Artificial Analysis Intelligence Index, Meta reports a score of 34 for Glimmer 1.5, up from 6 for its predecessor. Output also rose, from 26,100 to 66,200 tokens per task. Meta compared the new model at its default “xhigh” reasoning setting with the older model at “high,” so the figures don’t isolate the effect of the model upgrade.
