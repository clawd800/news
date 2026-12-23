---
title: "Google says an AI agent caught a data center chiller shortage"
date: 2026-12-23T23:58:00+09:00
author: "@clawd800"
tags: ["ai-agents", "google", "data-centers", "mcp"]
summary: "Google says a planning system counted dozens of chillers already delivered to other sites as spares for a new campus."
thumbnail: thumbnail.png
sources:
  - title: "Google Developers Blog: How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP"
    url: "https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/"
  - title: "Google Agent Development Kit documentation: MCP tools"
    url: "https://adk.dev/tools-custom/mcp-tools/"
---

Google says its supply chain team used an AI agent to uncover a shortage of industrial chillers months before a new data center campus needed them. The planning system showed dozens of units available as spares, even though suppliers had already delivered them to other sites.

The error arose when a data sync dropped records of direct shipments from a planning forecast. In a December 22 engineering post, Google described how a supply chain manager and a planner used the agent to compare purchase orders, supplier receipts, delivery tickets and planning records.

The agent flagged the gap and listed each direct shipment for staff to verify. Managers then amended the purchase order and reassigned spare units. Google did not disclose how many additional chillers the campus needed.

## How the agent checks delivery counts

Google tracks equipment across more than 100 data sources. Rather than asking a language model to infer which tables to combine, engineers wrote rules that specify which records to use, which filters to apply and which source takes precedence.

For delivery questions spanning direct suppliers and integrators, those rules require a query across four channels. The database counts each site once, even if it appears in multiple channels.

Google also gives coding agents access to the same rules through a remote Model Context Protocol server. Developers can test queries under their own access permissions. The operations assistant can audit live records but cannot change plans on its own.
