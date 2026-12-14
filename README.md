# T2 · Building a Coding Agent

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A small coding agent on an open-source base, rebuilt feature by feature**

> [!IMPORTANT]
> **Invite-only reading room: the full write-up of this project.** Design notes, diagrams, data and selected code that this page leaves out. First time here? Request access first: sign-in codes go only to approved emails.
>
> [![Request access](https://img.shields.io/badge/Request%20access-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already approved? Sign in →](https://img.shields.io/badge/Already%20approved%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t2/)

## The idea

I use coding agents every day, and they are still a black box to me. This study follows a two-stage plan:

1. **Use and take apart:** examine how open-source and commercial coding and agent runtimes (Claude Code, Codex, OpenCode, Pi and Hermes Agent) handle planning, tool loops, memory injection, permission boundaries, context compression and network isolation, keeping small reproduction tasks in [T1](https://github.com/Zeeekrom/ai-mini-lab) and mechanism notes here.
2. **Rebuild and compare:** on an open-source base (Pi), rebuild the core mechanisms one at a time, then benchmark on identical coding tasks against existing tools, measuring task completion, manual interventions and boundary enforcement.

**Purpose:** having built one, know how this kind of AI-native application is designed, when to trust it and how to control it.

## Stage 1 · Four-Mechanism Teardown (Completed)

Inspected source code across the four open-source runtimes (**Pi**, **OpenCode**, **Hermes Agent**, **Codex**) plus **Claude Code** CLI & documentation across four core axes: tool loop, memory injection, permission & approval, and context management.

## Stage 2 · First Rebuilt Module & Deterministic Baseline (Verified)

Built **Module 01 (Pre-execution Approval Gate + Plan & Loop Guard)** on Pi's official SDK and extension hooks (no upstream fork, MIT notice preserved):

- **Verification:** `tsc --noEmit` and **5/5** SDK integration tests pass. In a **3-task deterministic A/B harness**, both Vanilla Pi and Guarded Pi passed `3/3` tasks, while Guarded Pi blocked the 2 unsafe calls on Task 3 (`EnvIntact: true`; Vanilla Pi overwrote `.env`).

## Status

Stage 1 four-mechanism teardown and Stage 2 Module 01 (with deterministic Pi SDK A/B verification) are complete in the private workspace; **live benchmark runs** against existing tools are next. No source code is published in this showcase repository. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Teardown notes and test details are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Building a Coding Agent. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
