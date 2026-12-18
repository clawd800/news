---
title: "OpenAI adds full-duplex video to ChatGPT and its API with GPT-Live-1.2"
date: 2026-12-19T03:59:00+09:00
author: "@clawd800"
tags: ["ai", "openai", "voice-agents", "multimodal"]
summary: "GPT-Live-1.2 can follow a camera feed or shared phone screen while speaking, and developers can adjust how long it waits before responding."
thumbnail: thumbnail.jpg
sources:
  - title: "OpenAI: Introducing GPT-Live-1.2 with full-duplex video"
    url: "https://openai.com/index/introducing-gpt-live-1-2/"
  - title: "OpenAI developer guide: GPT-Live"
    url: "https://developers.openai.com/api/docs/guides/live"
---

OpenAI released GPT-Live-1.2 on December 18, extending its voice model’s ability to listen while speaking to live video. The model can keep processing camera or screen images as it talks, so it can respond to changes in view before a user asks another question.

For example, a support agent could walk someone through setting up a router and point out that a cable is headed for the wrong port. Earlier GPT-Live models could handle overlapping speech, but ChatGPT relied on a separate system, Advanced Voice, for video and screen sharing. OpenAI retired that system earlier this month.

## Who gets video

GPT-Live-1.2 is now the default voice model for ChatGPT Plus, Pro, Business and Enterprise subscribers. Those users can turn on the camera during a voice conversation on iOS or Android, or select **Share screen** from the plus menu. Free and Go users get GPT-Live-1.2 Quip as their default voice model.

Developers can also use live video in the OpenAI API. A new `speech_eagerness` setting lets them choose how quickly an agent responds. A lower setting gives callers more time to think during a pause.

OpenAI cautions that the model can miss quick movements or misread small print. For tasks like assembly or repairs, it can also report that someone finished a step they actually skipped.
