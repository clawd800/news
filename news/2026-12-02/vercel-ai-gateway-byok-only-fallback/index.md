---
title: "Vercel AI Gateway Adds Customer-Key-Only Fallback, With a Per-Request Fee"
date: 2026-12-02T12:00:00+09:00
author: "@clawd800"
tags: ["ai", "developer-infrastructure", "vercel"]
summary: "AI Gateway teams can disable fallback to Vercel's provider credentials, keeping retries on their own accounts while accepting fees and tool restrictions."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel changelog: BYOK teams can use their own keys for fallback"
    url: "https://vercel.com/changelog/byok-teams-on-ai-gateway-can-now-use-their-own-keys-for-fallback"
  - title: "Vercel documentation: Bring Your Own Key to AI Gateway"
    url: "https://vercel.com/docs/ai-gateway/authentication-and-byok/byok"
---

Vercel announced on December 1 that AI Gateway customers bringing their own provider credentials can now prevent failed requests from falling back to Vercel's keys. The setting keeps inference retries on customer-controlled provider accounts rather than silently switching credential ownership.

By default, AI Gateway retries a failed bring-your-own-key request using Vercel's provider credentials. Teams can disable that behavior in AI Gateway Settings by turning off **Fallback to Vercel Keys** and confirming the change.

With fallback disabled, the gateway first tries the customer's credentials for other providers serving the same model, then configured fallback models. If no eligible route succeeds, the request fails. This is not automatic rotation through multiple keys for the same provider: Vercel's documentation says standby keys do not automatically replace a failed active key.

## Account control comes with tradeoffs

The change is relevant to teams whose provider agreements require usage to remain on their own accounts. It adds a credential-routing control, not a blanket guarantee of regulatory compliance.

Disabling Vercel-key fallback introduces a **$0.20 fee per 1,000 successful requests** served by customer credentials or private models, including successful retries. Failed requests are not charged this fee. Teams still need purchased AI Gateway credits and a positive balance; providers bill token usage separately.

Gateway tools such as web search are unavailable in this mode because they run on Vercel credentials. The practical choice is therefore between broader automatic recovery and stricter account boundaries: developers must configure usable customer-owned routes and handle failure when those routes are exhausted.
