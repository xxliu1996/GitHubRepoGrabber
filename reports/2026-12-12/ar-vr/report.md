# GitHub 周报：AR / VR（2026-12-06 – 2026-12-13）

本周 AR / VR 赛道呈现出两条非常清晰的工程主线：一是空间计算开发全面向“AI 生成 + 跨端原生编译”靠拢，Google 接连推进的 Three-Live 与 XR Blocks 正在把 WebXR、MCP 代理编排与 visionOS/Android XR 原生渲染打通；二是围绕 Valve Steam Frame 与 Linux 开源 XR 栈的社区工具爆发，WayVR、FramePort 与 ALVR、REFramework 共同补齐了串流、桌面叠层和游戏兼容层。整体来看，硬件新平台的出现正在迅速拉动底层中间件与跨平台工具链的活跃度。

---

## 1. [google/three-live](https://github.com/google/three-live)

> Sandboxed Three.js for AI, mobile, and CAD: MCP tools, parametric domain kits, and on-device native compilation to Filament, RealityKit, GLB, and USDZ.

- 总计 602 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://google.github.io/three-live/

Three-Live 是 Google 推出的沙箱化 Three.js 运行与编译框架，既能在 Web 端安全执行不可信或 AI 生成的 3D 场景，也能通过 MCP 工具进行场景验证与参数化编辑。它面向需要把 3D/CAD 内容同时交付到 WebXR、Android XR（Google Filament / Jetpack XR）和 iOS/visionOS（Apple RealityKit / USDZ）的空间计算开发者。相比传统只停留在浏览器里的 WebGL 方案，它把 AI 辅助建模与端侧原生格式编译串成了一条统一流水线。

---

## 2. [google/xrblocks](https://github.com/google/xrblocks)

> XR Blocks is a lightweight WebXR + AI library for rapidly prototyping advanced AI + XR experiences.

- 总计 541 ⭐（本周增量未测得） ｜ TypeScript ｜ Apache-2.0
- 主页：https://xrblocks.github.io

XR Blocks 是 Google 基于 Three.js 构建的轻量级 WebXR + AI 原型开发库，重点面向 Android XR（如 Galaxy XR、XREAL Aura）和现代 Chrome 浏览器。它主要服务于希望快速验证多模态 AI 与空间交互结合创意的研究者和前端/XR 开发者，并内置桌面端模拟器以降低硬件门槛。与偏重游戏引擎的重型 XR SDK 相比，它原生融入 Gemini、LiteRT 等 AI 能力，让空间交互原型可以像写 Web 应用一样迅速迭代。

---

## 3. [alvr-org/ALVR](https://github.com/alvr-org/ALVR)

> Stream VR games from your PC to your headset via Wi-Fi

- 总计 8185 ⭐（本周增量未测得） ｜ Rust ｜ MIT

ALVR（Air Light VR）是一款用 Rust 编写的开源 PCVR 无线串流工具，可将 Windows 或 Linux 电脑上的 SteamVR 游戏通过 Wi-Fi 串流到独立头显。它面向拥有 Apple Vision Pro、Meta Quest 全系列、Pico 或 Play For Dream 等头显的 PCVR 玩家与开发者。相较于商业闭源串流软件，它完全开源且跨平台，对自定义编码参数和 Linux VR 生态的支持尤为突出。

---

## 4. [wayvr-org/wayvr](https://github.com/wayvr-org/wayvr)

> Your way to enjoy VR on Linux, incl. Frame. Run apps inside VR & access your Wayland/X11 screens from Monado/WiVRn/SteamVR.

- 总计 1542 ⭐（本周增量未测得） ｜ Rust ｜ GPL-3.0
- 主页：https://wayvr.org

WayVR（原名 WlxOverlay-S）是一款轻量级的 OpenXR/OpenVR 桌面叠层工具，让用户在 VR 环境中直接操作 Wayland/X11 桌面屏幕并启动应用。它面向使用 Monado、WiVRn、SteamVR 以及 Steam Frame 的 Linux VR 用户。与同类高开销叠层方案相比，它用 Rust 实现极简高效渲染，在保证高度可定制的同时尽量不抢占 VR 游戏的帧率预算。

---

## 5. [spoopyghosty0/frameport](https://github.com/spoopyghosty0/frameport)

> Port games to work with the Steam Frame

- 总计 320 ⭐（本周增量未测得） ｜ Python ｜ GPL-3.0
- 主页：https://frameport.app/

FramePort 是一款面向 Valve Steam Frame 头显的开源游戏移植与兼容辅助工具，可帮助用户把合法获取的 Quest 游戏、Android 应用、Linux 应用及 PCVR 游戏打补丁、上传并配齐封面导入 Steam 库。它主要服务于希望在新平台早期扩展可用软件库的 Steam Frame 玩家与极客社区。与零散的手动侧载脚本相比，它把环境初始化、开源兼容层拉取与补丁流程打包成了自动化工作流。

---

## 6. [praydog/REFramework](https://github.com/praydog/REFramework)

> Mod loader, scripting platform, and VR support for all RE Engine games

- 总计 5839 ⭐（本周增量未测得） ｜ C++ ｜ MIT
- 主页：https://reframework.praydog.com/

REFramework 是面向 Capcom RE 引擎系列游戏（涵盖《生化危机》多代与《怪物猎人》等）的开源 Mod 加载器、Lua 脚本平台与原生 VR 适配框架。它面向希望在 PCVR（支持 SteamVR、OpenXR 以及 Linux/Proton）中体验 3A 大作的玩家，以及编写游戏扩展插件的 Mod 开发者。相比单一游戏的临时 VR 补丁，它以通用引擎层框架的形式同时覆盖 DX11/DX12 和多款大作，长期处于 PCVR 社区基础设施位置。
