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

## 02 · 茶水间透明矿泉水瓶开集检测与防撞抓取

> **场景难点**：全透明 PET 水瓶在结构光相机下存在大面积深度空洞与折射，且货架 3×4 密集紧挨，普通抓取极易碰倒邻瓶。

- **开集零样本检测**：Thor GPU 常驻 **Grounded-SAM2** 单帧 `1.02s` 检出密集立式水瓶，前排掩码精度 **`IoU = 0.969`**；
- **不透明区域深度建模**：优先采样白色瓶盖/标签区深度并按瓶身半径反推轴心，配合前排无遮挡选瓶、`52mm` 瘦身夹爪开度与 `13cm` 垂直抬升避免扫倒邻瓶。

<div align="center">
  <img src="../assets/transparent_bottle_sam2.png" alt="Grounded-SAM2 Transparent Water Bottle Detection" width="76%" />
  <br />
  <sub>Grounded-SAM2 在真实茶水间密集透明水瓶场景下的零样本检测分割效果（前排 IoU = 0.969）</sub>
</div>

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
