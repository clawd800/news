---
title: "Google says attacker stole code from Gemini 4 Carbon and Hydrogen"
date: 2026-12-30T16:00:00+09:00
author: "@clawd800"
tags: ["ai", "google", "gemini", "cybersecurity"]
summary: "Google found no signs of unauthorized access to user or training data but did not say whether the attacker obtained either model’s weights."
thumbnail: thumbnail.jpg
sources:
  - title: "Google: Unauthorized access to a standalone testing environment"
    url: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
  - title: "Alphabet: December 29 Form 8-K, Item 1.05 — Material Cybersecurity Incidents"
    url: "https://d18rn0p25nwr6d.cloudfront.net/CIK-0001652044/ae5e6a82-d6ae-4fca-a109-9dba2bade8c5.pdf"
  - title: "Decrypt: FBI Investigates Hack That Stole Code From Google’s Most Powerful AI Model"
    url: "https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model"
---

Google said on December 29 that an attacker copied code from versions of **Gemini 4 Carbon and Gemini 4 Hydrogen** during a breach of a standalone cloud environment the company used to test its AI models.

The intrusion took place on December 24 and 25. Google said the attacker exploited a vulnerability involving an employee credential. Its security teams blocked the attacker’s access and found no signs that an insider helped carry out the breach.

Google’s parent company, Alphabet, reported the theft to the U.S. Securities and Exchange Commission under the category for material cybersecurity incidents. The filing gave no estimate of the financial impact. Alphabet said Google’s products and operations continued to run normally.

## What the attacker copied

Neither Google’s statement nor Alphabet’s filing specified which parts of the code the attacker took or whether the copies included **model weights**. Those numerical values encode what a model learned during training. Without the weights, the code alone would not be enough to reproduce the trained models.

Google said it found no signs that the attacker altered either model or accessed customer, user or training data. It also found no indication that the intruder reached other models, including those Google has yet to release.

The company said it was working with law enforcement to identify the attacker.
