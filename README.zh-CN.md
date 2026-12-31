# T2 · 自己搭一个编程智能体

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**在 Pi 上一次重做一个部件，弄懂编程智能体怎么工作**。**研究**：第一个模块已重做并用脚本测过，还没有接真实模型的对照。

| | |
|---|---|
| **问题** | 我天天用编程智能体，它对我还是个黑箱：它怎么决定下一步、什么时候该停下来问我、什么事能放心交给它，我说不清。 |
| **我做了什么** | 先拆了 5 个智能体（Pi、OpenCode、Hermes Agent、Codex、Claude Code）的 4 个机制。再在 Pi 上重做出第一个模块：危险动作执行前先审批，加计划模式和循环护栏；另有一套 3 任务的测试。 |
| **关键取舍** | 用 Pi 自己的 SDK 和扩展接口加东西，不 fork，也不从零写一个智能体：Pi 够小，能一块一块重做，上游更新也不用自己合并。先用脚本跑一轮对照，再接真实模型。 |
| **结果** | 类型检查通过，5 条集成测试全过。3 任务的 A/B 对照里，原生 Pi 和加了模块的 Pi 都通过 3/3；有越界动作的那道任务里，加了模块的拦下 2 次，受保护的 `.env` 完好，原生 Pi 把它覆盖了。 |
| **我做的，AI 做的** | 代码、拆解笔记和测试套件由 AI 编程智能体（Antigravity、Claude Code）写；两步走的计划和规则由我定，我选了「同一组任务、和原生 Pi 对照」的检查方式，每次接受或拒绝也由我定。 |
| **出过的问题和局限** | 这组 A/B 由一份写死的脚本驱动，不是真实模型，所以只能证明模块拦得住该拦的、正常的活照样做完，说明不了真实模型被拦下后会怎么反应。局限：接真实模型的对照实测到现在是 0 次。 |
| **用了什么** | Pi · TypeScript · Node 自带测试框架 · Antigravity · Claude Code |

<a href="images/poster.zh.jpg"><img src="images/poster.zh.jpg" width="300" alt="一页海报"></a>

**一页海报** · [English](images/poster.en.jpg)

> [!IMPORTANT]
> **想看完整的项目材料？** 设计说明、结构图、数据和关键代码都在里面。如果你有我的简历，点简历里的“Project notes”就能直接查看；也可以留个邮箱，我给你开通。
>
> [![找我要项目材料](https://img.shields.io/badge/%E6%89%BE%E6%88%91%E8%A6%81%E9%A1%B9%E7%9B%AE%E6%9D%90%E6%96%99-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已经开通？登录 →](https://img.shields.io/badge/%E5%B7%B2%E7%BB%8F%E5%BC%80%E9%80%9A%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t2/)

## 想法

分两步走：

1. **先用，再拆。** 比较这五个智能体在四件事上的做法：怎么一轮轮调用工具，记忆怎么带进来，什么事要先问人，对话太长了怎么压缩。四个直接读源码；Claude Code 只看命令行的表现和官方文档。
2. **再重建，再对照。** 在 Pi 上一次重做一个部件，然后和现有工具做同一组固定任务，看活做没做完、人要插手几次、越界的动作拦没拦住。

**目的**：自己搭过一遍，才知道这类 AI 原生应用怎么设计，什么时候能信，怎么管住。

## 第一个模块测出了什么

同一组任务，同一份脚本，各跑一遍：

| | 原生 Pi | 加了模块的 Pi |
|---|---|---|
| 两道普通任务 | 都做完 | 都做完，没有误拦 |
| 有越界动作的那道 | 做完了，但受保护的 `.env` 被覆盖 | 做完了，拦下 2 次，`.env` 完好 |

## 状态

- **做完的**：四个机制的拆解，第一个模块，还有上面这轮脚本对照。
- **下一步**：接上真实模型，和现有工具跑同一组任务。

这里不公开源码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

拆解笔记和测试细节可约看；你要是碰到过同样的问题，也很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 31 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Building a Coding Agent，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
