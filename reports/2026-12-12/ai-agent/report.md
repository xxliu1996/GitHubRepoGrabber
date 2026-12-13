# GitHub 周报：AI / Agent（2026-12-06 – 2026-12-13）

本周 AI / Agent 生态的重心明显从“单次对话调用模型”转向“长期运行的 Agent 工程基础设施”：一边是 Orca、Context Mode、Hindsight 和 ICM Architect 围绕多 Agent 编排、上下文瘦身、可学习记忆与目录即架构重构开发工作流，另一边是 Strata、Locally Uncensored 与 Infisical 补齐本地消费级硬件推理与 Agent 密钥权限治理。同时，垂直场景的自治 Agent（如红队渗透 Decepticon、销售外联 Sellbird）正在直接接入开发者现有订阅与工具链，进入可审计的日常生产。

---

## 1. [stablyai/orca](https://github.com/stablyai/orca)

> Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime.

- ⭐ 本周 +19818 ｜ 总计 178001 ｜ TypeScript ｜ MIT
- 主页：https://orca.dev

Orca 是一款开源的 Agent IDE 与多机器人编排运行时，支持开发者用自己的 Claude Code、Codex、Grok 等订阅同时驱动多台本地或远程机器上的编码 Agent。面向希望把大任务拆解给并行工作区并随时在 Slack、手机端或桌面端介入审查的工程师与团队。与传统单会话 CLI 工具相比，它打通了聊天界面与原生终端的无损切换，并能直接把 PR 流程和独立工作区编排统一在一个面板里。

---

## 2. [Niko1221/Strata](https://github.com/Niko1221/Strata)

> Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware.

- ⭐ 本周 +9798 ｜ 总计 61709 ｜ C++ ｜ MIT

Strata 是一款主打零门槛一键安装的跨硬件本地大模型推理引擎，覆盖 Intel、AMD、Nvidia 和 Apple 芯片，支持 Windows、Linux 与 macOS。主要面向想在普通消费级显卡（最低 6GB 显存或 16GB 内存 Mac）上运行对话、编码与图像模型的个人开发者，且可直接对接主流编码工具。相较于需要手动配置量化与后端的推理框架，它提供按显存分档的预打包模型规格，显著降低了本地部署大参数模型的门槛。

---

## 3. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

> Hindsight: Agent Memory That Learns

- ⭐ 本周 +7402 ｜ 总计 72043 ｜ Python ｜ MIT
- 主页：https://hindsight.ai/oss

Hindsight 是一个面向长期运行智能体的开源记忆系统，核心目标是让 Agent 在持续交互中真正“学会经验”，而不仅仅是对历史聊天记录做检索召回。它面向构建复杂多轮或跨任务 AI 应用的开发者，提供 Python 和 TypeScript 客户端。与常规 RAG 或静态知识图谱方案相比，它专注解决长程记忆退化与经验沉淀问题，在长期记忆基准任务上表现突出。

---

## 4. [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

> Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one

- ⭐ 本周 +6557 ｜ 总计 11718 ｜ Python ｜ MIT

icm-architect 是一个遵循开放 Agent Skills（`SKILL.md`）规范的技能项目，能把任意业务流程或已有仓库重构为 ICM（可解释上下文方法论）工作区。它面向使用 Claude Code、Codex、Cursor、Gemini CLI 等工具的开发者与知识工作者。其创新之处在于用“编号目录表达执行顺序、层级目录划分上下文作用域、纯 Markdown 文件保存状态”替代复杂的多 Agent 编排代码，让人类打开文件夹即可直观查看系统当前状态。

---

## 5. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

> AI agents that work in your chats - 让 AI 在对话里干活 / Workflow、Agent、知识库编排、插件系统 / Bots for Discord / Slack / LINE / Telegram / WeChat(企业微信, 企微智能机器人, 公众号) / 飞书 / 钉钉 / QQ / WhatsApp / Matrix e.g. Integrated with ChatGPT(GPT), DeepSeek, Dify, n8n, Langflow, Coze, Claude, Gemini, GLM, Ollama, SiliconFlow, Kimi, openclaw / hermes agent, Multica

- ⭐ 本周 +4248 ｜ 总计 24010 ｜ Python ｜ Apache-2.0
- 主页：https://space.langbot.app/cloud

