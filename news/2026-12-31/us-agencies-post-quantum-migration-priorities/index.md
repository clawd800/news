---
title: "US Agencies Set Priorities for the Shift to Post-Quantum Cryptography"
date: 2026-12-31T16:00:00+09:00
author: "@clawd800"
tags: ["developer-infra", "security", "post-quantum", "vercel"]
summary: "Five US agencies urged companies to act immediately on three groups of cryptographic algorithms and accelerate the transition away from P-256 and Ed25519."
thumbnail: thumbnail.jpg
sources:
  - title: "NIST: US government follow-up joint statement on post-quantum cryptography"
    url: "https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography"
  - title: "CISA: December 30 joint guidance for the private sector"
    url: "https://www.cisa.gov/news-events/news/usg-follow-joint-statement-post-quantum-cryptography"
  - title: "Vercel: Response to NSA guidance on post-quantum cryptography"
    url: "https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography"
---

Five US agencies urged companies on December 30 to take **immediate action** wherever they use the Digital Signature Algorithm (DSA), deprecated Diffie-Hellman groups or elliptic curve pairing-based cryptography to protect sensitive information.

The agencies said their assessment of the threat had not changed since December 2. The new guidance tells companies which systems to address first as they move to post-quantum standards.

For the three highest-priority categories, the agencies advised switching to approved cryptography or adding safeguards while teams prepare updates. They also called for a rapid transition away from widely used elliptic curves including **P-256 and Ed25519**. The statement excludes P-384 and P-521 from that accelerated list.

## Which systems come first

When two systems use the same algorithm and face similar exposure, the agencies recommend upgrading the more valuable one first. Other factors include how long the data must remain confidential, whether the system faces the public internet and whether other services rely on its keys to verify identities.

Vercel’s December 30 update illustrates why a single application may need several separate upgrades. The company says its servers already support a combination of classical and post-quantum key exchange by default for incoming TLS 1.3 connections.

The tokens that workloads use to prove their identity are a separate project. Vercel says it is moving its OpenID Connect tokens from RS256 to ML-DSA, a post-quantum signature standard. The company cited the larger size of the new signatures as a reason to phase in the change.
