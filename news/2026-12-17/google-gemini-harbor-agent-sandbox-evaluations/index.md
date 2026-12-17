---
title: "Google previews Harbor sandbox tests for AI agents on Gemini"
date: 2026-12-17T20:00:00+09:00
author: "@clawd800"
tags: ["ai-agents", "gemini", "harbor", "developer-tools"]
summary: "Google’s managed Harbor preview lets developers test what an agent changed and inspect its actions to find out why a task failed."
thumbnail: thumbnail.png
sources:
  - title: "Google Developers Blog: Evaluating sandbox agents with Harbor on Gemini platform"
    url: "https://developers.googleblog.com/evaluating-sandbox-agents-with-harbor-on-gemini-platform/"
  - title: "Google Cloud: Evaluate agents in Harbor sandboxes"
    url: "https://docs.cloud.google.com/gemini/platform/optimize/evaluation/evaluate-harbor?hl=en"
  - title: "Harbor: Task format"
    url: "https://docs.harborframework.com/tasks/overview"
---

An AI agent can run every command successfully and still save an expense report with the wrong total. Google’s Gemini platform now lets developers test the file an agent leaves behind alongside the steps it took to produce it.

Google announced the public preview of managed Harbor evaluations on December 16. The service runs tasks in isolated gVisor sandboxes inside the customer’s Google Cloud project. Developers can reuse tasks written for Harbor, an open-source evaluation framework.

Each task specifies a starting environment, instructions and a test script. After the agent stops, the script checks its work. Separate automated reviewers assess the sequence of actions. Teams can pin a dataset revision to compare models against the same tasks.

## What a missing policy looks like

Google tried six travel expense audits with two Gemini models, repeating each task three times per model. The tests checked whether the reimbursement total came within half a cent of the expected amount and whether the agent rejected the right expenses.

Without the company’s expense policy, neither model passed a single trial. The action logs showed that 30 of the 36 attempts hit the 10-minute time limit while searching for the rules.

When Google supplied the policy as a skill file, the agents opened it in all 36 trials and passed every check. The comparison shows what happened when agents gained access to missing rules. It leaves open whether putting those rules directly in the prompt would have worked just as well.