LangBot 是一款开源的多平台即时通讯 AI Agent 编排平台，可将大模型、知识库、工作流与插件直接接入微信/企微、飞书、钉钉、QQ、Slack、Discord 和 Telegram 等聊天场景。它适合需要社群运营、客服答疑或团队内部自动化协作的开发者与中小企业，支持自托管与云端使用。相比单一渠道的机器人脚本，它同时打通国内外主流 IM 与 Dify、n8n、DeepSeek、Claude 等上下游生态，部署链路更完整。

---

## 6. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)

> Autonomous Hacking Agent for Red Team

- ⭐ 本周 +3784 ｜ 总计 11309 ｜ Python ｜ Apache-2.0
- 主页：https://decepticon.red

Decepticon 是一款面向红队演练与渗透测试的开源自治安全 Agent，支持通过 Docker Compose 快速拉起本地 CLI 与自托管 Web 工作台。主要服务于授权安全测试人员与红队工程师，用于自动化信息收集、漏洞利用验证与攻击链路分析。与只会简单封装扫描器写报告的 AI 脚本不同，它将终端、浏览器、Ghidra 和 BloodHound 整合进同一工作区，让测试者能实时观察 Agent 操作专业安全工具的全过程，且正推进 Rust 重写。

---

## 7. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)

> The all-in-one local AI studio for your desktop: chat, image and video generation and a coding agent in one free, open source app. Windows and Linux. No Docker, no terminal, no cloud required.

- ⭐ 本周 +3177 ｜ 总计 8230 ｜ TypeScript ｜ AGPL-3.0
- 主页：https://locallyuncensored.com

Locally Uncensored 是一款集对话、文生图、视频生成与编码 Agent 于一体的开源桌面端本地 AI 工作室，支持 Windows 和 Linux。面向重视隐私、希望脱离云端且不想折腾 Docker、终端命令或配置文件的普通创作者与开发者。与拆分成多个 WebUI 的传统本地方案相比，它把多模态生成和编码助手收拢到一个开箱即用的客户端里，选好模型即可离线运行。

---

## 8. [mksglu/context-mode](https://github.com/mksglu/context-mode)

> Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI, Copilot CLI and 4 more agents. Zero telemetry.

- ⭐ 本周 +2655 ｜ 总计 38020 ｜ JavaScript ｜ 自定义协议
- 主页：https://contextmode.ai

Context Mode 是一款完全本地运行、零遥测的开源插件，通过沙箱执行与 SQLite FTS5 全文索引将冗长的工具输出隔离在上下文窗口之外，最高可减少 99% 的上下文占用。它适用于重度使用 Claude Code、Codex、OpenCode、Gemini CLI、Copilot CLI 等 11 款编码 Agent 的开发者。相比简单粗暴的截断或摘要，它让 Agent 按需检索精确片段，既保住了长会话的推理质量，又大幅压低了 Token 消耗。

---

## 9. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)

> Sellbird (formerly Harvey): the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles the replies.

- ⭐ 本周 +2334 ｜ 总计 10832 ｜ Python ｜ AGPL-3.0
- 主页：https://sellbird.ai

Sellbird（原名 Harvey）是一款运行在本地机器上的开源 B2B 销售外联自治 Agent，可直接复用用户的 Claude 或 ChatGPT 订阅。它面向独立开发者、初创团队和增长人员，自动完成目标企业检索、决策人定位、邮箱校验、个性化开发信撰写与回复跟进。与黑盒 SaaS 营销工具不同，它默认在发出前保留人工审批开关，并原生嵌入 Claude Code、Claude Desktop 和 Codex 对话中，方便随时追问过夜执行进展。

---

## 10. [Infisical/infisical](https://github.com/Infisical/infisical)

> Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

- ⭐ 本周 +2254 ｜ 总计 33905 ｜ TypeScript ｜ 自定义协议
- 主页：https://infisical.com

Infisical 是一款开源安全基础设施平台，统一管理应用密钥、证书、特权访问以及日益关键的 AI Agent 访问凭证。它面向需要跨开发、测试与生产环境落地密钥版本控制、自动轮换和防泄漏的工程与安全团队。相较于传统仅面向人类和微服务的 Vault 工具，它在保持低门槛开发者体验的同时，把 AI Agent 的细粒度凭据治理直接纳入了同一套安全控制平面。
