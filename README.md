# T2 · Building a Coding Agent

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A small coding agent on an open-source base, rebuilt feature by feature**

## The idea

I use coding agents every day, and they are still a black box to me. This study follows a two-stage plan:

1. **Use and take apart:** examine how open-source and commercial coding and agent runtimes (including Claude Code, Codex, OpenCode, Pi and Hermes Agent) handle planning, tool loops, memory injection, permission boundaries, context compression and network isolation, keeping small reproduction tasks in [T1](https://github.com/Zeeekrom/ai-mini-lab) and capability notes here.
2. **Rebuild and compare:** on an open-source base, rebuild the core mechanisms one at a time — tool loop, context management, plan mode, execution approvals, sub-agents and editor integration — then benchmark on identical coding tasks against existing tools, measuring task completion, manual interventions and boundary enforcement.

**Purpose:** having built one, know how this kind of AI-native application is designed, when to trust it and how to control it.

## Status

Initial tool-landscape survey and 6-step rebuild roadmap drafted in the private workspace; feature-by-feature implementation and controlled benchmark runs have not started yet, and no code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Building a Coding Agent. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
