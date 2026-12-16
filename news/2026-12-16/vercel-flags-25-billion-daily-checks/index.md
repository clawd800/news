---
title: "Vercel Reports More Than 25 Billion Feature Flag Checks a Day"
date: 2026-12-16T19:58:00+09:00
author: "@clawd800"
tags: ["developer-infra", "vercel", "feature-flags"]
summary: "Vercel says its Flags service handles about 7.5 million HTTP requests a day because applications can make billions of rollout decisions using rules stored in memory."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel Engineering: How we make Vercel Flags fast"
    url: "https://vercel.com/blog/how-we-make-vercel-flags-fast"
  - title: "Vercel Changelog: Vercel Flags starts 7x faster and no longer extends function duration"
    url: "https://vercel.com/changelog/vercel-flags-starts-7x-faster-and-no-longer-extends-function-duration"
---

Applications using Vercel Flags evaluate feature flags more than 25 billion times a day, Vercel engineers reported on December 15. The service that distributes the rules behind those decisions handles about 7.5 million HTTP requests a day across all projects.

The gap comes from where the decisions happen. An online store, for example, might check whether a shopper should see a new checkout page. The application can compare the shopper’s email domain against a rule in memory without sending a request to Vercel’s Flags service. The same file holds rules for other features, too.

## How applications spot a rule change

Vercel bundles a copy of the rules with the application at build time. Since October, its proxy has added a timestamp to incoming requests indicating when the project’s rules last changed. If that timestamp matches the local copy, even a newly started function can use it immediately.

In internal tests with up-to-date rules, Vercel said the time to initialize its Flags SDK at the 75th percentile fell from over 70 milliseconds to 10 milliseconds. That measurement covers SDK startup, not the entire page load.

A rollout can still take time to reach users. Vercel says updates typically reach all regions in about a second. If the SDK recently confirmed its copy was current, it can keep serving the old rules while fetching replacements. A new function starting with outdated rules waits for the download.
