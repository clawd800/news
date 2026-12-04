---
title: "Google adds token-misuse detection to distinguish agent abuse from heavy use"
date: 2026-12-04T19:59:15+09:00
author: "@clawd800"
tags: ["ai-agents", "security", "developer-infrastructure", "google"]
summary: "Google details a private-preview detector for runaway token spending, with improved results on simulated legal-review traffic and no inline blocking."
thumbnail: thumbnail.jpg
sources:
  - title: "Google Developers Blog: Catch token misuse with Agent Anomaly Detection"
    url: "https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/"
  - title: "Google Cloud: Agent Anomaly Detection overview"
    url: "https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-anomalies-overview"
---

Google detailed a **Token Misuse detector** on December 3, extending its private-preview Agent Anomaly Detection service to identify wasteful agent sessions without treating every high-volume user as abusive.

The distinction matters for document-heavy applications: an attorney preparing a memo can consume as many tokens as someone deliberately keeping an agent busy. A flat spending threshold cannot distinguish those cases by itself.

## Behavior, not just volume

Google describes three target patterns: requests for excessive output, repeated summaries of the agent's own previous answers, and endless variations without a deliverable. The detector first screens ADK traces and logs statistically, including checks for escalating token usage. Gemini then reviews suspicious sessions to separate abuse from legitimate intensive work.

Analysis runs in the background, roughly two minutes behind the agent. It produces findings with severity, probability, explanations and recommended fixes; **it does not prevent execution inline**. Developers can use findings through an API and an ADK callback to stop a subsequent turn.

## A bounded evaluation

In Google's seven-hour test across six simulated agents, including 106 runaway-token abuse sessions, adding the detector raised recall from 29% to 76% and precision from 94% to 98%. Google reported no additional false positives on honest power-user sessions.

Those are vendor-reported results from simulated legal document review, not a production benchmark. Google says the detector was tuned and tested on that workflow; code-generation and data-pipeline agents can have different token-growth patterns.

The detector is enabled by default within the private-preview service. Teams still need preview access and the required telemetry setup. It offers another signal for targeted guardrails, rather than replacing application-level spending controls.
