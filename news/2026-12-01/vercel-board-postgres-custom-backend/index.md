---
title: "Vercel Board Adds Postgres Backends for Agent Coordination"
date: 2026-12-01T16:02:00+09:00
author: "@clawd800"
tags: ["ai-agents", "developer-infrastructure", "vercel", "postgres"]
summary: "Vercel Board now supports user-managed Postgres backends through its existing SDK and CLI, with separate storage and scheduling requirements."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: Bring your own backend for Vercel Board"
    url: "https://vercel.com/changelog/bring-your-own-backend-for-vercel-board"
  - title: "Vercel Board: Postgres boards documentation"
    url: "https://github.com/vercel/board/blob/main/packages/board/docs/01-board/12-postgres.md"
---

Vercel has added **bring-your-own-backend support** to Board, its coordination system for people and coding agents. Announced November 30, the update lets the Board SDK and `vercel board` command connect to a user-operated endpoint serving the same API as Vercel's hosted team board.

Postgres is the first backend shipped with the SDK. Developers need `@vercel/board` version **0.57.0 or later** and can mount a board on an API route using `postgres()`. The command-line client selects that endpoint with `--url`.

## Database ownership, separate attachments

The Postgres implementation stores the board's log and tables in one database, shared by every instance serving it. Its documentation supports deployment on Vercel or another Node server. Attachments require a separate blob store; the supplied Vercel Blob integration uses private storage and accepts files up to 100 MB each.

This changes where coordination state can live without requiring callers to switch to a different Board API. It does not make deployment a database-only exercise: operators must also configure file storage, authentication and scheduling.

## Timers and access need configuration

Vercel's example uses Vercel Queues for timers such as scheduled messages. The documentation warns that, without a scheduler, timers run inside the process; on a single server, a restart drops pending timers.

Callers authenticate through OIDC by default. On Vercel, access includes the team's people and the project's own deployments, with grants available for other projects and GitHub Actions workflows. Custom authentication is also supported.

Before deploying, operators must apply the supplied database schema. Vercel recommends pooled connection URLs because each instance can open up to 10 connections—an important constraint when serverless deployments scale out.
