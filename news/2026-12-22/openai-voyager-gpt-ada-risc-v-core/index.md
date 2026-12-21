---
title: "OpenAI seeks GPT-Ada partners after RISC-V designs beat reference core in simulation"
date: 2026-12-22T03:58:00+09:00
author: "@clawd800"
tags: ["ai", "openai", "risc-v", "chip-design"]
summary: "OpenAI says passing CPU designs from GPT-Ada averaged five times the estimated throughput of a reference core in a test that capped chip area."
thumbnail: thumbnail.png
sources:
  - title: "OpenAI Voyager — Chip design"
    url: "https://openai.com/index/voyager/#capabilities"
  - title: "OpenAI — GPT-Ada helps physicists make progress on decades-old problems"
    url: "https://openai.com/index/gpt-ada-physics/"
  - title: "TechCrunch — OpenAI wants partners for GPT-Ada, a powerful unreleased AI model"
    url: "https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/"
---

OpenAI is recruiting companies and research groups to work with GPT-Ada, the first model available through its new Voyager program. In one test OpenAI described at launch, it gave the model a written specification for a 64-bit RISC-V processor core and left the internal design up to it.

The challenge was to beat a reference core without exceeding a fixed chip area. Both cores could execute instructions out of order, a technique that lets a processor get other work done while it waits for data.

GPT-Ada wrote the code describing how the hardware would operate. OpenAI checked each design in simulation against Spike, a reference simulator for the RISC-V instruction set. At the highest reasoning setting, OpenAI says, 90% of GPT-Ada’s designs passed its checks and beat the reference core on every workload held back for testing.

The passing designs averaged **five times the estimated throughput** of the reference core. Passing designs from GPT-6.3 Astra averaged 2.1 times the same baseline.

Those figures are estimates, not measurements from manufactured chips. OpenAI counted how many instructions each design completed per clock cycle in simulation, then multiplied that number by the maximum clock speed its design tools predicted.

Voyager is also taking on problems outside computing. In two preprints, physicists describe using GPT-Ada to study accelerated cosmic expansion and develop a method for simulating particle interactions over time.
