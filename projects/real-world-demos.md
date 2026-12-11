[← 返回 AetherBot 主页](../README.md)

# Real-World Demos · 实机闭环演示

> 记录 AetherBot 在真实非结构化室内环境中的端到端真机运行表现。所有视频均保留真实时间线与控制台状态机面板（现场人脸与环境敏感区域已做脱敏模糊）。

---

## 01 · AS2 + Piper-L 跨房间移动操作递物（52 秒一镜到底）

> **自然语言指令**：“把充电器给书房的迪迦。”

| 维度 | 实测配置与表现 |
| :--- | :--- |
| **硬件平台** | Unitree AS2 四足底盘 + AgileX Piper-L 六轴臂 + Jetson AGX Thor + 双目深度（头部 D455 + 腕部 D435i） |
| **任务链路** | `PickObject` → `NavToPose` → `LocatePerson` → `Handover`（确定性 Mission 状态机） |
| **端到端耗时** | **51.9 秒一镜到底**（常驻解耦 GPU 视觉 + 无人工接管完成递交） |
| **关键突破** | MobileSAM + 前景深度剥离人手背景 · 高位/全行程自适应手腕俯仰掌心递交 · 人脸身份核验 |

<table>
<tr>
<td width="50%" align="center">
<a href="../assets/as2-charger-delivery-demo.mp4"><img src="../assets/as2-pick-charger.gif" width="100%" alt="实机片段：AS2 腕部相机识别并从人手抓取充电器" /></a><br />
<b>01 / 手持抓取充电器（PickObject）</b><br />
<sub>常驻解耦视觉 + MobileSAM 深度点云自适应抓取，从人手稳稳接取物品。</sub>
</td>
<td width="50%" align="center">
<a href="../assets/as2-charger-delivery-demo.mp4"><img src="../assets/as2-nav-study.gif" width="100%" alt="实机片段：AS2 持物穿门自主导航前往书房" /></a><br />
<b>02 / 持物跨房导航（NavToPose）</b><br />
<sub>保持稳定夹持姿态穿门过廊，结合 3D 建图定位自主前往目标房间。</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<a href="../assets/as2-charger-delivery-demo.mp4"><img src="../assets/as2-locate-person.gif" width="100%" alt="实机片段：AS2 进入书房识别并核验目标接收人" /></a><br />
<b>03 / 寻人与身份核验（LocatePerson）</b><br />
<sub>进入书房定位目标人员，完成身份核验后自动衔接递交阶段。</sub>
</td>
<td width="50%" align="center">
<a href="../assets/as2-charger-delivery-demo.mp4"><img src="../assets/as2-palm-handover.gif" width="100%" alt="实机片段：AS2 识别掌心并将充电器精准放到手心" /></a><br />
<b>04 / 掌心自适应递交（Handover）</b><br />
<sub>实时锁掌、先抬升避障净空再精准松爪落入掌心，完成后自动回位。</sub>
</td>
</tr>
</table>

<p align="center">
<a href="../assets/as2-charger-delivery-demo.mp4"><b>▶ 观看完整实机视频（52 秒一镜到底 · 720p H.264 · 双视角 + 状态机面板）</b></a>
</p>

---

## 02 · AS2 + Piper-L 茶水间自主取矿泉水与下拉松爪交付（99 秒一镜到底）

> **自然语言指令**：“去茶水间帮我拿瓶矿泉水回来。”

| 维度 | 实测配置与表现 |
| :--- | :--- |
| **硬件平台** | Unitree AS2 四足底盘 + AgileX Piper-L 六轴臂 + Jetson AGX Thor + 双目深度（头部 D455 + 腕部 D435i） |
| **任务链路** | `NavToPose` → `ApproachTable` → `PickBottle` → `ReturnToStart` → `Pull-to-Release`（确定性 Mission 状态机） |
| **端到端耗时** | **98.7 秒一镜到底**（全部 5 个阶段一次通过 `attempt_1`，全程无人工干预） |
| **关键突破** | 常驻 Grounded-SAM2 透明水瓶分割（前排 **`IoU = 0.969`**）· 瓶盖居中无偏抓取与垂直拔升 · 碰撞安全退让返航 · 无外置力传感器下拉松爪 |

