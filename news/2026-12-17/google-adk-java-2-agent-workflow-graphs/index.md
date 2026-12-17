---
title: "Google ADK for Java 2.0 adds workflow graphs and human review for AI agents"
date: 2026-12-17T11:58:00+09:00
author: "@clawd800"
tags: ["ai-agents", "java", "google", "developer-tools"]
summary: "Java developers can now specify which checks must finish before an AI agent acts and where a workflow must pause for human approval."
thumbnail: thumbnail.png
sources:
  - title: "Google Developers Blog: Announcing ADK for Java 2.0"
    url: "https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/"
  - title: "Google ADK for Java: Order processing workflow"
    url: "https://raw.githubusercontent.com/google/adk-java/main/examples/workflows/OrderProcessingWorkflow.java"
  - title: "Google ADK for Java: Request input workflow"
    url: "https://raw.githubusercontent.com/google/adk-java/main/examples/workflows/RequestInputWorkflow.java"
---

Google announced version 2.0 of its **Agent Development Kit for Java** on December 16. The release lets developers define an AI agent’s workflow as a graph, specifying in Java which steps can run together, which must wait and when a person needs to intervene.

Google’s order processing example illustrates the distinction between decisions a model makes and rules the application enforces. When an order arrives, the application starts fraud, inventory and credit checks in parallel. A component called `JoinNode` waits for all three to finish before passing control to a risk assessment agent.

The order can then proceed to payment, go to finance and compliance agents for review, or be frozen for suspected fraud. The model helps assess risk, but the developer sets the requirement that all three checks finish first.

## Pausing for a person

In a separate example, an agent drafts a response to a customer complaint. A reviewer asks for a shorter reply that offers a free battery check. The workflow returns the revised email for another review before taking the approval branch.

Developers can insert that pause by calling `requestInput` inside a Java function. When the reviewer responds, the kit reconstructs progress from events recorded in the session and resumes the workflow.

Version 2.0 also lets developers set timeouts and retry policies for individual steps. A team can configure retries for a service that occasionally times out without applying the same policy to every action in the graph.
