# GitHub 周报：机器人（2026-11-29 – 2026-12-06）

本周机器人与具身智能赛道没有进入全局 Trending 榜的新晋黑马，但核心开源基础设施持续高强度演进：仿真与训练层正在向 GPU 原生加速和具身强化学习合拢，Newton（基于 NVIDIA Warp 与 MuJoCo Warp）、MuJoCo 与 RLinf 构成了从物理引擎到 VLA-RL 训练底座的完整拼图；硬件落地侧则由 openpilot 与开源 ROS2 扫地机器人 OOMWOO 分别代表了车端量产级自主系统与家用开源硬件的两种极客路径。

---

## 1. [commaai/openpilot](https://github.com/commaai/openpilot)

> openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

- 总计 64323 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://comma.ai/openpilot

openpilot 是 comma.ai 开源的机器人操作系统，目前主打为 300 余款在售车型升级高阶驾驶辅助系统，面向汽车极客与自动驾驶研究者。用户只需搭配 comma 硬件设备与对应车型线束，即可在真实道路上运行端到端驾驶模型与自定义分支代码。与封闭的车企智驾方案相比，它拥有全球最庞大的开源实车里程验证与活跃的社区适配生态。

---

## 2. [makerspet/oomwoo](https://github.com/makerspet/oomwoo)

> Open-source vacuum robot cleaner

- 总计 13327 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://oomwoo.com

OOMWOO 是一款可由个人 DIY 组装的开源家用扫地机器人项目，面向创客、ROS2 开发者和重视隐私的智能家居玩家。它结合树莓派、ESP32/Arduino、3D 打印机身与低成本 2D 激光雷达实现室内建图与自主导航，并可无缝接入 Home Assistant。相比强依赖云端服务器且难以维修的商业扫地机，它主打完全本地运行、无厂商锁定和高度可魔改。

---

## 3. [RLinf/RLinf](https://github.com/RLinf/RLinf)

> RLinf: Reinforcement Learning Infrastructure for Embodied and Agentic AI

- 总计 5790 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：rlinf.org

RLinf 是一套专为具身智能（Embodied AI）与 Agentic AI 设计的开源强化学习训练基础设施，面向 VLA-RL 及大规模策略学习研究者。它提供灵活可扩展的分布式 RL 训练框架与环境隔离方案，支持本地脚本及 Docker 镜像快速部署。与仅针对纯文本 LLM 后训练的 RL 框架不同，它针对视觉-语言-动作（VLA）与仿真环境交互做了专门架构优化。

---

## 4. [newton-physics/newton](https://github.com/newton-physics/newton)

> An open-source, GPU-accelerated physics simulation engine built upon NVIDIA Warp, specifically targeting roboticists and simulation researchers.

- 总计 6053 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://newton-physics.github.io/newton/stable/

Newton 是构建在 NVIDIA Warp 之上的开源 GPU 加速物理仿真引擎，专为机器人学者与仿真研究人员打造。它承接并扩展了原先的 `warp.sim` 模块，以 MuJoCo Warp 作为核心后端，并原生强调 GPU 并行计算与 OpenUSD 资产支持。相较传统 CPU 物理引擎，它为大规模机器人强化学习与可微物理仿真提供了更高吞吐的现代底座。

---

## 5. [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)

> Multi-Joint dynamics with Contact. A general purpose physics simulator.

- 总计 18744 ⭐（本周增量未测得） ｜ C++ ｜ Apache-2.0
- 主页：https://mujoco.org

MuJoCo（Multi-Joint dynamics with Contact）是 Google DeepMind 维护的通用多关节接触物理引擎，广泛服务于机器人控制、生物力学和强化学习研究团队。它以高性能 C API 和内置 XML 编译器预分配数据结构为核心，能够在保证接触动力学精度的同时提供极快仿真速度与交互式可视化。作为机器人学界事实标准的基准仿真器之一，其生态也正与 GPU 加速后端深度融合。

---

## 6. [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)

> Python sample codes and textbook for robotics algorithms.

- 总计 31029 ⭐（本周增量未测得） ｜ Python ｜ 自定义协议
- 主页：https://atsushisakai.github.io/PythonRobotics/

PythonRobotics 是机器人算法领域的经典开源代码库与配套在线教材，面向高校学生、自动驾驶入门者与机器人算法工程师。它用可读性极高的纯 Python 代码覆盖了定位（EKF、粒子滤波）、建图、SLAM、路径规划与运动控制等核心模块，并附带直观的动态可视化演示。相比庞大的工业级 C++ 框架，它剥离了工程复杂度，是理解与复现经典机器人算法的首选参考。
