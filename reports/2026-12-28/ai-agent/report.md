# GitHub 周报：AI / Agent（2026-12-22 – 2026-12-29）

本周 AI Agent 赛道的核心主线非常清晰：编码 Agent 正从“单兵对话工具”全面演进为可编排、可接入外部世界的工程化基础设施。一方面，多 Agent 编排底座（Orca、Pi）与生产级代码审查（Open Code Review）把 Agent 推进了真实团队协作流；另一方面，围绕“让 Agent 看见互联网、接管微信、逆向无 API 网站、解析复杂文档乃至自主生成宣发视频与执行红队渗透”的外设生态正在爆发，Skill 化与 CLI/MCP 化成为连接主流编程助手的共同语言。

---

## 1. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- ⭐ 本周 +18,464 ｜ 总计 220,343 ｜ TypeScript ｜ MIT
- 主页：https://orca.dev

面向开发者与工程团队的开源多 Agent 编排环境（ADE），支持自带 Claude Code、Codex、Grok 等订阅并在桌面端、手机端及远程机器上统一调度机器人集群。它允许直接从 Slack、Linear 或 GitHub 派发修 Bug 任务，由主 Agent 拆解并在独立工作区并行拉起多个子 Agent，最终交付经过测试的 PR，并支持在聊天界面与原生终端之间无缝切换上下文。

---

## 2. [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)

> Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

- ⭐ 本周 +7,825 ｜ 总计 14,749 ｜ Python ｜ MIT
- 主页：https://reverseapi.dev

面向需要抓取或对接“无官方 API 网站”的开发者与自动化 Agent，能通过捕获人工或 Agent 浏览页面时的底层网络请求，自动逆向生成强类型的 API 客户端并验证可用性。与传统脆弱的浏览器模拟脚本相比，它直接落地为本地可复用的代码客户端，默认对模型隐藏已识别凭证，并可无缝集成进 Claude Code、Codex、Cursor 等主流编程助手。

---

## 3. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

> Cinematic launch films and motion design from code, directed by your coding agent.

- ⭐ 本周 +6,968 ｜ 总计 15,242 ｜ TypeScript ｜ MIT

专为编码 Agent 设计的动态视觉与产品发布视频制作技能包（Cinetic Studio），适合独立开发者和产品团队用自然语言简报快速产出发布短片、功能演示与解说视频。它通过代码驱动脚本撰写、图形动效、音乐卡点与导出检查，最新 3.1 版本支持文字内嵌动态画面、路径排字与语音对齐，交付成片的同时保留完整可二次修改的源码。

---

## 4. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- ⭐ 本周 +5,795 ｜ 总计 28,404 ｜ Python ｜ Apache-2.0
- 主页：https://decepticon.red

面向安全研究与红队演练人员的自主渗透测试 Agent，提供终端 CLI 与 Docker Compose 部署栈，基于 LangGraph 等代理工作流编排自动化漏洞探测与利用测试。相较于仅能简单调用扫描器并堆砌报告的传统工具，它致力于构建端到端的红队任务执行闭环，并正在推进核心引擎向 Rust 迁移以提升稳定性与执行效率。

---

## 5. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

> Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.

- ⭐ 本周 +5,726 ｜ 总计 128,762 ｜ Python ｜ MIT
- 主页：https://agent-reach.ai

为 AI Agent 提供全网多平台深度阅读与检索能力的开源 CLI 工具，覆盖小红书、B 站、YouTube、Reddit、Twitter 和 GitHub 等主流内容社区，零官方 API 费用即可本地接入 Claude Code、Cursor、Codex 等工具。它不只返回搜索标题，而是帮助 Agent 读取完整内容与字幕上下文，并同时提供免安装的云端接入方式以适配网页与移动端助手。

---

## 6. [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)

> "Vibe-Trading: Your Personal Trading Agent"

- ⭐ 本周 +3,228 ｜ 总计 44,632 ｜ Python ｜ MIT
- 主页：https://vibetrading.wiki/

香港大学数据科学实验室（HKUDS）推出的个人量化与算法交易多 Agent 框架，面向希望用自然语言驱动策略研究、历史回测与组合管理的开发者和量化爱好者。项目将回测引擎、模拟盘（Shadow Account）与 MCP/API 接口打包为一条命令即可赋予 Agent 的交易能力集，降低了传统量化系统在数据接入与多策略协同上的工程门槛。

---

## 7. [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

> Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows.

- ⭐ 本周 +2,587 ｜ 总计 88,410 ｜ Python ｜ 自定义协议
- 主页：https://opendatalab.github.io/MinerU/

面向 RAG 与 Agentic 工作流的高精度复杂文档解析引擎，可将 PDF、扫描件、图片及 Office 文档转化为结构化的 Markdown 与 JSON，完整提取文本、表格、公式与插图并保留页码区块溯源。最新 4.5 版本重点强化了超长页、超宽折页及歪斜透视拍摄件的自动校正能力，让非结构化真实文档更稳定地成为 Agent 的高质量输入源。

---

## 8. [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

> Secure, fast, efficient, battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines + LLM Agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

- ⭐ 本周 +2,562 ｜ 总计 62,274 ｜ Go ｜ Apache-2.0
- 主页：https://open-codereview.ai

脱胎于阿里巴巴内部大规模工程实践的开源 AI 代码审查 CLI，面向研发团队提供精确到代码行的缺陷检测与评审建议。其核心差异在于采用“确定性规则流水线 + 具备工具调用能力的 LLM Agent”混合架构，不仅内置空指针、线程安全与安全注入等多语言规则，还能让 Agent 主动检索仓库上下文与完整文件，避免仅看表面 Diff 造成的误报与漏报。

---

## 9. [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)

> Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端

- ⭐ 本周 +2,478 ｜ 总计 3,765 ｜ Rust ｜ MIT
- 主页：https://thisnick.github.io/agent-wechat/

使用 Rust 编写的开源微信客户端替代方案，支持桌面端、命令行、HTTP API 以及 OpenClaw 等 AI Agent 直接接入，面向需要在微信生态内做消息自动化与智能体集成的开发者。与依赖模拟点击、无障碍抓取或内存 Hook 的脆弱 RPA 方案不同，它直接以协议层方式通信且无需运行官方客户端，大幅提升了跨平台稳定性与自动化可靠性。

---

## 10. [earendil-works/pi](https://github.com/earendil-works/pi)

> AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI

- ⭐ 本周 +2,323 ｜ 总计 130,295 ｜ TypeScript ｜ MIT

一款极简且高度可扩展的 AI Agent 运行底座与编码助手 CLI，内置统一 LLM 接口、核心 Agent 循环、终端交互界面（TUI）与 TypeScript SDK，适合希望按自身工作流深度定制 Agent 的开发者。它刻意保持核心精简，将子代理、计划模式等能力交给扩展、Skill 与可复用的 npm/git 扩展包来实现，并支持交互式、JSON/RPC 自动化等多种集成形态。
