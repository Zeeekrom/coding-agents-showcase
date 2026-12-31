# T2 · Building a Coding Agent

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Rebuilding one part at a time on Pi, to understand how a coding agent works**. **Research**: the first module is rebuilt and tested against a script, no live-model runs yet.

| | |
|---|---|
| **Problem** | I use AI coding agents every day and they are still a black box to me: I cannot say how they decide the next step, when they should stop and ask, or what it is safe to hand them. |
| **What I built** | First I took apart five agents (Pi, OpenCode, Hermes Agent, Codex, Claude Code) across four mechanisms. Then, on Pi, I rebuilt a first module: an approval step before risky actions, plus a plan mode and a loop guard, with a 3-task test harness. |
| **Key choice** | Extend Pi through its own SDK and hooks rather than fork it or write an agent from scratch: Pi is small enough to rebuild one mechanism at a time, and upstream updates need no merging. A scripted comparison comes before any real model. |
| **Results** | The type check passes and 5 of 5 integration tests pass. In a 3-task A/B run, plain Pi and guarded Pi both passed 3 of 3. On the task with unsafe calls, guarded Pi blocked 2 and left the protected `.env` intact, while plain Pi overwrote it. |
| **My part, AI's part** | AI coding agents (Antigravity, Claude Code) wrote the code, the teardown notes and the test harness. I set the two-step plan and the rules, chose to check the module against plain Pi on the same tasks, and accept or reject every change. |
| **What went wrong, and limits** | The A/B is driven by a fixed script, not a real model, so it shows the module blocks what it should and normal work still finishes, but not how a real model reacts to being blocked. Limits: 0 comparison runs with a real model so far. |
| **Tools** | Pi · TypeScript · Node test runner · Antigravity · Claude Code |

<a href="images/poster.en.jpg"><img src="images/poster.en.jpg" width="300" alt="One-page poster"></a>

**One-page poster** · [中文](images/poster.zh.jpg)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t2/)

## The idea

Two stages:

1. **Use, then take apart.** Compare how the five agents handle four things: running tools turn after turn, bringing memory in, deciding what needs a person's approval, and compressing a long conversation. Four were read from source; Claude Code only through its command line and official documentation.
2. **Rebuild, then compare.** Rebuild one part at a time on Pi, then run the same fixed tasks against existing tools and see whether the work gets done, how often a person has to step in, and whether out-of-bounds actions are stopped.

**Purpose:** having built one, know how this kind of AI-native application is designed, when to trust it and how to control it.

## What the first module showed

The same tasks and the same script, run once each:

| | Plain Pi | Pi with the module |
|---|---|---|
| Two ordinary tasks | Both finished | Both finished, nothing blocked by mistake |
| The task with unsafe calls | Finished, but the protected `.env` was overwritten | Finished, 2 calls blocked, `.env` intact |

## Status

- **Done:** the four-mechanism teardown, the first module, and the scripted comparison above.
- **Next:** connect a real model and run the same tasks against existing tools.

No source code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Teardown notes and test details are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 31 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Building a Coding Agent. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
