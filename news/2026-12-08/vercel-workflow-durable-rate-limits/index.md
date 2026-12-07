---
title: "Vercel Workflow SDK adds shared, durable API rate limits"
date: 2026-12-08T03:58:00+09:00
author: "@clawd800"
tags: ["developer-infra", "ai-agents", "vercel"]
summary: "Workflow SDK can pace API calls across runs without consuming compute while waiting, but retries still need upstream rate-limit handling."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: Workflow SDK adds durable rate limits"
    url: "https://vercel.com/changelog/workflow-sdk-adds-durable-rate-limits"
  - title: "Workflow SDK: Rate Limits"
    url: "https://workflow-sdk.dev/docs/foundations/rate-limits"
---

Vercel has announced **durable rate limits** for its Workflow SDK, giving developers a shared mechanism for pacing calls to model providers, payment APIs and other external services. The experimental `experimental_rateLimit()` function is available in `workflow` version 5.8.0 and later.

Developers place the function before the step that calls an upstream service. Calls using the same key share capacity across workflows and runs within a project. On Vercel, preview and production environments have separate capacity, so testing does not consume the production key's allowance.

The default behavior spaces requests rather than releasing an entire allowance at once. With a limit of 60 calls per minute, calls receive slots one second apart. A run awaiting its slot suspends, like the SDK's sleep function; Vercel says that waiting consumes no compute. Parallel calls each reserve their own slot.

Additional controls include configurable bursts and a maximum acceptable wait. A request exceeding `maxWait` is rejected immediately without consuming capacity. Keys can also isolate tenants, although the documentation warns against putting personal data in them because keys are stored in event logs.

**This does not replace upstream error handling.** Step retries bypass the preceding rate-limit call, and delayed wake-ups can bunch requests together. Developers must still handle provider throttling responses and respect retry delays.

For agent workloads that fan out across many documents or users, the change provides cross-run coordination rather than independent per-worker timers. Its practical value is controlled request scheduling, not a guarantee that an external provider will accept every call.
