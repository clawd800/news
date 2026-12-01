---
title: "Soket Releases EKA-1 Open-Weight Model With IndiaAI Backing"
date: 2026-12-01T20:00:00+09:00
author: "@clawd800"
tags: ["ai", "open-models", "developer-infrastructure"]
summary: "Soket lists EKA-1 as an Apache-licensed, 26.3-billion-parameter model as TechCrunch reports a $27 million financing package dominated by government compute support."
thumbnail: thumbnail.jpg
sources:
  - title: "Soket AI: EKA-1 release and specifications"
    url: "https://soket.ai/"
  - title: "TechCrunch: India leads Soket's $27M round"
    url: "https://techcrunch.com/2026/12/01/india-leads-sokets-27m-round-after-vcs-doubted-its-ai-model-ambitions/"
---

Soket AI announced the December 1 release of **EKA-1**, an open-weight model aimed at mathematics, coding and reasoning. The Bengaluru company's release page lists 26.3 billion total parameters, a 64,000-token context window and an Apache 2.0 license, with support from the IndiaAI Mission.

The release accompanies a financing package that TechCrunch reports totals **$27 million**. That headline does not represent an equivalent cash injection: approximately $21 million is government support, primarily computing and storage resources, while $6 million comes from private investors Bajaj Finserv, Pennant Technologies and Finvolve.

According to founder Abhishek Upperwal's interview with TechCrunch, the government allocation includes access to roughly 1,536 Nvidia H100 GPUs for a year through Yotta. Soket's own website also lists 1,536 H100s. Upperwal said 60% of the government support is structured to convert into equity, with the remainder a grant.

EKA-1 uses a hybrid mixture-of-experts architecture. Soket lists 3.6 billion active parameters, while TechCrunch describes approximately 3 billion per token; both put the total at 26.3 billion. The distinction matters because total model size and the computation activated for each token are different measures.

For developers, the concrete development is another openly licensed model intended for deployment under an organization's own control. Soket targets security-sensitive sectors including banking and defense. Those intended uses are not evidence of production reliability: Upperwal told TechCrunch the company had not yet signed a paying customer. Its larger-model plans remain future work rather than capabilities delivered by this release.