<table>
<tr>
<td width="50%" align="center">
<a href="../assets/as2-pantry-water-demo.mp4"><img src="../assets/as2-pantry-nav.gif" width="100%" alt="实机片段：AS2 穿走廊自主导航前往茶水间" /></a><br />
<b>01 / 自主跨房前往茶水间（NavToPose）</b><br />
<sub>基于 3D 点云定位与 Nav2 规划，从办公室出发稳健穿过走廊抵达茶水间。</sub>
</td>
<td width="50%" align="center">
<a href="../assets/as2-pantry-water-demo.mp4"><img src="../assets/as2-pantry-approach.gif" width="100%" alt="实机片段：AS2 安全逼近茶水间桌沿并抬臂观察" /></a><br />
<b>02 / 桌沿安全逼近与抬臂观测（ApproachTable）</b><br />
<sub>结合深度安全余量精确停靠至桌沿作业距离，抬起腕部相机锁定货架密集水瓶。</sub>
</td>
</tr>
<tr>
<td width="50%" align="center">
<a href="../assets/as2-pantry-water-demo.mp4"><img src="../assets/as2-pantry-grasp.gif" width="100%" alt="实机片段：AS2 居中夹紧密集透明水瓶瓶盖并垂直拔升" /></a><br />
<b>03 / 透明瓶盖居中抓取与垂直拔升（PickBottle）</b><br />
<sub>瓶盖高可见度深度建模 + 零横向偏置精对准，夹稳后垂直抬升不碰倒邻瓶。</sub>
</td>
<td width="50%" align="center">
<a href="../assets/as2-pantry-water-demo.mp4"><img src="../assets/as2-pantry-handover.gif" width="100%" alt="实机片段：AS2 返回出发点后通过轻拉水瓶自动松爪交付" /></a><br />
<b>04 / 持瓶返航与下拉感知自动松爪（Handover）</b><br />
<sub>自主绕行返回出发点；递交阶段仅需轻握瓶身下拉一下，关节力矩异常监测自动松爪。</sub>
</td>
</tr>
</table>

<p align="center">
<a href="../assets/as2-pantry-water-demo.mp4"><b>▶ 观看完整实机视频（99 秒一镜到底 · 720p H.264 · 双视角 + 状态机面板）</b></a>
</p>

<details>
<summary><b>展开透明水瓶 Grounded-SAM2 零样本分割实测图（前排 IoU = 0.969）</b></summary>
<br />

> **场景难点**：全透明 PET 水瓶在结构光相机下存在大面积深度空洞与折射，且货架 3×4 密集紧挨，普通抓取极易碰倒邻瓶。通过 Thor GPU 常驻 **Grounded-SAM2**（单帧 `1.02s`）配合不透明白色瓶盖深度建模、前排无遮挡选瓶与垂直抬升，实现密集阵列零倒瓶稳定抓取。

<div align="center">
  <img src="../assets/transparent_bottle_sam2.png" alt="Grounded-SAM2 Transparent Water Bottle Detection" width="76%" />
  <br />
  <sub>Grounded-SAM2 在真实茶水间密集透明水瓶场景下的零样本检测分割效果（前排 IoU = 0.969）</sub>
</div>

</details>

<p align="right"><a href="./aetherbot-grasp.md">查看抓取算法与规划详解 →</a></p>

---

## 03 · 更多实机验证场景（持续收录）

| 实机场景 | 关键技术 | 状态 | 详解文档 |
| :--- | :--- | :---: | :---: |
| **多外卖袋空间记忆 + 混合核单抓取** | `ShelfBagMemory` 最小停靠 + PP-OCRv6 (`95.9%`) + VLM 兜底 | 已实机验证 · 录屏整理中 | [AetherBot Brain →](./aetherbot-brain.md) |
| **语义门控自主续航 + 机械臂开门** | `1Hz` Costmap 门洞净宽监测 + 跨机派单 / 自主拉推开门 | 已实机验证 · 录屏整理中 | [AetherBot Nav →](./aetherbot-nav.md) |
| **轮式双臂人形（R1-A7-D）全身遥操** | `50Hz` CycloneDDS `/lowcmd` + 7-DOF DLS IK + 低延迟图传 | 已实机验证 · 录屏整理中 | [AetherBot Gateway →](./aetherbot-gateway.md) |

---

[← 返回 AetherBot 主页](../README.md) · [AetherBot Brain →](./aetherbot-brain.md) · [AetherBot Grasp →](./aetherbot-grasp.md)
