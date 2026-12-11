<div align="center">

<img src="assets/hero.svg" alt="AetherBot — Embodied AI & Mobile Manipulation by Dijiarong" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/ROS_2-Humble-0F172A?style=flat-square&logo=ros&logoColor=38BDF8" />
  <img src="https://img.shields.io/badge/NVIDIA-Jetson_AGX_Thor-0F172A?style=flat-square&logo=nvidia&logoColor=76B900" />
  <img src="https://img.shields.io/badge/Python-3.10+-0F172A?style=flat-square&logo=python&logoColor=38BDF8" />
  <img src="https://img.shields.io/badge/Go-1.24-0F172A?style=flat-square&logo=go&logoColor=00ADD8" />
  <img src="https://img.shields.io/badge/PyTorch-CUDA-0F172A?style=flat-square&logo=pytorch&logoColor=EE4C2C" />
  <img src="https://img.shields.io/badge/WebRTC-Low_Latency-0F172A?style=flat-square&logo=webrtc&logoColor=34D399" />
</p>

<p>
  <a href="#overview"><b>简介</b></a> ·
  <a href="#real-world-demos"><b>实机演示</b></a> ·
  <a href="#architecture"><b>系统架构</b></a> ·
  <a href="#capabilities"><b>核心技术</b></a> ·
  <a href="#ecosystem"><b>仓库矩阵</b></a>
</p>

</div>

---

<a id="overview"></a>

## 01 · Overview

我专注于 **具身智能（Embodied AI）与移动操作（Mobile Manipulation）** 的全栈真机落地——打通从自然语言理解、语义导航、端侧视觉感知到真实 6-DOF / 7-DOF 机械臂抓取交付的完整闭环。

围绕个人项目体系 **AetherBot**，已完成两套异构真机平台的统一大脑接入与实机验证：

| 真机平台 | 硬件配置 | 已落地闭环能力 |
| :--- | :--- | :--- |
| **四足 + 机械臂** | Unitree AS2 + AgileX Piper-L 6-DOF + D455 / D435i（Jetson AGX Thor） | 跨房手持取物与掌心递交、多外卖袋混合核单抓取、茶水间透明水瓶抓取、语义门控导航与自主开门 |
| **轮式双臂人形** | Unitree R1-A7-D（轮式底盘 + 升降柱 + 双 7-DOF 臂） | 50Hz CycloneDDS 上肢力位控制、URDF 7-DOF 逆运动学、低延迟 H.264 视觉流与 Web 实时操控台 |

---

<a id="real-world-demos"></a>

## 02 · Real-World Demos

> 为保持主页简洁，完整真机录屏、多阶段 GIF 拆解与实测图统一收纳在独立演示模块中。

