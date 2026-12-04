[← 返回 AetherBot 主页](../README.md)

# 🦾 AetherBot Grasp · 开集视觉 6-DOF 抓取引擎

> 运行在 NVIDIA Jetson AGX Thor 上的开集目标检测分割与 6-DOF 机械臂安全抓取运行时，支持软质外卖袋、透明矿泉水瓶与刚体目标。

---

## 1. 抓取流水线设计

```mermaid
flowchart LR
    Cam["腕部 RealSense D435i<br/>High-Density 5帧中值融合"] --> Det["常驻 GPU Grounded-SAM2<br/>(GroundingDINO + SAM2.1)"]
    Det --> Bag["外卖袋提手带深度补全<br/>& 束抓策略"]
    Det --> Bottle["透明水瓶不透明瓶盖/标签<br/>前表面深度估计 & 前排选瓶"]
    Bag --> Plan["Piper 6-DOF 笛卡尔 IK<br/>防撞桌面校验 + MOVE-J 规划"]
    Bottle --> Plan
    Plan --> Exec["100Hz 平滑执行<br/>逼近 → 水平切入 → 夹持 → 垂直抬升 → 退回持物位"]
```

---

## 2. 核心工程突破

### 2.1 透明 PET 矿泉水瓶抓取（克服深度空洞 + 防撞邻瓶）
- **痛点**：全透明塑料水瓶在 RealSense 结构光下会产生大面积深度空洞与背景折射；且茶水间水瓶通常 3×4 密集紧挨，普通抓取极易撞倒周围瓶子。
- **解法**：
  - 复用 GPU 常驻的 **Grounded-SAM2** 零样本检出全部立式水瓶（单帧 `1.02s`，前排掩码精度 `IoU = 0.969`）；
  - **不透明区域深度采样**：优先提取白色瓶盖/瓶肩（顶部 `0%–38%`）与不透明标签区（`25%–72%`）的有效深度，取 **28% 分位数**（前表面）+ 瓶身半径反推瓶轴中心；
  - **密集防撞选瓶与轨迹**：对前方有遮挡或需大幅向左横跨的瓶子施加惩罚，优先选取前排中轴/偏右无遮挡水瓶；抓点抬高至**瓶颈/瓶肩**配合 **`52mm` 瘦身夹爪开度**水平切入，抓稳后先**垂直抬升 `13cm`**再后撤，避免扫倒邻瓶。

<div align="center">
  <img src="../assets/transparent_bottle_sam2.png" alt="Grounded-SAM2 Transparent Water Bottle Detection" width="80%" />
  <br/><sub>Grounded-SAM2 在真实茶水间密集透明水瓶场景下的零样本检测效果（前排 IoU = 0.969）</sub>
</div>

### 2.2 软质外卖袋提手抓取 & 腕部特写核单
- 支持货架总览编号（`/v1/shelf/survey`）→ 腕部自动逼近小票高清特写（`/v1/shelf/closeup`）→ 指定袋号抓起（`/v1/sessions`）；
- 采用 5 帧同步中值深度融合 + 提手带深度增强 + `min_tcp_z_base_m` 桌面防撞保护，确保绝不驱动夹爪撞击桌面。

### 2.3 12 节点有状态抓取生命周期
- 通过 HTTP Bridge 暴露完整状态机（`preflight → bring_up → detect → plan → grasp → hold → release_forward`），支持异常持物检测（`may_hold_object`）与重启安全恢复，防止意外松爪跌落。

---

[← 返回 AetherBot 主页](../README.md) · [下一篇：AetherBot Nav →](./aetherbot-nav.md)
