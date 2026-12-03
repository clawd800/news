---
title: "Gemini API adds mid-conversation instructions without resetting prompt cache"
date: 2026-12-04T04:00:00+09:00
author: "@clawd800"
tags: ["ai-agents", "google", "developer-tools"]
summary: "Google's preview lets Gemini agents change system instructions and function tools during a session while preserving cached conversation history."
thumbnail: thumbnail.jpg
sources:
  - title: "Google: Introducing mid-conversation instructions in the Gemini API"
    url: "https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/"
  - title: "Gemini API documentation: Mid-conversation instructions"
    url: "https://aistudio.google.com/docs/mid-conversation-instructions"
---
Google introduced a public preview on December 3 that lets developers update system instructions and function tools during a Gemini conversation without invalidating the cache for earlier turns. The feature is available across Gemini 4 models through the Interactions API's v1beta endpoint.

For long-running agents, the change addresses a practical tradeoff: updating top-level instructions or tool definitions previously invalidated the prompt cache, while putting new rules in ordinary user messages gave them lower authority. Google's new `system_input` step appends instructions at the current turn boundary instead.

Developers link a request to the previous interaction and place the new step directly before the user input. The top-level system instruction stays unchanged. Added instructions remain active alongside it; where instructions conflict, Google says the model favors the most recent one. The steps also appear in retrieved interaction histories for auditing.

## Tools can change without restarting context

Applications can add or remove function tools as a session evolves, such as withdrawing a refund function while an account is under review. The preview does not support updating MCP server tools this way. Tool changes persist until a later update modifies them.

Google cautions that these controls steer model behavior rather than replace backend authorization. Applications still need to authorize every function call and exclude untrusted content from system instructions.

There is no separate feature fee: new instruction tokens use standard input pricing, while earlier turns remain eligible for cached-token rates. The benefit is continuity for agents whose operating rules change mid-task, not a guarantee of lower costs for every workload.
