---
title: "Vercel Connect adds connector requests with approval controls for agents"
date: 2026-12-13T08:02:00+09:00
author: "@clawd800"
tags: ["developer-tools", "ai-agents", "security"]
summary: "Vercel lets teams request service connectors through its dashboard, CLI or MCP server while keeping creation rights with authorized reviewers."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel changelog: Request Vercel Connect connectors for approval"
    url: "https://vercel.com/changelog/request-vercel-connect-connectors-for-approval"
  - title: "Vercel documentation: Connector Requests"
    url: "https://vercel.com/docs/connect/connector-requests"
---

Vercel announced connector requests for Vercel Connect on December 11, letting developers propose service connections without granting them permission to create those connections. The feature is available on Pro and Enterprise plans, not Hobby.

Requests capture the service an application needs, selected scopes and triggers, and the requester's reason for access. Project requests also identify the target project and environments. Developers can submit them through the dashboard, the `vercel connect requests create` command, or an agent using Vercel's MCP server.

The approval boundary matters for agent-assisted development. Vercel's documentation says apps acting on a user's behalf, including its MCP server, cannot approve a request that user created or last edited. An authorized user can approve their own request from a signed-in dashboard session. This is therefore not a universal two-person approval requirement.

Reviewers must have connector-creation permission and, for project requests, permission to link the connector to that project. Editing an approved request sends it back for review and clears its approval.

Requesters can leave credentials blank for the reviewer to supply during setup. If a requester provides a credential, Vercel says it encrypts the value so nobody can read it back, then deletes the request's stored copy when the request is fulfilled, rejected or withdrawn.

The change separates proposing an integration from authorizing its creation. Teams can let developers and agents prepare connection settings while retaining existing controls over who gives applications access to external services.
