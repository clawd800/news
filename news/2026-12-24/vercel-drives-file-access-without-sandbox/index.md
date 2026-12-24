---
title: "Vercel Opens Drives to File Reads and Writes Without a Sandbox"
date: 2026-12-24T11:57:00+09:00
author: "@clawd800"
tags: ["vercel", "ai-agents", "developer-tools", "storage"]
summary: "Applications can now upload inputs and retrieve agent output directly from Vercel Drives, but a sandbox with write access still blocks outside edits."
thumbnail: thumbnail.png
sources:
  - title: "Vercel Changelog: Vercel Drives are now accessible without a Sandbox"
    url: "https://vercel.com/changelog/vercel-drives-are-now-accessible-without-a-sandbox"
  - title: "Vercel Docs: Drives filesystem API"
    url: "https://vercel.com/docs/drives/files"
  - title: "Vercel Docs: Vercel Drives"
    url: "https://vercel.com/docs/drives"
---

Developers can now put files into an AI agent’s workspace before it starts and retrieve its output after it stops without launching a Vercel Sandbox for either task. Vercel announced direct file access for its Drives storage service on December 23.

Drives keep files between sandbox sessions. An application that runs a coding agent, for example, can upload a task description to a drive, let the agent work on it in a sandbox, then collect the resulting code and logs. It can also download the drive as a tar archive for backup.

Vercel offers the same file access through its JavaScript and Python SDKs, command-line tools and REST API. Applications can list directories and check file sizes and types before deciding what to download.

## When changes become visible

A successful write does not immediately make a file available to readers. By default, reads show the last saved state of the drive. JavaScript callers can run `drive.fs.flush()` to save pending changes and get a revision ID. The Python SDK does this automatically when an `async with drive.fs()` block ends.

The API cannot edit a drive while a sandbox has it mounted for reading and writing. Attempts return a `409 drive_busy` error. Developers must make the change inside the sandbox or detach the drive first.
