# GitHub 周报：AI 智能眼镜（2026-11-29 – 2026-12-06）

智能眼镜开源生态仍处于早期爬坡期，本周整体动静不大，但方向极其聚焦——「打破大厂云端绑定、把眼镜控制权与 AI 模型选择权还给用户」。一方面，围绕 Ray-Ban / Oakley Meta 眼镜涌现出 Visor、Avenkin（OpenGlasses）等隐私优先的第三方客户端，支持离线端侧推理与自选大模型；另一方面，MentraOS、QuietFrame 与 Brilliant Labs Halo 官方固件则分别在跨品牌 OS、低成本开源硬件助盲和 Zephyr + Lua 可编程固件上持续推进。

---

## 1. [BasedHardware/omi](https://github.com/BasedHardware/omi)

> AI that sees your screen, listens to your conversations and tells you what to do

- 总计 14109 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://omi.me

Omi 是一套开源可穿戴 AI 助手平台，覆盖挂件、智能眼镜、手机与桌面端，面向希望构建「全天候第二大脑」的用户与开发者。它能实时捕获屏幕画面与日常对话，自动完成语音转写、摘要提炼、待办生成与上下文记忆检索。相比闭源可穿戴 AI 硬件，它开放了从端侧硬件到手机应用与后端的完整生态，方便开发者自定义插件和工作流。

---

## 2. [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS)

> MentraOS is the leading smart glasses OS. See live captions, stream your view, talk to AI, and capture photos hands-free on compatible glasses.

- 总计 2476 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://Mentraglass.com

MentraOS 是一款采用 Apache-2.0 协议的开源智能眼镜操作系统与开发框架，面向希望「一次编写、多款眼镜运行」的应用开发者。它统一封装了蓝牙配对、连接管理、音视频流传输和硬件访问，目前已官方支持 Mentra Live 与 Even Realities G2 等设备，开箱提供实时字幕、AI 对话与免提拍照等能力。相比各硬件厂商割裂的私有 SDK，它将智能眼镜应用开发周期从数月缩短到数天。

---

## 3. [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame)

> QuietFrame — open-source AI glasses that stay quiet until they're sure.

- 总计 725 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://dresdengman.github.io/QuietFrame/

QuietFrame 是一款面向低视力导航与日常记忆辅助的开源硬件 AI 眼镜原型及配套全天记录应用，整机硬件物料成本控制在 35 美元以内。它的核心设计原则是「不确定就保持沉默或坦承不确定，绝不胡乱猜测」，避免大模型幻觉在视觉辅助场景下误导用户。与动辄数百美元的商业智能眼镜相比，它结合 3D 打印开源硬件与高克制交互策略，为无障碍穿戴设备提供了可复现的研究范本。

---

## 4. [macedonga/visor](https://github.com/macedonga/visor)

> A de-metaified Meta Glasses client.

- 总计 277 ⭐（本周增量未测得） ｜ Kotlin ｜ AGPL-3.0
- 主页：https://visor.macedonga.com

Visor 是一款用于替代官方 Meta AI 应用的开源 Android 客户端，面向注重隐私的 Ray-Ban Meta、Oakley Meta 等 Meta 智能眼镜用户。它通过蓝牙与 Wi-Fi Direct 直接与眼镜底层协议通信，让照片留在本地手机、「Hey Meta」唤醒词接入用户自选的大模型，并支持第三方应用调用眼镜能力。相比强制绑定账号与云服务的官方 App，它实现了真正意义上的「去 Meta 化」掌控。

---

## 5. [straff2002/OpenGlasses](https://github.com/straff2002/OpenGlasses)

> Avenkin: a private AI assistant for iPhone, AirPods, Apple Watch and Ray-Ban/Oakley Meta glasses. Use any AI: Claude, Gemini, ChatGPT, Grok, Mistral, DeepSeek, Qwen, 500+ via OpenRouter, your own server, or fully on-device. Field Assist guides technicians step by step; My Manuals answers from your own manuals, with sources. TestFlight below.

- 总计 146 ⭐（本周增量未测得） ｜ Swift ｜ 自定义协议
- 主页：https://testflight.apple.com/join/1dcAytte

Avenkin（OpenGlasses）是一款面向苹果生态与 Ray-Ban/Oakley Meta 眼镜的隐私优先 AI 助手，兼容 iPhone、AirPods 与 Apple Watch。用户可自由切换 Claude、Gemini、ChatGPT、DeepSeek 等云端模型、自建服务或基于 MLX 的本地离线模型，并内置面向一线技术人员的分步指导（Field Assist）与本地手册问答功能。相比通用语音助手，它兼顾了完全离线隐私与垂直工业现场辅助场景。

---

## 6. [brilliantlabsAR/halo-firmware](https://github.com/brilliantlabsAR/halo-firmware)

> Firmware for Halo, Brilliant Labs' AI glasses — Zephyr RTOS on the Alif Balletto, with a Lua runtime for on-device apps and BLE OTA updates

- 总计 72 ⭐（本周增量未测得） ｜ C ｜ 自定义协议

halo-firmware 是 Brilliant Labs 为旗下 Halo AI 眼镜开源的官方固件，运行在 Alif Balletto B1（Cortex-M55 + Ethos-U55 NPU）芯片上的 Zephyr RTOS 之上。它内置 Lua 端侧应用运行时、带回声消除的语音管线与 MIPI-DSI 显示驱动，支持通过 BLE OTA 无线刷入自编译固件，并借助 MCUboot 提供启动失败自动回滚保护。相比绝大多数封闭固件的商业眼镜，它让普通开发者无需专用烧录器即可安全魔改底层固件。
