# T2 · 自己搭一个编程智能体

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**在开源底座上，一块一块重做**。**研究**：一个模块已重做并用脚本测过，还没有接真实模型的对照。

| | |
|---|---|
| **问题** | 我天天用编程智能体，它对我还是个黑箱：它怎么决定下一步、什么时候该停下来问我、什么事能放心交给它，我说不清。 |
| **我做了什么** | 先拆了 5 个智能体（Pi、OpenCode、Hermes Agent、Codex、Claude Code）的 4 个机制。再在开源的 Pi 上重做出第一个模块：危险动作执行前先审批，加计划模式和循环护栏。用的是 Pi 自己的 SDK 和扩展接口，没有 fork，保留 MIT 声明；另有一套 3 任务的测试。 |
| **关键取舍** | 用 Pi 自己的 SDK 和扩展接口加东西，不 fork，也不从零写一个智能体：Pi 够小，能一块一块重做，上游更新也不用自己合并。先跑一轮不花钱的脚本对照，再接真实模型。 |
| **结果** | 类型检查通过，5 条集成测试全过。3 任务的 A/B 对照里，原生 Pi 和加了模块的 Pi 都通过 3/3；有越界动作的那道任务里，加了模块的拦下 2 次，受保护的 `.env` 完好，原生 Pi 把它覆盖了。到目前花费 0 美元。 |
| **我做的，AI 做的** | 代码、拆解笔记和测试套件由 AI 编程智能体（Antigravity、Claude Code）写；两步走的计划和规则由我定，我选了「同一组任务、和原生 Pi 对照」的检查方式，每次接受或拒绝也由我定。 |
| **出过的问题和局限** | 这组 A/B 由一份写死的脚本驱动，不是真实模型，所以只能证明模块拦得住该拦的、正常的活照样做完，说明不了真实模型被拦下后会怎么反应。局限：接真实模型的对照实测到现在是 0 次。 |
| **用了什么** | Pi · TypeScript · Node 自带测试框架 · Antigravity · Claude Code |

> [!IMPORTANT]
> **受邀资料室：这个项目的完整介绍。** 有本页没放的设计说明、结构图、数据和关键代码。第一次来请先申请，获批的邮箱才收得到登录验证码。
>
> [![申请查看](https://img.shields.io/badge/%E7%94%B3%E8%AF%B7%E6%9F%A5%E7%9C%8B-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已获批准？登录 →](https://img.shields.io/badge/%E5%B7%B2%E8%8E%B7%E6%89%B9%E5%87%86%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t2/)

## 想法

天天用编程智能体，它对我还是个黑箱。这项研究按两步推进：

1. **用与拆**：对比开源和商业编程及智能体工具（Claude Code、Codex、OpenCode、Pi、Hermes Agent）在任务规划、工具循环、记忆注入、权限边界、上下文压缩和网络访问控制上的差异，把小实验放进 [T1](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md)，机制心得留在这里。
2. **重建与对照**：在一个开源底座（Pi）上逐一重建核心部件，再用同一组固定编码任务与现有商业工具对照，记录完成率、人工介入点与权限拦阻效果。

**目的**：自己搭过一遍，才知道这类 AI 原生应用怎么设计，什么时候能信，怎么管住。

## 第一步 · 四维机制拆解（已完成）

直读 4 个开源底座（**Pi**、**OpenCode**、**Hermes Agent**、**Codex**）源码并结合 **Claude Code** CLI 与官方文档，围绕工具循环、记忆注入、权限审批、上下文管理四个核心机制完成横向拆解。

## 第二步 · 首个重建模块与确定性基线（已验证）

基于 Pi 官方 SDK 与扩展接口（**不 fork 上游**，保留 MIT 声明）建成 **模块 01：执行前审批门禁与 Plan / 循环护栏**：

- **验证结果**：`tsc --noEmit` 与 **5/5** Pi SDK 集成测试通过；在自建的 **3 任务确定性 A/B 套件**中，原生 Pi 与增强版 Pi 均通过 `3/3` 任务，增强版在任务 3 成功阻断 2 次越界/提权探针并保住 `.env`（原生 Pi 直接覆盖了 `.env`）。

## 状态

已在私有仓库完成第一步四维拆解与第二步首个模块重建及确定性 A/B 验证；下一步是和现有工具做**真实大模型横向实测**。本展示仓库不公开源码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

拆解笔记和测试细节可约看；你要是碰到过同样的问题，也很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 13 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Building a Coding Agent，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
