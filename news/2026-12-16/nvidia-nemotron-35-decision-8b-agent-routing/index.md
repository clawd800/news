---
title: "Nvidia releases Nemotron 3.5 Decision to route AI agent requests"
date: 2026-12-16T07:58:00+09:00
author: "@clawd800"
tags: ["ai-agents", "nvidia", "nemotron", "decision-models"]
summary: "Nvidia’s open-weight 8B model scores a fixed list of options so developers can route requests, select tools or flag uncertain cases for review."
thumbnail: thumbnail.jpg
sources:
  - title: "Nvidia: Nemotron 3.5 Decision brings fast, accurate decisions to AI agents"
    url: "https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/"
  - title: "Nvidia: Nemotron 3.5 Decision 8B NVFP4 model card"
    url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4"
  - title: "TechCrunch: Nvidia is latest to challenge Jev with its first open weight decision model"
    url: "https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/"
---

Nvidia released **Nemotron 3.5 Decision** on December 15, its first open-weight model for choosing among options that developers define. The 8-billion-parameter model returns a probability for each option instead of generating a written answer.

An agent handling a support request, for example, could pass the customer’s message to the model and ask which team should handle it. The model scores the available teams in one pass. The application can then route the ticket automatically or send it to a person if no score clears a threshold the developer sets.

The same approach can help an agent choose a tool or decide which language model should answer a query. Nvidia’s NeMo Switchyard routing software can use the new model to make that choice. The selected language model still has to produce the response.

Nvidia reported a median time of **about 18 milliseconds per decision** on a single RTX PRO 6000 GPU in the Decision Index benchmark. That figure measures the routing step, not the time a user waits for a complete answer.

Nvidia published two versions of the weights on Hugging Face. It recommends the lower-precision NVFP4 version for inference and the BF16 version as a starting point for fine-tuning. Developers can use Nvidia’s NeMo AutoModel or PyTorch training examples to adapt the model to their own categories and scoring criteria.
