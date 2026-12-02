---
title: "AWS plans on-premises Claude through AI Factories"
date: 2026-12-02T23:59:00+09:00
author: "@clawd800"
tags: ["ai", "anthropic", "aws", "developer-infrastructure"]
summary: "AWS and Anthropic are bringing Claude to customer data centers through managed AI Factories infrastructure and Amazon Bedrock."
thumbnail: thumbnail.jpg
sources:
  - title: "TechCrunch: AWS is making Anthropic Claude available on-premises for the first time"
    url: "https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/"
  - title: "AWS AI Factories"
    url: "https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/"
  - title: "AWS AI Factories FAQs"
    url: "https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/"
---

AWS and Anthropic have announced plans to let enterprise customers run Claude in their own data centers through **AWS AI Factories and Amazon Bedrock**, according to TechCrunch's December 2 report from re:Invent. The report describes this as Claude's first on-premises offering.

The deployment model is managed infrastructure, not a release of downloadable model weights. AWS's product documentation says customers supply data center space and power, while AWS deploys and operates the AI infrastructure. That includes Trainium accelerators or NVIDIA GPUs, networking and storage, alongside services such as Bedrock and SageMaker.

## Local infrastructure, managed services

AWS describes AI Factories as dedicated environments for organizations with sovereignty requirements and workloads that need isolation. Its FAQ says Bedrock models are delivered through the Bedrock distributed inference engine, with AWS working with closed-weight and third-party providers to validate model availability.

TechCrunch also reports a related offering called Claude Managed Agents for Amazon Bedrock, intended to let enterprises run Claude agents within their own AWS infrastructure. The report attributes the new deployment's workload-isolation protections to Amazon's Nitro v7 hardware.

For developers serving regulated organizations, the important change is where a proprietary model can run: inside customer facilities rather than exclusively through remote cloud infrastructure. AWS still operates the underlying stack, so this should not be confused with independently self-hosting an open-weight model.

The AWS product pages reviewed describe the infrastructure but do not specify Claude versions, pricing or a general-availability date for the new offering. Those details remain important procurement questions rather than established launch terms.
