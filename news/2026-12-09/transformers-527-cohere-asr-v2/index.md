---
title: "Transformers 5.27 Adds Cohere ASR v2 With a Smaller Nano Model"
date: 2026-12-09T08:05:00+09:00
author: "@clawd800"
tags: ["ai", "developer-tools", "speech-recognition"]
summary: "Hugging Face adds Cohere ASR v2 support, including 2.15B and 0.45B models, transcript controls, and a distinct integration path for developers."
thumbnail: thumbnail.jpg
sources:
  - title: "Hugging Face Transformers v5.27.0 release"
    url: "https://github.com/huggingface/transformers/releases/tag/v5.27.0"
  - title: "Cohere ASR v2 documentation at the v5.27.0 release"
    url: "https://github.com/huggingface/transformers/blob/v5.27.0/docs/source/en/model_doc/cohere_asr_v2.md"
---

Hugging Face's **Transformers 5.27.0**, released December 7, adds support for Cohere ASR v2, a speech-recognition architecture available in a 2.15-billion-parameter version and a smaller 450-million-parameter nano version. The integration gives developers two model sizes for building transcription applications within the Transformers ecosystem.

Both versions pair a Conformer audio encoder with a Transformer decoder. Compared with the earlier Cohere ASR architecture, the update introduces rotary position embeddings, QK normalization, SwiGLU feed-forward layers, and RMSNorm. The decoder also uses grouped-query attention; the documentation says this halves the self-attention cache retained during generation.

## More control over transcripts

The models support **14 languages**, including English, Arabic, Chinese, Japanese, and Korean. Developers can specify a language or allow automatic detection. The documentation recommends supplying the language when known, noting that detection is slightly less accurate, especially on clips shorter than three seconds.

Transcript formatting is also configurable. The default verbatim mode preserves fillers and repetitions, while clean mode removes them. The release additionally describes long-audio chunking and word-level timestamps.

## An integration caveat

This is not a drop-in addition to Transformers' standard `automatic-speech-recognition` pipeline. The model documentation explicitly says that pipeline is unsupported because it does not construct the required decoder prompt.

Instead, the documented workflow loads an `AutoProcessor` and `AutoModelForSpeechSeq2Seq`, prepares audio through `apply_transcription_request`, and calls model generation. Audio can come from a URL, a local file, or a 16 kHz array. For teams upgrading an existing speech application, that prompt-building requirement is a concrete implementation change to account for before deployment.
