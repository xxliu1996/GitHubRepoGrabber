# GitHub 周报：AI / Agent（2026-11-29 – 2026-12-06）

本周 AI / Agent 赛道最鲜明的分水岭在于「Agent 能力封装与执行底座的工业化」：单纯的聊天套壳已经退场，涨星最猛的项目集中在多 Agent 编排调度（Orca）、可复用的 Agent Skills 标准（Superpowers、diagram-design、last30days-skill），以及把传统软件和网页变成 Agent 原生工具链的中间层（Firecrawl、CLI-Anything、AutoClip）。与此同时，本地优先的个人电脑操控 Agent（Nod）与面向 CI/CD 故障自愈的垂直运维 Agent（OpenSRE）也开始进入工程实用阶段。

---

## 1. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- ⭐ 本周 +14537 ｜ 总计 158519 ｜ TypeScript ｜ MIT
- 主页：https://orca.dev

Orca 是一款开源的 Agent IDE 与多 Bot 编排平台，面向重度使用 Claude Code、Codex、Grok 等编码代理的开发者和工程团队。它允许用户直接复用现有订阅和本地/远程算力，在 Slack、Linear、GitHub 或手机端派发任务并自动产出经过测试的 PR。与同类单一 CLI 工具相比，它的亮点在于支持在聊天界面与原生终端之间无缝切换上下文，并把多代理协作收拢到统一工作台。

---

## 2. [obra/superpowers](https://github.com/obra/superpowers)

> An agentic skills framework & software development methodology that works.

- ⭐ 本周 +5922 ｜ 总计 333395 ｜ Shell ｜ MIT

Superpowers 是一套面向编码 Agent 的软件工程方法论与可组合 Skills 框架，适配 Claude Code、Cursor、Codex、Gemini CLI、OpenCode 等主流代理宿主。它通过一套结构化的初始指令和子代理驱动开发流程，强制 Agent 按头脑风暴、规划、实现与验证的工程纪律工作。相比零散的提示词模板，它把整套 SDLC 最佳实践沉淀为跨平台可复用的技能包。

---

## 3. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

> Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

- ⭐ 本周 +5254 ｜ 总计 217290 ｜ TypeScript ｜ AGPL-3.0
- 主页：https://firecrawl.dev

Firecrawl 定位为面向 AI Agent 的网页与外部知识基础设施，支持单二进制本地运行（Firecrawl Local）、自托管和云端服务，并原生提供 MCP Server。它不仅能将任意网页转为干净的 Markdown 供 Agent 检索和交互，还通过 Alexandria 数据源接入公司财报、法庭记录与研究论文等结构化信息。相比传统爬虫框架，它以单一接口同时解决了 Agent 的网页读取、操作和权威数据源检索问题。

---

## 4. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

> Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop.

- ⭐ 本周 +4816 ｜ 总计 79605 ｜ HTML ｜ MIT
- 主页：https://diagramdesign.dev

diagram-design 是一个专为编码 Agent 打造的编辑级图表绘制技能，覆盖 54 种图表类型，适配 Claude Code、Cursor、Copilot 等主流工具。用户只需用自然语言描述需求，它就能生成单文件自包含的 HTML + SVG 图表，并支持从 Draw.io、Mermaid、Excalidraw 或 PlantUML 导入。与常见的粗糙 Mermaid 渲染相比，它强调克制的排版美学与品牌配色定制，直接产出可发布级的架构图与信息图。

---

## 5. [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)

> AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。

- ⭐ 本周 +4478 ｜ 总计 22394 ｜ Python ｜ MIT
- 主页：https://autoclip.tv/

AutoClip 是一款本地优先的开源 AI 视频切片桌面工具，定位为无订阅费的 OpusClip 替代品，面向播客主、课程创作者与短视频运营团队。它可将长视频或直播回放自动剪辑成适配多平台的短视频，一站式完成智能构图、字幕、封面和文案生成。新意在于内置了 AI 风格克隆、36 套模板库以及面向 AI Agent 的 MCP 接口，让视频剪辑链路也能被外部代理自动化编排。

---

## 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

> The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

- ⭐ 本周 +4425 ｜ 总计 81108 ｜ Python ｜ MIT

last30days-skill 是一款面向 AI 代理的实时社交舆情与热点调研技能，支持 Claude Code、Cursor、Codex、Gemini CLI 等 50 余种 Agent Skills 宿主。它能跨 Reddit、X、YouTube、TikTok、Hacker News 和 Polymarket 等 15+ 渠道抓取近 30 天讨论，并按点赞、浏览量和真金白银的预测市场信号综合排序。相比传统网页搜索引擎，它直接帮 Agent 提炼真实社区共识与近期风向，减少过时 SEO 内容干扰。

---

## 7. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

> "CLI-Anything: Making ALL Software Agent-Native" -- CLI-Hub: https://clianything.cc/

- ⭐ 本周 +3951 ｜ 总计 71310 ｜ Python ｜ Apache-2.0
- 主页：https://clianything.cc/

CLI-Anything 由香港大学数据智能实验室推出，目标是为现有各类桌面与专业软件自动构建 Agent 友好的 CLI 封装层，并提供配套的 CLI-Hub 社区市场。开发者安装对应 CLI 后，AI Agent 就能直接驱动软件产出 CAD 模型、3D 场景、图表或字幕等真实产物，而不必依赖脆弱的 GUI 点击。与纯视觉 Computer-Use 方案相比，它用确定性的命令行接口大幅提升了 Agent 操作复杂软件的可靠性。

---

## 8. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)

> 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours.

- ⭐ 本周 +3262 ｜ 总计 75687 ｜ Python ｜ Apache-2.0
- 主页：https://jingyaogong.github.io/minimind

MiniMind 是一个面向个人开发者与学习者的超轻量大模型从零训练项目，仅需普通单卡 GPU 和约两小时即可训练出 64M 参数的语言模型。它用纯原生 PyTorch 完整实现了从数据清洗、预训练、SFT、LoRA 到 DPO、PPO/GRPO、Tool Use 与 Agentic RL 的全链路代码，不依赖高层黑盒训练框架。近期还延伸出视觉、多模态 Omni 与扩散语言模型分支，是理解现代 LLM 与 Agent 训练细节的极简教学标杆。

---

## 9. [n8n-io/nod](https://github.com/n8n-io/nod)

> Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.

- ⭐ 本周 +2161 ｜ 总计 6921 ｜ TypeScript ｜ Apache-2.0
- 主页：https://nod.n8n.io/

Nod 是工作流自动化厂商 n8n 推出的开源本地个人 Agent，面向需要处理日常跨应用琐事的知识工作者。它运行在用户本机并支持自选模型，能串联 Gmail、Calendar、Slack、Notion 与真实网页，自动完成会前简报、催收发票、退订试用等任务。与其他全自动 Computer-Use 代理不同，它强调「先征得确认再执行」的审批机制，在自主干活与隐私安全之间找到了务实平衡。

---

## 10. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)

> The open-source agent for CI/CD reliability.

- ⭐ 本周 +1976 ｜ 总计 18253 ｜ Python ｜ Apache-2.0
- 主页：https://opensre.com

OpenSRE 是一款专注于 CI/CD 稳定性与故障自愈的开源命令行 Agent，面向 DevOps 与研发团队。当流水线失败时，它能自动读取失败日志、追踪根因并提交修复代码供工程师评审，同时支持自托管和接入自有大模型。相比仅停留在告警通知或静态日志分析的传统可观测性工具，它把故障排查到生成修复 PR 的闭环直接集成进终端工作流。
