---
title: "Tether releases TranscribePsy2 for offline speech recognition in 25 languages"
date: 2026-12-11T12:02:00+09:00
author: "@clawd800"
tags: ["ai", "speech-recognition", "on-device-ai", "tether"]
summary: "Tether's open-weight TranscribePsy2 brings 25-language transcription to phones, with benchmark gains still awaiting leaderboard submission."
thumbnail: thumbnail.jpg
sources:
  - title: "Tether release announcement"
    url: "https://tether.io/news/tether-introduces-transcribepsy2-for-offline-speech-recognition-across-25-european-languages/"
  - title: "QVAC TranscribePsy2-0.6B model card"
    url: "https://huggingface.co/qvac/TranscribePsy2-0.6B"
  - title: "Unchained reporting"
    url: "https://unchainedcrypto.com/tether-releases-offline-speech-model-for-25-languages-built-on-nvidias-parakeet/"
---

Tether AI Research released **TranscribePsy2** on December 10, an open-weight speech-recognition family designed to transcribe audio locally on smartphones and laptops. Its larger model supports 25 European languages, extending the phone-based language coverage beyond the eight supported by the previous generation.

The main model, TranscribePsy2-0.6B, is fine-tuned from NVIDIA's Parakeet-TDT-0.6B-v3 and has approximately 627 million parameters. A smaller, roughly 254-million-parameter variant supports eight languages, including English, German, French and Spanish. The release includes NeMo checkpoints for GPUs and GGUF builds for CPUs and phones.

Tether says the compressed 25-language download starts at **411 MiB**, while the eight-language version starts at 180 MiB. Running inference locally lets applications process recordings without uploading them to a transcription server, though developers still need to integrate the model into their software.

## Benchmark gains need context

QVAC reports that the larger model produces 19% fewer English errors and 17% fewer multilingual errors than its Parakeet base under the Open ASR Leaderboard evaluation protocol. These are developer-reported results, not a confirmed leaderboard placement: the model card says its positions are projected and submission is in progress. The comparisons were prepared against leaderboard data as of December 2.

There are also practical limits. The model transcribes complete utterances rather than streaming audio, and its documentation warns against high-stakes medical, legal or safety-critical use without human oversight. For developers, the concrete release is a downloadable, multilingual local-transcription option—not evidence that cloud speech services or supervised workflows can universally be replaced.
