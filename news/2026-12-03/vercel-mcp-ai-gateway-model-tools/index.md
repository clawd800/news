---
title: "Vercel MCP adds four tools to run AI Gateway models"
date: 2026-12-03T03:58:00+09:00
author: "@clawd800"
tags: ["ai-agents", "developer-infrastructure", "mcp", "vercel"]
summary: "Vercel agents can now call text, image, decision and extraction models through MCP, using existing sign-in and team AI Gateway credits."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel changelog: Vercel MCP can now run AI Gateway models"
    url: "https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models"
  - title: "Vercel MCP AI Gateway tools reference"
    url: "https://vercel.com/docs/agent-resources/vercel-mcp/tools/ai-gateway"
---

Vercel announced on December 2 that its Model Context Protocol service can now run AI Gateway models directly from an agent. The update adds four tools covering text generation, image generation, structured decisions and field extraction, without requiring a separate AI Gateway API key.

The text tool sends a conversation to a Gateway text model and returns its reply. The image tool creates up to four images from a prompt, with controls for size, quality and output format. The decision tool answers typed questions with choices, scores or boolean probabilities, while the extraction tool retrieves typed fields from text, PDFs and images.

## Chaining generation and evaluation

Vercel describes workflows that combine these tools within one agent session. Its example generates four product thumbnails, evaluates how closely each matches the requested description, and retains the highest-scoring image. The reference documentation also describes decision calls for support-ticket routing and extraction calls for invoice fields.

This makes model invocation an explicit tool operation inside the assistant's workflow, rather than only a response produced by the assistant's own model. It also separates free-form generation from structured scoring and extraction.

## Existing sign-in, metered usage

Authentication uses the existing Vercel MCP sign-in, but inference is not free: calls consume the relevant team's AI Gateway credits. The documentation says decision-model fallback reruns are billed too.

Developers therefore need to account for each model call in a chained workflow. The announcement establishes the new tool interfaces and authentication path; it does not provide independent accuracy or cost comparisons for those workflows.
