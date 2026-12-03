---
title: "Vercel adds selective CDN cache bypass for framework bot requests"
date: 2026-12-04T08:00:00+09:00
author: "@clawd800"
tags: ["developer-infrastructure", "vercel", "nextjs"]
summary: "New Build Output API rules let frameworks inspect cached metadata before sending bot requests to a function, rather than always bypassing the CDN."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: CDN adds cache bypass rules for frameworks"
    url: "https://vercel.com/changelog/vercel-cdn-adds-cache-bypass-rules-for-frameworks"
  - title: "Vercel documentation: Build Output Configuration"
    url: "https://vercel.com/docs/build-output-api/configuration#aftercachebypass"
---

Vercel introduced **selective cache bypass rules** on December 3, allowing frameworks to decide whether a cached prerendered page can satisfy a request by inspecting both incoming headers and headers stored with the cached response.

The new `afterCacheBypass` configuration lives in the Build Output API. Vercel evaluates rules in order after finding a cached prerender. When all conditions in a rule match, it invokes the prerender function and returns an uncached response marked `x-vercel-cache: BYPASS`. Otherwise, the cached page can be served. Cache misses retain their usual behavior.

## Avoiding unnecessary bot renders

Next.js is the first framework using the feature. Previously, requests from HTML-limited bots such as Bingbot and Slackbot bypassed the cache on partially prerendered pages because the framework could not determine whether the cached version contained complete head metadata.

According to Vercel, Next.js 16.5 bypasses the cache only when that metadata is missing, with no configuration required beyond upgrading. The company reports that more than 70% of those requests on nextjs.org are now cache hits. That figure describes its own site, not a guaranteed improvement for other deployments.

## A narrowly scoped control

The configuration supports up to three rules, each with one to three header conditions. Rules apply to prerendered pages, not API routes or server-rendered pages.

For framework authors, the practical change is a way to preserve cached delivery when a response is already suitable for a bot, while still rendering complete metadata when needed. It is not a general replacement for application caching policy.
