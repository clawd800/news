---
title: "Nvidia’s Mellanox agreement faces scrutiny over China’s AI networking access"
date: 2026-12-08T08:02:00+09:00
author: "@clawd800"
tags: ["ai", "nvidia", "infrastructure", "export-controls"]
summary: "New reporting connects confidential conditions on Nvidia’s Mellanox acquisition to Chinese AI infrastructure, while leaving export-law questions unresolved."
thumbnail: thumbnail.jpg
sources:
  - title: "CBS News investigation into Nvidia’s China agreement"
    url: "https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/"
  - title: "DeepSeek-V3 Technical Report"
    url: "https://arxiv.org/html/2412.19437v1"
  - title: "TechCrunch reporting on Mellanox and DeepSeek"
    url: "https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/"
---

Nvidia’s 2020 acquisition of Mellanox is drawing renewed scrutiny after reporting linked confidential commitments to Chinese regulators with the networking technology used in Chinese AI systems. CBS News reported December 7 that one undisclosed condition involved keeping critical Mellanox technology from being moved to the United States.

According to CBS, Nvidia’s chief counsel acknowledged that commitment during congressional questioning last week. The reporting describes conditions attached to China’s approval of the $6.9 billion acquisition, including continued supplies of Nvidia accelerators and Mellanox networking hardware to the Chinese market.

## Why networking matters

The technical issue extends beyond individual chips. Fast connections allow many accelerators to work together on training workloads, making networking a consequential part of AI infrastructure rather than a peripheral component.

DeepSeek’s own V3 technical report documents training on 2,048 Nvidia H800 GPUs, with eight GPUs per node. It describes NVLink and NVSwitch connections within nodes and InfiniBand communication between them, alongside software optimizations to use that bandwidth efficiently. That establishes the role of high-speed networking in the system, but does not itself establish an export-control violation.

## Legal questions remain open

CBS reported Chinese deployments of H800 clusters after restrictions tightened, but said the available filings did not establish when the chips were originally purchased. Nvidia maintains that it complied with export regulations and denies allegations that it compromised U.S. national security.

The unresolved distinction is important: evidence that networking improved Chinese AI capabilities is not, by itself, proof that particular chip sales were unlawful.
