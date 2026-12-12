---
title: "Vercel mandates authenticator apps for all accounts by January 20"
date: 2026-12-13T03:58:00+09:00
author: "@clawd800"
tags: ["developer-infrastructure", "security", "vercel"]
summary: "Vercel's mandatory 2FA rollout covers dashboard, CLI and API access, with teams urged to check accounts behind CI/CD tokens."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel: Two-factor authentication required for all accounts"
    url: "https://vercel.com/changelog/two-factor-authentication-required-for-all-vercel-accounts-by-january-20-2027"
  - title: "Vercel: Two-factor authentication documentation"
    url: "https://vercel.com/docs/two-factor-authentication"
---

Vercel will require every account to have an authenticator app enabled by **January 20, 2027**, extending two-factor authentication beyond teams that already enforce it. The company announced the change on December 11 and said enforcement will roll out in stages, beginning with Enterprise teams.

The requirement reaches developer tooling as well as interactive logins. Once enforcement applies to an account, its owner must set up an authenticator app before continuing to use the **dashboard, CLI or API**. Vercel says affected accounts will receive email and dashboard notifications.

## Automation accounts need attention

Vercel specifically advises teams to identify accounts whose personal access tokens power CI/CD pipelines or scripts and ensure those accounts have an authenticator app enrolled. That makes the rollout an operational checklist for deployment owners, not simply a login preference for individual developers.

Team owners can review members without 2FA, enable team-level enforcement now and consult the Security Dashboard for action items. Accounts that already have an authenticator app enabled meet the new requirement.

## Passkeys do not replace enrollment

Vercel's documentation says existing passkey users should keep their passkeys but also add an authenticator app. Supported options include authenticator applications and password managers that generate time-based one-time passwords.

Setup takes place in Authentication settings. Users scan a QR code or enter a setup key, verify a six-digit code and save recovery codes securely. Each recovery code works once.

The immediate preparation is to check both personal accounts and token-owning automation accounts before their enforcement notice arrives, rather than assuming access will remain unchanged until the final deadline.
