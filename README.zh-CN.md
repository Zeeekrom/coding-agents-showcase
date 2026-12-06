# T2 · 自己搭一个编程智能体

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**在开源底座上，一块一块重做**

## 想法

天天用编程智能体，它对我还是个黑箱。这项研究按两步推进：

1. **用与拆**：对比开源和商业编程及智能体工具（如 Claude Code、Codex、OpenCode、Pi、Hermes Agent 等）在任务规划、工具循环、记忆注入、权限边界、上下文压缩和网络访问控制上的差异，把小实验放进 [T1](https://github.com/Zeeekrom/ai-mini-lab/blob/main/README.zh-CN.md)，机制心得留在这里。
2. **重建与对照**：在一个开源底座上逐一重建核心部件——工具循环、上下文管理、计划模式、执行前审批、子智能体和编辑器接入——再用同一组固定编码任务与现有商业工具对照，记录完成率、人工介入点与权限拦阻效果。

**目的**：自己搭过一遍，才知道这类 AI 原生应用怎么设计，什么时候能信，怎么管住。

## 状态

已在私有仓库完成前期调研与六步重建路线梳理；逐模块重建与同题对照尚未开始，这里没有代码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 Building a Coding Agent，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
