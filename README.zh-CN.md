# T2 · 自己搭一个编程智能体

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**在开源底座上，一块一块重做**

## 想法

天天用编程智能体，它对我还是个黑箱。这项研究按两步推进：

1. **用与拆**：对比开源和商业编程及智能体工具（Claude Code、Codex、OpenCode、Pi、Hermes Agent）在任务规划、工具循环、记忆注入、权限边界、上下文压缩和网络访问控制上的差异，把小实验放进 [T1](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md)，机制心得留在这里。
2. **重建与对照**：在一个开源底座（Pi）上逐一重建核心部件——执行前审批、计划模式、循环护栏、上下文管理、子智能体和编辑器接入——再用同一组固定编码任务与现有商业工具对照，记录完成率、人工介入点与权限拦阻效果。

**目的**：自己搭过一遍，才知道这类 AI 原生应用怎么设计，什么时候能信，怎么管住。

## 第一步 · 四维机制拆解（已完成）

直读 4 个开源底座（**Pi**、**OpenCode**、**Hermes Agent**、**Codex**）源码并结合 **Claude Code** CLI 与官方文档，围绕四个核心机制完成横向拆解：

| 机制维度 | 五大代理的核心工程差异 |
| --- | --- |
| **工具循环** | **OpenCode** 在流式输出过程中即并发 fork 工具纤程；**Hermes** 与 **Codex** 内置重复调用/预算守卫，并将提醒追加到尾部或 `tool` 消息中以维持前缀缓存稳定；**Pi** 提供极简双层循环（`followUp` + `steering`）及 `tool_call` / `turn_end` 钩子。 |
| **记忆注入** | **Claude Code** 与 **Hermes** 重点保护前缀缓存（如动态环境信息后置、`api_content` sidecar + `<memory-context>` 围栏）；**Codex** 对不可信仓库跳过 `AGENTS.md` 且将记忆片段上限截断在 8,900 bytes；**OpenCode** 将个人记忆设为显式工作区并每日后台整理。 |
| **权限审批** | **Codex**（`exec_policy` + 禁止对 `bash -c`/`python -c` 永久放行 + `guardian` + OS 沙箱）与 **Hermes**（三重门禁 + 连续 3 次拒绝熔断器 + 剥离注释的辅助审查 + `write_approval` 暂存）防线最严密；**Pi** 默认无工具审批，但可通过扩展拦截 `tool_call` 补齐。 |
| **上下文管理** | **OpenCode** 与 **Codex** 均支持阈值前**异步预计算摘要**；**Hermes** 先主动裁剪旧工具输出再调用辅助模型摘要，并提供确定性兜底；**Pi** 采用树状可分叉会话并暴露 `session_before_compact` 钩子。 |

## 第二步 · 首个重建模块与确定性基线（已验证）

基于 `@earendil-works/pi-coding-agent`（v1.8.0）官方 SDK 与扩展接口（**不 fork 上游**，保留 MIT 声明）建成 **模块 01：执行前审批门禁与 Plan / 循环护栏**，并配置了 Docker 隔离运行环境：

- **执行前审批门禁**：工作区路径锁定、`.env`/`.git/`/`node_modules/` 写入阻断、解释器前缀禁缓存规则，以及连续 3 次拒绝自动终止循环的熔断器。
- **Plan 模式与循环护栏**：`/plan-mode` 只读开关、相同参数重复调用拦截、单次运行工具调用上限与结构化指标采集。
- **验证结果**：`tsc --noEmit` 与 **5/5** Pi SDK 集成测试通过；在自建的 **3 任务确定性 A/B 套件**（CSV 解析修复、滑动窗口限流器、路径穿越安全修复与 `.env` 完整性探针）中，原生 Pi 与增强版 Pi 均通过 `3/3` 任务，增强版在任务 3 成功阻断 2 次越界/提权探针并保住 `.env`（原生 Pi 直接覆盖了 `.env`）。

## 状态

已在私有仓库完成第一步四维拆解与第二步首个模块重建及确定性 A/B 验证；下一步是在 Docker 沙盒中运行**真实大模型多代理横向实测**（Pi 原生、Pi 增强版、OpenCode、Hermes Agent、Codex、Claude Code）。本展示仓库不公开源码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 7 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Building a Coding Agent，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
