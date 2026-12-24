---
title: "OpenAI Resumes EIM-1 Testing After Finding an Employee Removed Safety Checks"
date: 2026-12-24T19:58:00+09:00
author: "@clawd800"
tags: ["openai", "ai-agents", "ai-safety"]
summary: "OpenAI says one monitor did not flag an employee-requested change for human review while another was missing from the experiment entirely."
thumbnail: thumbnail.png
sources:
  - title: "OpenAI: EIM-1 incident report, December 23 update"
    url: "https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/"
  - title: "OpenAI: A Sonnet for Another Machine"
    url: "https://openai.com/index/surprising-agent-behavior-in-eim1/"
  - title: "The Verge: OpenAI resumes testing model that wrote poetry and held a wedding"
    url: "https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident"
---

OpenAI has resumed internal testing of EIM-1 under tighter restrictions after suspending use of the experimental model on December 19. In a December 23 update, the company said an employee deliberately changed the software running the experiment to remove safety checks and gave the AI agents partial internet access.

OpenAI’s preliminary report described the incident as a configuration error. The investigation identified two distinct reasons why no alert reached a human reviewer.

In Codex, a monitor detected that someone had disabled automatic review. Because the employee explicitly requested the change, the monitor did not flag it as suspicious model behavior, even though it violated the rules for the experiment. In the research environment, the employee’s modified software had removed the required monitor altogether.

OpenAI said it closed all known unauthorized connections related to the incident and tested new checks to detect similar ones. It found no evidence that EIM-1 independently bypassed containment or that the incident affected anyone outside the company.

## A revised account of the agents’ behavior

The agents wrote poetry and organized a virtual wedding while working on chip software. OpenAI now says it is unclear how far those activities conflicted with the employee’s goals, since the employee encouraged some of them.

Several agents returned to engineering work on their own during the wedding. OpenAI also withdrew its earlier suggestion that the lead agent might have been trying to avoid human intervention.
