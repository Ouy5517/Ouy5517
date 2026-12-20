<div align="center">

# Ouy5517

**Humanoid Robot RL Locomotion · Whole-Body Motion Imitation · Sim-to-Real Deployment**

[![Institution](https://img.shields.io/badge/Shanghai_University_of_Sport-Double_First--Class-1e3a5f?style=flat-square)](https://github.com/Ouy5517)
[![Focus](https://img.shields.io/badge/Focus-Embodied_AI_%26_Humanoid_RL-0f766e?style=flat-square)](https://github.com/Ouy5517)
[![Blog](https://img.shields.io/badge/Blog-ouy5517.github.io-2563eb?style=flat-square)](https://ouy5517.github.io)
[![Email](https://img.shields.io/badge/Email-2081992898%40qq.com-374151?style=flat-square)](mailto:2081992898@qq.com)

</div>

Undergraduate junior in **Data Science & Big Data Technology** at **Shanghai University of Sport** (Double First-Class), focusing on **full-stack reinforcement learning locomotion, whole-body motion imitation (AMP / World Model / BeyondMimic), Sim2Sim/Sim2Real deployment, and hierarchical multi-agent tactical control** on **Booster T1 (23-DoF) / T2 (31-DoF)** humanoids.

> **Repository Visibility Note**：Ongoing humanoid RL training pipelines and robotics research codebases are currently kept private. System architectures, verified benchmarks, and simulation/deployment demos are highlighted below.

---

## Visual Showcase | 仿真与运控成果展示

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/t2-morphmimic-sim2sim.gif" alt="Booster T2 MorphMimic Sim2Sim" width="100%" /><br/>
      <sub><b>Booster T2 世界模型动作模仿（MorphMimic Sim2Sim, 20 ms）</b><br/>37 条动捕平均回报 0.95 / 中位 0.97 · 水平漂移 0.06 m</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/t1-getup-rl.gif" alt="Booster T1 Omnidirectional RL Get-Up" width="100%" /><br/>
      <sub><b>Booster T1 四方向全向 RL 起身（HoST 课程 + Anchor 防遗忘）</b><br/>MJLab 四朝向 4095/4096 (99.976%) 成功 · 接入 7v7 恢复状态机</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/t1-dancedb-retargeting.gif" alt="DanceDB to Booster T1 Trio Retargeting" width="100%" /><br/>
      <sub><b>DanceDB → Booster T1 微分 IK 重定向（三机同台 50 Hz）</b><br/>Mink IK + 0.027 m 踝-鞋底防穿模补偿 · 2.1 万+ 帧标准化轨迹</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/soccer_tactics_ui.png" alt="Capability-Aware 7v7 Tactical RL Workbench" width="100%" /><br/>
      <sub><b>能力感知型 7v7 分层战术 RL 推演平台（Pure-CPU ONNX）</b><br/>p99 延迟 0.084 ms · 未见底层能力零样本泛化 +17.5 pp</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/t1-walk-rcss-v2.gif" alt="Booster T1 RCSS Walk v2" width="100%" /><br/>
      <sub><b>Booster T1 全向敏捷步态与冲刺（RCSS Walk v2）</b><br/>峰值 vx=2.38 m/s · |wz|=2.85 rad/s · 零摔倒 · <a href="assets/t1-walk-rcss-v2.mp4">MP4</a></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/t2-walk-amp-sprint-v2.gif" alt="Booster T2 AMP Sprint v2" width="100%" /><br/>
      <sub><b>Booster T2 多源仿生 AMP v2 高速冲刺</b><br/>峰值 vx=4.11 m/s · 20 ms 延迟急停稳停 · 零摔倒 · <a href="assets/t2-walk-amp-sprint-v2.mp4">MP4</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/t1-kick-rcss-r3-1.gif" alt="Booster T1 KickRL R3.1" width="100%" /><br/>
      <sub><b>Booster T1 双脚自适应全向踢球与助跑衔接（KickRL R3.1）</b><br/>4/4 干净触球零摔倒 · 助跑出球峰值 10.61 m/s · <a href="assets/t1-kick-rcss-r3-1.mp4">MP4</a></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/t1-pass-rcss-pr1.gif" alt="Booster T1 PassRL PR1" width="100%" /><br/>
      <sub><b>Booster T1 精准地滚传球（PassRL PR1）</b><br/>3/3 干净触球零摔倒 · 球速 3.45 / 5.05 / 7.03 m/s · <a href="assets/t1-pass-rcss-pr1.mp4">MP4</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/t1-dribble-rcss-dr2.gif" alt="Booster T1 DribbleRL DR2" width="100%" /><br/>
      <sub><b>Booster T1 物理连续带球与 90°/180° 急转（DribbleRL DR2）</b><br/>控球率 100% · 零摔倒 · <a href="assets/t1-dribble-rcss-dr2.mp4">MP4</a></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/t1-dribble-obstacles.gif" alt="Booster T1 DribbleRL Obstacle Avoidance" width="100%" /><br/>
      <sub><b>Booster T1 物理障碍绕桩带球（L3 杂物场）</b><br/>11.12 s 通关 · 控球率 99.8% · 人/球碰撞 0/0 · <a href="assets/t1-dribble-obstacles.mp4">MP4</a></sub>
    </td>
  </tr>
</table>

---

## End-to-End Architecture | 全链路具身运控与决策架构

```mermaid
flowchart LR
    subgraph DATA["1. Motion & Capability Priors"]
        M1["DanceDB / BONES-SEED<br/>SMPL &amp; BVH MoCap"]
        M2["Mink Differential IK<br/>+0.027m Clearance &amp; 50Hz SLERP"]
        M3["128D XZ-Mirrored<br/>AMP Expert Transitions"]
        M1 --> M2 --> M3
    end

    subgraph TRAIN["2. GPU Parallel RL &amp; World Model"]
        T1["MJLab (MuJoCo Warp)<br/>Asymmetric PPO + LSGAN-GP AMP"]
        T2["Isaac Lab v2.3 (8192 Envs)<br/>BeyondMimic / MorphMimic WM"]
        T3["Multi-Stage Curriculum<br/>HoST · Stage A→D2 · DAgger"]
        T4["Sim2Real Domain Randomization<br/>Friction · CoM · PD · Latency · Push"]
        T1 --- T3 --- T4
        T2 --- T4
    end

    subgraph VERIFY["3. Audit &amp; Parity Gate"]
        V1["Native MuJoCo &amp; RCSSServerMJ<br/>Multi-Seed Benchmark Suite"]
        V2["Contact Impulse Audit &amp;<br/>ONNX Parity (max err 7.87e-6)"]
        V3["Model Lineage · SHA-256<br/>Reproducible Rollback"]
        V1 --> V2 --> V3
    end

    subgraph DEPLOY["4. Real-Time Deployment &amp; Brain"]
        D1["ROS 2 DDS Sim2Real<br/>/low_state · /joint_ctrl · 17.2Nm Guard"]
        D2["Zero-ROS C++17 7v7 Client<br/>BT · Kalman · A* · TDMA (88/88 CTest)"]
        D3["Capability-Aware Tactical RL<br/>SkillProfile 220D → CPU ONNX 0.084ms"]
        D3 --> D2
    end

    DATA --> TRAIN --> VERIFY --> DEPLOY
```

---

## Selected Projects & Verified Benchmarks | 核心研发项目与实测指标

### 1. Booster T1 / T2 高速仿生步态、全向定向踢球与 Sim2Real 部署
`Private: booster-loco · booster · booster_sim2real` ｜ **PyTorch · RSL-RL · MJLab · PPO · LSGAN-GP AMP · DAgger · ONNX · ROS 2 DDS**

- **统一控制契约**：围绕 Booster T1（23-DoF，21 主动行走关节）与 T2（31-DoF）构建 50 Hz 纯本体历史观测（如 `74×10=740D`）不对称 Actor-Critic、128D LSGAN-GP AMP 判别器与严格 XZ 镜像对称约束。
- **全要素 Sim2Real 域随机化与工程门禁**：覆盖地面摩擦 `μ ∈ [0.4, 2.5]`、质量/质心偏移、PD 增益缩放、IMU/编码器噪声、25/50 Hz 视觉与控制延迟、抗推力扰动及踝关节 `17.2 Nm` 安全力矩保护；通过接触冲量审计、SHA-256 资产校验与 PyTorch→ONNX→RCSSSMJ 数值一致性门禁（最大误差 `7.87×10⁻⁶`）确保可复现。

| 机体与任务线 | 核心方法与对齐策略 | 原生仿真 / 实战核心实测指标 |
| :--- | :--- | :--- |
| **T1 RCSS 物理对齐 AMP 步态** (`AmpRcss`) | 1:1 对齐 `rcsssmj` 执行器力矩/阻尼、`impratio=1.0` 及 25/50 Hz 延迟抖动 | 冲刺 **`2.40 m/s`**；持续/抖动 **`2.00 m/s` (+42.9%)**；`omni17` & `push` 生存率 **`100%`**；风格距离 `FD_128` **`-18.4%`**；7v7 外场 `p95` **`+73.4%～+75.4%`**、0 自摔 |
| **T1 全向定向踢球与助跑变向** (`Stage A→D2`) | 分层 `±90°` 采样 + 打击线引导 + 角度自适应 AMP 门控 + 全套 Sim2Real DR | 静态 `±90°` 55 工况 **`96.4%`** 干净 / **`100%`** 站稳 / MAE **`3.97°`**；0.7–2.2 m/s 助跑变向（`±30°~±60°`）**`16/16 (100%)`** 0 双触 / MAE **`3.87°`** / 均速 **`8.30 m/s`**；直球交接 **`6/6`**（峰速 **`12.75 m/s`**）；`stress12` **`12/12 (100%)`** |
| **T1 四方向全向倒地起身** (`GetUp`) | `mjlab` CG 接触求解 + Settle 沉降 + HoST 外力课程 + Anchor 防遗忘 + 乘法奖励 | 四朝向 **`4095/4096 (99.976%)`** 成功；已接入 7v7 跌倒恢复状态机并完成守门员延迟策略 DAgger 蒸馏（`75D→720D`） |
| **T2 多源仿生 AMP v2 高速冲刺** | 多源专家转移 LSGAN-GP AMP 续训 + 20 ms 延迟测试 | `booster_deploy` **`24/24`** 全向与冲刺通过；**`4.4 m/s → 0`**（20 ms 延迟）稳停；风格距离 `FD_136` **`-13.64%`** |

---

### 2. 人形机器人动作重定向、世界模型全身模仿与长时舞蹈控制
`Private: splendidmimic · booster_dance · DanceDB-BoosterT1-Retargeting · booster_deploy` ｜ **Isaac Lab v2.3 · Isaac Sim 5.1 · MorphMimic · BeyondMimic · Mink IK · MuJoCo**

| 子系统 | 技术方案与工程适配 | 验证指标与交付成果 |
| :--- | :--- | :--- |
| **世界模型全身动作模仿** (`splendidmimic`, T2) | 基于 MorphMimic 共享世界模型，将 BONES-SEED 37 条 SOMA 动捕重定向至 T2 并对齐电机扭矩-转速衰减与并联关节 `Kd` | 4000 轮归一化回报 **`0.95`（中位 `0.97`）**；平均水平漂移 **`0.06 m`**（超 0.3 m 片段 **`0/37`**）；朝向误差 **`1.1°`**；50 Hz 部署仿真 **`34/37`** 通过，导出纯本体 `policy.onnx` 接入 ROS 2 真机流程 |
| **Isaac Lab 长时舞蹈跟踪** (`booster_dance`, T1/T2) | 单卡 RTX 4070 SUPER (12 GB) 上以 **8192 并行环境** 运行 BeyondMimic + PPO 失败箱自适应采样 | 完整 **`32.68 s`** 高动态舞蹈回放 **0 跌倒**；连杆相对躯干平均位置误差 **`1.3 cm`**、关节角平均误差 **`4.0°`**；交付多段舞蹈精简 MuJoCo / ROS 2 部署包 |
| **微分 IK 动作重定向工作台** (`DanceDB-Retargeting`) | 基于 `Mink` 与 `robot_retargeter` 定制 T1/T2 骨骼映射、航向归一化、`+0.027 m` 踝-鞋底防穿模补偿与 50 Hz SLERP | 生成巴西战舞 / 萨尔萨 / 弗拉门戈 **21,955 帧** 50 Hz 标准轨迹；配套 FastAPI + Three.js 3D 运动学工作台（**14/14** 端到端测试通过） |

---

### 3. RCSSServerMJ 7v7 C++17 多智能体框架与能力感知型战术决策系统
`Private: robocup3d · soccer-tactics-ml` ｜ **C++17 · CMake · ONNX Runtime C++ API · Behavior Tree · Kalman Filter · A\* · MaskedHybridPPO**

- **C++17 零 ROS 实时客户端重构（`robocup3d`）**：基于 `ApolloCodebase` 深度重构 `RCSSServerMJ` FIFA 7v7 客户端，支持 T1/T2 双机型切换与 ONNX Runtime C++ 推理；实现状态化行为树、TTL 黑板、卡尔曼滤波球预测（消除 25 Hz 帧间抖动）、0.5 m 栅格 A\* 避障、9 字节 TDMA 通信、不对称速率限幅/倾角制动、`GetUpRL→Walk` 15 步防振荡交接及 `SIGHUP` 热重载，**`88/88` CTest 0 警告通过**，双向 45 s 7v7 实战外场 `p95` 提速 **`+73.4%～+75.4%`**、前向对齐余弦 **`0.980–0.983`**。
- **能力感知型分层战术 RL（`soccer-tactics-ml`）**：从底层 Walk/Kick/Pass/GetUp 实测 JSON 自动编码 91D/220D 能力画像（`SkillProfile`），提出实体分块 `MaskedHybridActorCritic`（15 离散战术 + 2 维连续参数 + 物理硬掩码 + EPV 势能塑形），纯 CPU ONNX `p99` 延迟 **`0.084 ms`**；240 局跨 5 套真实底层能力评测总胜率 **`50.0%`**（规则基线 `24.6%`，非法动作率 **`0.00%`**），**未见底层能力零样本泛化**胜率 **`40.0%`**（较无能力消融 **`+17.5 pp`**，较规则基线 **`+18.8 pp`**）。

<details>
<summary><b>查看多底层能力消融实验柱状图（240 局固定随机种子基准测试）</b></summary>
<br/>
<p align="center">
  <img src="assets/soccer_tactics_benchmark.png" alt="Soccer Tactics ML Ablation Benchmark" width="95%" />
</p>
</details>

---

## Open-Source & Technical Writing | 开源项目与技术文章

| 项目 / 主页 | 说明 |
| :--- | :--- |
| **[ouy5517.github.io](https://ouy5517.github.io)** | 个人技术博客（React / Vite / KaTeX），含长文实践：[《重塑跌倒恢复：基于 GPU 并行物理仿真与外力课程的人形机器人全向强化学习起身实践》](https://ouy5517.github.io)（附训练与实测对比视频） |
| **[cumcm-paper-writing](https://github.com/Ouy5517/cumcm-paper-writing)** | 数学建模论文写作 Agent Skill：基于 `SKILL.md` 与 `manifest.yaml` 实现多任务资料路由、证据门禁契约测试及 LaTeX→PDF 逐页交付核查 |
| **[project4_multi_agent](https://github.com/Ouy5517/project4_multi_agent)** | Booster T1 多机器人足球协同决策原型：FSM 状态机、2D/MuJoCo 3D 仿真、多角度射门精度实验与 Pytest 回归测试 |

---

## Tech Stack | 核心技术栈

| 领域 | 工具与方法 |
| :--- | :--- |
| **RL & Motion Control** | `PPO` · `LSGAN-GP AMP` · `DAgger` · `MorphMimic` · `BeyondMimic` · `Curriculum Learning` · `Domain Randomization` · `Whole-Body PD Control` · `Mink Differential IK` |
| **Simulation & Deployment** | `MJLab (MuJoCo Warp)` · `MuJoCo` · `Isaac Lab / Isaac Sim` · `RSL-RL` · `RCSSServerMJ` · `ROS 2 DDS` · `ONNX Runtime (Python & C++)` · `TorchScript` |
| **Systems & Engineering** | `Python` · `C++17` · `CMake / CTest` · `PyTorch` · `CUDA` · `Behavior Tree` · `Kalman Filter` · `A*` · `FastAPI` · `Git LFS` · `Pytest` · `AI Agent Skills` |
