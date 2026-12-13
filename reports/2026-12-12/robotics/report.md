# GitHub 周报：机器人（2026-12-06 – 2026-12-13）

本周机器人开源生态的焦点集中在“具身智能训练闭环”与“软硬件基础设施解耦”两条脉络：在算法与数据层，RLinf 与 RoboKit 分别向大规模强化学习/VLA 基础设施和千级并行仿真求解发力，Rerun 则用 Rust 列式存储打通了多模态传感器日志到训练流的最后一公里；在整机与底层引擎层，MuJoCo 和 openpilot 持续巩固仿真与车端机器人 OS 的行业基准，而全开源可 3D 打印的扫地机器人 OOMWOO 也展现出社区自研家用硬件的强劲号召力。

---

## 1. [makerspet/oomwoo](https://github.com/makerspet/oomwoo)

> Open-source vacuum robot cleaner

- 总计 13372 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://oomwoo.com

OOMWOO 是一个主打完全本地化、无云端绑定的开源 DIY 家用扫地机器人项目，整合了树莓派、ESP32/Arduino、低成本 2D 激光雷达、3D 打印结构件以及 ROS 2 与 Home Assistant。它面向机器人爱好者、创客和关注家庭隐私的极客，目前可先在仿真环境中运行，实机 BOM 验证也在公开推进中。相比依赖封闭云服务与高价耗材的商业扫地机，它从硬件图纸到 SLAM 导航固件全面开放，让家用机器人真正可维修、可二次开发。

---

## 2. [RLinf/RLinf](https://github.com/RLinf/RLinf)

> RLinf: Reinforcement Learning Infrastructure for Embodied and Agentic AI

- 总计 5826 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://rlinf.org

RLinf 是专为具身智能与 Agentic AI 设计的开源强化学习训练基础设施，支持 VLA-RL 等多种前沿训练范式与预构建 Docker/CLI 环境管理。它面向需要规模化训练机器人策略模型或智能体决策系统的研究团队与算法工程师。相较于零散拼凑仿真器与分布式训练脚本的传统做法，它通过轻量化 `rlinf-cli` 统一隔离多套依赖栈并内置标准训练配方，显著降低了单卡验证到多机扩展的工程摩擦。

---

## 3. [rerun-io/rerun](https://github.com/rerun-io/rerun)

> The interface to robotics data.   Rerun SDK is an open-source toolkit for robotics data, from collection to training and deployment. It includes the Rerun Viewer and Rerun DB local to inspect and query your data.

- 总计 11989 ⭐（本周增量未测得） ｜ Rust ｜ Apache-2.0
- 主页：https://rerun.com

Rerun 是一套用 Rust 构建的开源机器人多模态数据基础设施，涵盖 Python/Rust/C++ SDK、实时同步可视化 Viewer 与本地列式数据库，支持直接读取 MCAP、LeRobot、仿真与人机数采日志。它面向每天需要调试图像、点云、关节状态与时序数据的具身智能及机器人工程团队。与只管画图的传统可视化工具不同，它基于面向多采样率物理数据的列块存储，同一份数据既能交互式回放、也能用 SQL/DataFrame 查询并直接流式送入模型训练。

---

## 4. [openrobokit/robokit](https://github.com/openrobokit/robokit)

> A high-performance, general-purpose toolkit for versatile robotic tasks.

- 总计 498 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://openrobokit.com/robokit/

RoboKit 是一款高性能通用机器人任务工具包，覆盖逆运动学、模型预测控制（MPC）、运动规划、强化学习与机器人仿真，支持从单机任务平滑扩展到数千台机器人并行求解。它面向从事灵巧手操作、人形机器人搬运攀爬、四足复杂地形行走和机械臂装配的研究者与控制工程师。相比将传统最优控制与强化学习割裂开来的工具库，它在同一高性能仿真框架下同时跑通了灵巧手转笔、G1 搬箱和 Franka 装配等多样化基准任务。

---

## 5. [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)

> Multi-Joint dynamics with Contact. A general purpose physics simulator.

- 总计 18946 ⭐（本周增量未测得） ｜ C++ ｜ Apache-2.0
- 主页：https://mujoco.org

MuJoCo 是由 Google DeepMind 维护的通用多关节接触动力学物理引擎，提供底层高性能 C API、Python 绑定、Unity 插件以及原生桌面与浏览器可视化。它长期服务于机器人控制、具身智能强化学习、生物力学与动画仿真领域的研究者和开发者。凭借内置 XML 编译器预分配底层数据结构与精确的接触力学求解，它在速度与物理保真度之间取得了极佳平衡，仍是众多机器人算法的事实标准底座。

---

## 6. [commaai/openpilot](https://github.com/commaai/openpilot)

> openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

- 总计 64390 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://comma.ai/openpilot

openpilot 是由 comma.ai 开源的机器人操作系统，目前已在超过 325 款量产车型上落地为端到端高级驾驶辅助系统（ADAS）。它面向希望给现有车辆升级开源辅助驾驶体验的车主，以及研究真实道路大规模机器人感知与控制的开发者。与仅停留在仿真或封闭车企内部的自动驾驶方案相比，它以相对低廉的专用硬件（comma four）加线束形态，在真实世界积累了最活跃的开源量产车端实践。
