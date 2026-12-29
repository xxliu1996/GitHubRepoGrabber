# GitHub 周报：AR / VR（2026-12-22 – 2026-12-29）

本周 AR / VR 赛道整体偏沉寂（无项目登上 GitHub 全局 Trending 榜），但从社区持续活跃的搜索候选来看，空间计算与 AI 编程工作流的交汇正在成为最明确的新变量。Google 的 Three-Live 与社区的 Unity-Skills 分别在 Web/原生跨端渲染和 Unity 编辑器两侧引入了 MCP 与 AI Skill 自动化；与此同时，WebGPU/3DGS 引擎（PlayCanvas）、跨平台无线串流（ALVR）以及原生 OpenXR 游戏重制（D2R VR）仍在稳步夯实底层内容与体验基础。

---

## 1. [google/three-live](https://github.com/google/three-live)

> Sandboxed Three.js for AI, mobile, and CAD: MCP tools, parametric domain kits, and on-device native compilation to Filament, RealityKit, GLB, and USDZ.

- 总计 663 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://google.github.io/three-live/

Google 开源的沙箱化 Three.js 运行与编译框架，面向 AI 3D 生成、空间计算及 CAD 开发者。它允许安全执行 AI 生成的 Three.js / React Three Fiber 代码并通过 MCP 工具校验编辑场景，最大的亮点在于能够直接将场景在端侧编译为 Android XR（Google Filament / Jetpack XR）、iOS/visionOS（Apple RealityKit / USDZ）以及 WebXR 原生资产，打通了 AI 代码生成到多端空间渲染的最后一公里。

---

## 2. [Besty0728/Unity-Skills](https://github.com/Besty0728/Unity-Skills)

> AI automation skills specifically designed for Unity

- 总计 2,016 ⭐（本周增量未测得） ｜ C# ｜ MIT
- 主页：https://www.micostar.cc

基于 REST API 的 AI 驱动 Unity 编辑器自动化引擎，面向 Unity 2022.3+ / Unity 6 的游戏及 VR/MR 开发者。它将编辑器场景操作封装为标准化的 Agent Skills，让 Claude Code、Cursor、Codex 等主流 AI 助手可以直接操控和搭建 Unity 场景，把传统手工拖拽和繁琐的编辑器脚本配置转化为可对话执行的自动化工作流。

---

## 3. [playcanvas/engine](https://github.com/playcanvas/engine)

> Open-source web graphics engine built on WebGPU and WebGL2

- 总计 17,641 ⭐（本周增量未测得） ｜ JavaScript ｜ MIT
- 主页：https://playcanvas.com

基于 WebGPU 与 WebGL2 构建的成熟开源 Web 图形引擎，面向需要在任意浏览器中交付高性能 3D 应用、交互式可视化和 WebXR 体验的开发者。相较于偏重底层的渲染库，PlayCanvas 提供了完整的游戏与实时渲染架构、TypeScript 类型声明及免构建 CDN 运行方式，并深度支持 3D Gaussian Splatting（3DGS）与 WebXR 标准。

---

## 4. [alvr-org/ALVR](https://github.com/alvr-org/ALVR)

> Stream VR games from your PC to your headset via Wi-Fi

- 总计 8,217 ⭐（本周增量未测得） ｜ Rust ｜ MIT

采用 Rust 重构维护的开源无线 PCVR 串流工具，面向希望将 PC 端 SteamVR 游戏通过局域网 Wi-Fi 串流到 Quest 等一体机头显的玩家与开发者。作为完全开源且同时支持 Windows 与 Linux 的方案，它绕开了闭源串流软件的生态限制，提供了细粒度的编解码与画质调优能力。

---

## 5. [google/model-viewer](https://github.com/google/model-viewer)

> Easily display interactive 3D models on the web and in AR! 

- 总计 8,492 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://modelviewer.dev

Google 维护的开源 Web Components 组件库，让前端与电商开发者能以极低门槛在网页中嵌入交互式 glTF/GLB 3D 模型并一键唤起移动端 AR 预览。仓库配套提供后处理插件、渲染保真度评测工具与在线场景编辑器，是轻量级 WebAR 展示场景下最省心的标准组件之一。

---

## 6. [natpoh/diablo2-vr-port](https://github.com/natpoh/diablo2-vr-port)

> D2R VR Authentic - Diablo II: Resurrected in a VR headset: first person with your body as the hero, third person, the game on your floor, and the classic view in 3D. Free mod (D2RLoader plugin).

- 总计 187 ⭐（本周增量未测得） ｜ C++ ｜ 自定义协议
- 主页：https://bodywalkvr.com/mods/d2r-vr

针对《暗黑破坏神 II：重制版》打造的免费开源 VR/MR Mod，面向热衷探索经典游戏立体化体验的 PCVR 玩家。除了经典俯视真 3D、第三人称跟随和房间地面沙盘混合现实视角外，它还实现了支持体感挥砍、投掷与拉弓的第一人称视角，并正在推进原生 OpenXR 手柄直连支持，展示了社区深度改造非原生 VR 游戏的工程潜力。
