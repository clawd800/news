---
title: "Google adds LiteRT acceleration for Gemma 4 on NVIDIA, Apple and Intel chips"
date: 2026-12-18T19:58:00+09:00
author: "@clawd800"
tags: ["ai", "gemma", "litert", "on-device-ai", "developer-tools"]
summary: "Google reports that LiteRT cut the wait for Gemma 4’s first token from 14.8 to 8.6 seconds in a laptop test with a 32,000-token context."
thumbnail: thumbnail.png
video: video.mp4
sources:
  - title: "Google Developers Blog: Run Gemma 4 faster on desktop with new LiteRT accelerators"
    url: "https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/"
  - title: "Google AI Edge: LiteRT-LM with the Antigravity SDK"
    url: "https://developers.google.com/edge/litert-lm/integrations/antigravity"
  - title: "Google AI Edge: Run LLMs on NPUs with LiteRT-LM"
    url: "https://developers.google.com/edge/litert/next/litert_lm_npu"
---

Google has added three ways to run Gemma 4 locally with LiteRT. Developers can now use NVIDIA’s TensorRT RTX on compatible GPUs, Apple’s Core AI on the Neural Engine and Intel’s OpenVINO on neural processing units. LiteRT already supported desktop CPUs and GPUs.

## A shorter wait for the first token

On a Microsoft Surface Laptop Ultra with NVIDIA RTX Spark, Google measured how long Gemma 4 took to start answering with a 32,000-token context. With the cache warm, LiteRT took **8.6 seconds** to produce the first token, compared with 14.8 seconds for llama.cpp. Once generation began, LiteRT produced 72.7 tokens per second.

The distinction matters for coding agents that read large files before responding. The first run also involves extra work: LiteRT compiles TensorRT engines for the specific GPU and saves them alongside the model for reuse.

Developers using Google’s Antigravity SDK can opt into TensorRT RTX for Gemma 4 26B-A4B. Google lists an RTX 30 series GPU or newer with at least 16 GB of video memory as a requirement. The preview with multi-token prediction requires a nightly LiteRT-LM build.

## Local transcription and editing

On Apple silicon Macs, Google demonstrated Gemma 4 E2B summarizing meeting transcripts in its Foresight app. The LiteRT-LM command-line tool requires macOS 27 or later for Neural Engine support.

On Intel Core Ultra Series 3 PCs, Google’s Eloquent app uses Gemma 4 12B for offline dictation and voice-directed edits on Windows.
