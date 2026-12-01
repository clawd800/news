---
title: "Vercel adds browser-streamed Sandbox desktops for humans and agents"
date: 2026-12-01T12:02:00+09:00
author: "@clawd800"
tags: ["ai-agents", "developer-tools", "vercel"]
summary: "Vercel's screen-relay streams Sandbox desktops to a browser, letting developers watch agents work and transfer input control."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: Stream a Vercel Sandbox desktop to your browser"
    url: "https://vercel.com/changelog/stream-a-vercel-sandbox-desktop-to-your-browser"
  - title: "Vercel Labs screen-relay repository"
    url: "https://github.com/vercel-labs/screen-relay"
---

Vercel announced on November 30 that developers can stream a Vercel Sandbox desktop directly to a browser using **screen-relay**, an open-source tool from Vercel Labs. The stream shows whatever runs on the desktop, including a browser, Blender, a game or a terminal. Users can control the session themselves or watch an AI agent operate it through the command-line interface.

## Shared desktop, explicit handoff

The Sandbox setup requires signing in with Sandbox CLI version 4.12.0 or later. Vercel provides a prebuilt image containing both the desktop and screen-relay, avoiding a separate desktop installation for this workflow.

Only one viewer or agent can own input at a time. A user can select **Release control** in the browser viewer to let an agent take over while continuing to watch. This makes the feature useful for observing graphical agent workflows rather than relying solely on terminal output.

The repository describes an H.264 desktop stream and three interfaces into the same session: a CLI, a Node SDK, and an HTTP and WebSocket API. Agents can take screenshots, click and type, then inspect the result. Its documentation cautions that successfully applying an input does not prove an application responded as intended.

## Viewer links carry authority

The Sandbox launch command prints a viewer URL containing an access token. Vercel warns that anyone holding the full link can view and control the desktop, so it must remain private. The single-controller model governs input ownership; it does not make a shared viewer link harmless.