| 实机演示 | 核心链路与实测表现 | 入口 |
| :--- | :--- | :---: |
| **AS2 跨房间移动操作递物** | “把充电器给书房的迪迦”：`PickObject → NavToPose → LocatePerson → Handover`，**52 秒一镜到底**（含双相机 + 状态机完整视频） | [**进入观看 →**](./projects/real-world-demos.md#01--as2--piper-l-跨房间移动操作递物52-秒一镜到底) |
| **AS2 茶水间取矿泉水与下拉交付** | “去茶水间帮我拿瓶矿泉水回来”：`Nav → Approach → PickBottle → Return → Pull-to-Release`，**99 秒一镜到底**（5 阶段一次通过） | [**进入观看 →**](./projects/real-world-demos.md#02--as2--piper-l-茶水间自主取矿泉水与下拉松爪交付99-秒一镜到底) |
| **外卖核单 · 门控续航 · 双臂遥操** | `ShelfBagMemory` 最小停靠 + PP-OCRv6 (`95.9%`) · `1Hz` Costmap 门洞监测 · `50Hz` R1 双臂控制 | [**全部演示 →**](./projects/real-world-demos.md) |

---

<a id="architecture"></a>

## 03 · Full-Stack Architecture

<img src="assets/architecture.svg" alt="AetherBot Full-Stack Embodied AI Architecture" width="100%" />

---

<a id="capabilities"></a>

## 04 · Core Capabilities & Engineering Highlights

<table>
<tr>
<td width="50%" valign="top">

#### 01 · 多外卖袋空间记忆与混合核单
- 全局地图坐标系 `ShelfBagMemory` + 1D 最小区间覆盖停靠规划（3 袋 1 站、5 袋 2 站），三视角扫视自动去重。
- 端侧 **RapidOCR (PP-OCRv6)** 同行折痕拼接 + 中心优先，73 张真实小票本地命中 **`95.9%`**（`~0.9s`），仅 ~4% 模糊样本回退 VLM。

[查看架构与算法详解 →](./projects/aetherbot-brain.md)

</td>
<td width="50%" valign="top">

#### 02 · 开集视觉抓取与自适应掌心递交
- Thor GPU 常驻 **Grounded-SAM2** 克服透明水瓶深度空洞（`IoU = 0.969`），瓶颈抓点 + `52mm` 瘦身开度 + `13cm` 垂直抬升防撞邻瓶。
- 解耦视觉常驻 worker + MobileSAM 前景深度自适应抓取；递交支持高位先抬升净空、自适应手腕俯仰全行程与拉力松爪兜底。

[查看视觉抓取详解 →](./projects/aetherbot-grasp.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 03 · 语义门控自主续航导航 (`DoorAssist`)
- 导航中以 `1Hz` 直接采样 ROS 2 `OccupancyGrid` 门框栅格计算最大连续净宽 `max_free_gap_m`，提前拦截闭门死循环。
- 门前分级协助：优先派单空闲开门队友 → 自主开门 / 语音请人协助 → 雷达连续 `1.5s` 确认畅通自动续航。

[查看门控导航详解 →](./projects/aetherbot-nav.md)

</td>
<td width="50%" valign="top">

#### 04 · 轮式双臂人形平台适配 (`R1-A7-D`)
- 原生 CycloneDDS 接入 `/cmd_vel` 与 `50Hz` `/lowcmd`（Unitree CRC32 + 余弦平滑保持），覆盖底盘、升降柱与双 7-DOF 机械臂。
- 基于官方 URDF 的纯 NumPy 7-DOF 阻尼最小二乘 IK/FK、低延迟多播 RTP/H.264 视频流与 Web 交互式关节测试台。

[查看双臂与网关详解 →](./projects/aetherbot-gateway.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 05 · 多机团队协同与智能家居联动
- 支持四足 AS2 与轮式双臂 R1 等异构设备共享在线位姿与能力快照，按能力自动完成跨机派单协同。
- 深度集成 **Home Assistant** 与局域网 IoT（灯光、空调、窗帘、智慧屏），将移动操作与全屋设备控制统一在一条语音链路内。

[查看协同与家居详解 →](./projects/aetherbot-brain.md#25-多机器人团队协同与智能家居联动)

</td>
<td width="50%" valign="top">

#### 06 · 确定性长程任务引擎与证据闭环
- SQLite WAL 持久化任务状态、断点检查点与定时调度，支持分钟级复合长任务与瞬态异常局部自愈。
- 所有物理动作经急停门禁、租约与停稳证明校验，按 `VERIFIED / NO_EFFECT / FAILED` 留存执行收据与双目录屏证据。

[查看任务引擎详解 →](./projects/aetherbot-brain.md#24-长程稳态任务引擎与断点自愈)

</td>
</tr>
</table>

---

<a id="ecosystem"></a>

## 05 · AetherBot Ecosystem

| Module | Stack | Focus | Deep Dive |
| :--- | :--- | :--- | :---: |
| **Real-World Demos** | MP4 · GIF · Telemetry | 实机一镜到底递物视频、透明水瓶实测与多场景验证 | [实机演示专区 →](./projects/real-world-demos.md) |
| **AetherBot Brain** (`robot-brain`) | Python · FastAPI · ROS 2 · ONNX | 确定性任务引擎、空间记忆、PP-OCRv6 混合核单、R1 50Hz 控制 | [技术详解 →](./projects/aetherbot-brain.md) |
| **AetherBot Grasp** (`robot-grasp`) | Python · PyTorch · CUDA · SAM2 | 常驻解耦视觉、Grounded-SAM2、透明水瓶/软袋/充电器 6-DOF 抓放 | [技术详解 →](./projects/aetherbot-grasp.md) |
| **AetherBot Nav** (`robot-nav`) | ROS 2 · Nav2 · Super-LIO · MapStack | 3D 建图重定位（单仓集成 NavStack + SpatialMind + TTS）、1Hz 门控续航（`DoorAssist`） | [技术详解 →](./projects/aetherbot-nav.md) |
| **AetherBot Gateway** (`robot-gateway`) | Go · WebRTC · TURN / STUN | 公网低延迟 WebRTC 图传、远程信令网关与安全遥控 | [技术详解 →](./projects/aetherbot-gateway.md) |
| **AetherBot App** (`robot-app`) | Kotlin · Jetpack Compose · WebRTC | 原生移动端交互客户端、任务问答与通知收件箱、横屏双摇杆现场遥控 | [技术详解 →](./projects/aetherbot-app.md) |

---

<div align="center">
  <sub>Contact: <a href="mailto:dijiarong@163.com">dijiarong@163.com</a> · Built for real-world embodied robotics.</sub>
</div>
