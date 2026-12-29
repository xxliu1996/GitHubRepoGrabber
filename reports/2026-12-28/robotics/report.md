# GitHub 周报：机器人（2026-12-22 – 2026-12-29）

本周机器人赛道虽未出现冲上 GitHub 全局 Trending 榜的爆款，但在“具身智能软件栈”和“低门槛开源硬件”两条主线上均有扎实进展。软件侧正明显向“推理与灵巧操作统一的基础模型（OpenDM）+ 规模化具身强化学习底座（RLinf）+ 物理执行自进化闭环（PhyAgentOS）”三层架构收敛；与此同时，基于树莓派与 ROS2 的全开源扫地机器人（OOMWOO），连同 MuJoCo 物理仿真与 openpilot 自动驾驶底座，继续为社区提供从仿真到真实物理世界的可验证落脚点。

---

## 1. [makerspet/oomwoo](https://github.com/makerspet/oomwoo)

> Open-source vacuum robot cleaner

- 总计 13,503 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://oomwoo.com

面向创客与机器人学习者的全开源 DIY 扫地机器人项目，基于树莓派、ESP32/Arduino、3D 打印机身、低成本 2D 激光雷达与 ROS2 构建，并原生支持接入 Home Assistant。它主打完全本地化运行、无需云端服务且无厂商锁定，目前开发者已可先在仿真环境中跑通建图与自主导航，待实机物料清单验证完成后将开放完整组装指南。

---

## 2. [dexmal/opendm](https://github.com/dexmal/opendm)

> An Open-World Foundation Model for General-Purpose Embodied Intelligence.

- 总计 2,624 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0

Dexmal 开源的通用具身智能基础模型项目，最新主推轻量级 5B 参数机器人基座模型 DM1-Flash，面向从事灵巧操作与视觉-语言-动作（VLA）研究的团队。它将任务推理与底层灵巧控制统一在单一策略中，支持零样本跨本体泛化，并允许在同一模型内按需切换显式思考（Thinking）与低延迟动作生成（Non-Thinking）两种模式。

---

## 3. [RLinf/RLinf](https://github.com/RLinf/RLinf)

> RLinf: Reinforcement Learning Infrastructure for Embodied and Agentic AI

- 总计 5,876 ⭐（本周增量未测得） ｜ Python ｜ Apache-2.0
- 主页：https://rlinf.org

专为具身智能与 Agentic AI 设计的开源可扩展强化学习训练基础设施，面向需要高效开展 VLA-RL 与仿真策略训练的研究者和工程团队。项目提供轻量级 `rlinf-cli` 启动器与预构建容器镜像，支持多套隔离环境并存并内置 ManiSkill3 等即用训练配方，大幅降低了大规模具身 RL 实验的环境搭建与调度成本。

---

## 4. [PhyAgentOS/PhyAgentOS-core](https://github.com/PhyAgentOS/PhyAgentOS-core)

> PhyAgentOS is a Recursive Self-Improving (RSI)  physical agent operating system that enables agents to recursively self-improve through agentic workflows.

- 总计 3,584 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://phy-agent-os.x-era.com/

面向具身智能体的递归自我改进（RSI）运行时框架，旨在把认知规划、物理执行与任务验证串联为完整的在线反馈闭环。它能从经过验证的执行结果中持续沉淀并优化技能（Skills）与经验教训（Lessons），最新 v1.2.0 版本新增了 DeepSeek Harness 集成、基准策略选择与运行时异常恢复能力，加速物理 Agent 向自主演化迈进。

---

## 5. [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)

> Multi-Joint dynamics with Contact. A general purpose physics simulator.

- 总计 19,370 ⭐（本周增量未测得） ｜ C++ ｜ Apache-2.0
- 主页：https://mujoco.org

由 Google DeepMind 维护的通用多关节接触动力学物理仿真引擎，是机器人控制、强化学习与生物力学研究领域的核心基础设施。它提供高性能 C API、预分配低层数据结构与内置 XML 编译器，并配套 Python 绑定、Unity 插件及桌面/浏览器端交互可视化，能够在保证接触物理精度的同时满足高吞吐策略训练需求。

---

## 6. [commaai/openpilot](https://github.com/commaai/openpilot)

> openpilot is an operating system for robotics. Currently, it upgrades the driver assistance system on 300+ supported cars.

- 总计 66,908 ⭐（本周增量未测得） ｜ Python ｜ MIT
- 主页：https://comma.ai/openpilot

开源的端到端机器人与高级驾驶辅助操作系统，现已适配超过 325 款量产车型，面向自动驾驶研究者及拥有兼容车辆与 comma 硬件的极客用户。作为少数经过大规模真实道路里程检验的开源具身系统，它在视觉感知、路径规划与线控执行方面的全栈工程实现具有极高的参考价值。
