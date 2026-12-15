---
title: "Vercel Terraform Provider Adds OIDC Login for CI Jobs"
date: 2026-12-15T19:58:00+09:00
author: "@clawd800"
tags: ["developer-infra", "terraform", "vercel", "oidc"]
summary: "Vercel’s Terraform provider can now exchange a CI job’s identity token for short-lived access, removing the need to store a long-lived Vercel API token."
thumbnail: thumbnail.jpg
sources:
  - title: "Vercel Changelog: Vercel Terraform provider supports OIDC token exchange"
    url: "https://vercel.com/changelog/vercel-terraform-provider-supports-oidc-token-exchange"
  - title: "Vercel Terraform provider: Authenticating with OIDC"
    url: "https://raw.githubusercontent.com/vercel/terraform-provider-vercel/main/docs/index.md"
  - title: "Vercel Terraform provider: OIDC federation policy"
    url: "https://raw.githubusercontent.com/vercel/terraform-provider-vercel/main/docs/resources/oidc_federation_policy.md"
---

Teams running Terraform in GitHub Actions can now manage Vercel infrastructure without saving a long-lived Vercel API token in their repository secrets. Vercel announced on December 14 that version 5.32.1 and later of its Terraform provider can exchange a job’s OpenID Connect (OIDC) token for a short-lived Vercel access token.

A team first creates a federation policy for the Vercel CLI. The policy specifies which identity provider to trust and which claims a job must present, such as the name of its GitHub repository. It also sets the permissions Terraform receives, including the required `read:team` permission.

The team then specifies the target team in the Terraform provider configuration and supplies either the token itself or a path to a file containing it.

## What happens during a long run

The provider tries to renew its Vercel access before it expires. That exchange requires a valid identity token, and GitHub Actions tokens typically last about five minutes. If the original token has expired and no replacement is available, the run fails when the Vercel access token expires.

For longer runs, Vercel recommends pointing the provider at a file that the workflow keeps up to date. The provider rereads it on every exchange.

One setup step remains separate. The exchanged credential belongs to the Vercel CLI app, not a user, so Terraform cannot use it to manage the federation policy itself.
