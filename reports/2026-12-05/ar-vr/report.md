# GitHub 周报：AR / VR（2026-11-29 – 2026-12-06）

本周 AR / VR 赛道整体偏稳健迭代，没有出现现象级出圈爆款，但底层的「跨平台空间计算运行时」与「桌面级 VR 生态基础设施」非常活跃：Google 的 Three-Live 尝试把 AI 生成的 Three.js 代码即时编译到 Jetpack XR、visionOS 与 WebXR，而 PlayCanvas、model-viewer 持续夯实 WebGPU / 3DGS 与 Web AR 能力；PCVR 侧则由 ALVR、WayVR 和 REFramework 撑起无线串流、Linux 桌面叠加层与经典大作 VR 化的核心体验。

---

## 1. [google/three-live](https://github.com/google/three-live)

> AI-first Native 3D, CAD & spatial computing. Runtime and JIT compiler for Android (Filament & Jetpack XR), iOS/visionOS (RealityKit), and WebGL2/WebXR.

- 总计 566 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://google.github.io/three-live/

Three-Live 是一个面向 AI 原生 3D、CAD 与空间计算的端侧 JIT 编译器和运行时，服务于需要跨平台部署 XR 内容的开发者。它可以将实时生成的 Three.js 代码直接编译运行在 Android（Filament 与 Jetpack XR）、iOS/visionOS（RealityKit）以及 WebXR 之上。与传统的跨端桥接方案不同，它打通了大模型擅长的 Web 3D 代码生成与原生空间计算引擎之间的鸿沟。

---

## 2. [playcanvas/engine](https://github.com/playcanvas/engine)

> Open-source web graphics engine built on WebGPU and WebGL2

- 总计 17437 ⭐（本周增量未测得） ｜ JavaScript ｜ MIT
- 主页：https://playcanvas.com

PlayCanvas Engine 是基于 WebGPU 与 WebGL2 构建的开源 Web 图形引擎，面向希望在浏览器中交付高性能 3D 应用、游戏和 WebXR 体验的团队。它原生支持 glTF 管线与 3D Gaussian Splatting（3DGS），无需安装客户端即可跨桌面、移动和头显浏览器运行。相较重量级原生引擎，它在 WebGPU 渲染性能与 3DGS 空间场景加载方面走在前端生态前列。

---

## 3. [alvr-org/ALVR](https://github.com/alvr-org/ALVR)

> Stream VR games from your PC to your headset via Wi-Fi

- 总计 8162 ⭐（本周增量未测得） ｜ Rust ｜ MIT

ALVR 是一款用 Rust 编写的开源 PCVR 无线串流工具，面向希望脱离有线束缚、通过 Wi-Fi 在一体机头显上游玩 SteamVR 游戏的玩家与开发者。它提供 Windows 与 Linux 启动器，覆盖 Quest 系列乃至 Apple Vision Pro 等多种头显设备。相比厂商闭源串流方案，它支持深度自定义编解码参数、开源可控且对 Linux VR 生态尤为友好。

---

## 4. [google/model-viewer](https://github.com/google/model-viewer)

> Easily display interactive 3D models on the web and in AR!

- 总计 8375 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://modelviewer.dev

model-viewer 是 Google 维护的 Web Component 组件库，面向电商、教育及品牌官网前端开发者，用来以极低门槛在网页中嵌入可交互 3D 模型与一键 AR 预览。它基于 Three.js 封装，开箱支持 glTF/GLB、环境光照、后处理插件以及移动端 WebXR/原生 AR 唤起。相比手写底层 WebGL 与各平台 AR 适配代码，它用标准 HTML 标签即可完成跨端 3D 与 AR 展示。

---

## 5. [wayvr-org/wayvr](https://github.com/wayvr-org/wayvr)

> Your way to enjoy VR on Linux, incl. Frame. Run apps inside VR & access your Wayland/X11 screens from Monado/WiVRn/SteamVR.

- 总计 1528 ⭐（本周增量未测得） ｜ Rust ｜ GPL-3.0
- 主页：https://wayvr.org

WayVR（原 WlxOverlay-S）是一款基于 Rust 的轻量级 OpenXR/OpenVR 桌面叠加层工具，专为 Linux VR 用户打造。它支持在 Monado、WiVRn、SteamVR 及 Steam Frame 环境下直接查看并操作 Wayland/X11 桌面屏幕，甚至在 VR 中启动应用。与其他桌面投影工具相比，它主打极低性能开销与高可定制性，确保与大型 VR 游戏并行时不拖慢帧率。

---

## 6. [praydog/REFramework](https://github.com/praydog/REFramework)

> Mod loader, scripting platform, and VR support for all RE Engine games

- 总计 5811 ⭐（本周增量未测得） ｜ C++ ｜ MIT
- 主页：https://reframework.praydog.com/

REFramework 是面向 Capcom RE Engine 系列游戏（如《生化危机》《怪物猎人》等）的开源 Mod 加载器、Lua 脚本平台与 VR 适配框架。玩家只需将组件放入游戏目录，即可通过 SteamVR 或 OpenXR 以完整 VR 视角体验原本不支持 VR 的 3A 大作，同时兼容 Linux/Proton 环境。相比单一游戏补丁，它以通用引擎层注入实现了跨多款大作的持续 VR 化支持。
