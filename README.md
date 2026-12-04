<div align="center">

<img src="assets/hero.svg" alt="AetherBot — Embodied AI & Mobile Manipulation by Dijiarong" width="100%" />

<p>
  <img src="https://img.shields.io/badge/ROS_2-Humble-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/NVIDIA-Jetson_Thor-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-1.24-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-CUDA-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/WebRTC-RealTime-333333?style=for-the-badge&logo=webrtc&logoColor=white" />
</p>

</div>

---

## 🧠 What I Build · 我在做什么

我专注于 **具身智能（Embodied AI）与移动操作（Mobile Manipulation）** 的全栈落地——从自然语言指令理解、自主跨房间导航，到端侧视觉感知与真实机械臂 6-DOF/7-DOF 抓取交付，让机器人在真实非结构化室内环境中稳定闭环完成任务。

目前围绕个人项目体系 **AetherBot**，已完成 **两套异构真实硬件平台** 的统一大脑接入与实机闭环：
- **四足 + 6-DOF 机械臂平台（Unitree AS2 + Piper-L + D455/D435i）**：语义门控导航、多外卖袋自动核单抓取、茶水间透明矿泉水抓取与递送。
- **轮式双臂人形平台（Unitree R1-A7-D）**：CycloneDDS 50Hz 上肢力位控制、URDF 7-DOF 逆运动学与手眼标定、低延迟 H.264 视觉流与 Web 实时操控台。

---

## 🏗️ Full-Stack Architecture · 系统架构

```mermaid
flowchart TB
    subgraph Interaction["交互与远程接入 (AetherBot Gateway)"]
        Console["Web 控制台 / 语音指令 / 功能测试台"]
        RTC["WebRTC 音视频流 & 远程信令网关 (Go)"]
    end

    subgraph Brain["多机具身大脑 (AetherBot Brain)"]
        Planner["长程稳态任务引擎 & 安全护栏<br/>(Checkpoint · 定时调度 · 断点自愈)"]
        Team["多机团队协同 & 智能家居联动<br/>(跨机派单 · Home Assistant / IoT)"]
        DoorNav["语义导航 + DoorAssist<br/>(1Hz Costmap 门洞净宽监测)"]
        Spatial["空间记忆 & 端侧混合核单<br/>(ShelfBagMemory · PP-OCRv6 + VLM)"]
    end

    subgraph Grasp["开集视觉抓取引擎 (AetherBot Grasp)"]
        GSAM["Grounded-SAM2 开集检测分割"]
        Bottle["透明水瓶深度过滤 & 密集前排选瓶"]
        IK["Piper 6-DOF 笛卡尔 IK & MOVE-J 规划"]
    end

    subgraph Hardware["异构真机平台"]
        AS2["Unitree AS2 四足 + Piper 机械臂<br/>(Jetson AGX Thor)"]
        R1["Unitree R1-A7-D 轮式双臂<br/>(50Hz CycloneDDS · 7-DOF IK)"]
    end

    Console <--> RTC <--> Brain
    Planner --> DoorNav --> AS2
    Planner --> Team
    Planner --> Spatial
    Planner --> Grasp
    GSAM --> Bottle --> IK --> AS2
    Brain --> R1
```

---

## 🚀 Core Capabilities & Real-World Benchmarks · 核心能力与实测指标

<table>
<tr>
<td width="50%" valign="top">

### 📦 1. 多外卖袋空间记忆 + 混合核单抓取
- **最小停靠规划**：基于地图坐标系构建 `ShelfBagMemory`，用 1D 区间覆盖算法提前算出最优停靠站（3 袋 1 站、5 袋 2 站），支持三视角广域扫视与跨视角自动去重。
- **端侧 PP-OCRv6 + VLM 混合核单**：
  - 同行折痕断框自动拼接 + 画面中心优先防串袋；
  - 73 张真实热敏小票实测手机尾号纯本地命中率 **95.9%**（单张 `~0.8–1.1s`），仅 ~4% 极模糊样本自动回退 VLM 兜底。
- **闭环对正抓取**：命中后自动旋转对正并贴近桌沿 `0.30m`，联动 6-DOF 机械臂稳定抓起交付。

[📖 架构与算法详解 →](./projects/aetherbot-brain.md)

</td>
<td width="50%" valign="top">

### 💧 2. 透明水瓶开集检测与密集防撞抓取
- **透明物体深度空洞克服**：复用 Thor GPU 常驻 **Grounded-SAM2** 零样本检出透明 PET 水瓶（前排掩码精度 `IoU = 0.969`，单帧 `1.02s`），优先采样不透明白色瓶盖与标签区深度 + 瓶身半径反推轴心。
- **密集水瓶防撞策略**：前排遮挡惩罚 + 中轴/右外侧优先选瓶，采用瓶颈高位抓点 + `52mm` 瘦身夹爪开度 + `13cm` 垂直抬升，避免扫倒邻瓶。

