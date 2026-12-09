---
title: "Google ADK for Kotlin 2.0 Adds Graph Workflows and Human Review Checkpoints"
date: 2026-12-10T04:00:00+09:00
author: "@clawd800"
tags: ["ai-agents", "kotlin", "developer-tools"]
summary: "Google's Kotlin agent toolkit adds graph-based orchestration, node-level retries and human review checkpoints for JVM applications."
thumbnail: thumbnail.jpg
sources:
  - title: "Google Developers Blog: ADK for Kotlin 2.0"
    url: "https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/"
  - title: "Google ADK for Kotlin repository"
    url: "https://github.com/google/adk-kotlin"
---

Google announced Agent Development Kit (ADK) for Kotlin 2.0 on December 9, adding graph-based workflow orchestration for applications running on the Java Virtual Machine. The project's repository lists version 2.0.0 for the core dependency and provides a Spring Boot order-support example.

The release gives developers a Kotlin domain-specific language for connecting model-driven agents with typed function nodes. Google describes support for classifier-based routing, parallel branches that rejoin, nested workflows and loops. These controls let teams define how work proceeds rather than leave every routing decision to an open-ended agent conversation.

## Retries and human checkpoints

A node configuration can attach retries and timeouts to individual steps. Function nodes can also request human input, suspending a workflow until someone approves, rejects or supplies revision feedback. Google says execution resumes from its checkpoint when the answer arrives.

The accompanying Spring Boot WebFlux example illustrates the division of responsibility. A triage agent extracts structured order information, while deterministic Kotlin code looks up the order and enforces a 30-day refund window. Generated tool functions connect the workflow to a Spring service, with JSON and streaming response options.

## Integration rather than a reliability guarantee

Google also lists bidirectional live streaming, model adapters and graph visualization among the release's capabilities. The repository documents Spring AI integration and configurable OpenTelemetry trace export.

For JVM teams, the concrete change is a more explicit execution model around language-model calls. Checkpoints, traces and coded business rules provide control mechanisms; they do not establish that an application's model outputs or downstream actions are correct. Those still require application-specific validation.
