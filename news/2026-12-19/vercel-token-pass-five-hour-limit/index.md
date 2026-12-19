---
title: "Vercel adds a $5 Token Pass with a five-hour usage cap"
date: 2026-12-19T15:58:00+09:00
author: "@clawd800"
tags: ["vercel", "ai-gateway", "ai-agents", "developer-tools"]
summary: "Vercel’s $5 plan covers $25 to $100 in monthly usage depending on the model, and standard API keys can keep spending regular credits after the cap."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel changelog: Token Pass now starts at $5 for up to $100 in tokens"
    url: "https://vercel.com/changelog/token-pass-now-starts-at-5-for-up-to-100-in-tokens"
  - title: "Vercel Token Pass: Plans and multipliers"
    url: "https://vercel.com/docs/ai-gateway/token-pass#plans-and-multipliers"
  - title: "Vercel Token Pass: Models and routing"
    url: "https://vercel.com/docs/ai-gateway/token-pass/models-and-routing"
---

Vercel introduced a $5 monthly Token Pass for teams using open-weight AI models through its AI Gateway. The plan covers up to $100 in monthly usage at list prices, but the amount depends on which model a team chooses.

A team that spends its entire allowance on GLM 5.3 gets $100 worth of requests at list prices. The same allowance covers $50 on DeepSeek V4.1 Flash or $25 on Kimi K3.1 Pro. Coding agents and applications on the same team draw from one pool, even when they use different models.

The first eligible request starts a **five-hour window**. During that time, the team can use at most 20% of its monthly allowance. For a team using only GLM 5.3, that works out to $20 in requests per window.

## What happens at the limit

With a standard API key, an agent can keep working after hitting either limit. AI Gateway then charges the team’s regular credits at the serving provider’s rates. Teams that want requests to stop instead can select **Restrict to Token Pass only** when creating an API key.

Vercel also introduced Token Pass Plus at $20 per team per month. It doubles the monthly allowance and removes the five-hour cap. Both tiers are available to Hobby and Pro teams. Existing subscribers keep their previous plan at launch.
