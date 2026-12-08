---
title: "Google rolls out Nano Banana 3 image editing in Search"
date: 2026-12-09T04:00:00+09:00
author: "@clawd800"
tags: ["ai", "google", "image-generation"]
summary: "Nano Banana 3 reaches Google Search with finer image editing and transparent backgrounds, while its API adds layering and SVG output."
thumbnail: thumbnail.jpg
sources:
  - title: "Google Search: Create and edit images with Nano Banana 3"
    url: "https://blog.google/products-and-platforms/products/search/nano-banana-3-search/"
  - title: "Google DeepMind: Introducing Nano Banana 3"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
---

Google began rolling out Nano Banana 3 globally in Search on December 8, bringing its latest image model into a product where users can generate pictures or upload existing ones for editing. Google says the update improves instruction following, character consistency and real-world knowledge, and adds support for transparent backgrounds.

Users can ask Search to create an image, upload one through the plus menu in the Search box or AI Mode, or choose the Create option in Google Lens. The announcement emphasizes iterative refinement rather than generating a replacement image for every change.

## More control, with product-specific limits

In its accompanying model announcement, Google describes object-level edits that preserve the surrounding scene, splitting flat images into separate layers, and recoloring objects using specific hex codes. It also says the API and Google Flow support SVG outputs with editable text and scene-aware effects.

Those capabilities should not all be assumed available in Search: Google explicitly says features vary by product. Developers can access the model through the Gemini API paid tier; Google AI Studio access requires a paid API key or an eligible Google AI subscription.

Google says images generated or edited with Nano Banana 3 carry both an imperceptible SynthID watermark and C2PA Content Credentials. Its claims about editing precision and consistency remain vendor claims, not independent benchmark results. The practical change is broader access to controlled image editing inside Search, alongside a more configurable developer interface.
