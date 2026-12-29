# GitHub 周报：AI 智能眼镜（2026-12-22 – 2026-12-29）

本周 AI 智能眼镜赛道虽然没有项目进入全站 Trending 榜，但社区内部呈现出非常鲜明的“去厂商锁定”与“本地隐私优先”趋势。针对 Ray-Ban Meta 等热门硬件，第三方开源客户端（Visor、OpenVision）正通过协议逆向与端侧 MLX 模型夺回数据与模型选择权；与此同时，跨品牌操作系统（MentraOS）、面向视障人群的低成本开源硬件（QuietFrame）、第一视角多模态记忆（LightMem-Omni）以及手机直连 AR 眼镜空间桌面（Pocket XR）共同勾勒出智能眼镜从“拍照蓝牙耳机”向“全天候个人计算终端”演进的完整拼图。

---

## 1. [Mentra-Community/MentraOS](https://github.com/Mentra-Community/MentraOS)

> MentraOS is the leading smart glasses OS. See live captions, stream your view, talk to AI, and capture photos hands-free on compatible glasses.

- 总计 2,517 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://Mentraglass.com

完全开源的跨硬件智能眼镜操作系统与应用开发平台，面向希望快速构建实时字幕、第一视角推流、对话式 AI 与免提拍照应用的开发者与企业。它统一封装了设备配对、连接管理、数据流传输和硬件访问层，目前官方重点支持 Mentra Live 与 Even Realities G2，让开发者能够“一次编写、跨品牌运行”，大幅压缩眼镜应用的研发周期。

---

## 2. [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame)

> QuietFrame — open-source AI glasses that stay quiet until they're sure.

- 总计 774 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://dresdengman.github.io/QuietFrame/

成本低于 35 美元的开源硬件 AI 眼镜及全天候记忆应用原型，面向视障辅助导航与日常信息回溯场景的研究者和创客。与动辄强行播报、容易产生幻觉的同类可穿戴助手不同，QuietFrame 将“不确定就保持沉默或坦诚未知”作为核心设计准则，在红绿灯、障碍物和斑马线识别中以低打扰、高可信的简短语音提示优先保障实用体验。

---

## 3. [macedonga/visor](https://github.com/macedonga/visor)

> A de-metaified Meta Glasses client for Android, iOS, Windows, macOS and Linux.

- 总计 396 ⭐（本周增量未测得） ｜ Kotlin ｜ AGPL-3.0
- 主页：https://visor.macedonga.com

专为 Ray-Ban Meta、Oakley Meta 等智能眼镜打造的“去 Meta 化”开源替代客户端，面向重视隐私与可控性的眼镜用户。它通过蓝牙与 Wi-Fi Direct 直接对接眼镜底层协议，让照片始终留在本地手机、语音唤醒可自由接入自选 AI 模型，还支持通过手机中继让 Windows、macOS 和 Linux 桌面电脑直接调用眼镜能力。

---

## 4. [rayl15/OpenVision](https://github.com/rayl15/OpenVision)

> Open-source iOS app connecting Meta Ray-Ban smart glasses to AI — 5 backends (on-device MLX models, Apple Intelligence, OpenAI, Gemini Live, OpenClaw), on-device neural voice, face recognition & live web search. Private and offline-capable.

- 总计 285 ⭐（本周增量未测得） ｜ Swift ｜ MIT

开源的 iOS 端 Meta Ray-Ban 智能眼镜 AI 伴侣应用，面向希望在苹果生态下解锁自定义模型与离线视觉问答的极客用户。它支持端侧 MLX 本地模型、Apple Intelligence、OpenAI、Gemini Live 与 OpenClaw 等多套云端及本地后端，结合端侧神经语音、人脸识别与 OpenClaw 工具链，可免提完成视觉理解、邮件发送与智能家居控制。

---

## 5. [zjunlp/LightMem-Omni](https://github.com/zjunlp/LightMem-Omni)

> [EMNLP 2026] LightMem-Ego: Your AI Memory for Everyday Life

- 总计 142 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://lightmem-ego.zjukg.cn/

浙江大学自然语言处理实验室（ZJUNLP）开源的可自托管多模态长期记忆框架，源自 EMNLP 2026 相关工作，面向智能眼镜、桌面 Agent 等具备连续视觉与听觉输入的设备。它突破了传统纯文本记忆或仅看当前画面的局限，可将持续的视频流、音频、屏幕行为与传感器上下文压缩整理为结构化、可检索的跨设备个人记忆库。

---

## 6. [pocket-xr/pocket-xr](https://github.com/pocket-xr/pocket-xr)

> Turn your Android phone and AR glasses into a spatial desktop. Built on XREAL Aura and One, community-tested on XREAL One Pro, 1S, Air 2 and VITURE Beast. Free and open source.

- 总计 102 ⭐（本周增量未测得） ｜ Kotlin ｜ GPL-3.0
- 主页：https://youtu.be/H8dBKm-I6zw

将 Android 手机与分体式 AR 眼镜瞬间变成多窗口空间桌面的免费开源应用，现已由社区适配多款 XREAL、VITURE 及实验性支持 RayNeo 眼镜。用户可将常用应用以可缩放、可弯曲的悬浮窗口布置在视野周围，配合头部追踪与手机触控板、空间指针或手势交互进行操控，无账号绑定与广告，在 Android XR 设备上还支持串流电脑屏幕与 PC VR。
