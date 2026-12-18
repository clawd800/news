---
title: "Vercel Lets AI Gateway Teams Require Independent Data Retention Audits"
date: 2026-12-18T15:59:00+09:00
author: "@clawd800"
tags: ["ai", "developer-infra", "privacy", "vercel"]
summary: "AI Gateway’s Strict mode limits both initial requests and fallbacks to providers with published zero data retention audits, starting with Baseten and Modal."
thumbnail: thumbnail.png
sources:
  - title: "Vercel: Audited ZDR is now live on AI Gateway"
    url: "https://vercel.com/changelog/audited-zdr-is-now-live-on-ai-gateway"
  - title: "Vercel AI Gateway documentation: Audited Zero Data Retention"
    url: "https://vercel.com/docs/ai-gateway/security-and-compliance/audited-zdr"
---

Vercel added a team setting to AI Gateway on December 17 that lets developers require an independent audit of how inference providers handle prompts and responses. **Baseten and Modal** are the first providers to complete the zero data retention (ZDR) audits. Vercel says both will repeat them quarterly.

The setting matters when a model provider goes offline. In **Strict mode**, AI Gateway can reroute a request only to another provider with a published independent audit. If no eligible provider can serve the model, the gateway returns an HTTP 400 error on ordinary HTTP requests rather than relaxing the restriction.

Teams that need a wider selection of models can choose Standard mode. It also allows certain cloud providers and model developers that have ZDR agreements with Vercel but have not undergone the independent review.

## What auditors check

Security firms examine code, infrastructure and live traffic to see whether customer data can end up in persistent storage, including logs and crash dumps. They also check that prompt caches stay in memory and that providers keep customer data out of training and evaluation datasets.

The audits cover Vercel’s accounts with providers. Teams that supply their own API keys still need to check their own agreements. Marking a key as ZDR does not make an otherwise ineligible model endpoint available under Strict mode.
