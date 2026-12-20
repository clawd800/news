---
title: "GitHub will make Adaptive the default for Copilot code reviews on January 14"
date: 2026-12-20T15:58:00+09:00
author: "@clawd800"
tags: ["github", "copilot", "code-review", "developer-tools"]
summary: "Unless a team or developer has set a review level, Copilot will choose how closely to review each pull request based on its complexity and risk."
thumbnail: thumbnail.png
sources:
  - title: "GitHub Changelog: Copilot code review Max, Adaptive and security scans"
    url: "https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount/"
  - title: "GitHub Docs: Copilot code review and estimated AI credit consumption"
    url: "https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review"
  - title: "The GitHub Blog: Questions from GitHub Copilot Day"
    url: "https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/"
---

GitHub will switch the built-in default for Copilot code reviews from Balanced to Adaptive on January 14, 2027. Instead of applying the same level of scrutiny to every pull request, Copilot will weigh the complexity and risk of each change and choose Lite, Balanced or Max.

The switch only affects reviews where nothing else determines the effort level. A developer’s choice for an individual review, the level used in a previous review of the same pull request, or a saved personal, repository, organization or enterprise setting takes precedence.

## What the choice costs

GitHub estimates that a Lite review uses an average of $0.25 in AI credits, compared with $1.50 for Balanced and $10 for Max. Those figures exclude GitHub Actions minutes. Larger pull requests and custom repository instructions generally increase credit use.

At Max, models from different providers examine the changes independently. Copilot combines their findings into one review. GitHub cites changes to authentication logic or a library shared by several services as examples of work that may warrant closer scrutiny.

Teams can let Copilot choose between Lite and Balanced without paying for Max reviews. Setting the maximum review effort to Balanced prevents Adaptive from selecting Max, even for a change Copilot considers risky. Teams that want every review to stay at Balanced can save it as their default instead.
