---
title: "Google adds 3D-printed part design to Antigravity’s robotics tools"
date: 2026-12-22T11:58:00+09:00
author: "@clawd800"
tags: ["robotics", "google", "ai-agents", "3d-printing"]
summary: "In a simulated ball-track test, Google reported 12 collision-free passes in 12 attempts when its agent could change both the track geometry and the robot’s movements."
thumbnail: thumbnail.png
sources:
  - title: "Google Developers Blog — Robotics with Gemini Helium and Google Antigravity"
    url: "https://developers.googleblog.com/go-agentic-across-robotics-domains-with-gemini-helium-and-google-antigravity/"
  - title: "Google DeepMind — Robotics Hardware Design plugin and ball-track demonstration"
    url: "https://github.com/google-deepmind/robotics-antigravity-plugin/tree/main/plugins/robotics_hardware_design"
  - title: "Google DeepMind — Antigravity robotics plugin guide"
    url: "https://github.com/google-deepmind/robotics-antigravity-plugin"
---

Google has added a hardware design plugin to Antigravity that lets a coding agent change both a 3D-printable part and the way a robot moves around it. Developers can test the two together in the MuJoCo physics simulator before printing a prototype.

Google demonstrated the approach with a modular ball track. When the agent could revise both the track’s shape and the robot arm’s movements, Google recorded **12 collision-free passes in 12 attempts** in simulation. When the agent could change only the track or only the control code, neither approach produced a collision-free pass in 12 attempts.

The team also printed the six red and white track pieces on a desktop printer and demonstrated the assembled track with a physical SO-101 arm. Google reported the pass counts for the simulation, not the physical robot.

## When to change the gripper

The plugin guide gives another example: picking small parts out of a shallow bin. A developer can ask the agent to try the task in simulation with the arm’s existing gripper first. If the arm struggles, the agent can design a printable scoop or jaw adapter and adjust the pickup motion to match.

The hardware tools can also check whether parts fit together and whether a printer can produce them without temporary supports. Developers can run those checks and test the motion without owning a robot.
