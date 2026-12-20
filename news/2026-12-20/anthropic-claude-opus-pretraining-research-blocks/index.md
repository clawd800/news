---
title: "Anthropic will block pretraining research in the next Claude Opus"
date: 2026-12-20T11:59:00+09:00
author: "@clawd800"
tags: ["anthropic", "claude", "ai-research", "ai-safety"]
summary: "Claude apps will automatically switch blocked requests to an older model, while API developers can opt in to that fallback."
thumbnail: thumbnail.png
sources:
  - title: "Anthropic: Expanding our safeguards on AI research"
    url: "https://www.anthropic.com/news/expanding-safeguards-ai-research"
  - title: "TechCrunch: Is Anthropic restricting AI research for safety or to ‘kneecap’ its competitors?"
    url: "https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/"
---

Anthropic says the next version of Claude Opus will block requests for help with pretraining large language models, even when researchers are working on small models. The restriction will apply to all users by default.

In a December 18 announcement, Anthropic co-founder Sam McCandlish said the blocks will cover training data, tokenizers, model architectures, optimizers and scaling. Pretraining is the initial stage in which a language model learns patterns from data.

## What happens to a blocked request

Claude will tell users when it blocks a request. In Anthropic’s apps, an older Claude model will automatically take over the work. Developers using the API can opt in to that fallback.

Most reinforcement learning and GPU kernel work will remain available on the next Opus. Anthropic said it does not intend to block work on other types of models, such as fraud detectors and recommendation systems, but warned that the filters may flag unrelated requests.

## Why internal models are exempt

McCandlish said Claude could help researchers discover algorithms that let them train equally capable models with fewer chips. Once researchers publish those techniques, other labs can quickly adopt them.

Anthropic’s own research models will operate without those limits. McCandlish said the company can keep internal discoveries confidential and test the resulting models before release. Critics including biologist Carl Bergstrom argued that the distinction gives Anthropic an unfair advantage over competitors.
