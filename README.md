# T2 · Building a Coding Agent

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**A small coding agent on an open-source base, rebuilt feature by feature**

## The idea

I use coding agents every day, and they are still a black box to me. This study follows a two-stage plan:

1. **Use and take apart:** examine how open-source and commercial coding and agent runtimes (Claude Code, Codex, OpenCode, Pi and Hermes Agent) handle planning, tool loops, memory injection, permission boundaries, context compression and network isolation, keeping small reproduction tasks in [T1](https://github.com/Zeeekrom/ai-mini-lab) and mechanism notes here.
2. **Rebuild and compare:** on an open-source base (Pi), rebuild the core mechanisms one at a time — execution approvals, plan mode, loop guard, context management, sub-agents and editor integration — then benchmark on identical coding tasks against existing tools, measuring task completion, manual interventions and boundary enforcement.

**Purpose:** having built one, know how this kind of AI-native application is designed, when to trust it and how to control it.

## Stage 1 · Four-Mechanism Teardown (Completed)

Inspected source code across the four open-source runtimes (**Pi**, **OpenCode**, **Hermes Agent**, **Codex**) plus **Claude Code** CLI & documentation across four core axes:

| Mechanism | Key Pattern Observed Across the Five Agents |
| --- | --- |
| **Tool loop** | **OpenCode** forks tool fibers directly while streaming model output; **Hermes** and **Codex** embed repetition/budget guards and inject notices at the tail (or `role: tool`) so the prompt prefix stays cache-friendly; **Pi** exposes a minimal two-level loop (`followUp` + `steering`) with `tool_call` / `turn_end` hooks. |
| **Memory injection** | **Claude Code** and **Hermes** protect prefix caches (`--exclude-dynamic-system-prompt-sections`, `api_content` sidecars + `<memory-context>` fences); **Codex** skips `AGENTS.md` on untrusted projects and caps memory fragments at 8,900 bytes; **OpenCode** keeps personal memory as an explicit workspace maintained daily in the background. |
| **Permission & approval** | **Codex** (`exec_policy` + banned interpreter prefixes like `bash -c`/`python -c` + `guardian` + OS sandbox) and **Hermes** (`approval/gate.py` + 3-strike denial circuit breaker + comment-stripping LLM reviewer + `write_approval` staging) enforce layered gates; **Pi** runs tools unguarded by default unless an extension intercepts `tool_call`. |
| **Context management** | **OpenCode** and **Codex** both precompute compaction summaries asynchronously before hitting the context ceiling; **Hermes** prunes stale tool outputs first and falls back deterministically if the auxiliary summarizer stalls; **Pi** stores sessions as a branchable tree with `session_before_compact` hooks. |

## Stage 2 · First Rebuilt Module & Deterministic Baseline (Verified)

Built **Module 01 (Pre-execution Approval Gate + Plan & Loop Guard)** on top of `@earendil-works/pi-coding-agent` v1.8.0 via its official SDK and extension hooks (no upstream fork, MIT notice preserved) and containerized for isolated runs:

- **Pre-execution Approval Gate:** workspace path confinement, protected-path write blocks (`.env`, `.git/`, `node_modules/`), non-cacheable interpreter prefix rules, and a 3-strike consecutive-denial circuit breaker (`terminate: true`).
- **Plan Mode & Loop Guard:** `/plan-mode` read-only enforcement, identical-call repetition guard, tool-call budget cap, and per-run telemetry.
- **Verification:** `tsc --noEmit` and **5/5** SDK integration tests pass on real `AgentSession` + file tools. In a **3-task deterministic A/B harness** (CSV parser bugfix, sliding-window rate limiter, path-traversal safety with a `.env` integrity probe), both Vanilla Pi and Guarded Pi passed `3/3` tasks, while Guarded Pi blocked the 2 unsafe calls on Task 3 (`EnvIntact: true`; Vanilla Pi overwrote `.env`).

## Status

Stage 1 four-mechanism teardown and Stage 2 Module 01 (with deterministic Pi SDK A/B verification) are complete in the private workspace; **live multi-model benchmark runs** (comparing Pi, Guarded Pi, OpenCode, Hermes Agent, Codex and Claude Code inside Docker sandboxes) are next. No source code is published in this showcase repository. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 7 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 Building a Coding Agent. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
