---
title: "Amazon Launches Ergo Open-Weight Model for Coding and AI Agents"
date: 2026-12-02T04:00:00+09:00
author: "@clawd800"
tags: ["ai-agents", "open-models", "aws"]
summary: "Amazon's Ergo is generally available through Bedrock, with downloadable weights and a faster turbo mode in limited preview."
thumbnail: thumbnail.jpg
sources:
  - title: "AWS: AWS builds for more ambitious agents"
    url: "https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/"
  - title: "TechCrunch: Amazon releases its first open-weight model, Ergo"
    url: "https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/"
---

Amazon announced **Ergo**, an open-weight model for software engineering and agentic workflows, at re:Invent on December 1. AWS says the model is generally available through Amazon Bedrock, while its open weights allow customers to run it on their own infrastructure or customize it through Amazon SageMaker AI.

TechCrunch describes Ergo as Amazon's first internally developed open-weight model and reports that it has 1.1 trillion parameters. Its focus is long-horizon work: tasks where an agent must carry out multiple steps rather than return a single answer.

## Pricing and speed

AWS lists Bedrock pricing at **$1 per million input tokens and $3 per million output tokens** and claims generation speeds above 400 output tokens per second. A turbo mode reaches 2,200 output tokens per second, according to AWS, but remains in limited preview with pricing still to be announced.

Those throughput figures are vendor claims, not independent measurements of completed coding tasks. TechCrunch reports that Ergo is optimized for Amazon's own chips and AI systems, so customers should not assume the same performance on other infrastructure.

## Control over enterprise context

Amazon is also positioning open weights as a way for enterprises to retain control over prompts and business data. Self-hosting changes where that information is processed, although it does not by itself establish a secure deployment.

For developers, the concrete addition is another deployable model option for agent workloads, with published hosted pricing. The faster turbo offering is a separate preview, not part of the model's general-availability performance promise.
