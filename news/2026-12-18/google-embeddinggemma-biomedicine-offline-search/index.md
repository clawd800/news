---
title: "Google releases EmbeddingGemma for offline search across medical images and records"
date: 2026-12-18T23:58:00+09:00
author: "@clawd800"
tags: ["ai", "health-ai", "embeddings", "developer-tools"]
summary: "EmbeddingGemma for Biomedicine lets developers search medical images, clinical notes and single-cell gene expression profiles using one local model."
thumbnail: thumbnail.jpg
sources:
  - title: "Google: Introducing EmbeddingGemma for Biomedicine"
    url: "https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/"
  - title: "Google Health AI Developer Foundations: EmbeddingGemma for Biomedicine model card"
    url: "https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card"
---

Google released EmbeddingGemma for Biomedicine on December 17, giving developers a way to search medical images and clinical notes together without sending patient records to a cloud service. The open model can run offline on a workstation or hospital server.

A developer could use a written description to find matching chest X-rays, even if the accompanying reports use different terminology. Google illustrates the approach with a browser demo that matches X-rays to text prompts.

## How the search works

The model turns each image, passage of text or single-cell gene expression profile into a list of 768 numbers called an embedding. Because the model represents all three types of data in the same numerical space, a search application can compare a text query directly with an image.

Developers can load just the components they need. Google lists 270 million parameters for text alone and 440 million for text and images together. Developers can also shorten each embedding to 256 numbers, cutting storage for the vectors by two-thirds at the same numerical precision. Google cautions that going below 256 noticeably hurts clinical text retrieval.

## Limits on clinical use

The model returns numerical representations rather than medical advice. Google says developers need to validate and adapt applications for their intended use before relying on results for clinical decisions. They also remain responsible for controlling which records a search can return.
