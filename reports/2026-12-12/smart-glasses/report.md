# GitHub 周报：AI 智能眼镜（2026-12-06 – 2026-12-13）

本周 AI 智能眼镜赛道虽属早期细分市场，但开源社区的“去封闭化”趋势已经十分鲜明：一方面，围绕 Meta Ray-Ban 与 RayNeo iO 的第三方开源客户端（Visor、OpenVision、OpenRayneo）正在绕开厂商云服务，把照片同步、语音唤醒和本机 MLX/多模型推理交还给用户；另一方面，从跨设备操作系统 MentraOS、35 美元开源助盲硬件 QuietFrame，到支持蓝牙 OTA 自编译的 Brilliant Labs Halo 官方固件，软件层与硬件层都在加速开放。

---

## 1. [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS)

> MentraOS is the leading smart glasses OS. See live captions, stream your view, talk to AI, and capture photos hands-free on compatible glasses.

- 总计 2489 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://Mentraglass.com

MentraOS 是一款采用 Apache-2.0 协议的开源智能眼镜操作系统，统一封装了蓝牙配对、连接管理、数据流传输与硬件调用，内置实时字幕、视角推流、AI 语音对话与免提拍照等能力。它面向希望“一次开发、多款眼镜运行”的应用开发者和企业团队，当前官方支持 Mentra Live 与 Even Realities G2。与各家厂商割裂的私有 SDK 相比，它大幅压缩了跨硬件适配周期，将原本数月的开发工作缩短至几天。

---

## 2. [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame)

> QuietFrame — open-source AI glasses that stay quiet until they're sure.

- 总计 833 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://dresdengman.github.io/QuietFrame/

QuietFrame 是一套总物料成本低于 35 美元的开源 3D 打印 AI 眼镜硬件与全天记忆辅助应用，专为低视力导航与日常回忆场景设计。它面向无障碍技术研究者、开源硬件创客及视障辅助社区，目前已有数十名真实用户参与试用与反馈。与动辄频繁播报或强行猜测结果的商业 AI 眼镜不同，它坚持“不确定就保持沉默或坦承不确定”的交互原则，避免在关键导航场景中产生误导性幻觉。

---

## 3. [macedonga/visor](https://github.com/macedonga/visor)

> A de-metaified Meta Glasses client.

- 总计 296 ⭐（本周增量未测得） ｜ Kotlin ｜ AGPL-3.0
- 主页：https://visor.macedonga.com

Visor 是一款用于替代官方 Meta AI 应用的开源 Android 客户端，直接通过蓝牙与 Wi-Fi Direct 对接 Ray-Ban Meta、Oakley Meta 等眼镜的原生协议。它面向注重隐私、不愿把拍摄素材和语音数据上传到 Meta 云端的智能眼镜用户。相比官方伴侣 App，它不仅提供 3D 眼镜状态与电量面板、自动本地导入相册，还允许将“Hey Meta”语音唤醒路由到用户自选的 AI 模型并向其他应用开放眼镜能力。

---

## 4. [rayl15/OpenVision](https://github.com/rayl15/OpenVision)

> Open-source iOS app connecting Meta Ray-Ban smart glasses to AI — 5 backends (on-device MLX models, Apple Intelligence, OpenAI, Gemini Live, OpenClaw), on-device neural voice, face recognition & live web search. Private and offline-capable.

- 总计 255 ⭐（本周增量未测得） ｜ Swift ｜ MIT

OpenVision 是一款开源 iOS 应用，可将 Meta Ray-Ban 智能眼镜接入 5 种 AI 后端（含端侧 MLX 模型、Apple Intelligence、OpenAI、Gemini Live 和 OpenClaw），支持实时翻译、免提烹饪指引、端侧神经语音与人脸识别。它面向想在 iPhone 上自由切换云端或完全离线模型的 Ray-Ban Meta 用户。与绑定单一云端厂商的默认体验不同，它把模型选择权和离线隐私能力完整下放到了手机本地。

---

## 5. [Tobi1chi/OpenRayneo](https://github.com/Tobi1chi/OpenRayneo)

> Unofficial macOS Bluetooth bridge for RayNeo iO glasses: local HTTP notifications and teleprompter control.

- 总计 133 ⭐（本周增量未测得） ｜ Swift ｜ Apache-2.0

OpenRayneo 是面向 RayNeo iO 智能眼镜的开源非官方伴侣与本机 Agent 接入层，覆盖 macOS 桥接端与 Android 随身端，且不依赖官方账号和云服务。它面向希望把眼镜接入桌面工作流或手机本机 Agent 的极客用户，支持虚拟麦克风路由、本机 HTTP 通知转发、提词器、实时字幕与全天本地声纹录音。相比原厂封闭客户端，它通过逆向 BLE/RFCOMM 协议与自研 CoreAudio 虚拟音频驱动，把眼镜彻底变成了可编程的个人外设。

---

## 6. [brilliantlabsAR/halo-firmware](https://github.com/brilliantlabsAR/halo-firmware)

> Firmware for Halo, Brilliant Labs' AI glasses — Zephyr RTOS on the Alif Balletto, with a Lua runtime for on-device apps and BLE OTA updates

- 总计 73 ⭐（本周增量未测得） ｜ C ｜ 自定义协议

Halo Firmware 是 Brilliant Labs 为旗下 Halo AI 眼镜开源的官方嵌入式固件，基于 Zephyr RTOS 运行在 Alif Balletto B1（Cortex-M55 + Ethos-U55 NPU）芯片上，内置 Lua 端侧应用运行时、回声消除语音管线与 MIPI-DSI 显示驱动。它面向嵌入式开发者与可穿戴硬件黑客。与大多数锁死 Bootloader 的消费级眼镜不同，它原生支持免线缆、免开发套件的蓝牙 OTA 自编译刷机，并通过 MCUboot 自动回滚机制保障玩家安全折腾底层固件。