<img src="assets/transparent_bottle_sam2.png" alt="Grounded-SAM2 Zero-Shot Transparent Water Bottle Detection" width="100%" />

[📖 透明物体抓取详解 →](./projects/aetherbot-grasp.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚪 3. 语义门控自主续航导航 (`DoorAssist`)
- **实时 Costmap 门洞监测**：导航过程中以 `1Hz` 直接采样 ROS2 `OccupancyGrid` 门框矩形内约 70 个栅格，计算最大连续可通行净宽 `max_free_gap_m`，在 Nav2 盲目绕路前提前精准拦截。
- **分级协助 + 自动续航**：先停门前等待位 → 优先派单空闲 `open_door` 队友（如 R1 管家）→ 降级 TTS 语音 + 控制台提醒人工开门 → 雷达连续 `1.5s` 确认门洞畅通后自动恢复原终点导航。

[📖 门控导航原理详解 →](./projects/aetherbot-nav.md)

</td>
<td width="50%" valign="top">

### 🦾 4. 双臂人形平台接入 (`Unitree R1-A7-D`)
- **实时底层控制**：原生 CycloneDDS 接入 `/cmd_vel` 与 `50Hz` `/lowcmd`（Unitree CRC32 + 余弦平滑插值保持回路），覆盖轮式底盘、升降柱、双 7-DOF 机械臂与夹爪。
- **运动学与交互**：基于官方 URDF 实现纯 NumPy 7-DOF 阻尼最小二乘 IK/FK 与手眼一致性校验；自研低延迟多播 RTP/H.264 头部相机流 + Web 交互式 SVG 关节映射测试台。

[📖 双臂适配与远程网关详解 →](./projects/aetherbot-gateway.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤝 5. 多机团队协同 & 智能家居联动
- **异构机器人组队协同**：支持多台不同形态机器人（如四足 AS2 + 轮式双臂 R1）通过 Team 快照实时共享在线状态、位置与能力清单，自动完成跨机任务委派（如 AS2 导航遇门自动呼叫空闲 R1 队友协助开门）。
- **物理世界 × 数字家居联动**：集成 **Home Assistant** 与局域网 IoT 协议，实现自然语言统一控制灯光、空调、窗帘、电视/智慧屏等设备，将机器人移动操作与全屋智能场景无缝打通。

[📖 团队协同与家居联动详解 →](./projects/aetherbot-brain.md#25-多机器人团队协同与智能家居联动)

</td>
<td width="50%" valign="top">

### ⏳ 6. 长程稳态任务引擎 & 证据闭环
- **持久化长任务与定时调度**：基于 SQLite WAL 持久化任务状态、执行计划修订（`PlanRevisions`）、检查点与周期/定时触发器，支持跨分钟级多步复合任务与异常断点自愈。
- **确定性安全护栏与证据收据**：所有物理动作经过控制门锁、急停许可与资源租约校验，每步动作按三态（`VERIFIED / NO_EFFECT / FAILED`）留存执行收据与现场视觉证据，绝不盲目幻觉回报。

[📖 长程任务引擎详解 →](./projects/aetherbot-brain.md#24-长程稳态任务引擎与断点自愈)

</td>
</tr>
</table>

---

## 📂 AetherBot Repository Ecosystem · 仓库矩阵

| Project | Architecture & Deep Dive | Stack | Highlights |
| --- | :---: | --- | --- |
| **🧠 AetherBot Brain** (`robot-brain`) | [📖 查看技术详解 →](./projects/aetherbot-brain.md) | Python · FastAPI · ROS 2 · ONNX | 多机大脑、空间记忆最小停靠、PP-OCRv6 混合核单、R1 50Hz 控制 |
| **🦾 AetherBot Grasp** (`robot-grasp`) | [📖 查看技术详解 →](./projects/aetherbot-grasp.md) | Python · PyTorch · CUDA · SAM2 | Grounded-SAM2 开集检测、透明水瓶 & 软袋 6-DOF 抓取 |
| **🗺️ AetherBot Nav** (`robot-nav`) | [📖 查看技术详解 →](./projects/aetherbot-nav.md) | ROS 2 · Nav2 · FAST-LIO · MapStack | 3D 建图定位、1Hz Costmap 语义门控续航（`DoorAssist`）、机载 TTS |
| **🌐 AetherBot Gateway** (`robot-gateway`) | [📖 查看技术详解 →](./projects/aetherbot-gateway.md) | Go · WebRTC · TURN/STUN | 公网低延迟 WebRTC 图传、远程信令网关与安全遥控 |

---

<div align="center">
  <sub>📫 Contact: <a href="mailto:dijiarong@163.com">dijiarong@163.com</a> · Built with passion for real-world robotics.</sub>
</div>
