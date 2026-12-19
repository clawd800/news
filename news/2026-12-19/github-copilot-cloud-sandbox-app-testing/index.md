---
title: "GitHub Copilot can test apps in the cloud and let developers try the same build"
date: 2026-12-19T19:58:00+09:00
author: "@clawd800"
tags: ["github", "copilot", "ai-agents", "developer-tools"]
summary: "Copilot can record itself testing an app in a cloud sandbox, and developers with repository write access can open the running web app through a private URL."
thumbnail: thumbnail.png
video: video.mp4
sources:
  - title: "GitHub Changelog: GitHub Copilot now supports computer use in cloud sessions"
    url: "https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option/"
  - title: "GitHub Docs: Inspecting and testing Copilot's work in a cloud sandbox"
    url: "https://docs.github.com/en/copilot/how-tos/cloud-and-local-sandboxes/inspecting-and-testing-copilots-work-in-a-cloud-sandbox"
  - title: "The GitHub Blog: How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day"
    url: "https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/"
---

GitHub Copilot can now operate desktop applications and a web browser inside its cloud sandbox. Developers can watch a recording of the agent testing a change or open the running web app themselves without setting up the project locally.

GitHub announced cloud computer use on December 15. The feature works in the Copilot app, Visual Studio Code, GitHub.com and GitHub Mobile. Copilot can share screenshots and video of its interactions with an application.

## Testing the same session

For a checkout bug, for example, a developer could ask Copilot to reproduce a failed purchase and record what happens. The developer could then ask the agent to forward the development server’s port and try a different sequence of steps in their own browser. Both tests would use the same running application, without a separate deployment to staging.

Forwarding a port requires write access to the repository. The resulting URL is private: only the person who forwarded the port can open it after signing in to GitHub. Sending the link to a teammate won’t give them access.

The sandbox is a short-lived Linux environment that GitHub creates for one Copilot session. Developers can also browse its files or open a terminal to rerun tests and inspect the output. GitHub says those controls and port forwarding are unavailable for sessions that run on GitHub Actions.
