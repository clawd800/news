---
title: "Vercel Reports Workflow Event Latency Fell From 150 ms to 70 ms on Nitro v3"
date: 2026-12-25T03:58:00+09:00
author: "@clawd800"
tags: ["vercel", "nitro", "developer-tools", "web-infrastructure"]
summary: "Vercel says its Workflow SDK backend now handles about 500 million requests a day on Nitro v3, with median latency for recording events down by more than half."
thumbnail: thumbnail.png
sources:
  - title: "Vercel: Nitro v3 on Vercel"
    url: "https://vercel.com/blog/nitro-v3-on-vercel"
  - title: "Nitro: Nitro v3 is stable"
    url: "https://nitro.build/blog/v3"
---

Vercel says the median time to record a workflow run event fell from roughly 150 milliseconds to 70 milliseconds after it moved the backend for its Workflow SDK to Nitro v3. The service now handles about 500 million requests a day on the open-source server framework.

The improvement varied by metric. Across the REST API, function latency at the 99th percentile fell 13%, from 3,279 milliseconds to 2,841 milliseconds. That figure describes the slower end of REST requests, while the larger drop in median latency applies to one operation.

Vercel compared production traffic before and after the migration, including more than 1.4 billion requests on Nitro. The mix of requests changed during the rollout, so the team analyzed REST calls, streams and WebSocket traffic separately.

## What changed across 120 routes

Workflow Server already used the standard web `Request` and `Response` interfaces that Nitro v3 supports. That let Vercel keep its business logic and middleware across 120 API routes. The team added an adapter to preserve request tracing and automatic responses to `HEAD` and `OPTIONS` requests.

Nitro’s maintainers have declared v3 stable. The rewrite lets developers use an existing Express or Hono application as the server entry point. It also changes how projects manage optional dependencies. Nitro can install packages for features such as storage on demand during local builds, but teams running continuous integration builds must list those packages explicitly.
