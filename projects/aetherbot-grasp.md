[← 返回 AetherBot 主页](../README.md)

# AetherBot Grasp · 开集视觉 6-DOF 抓取与灵巧交付引擎

> 运行在 NVIDIA Jetson AGX Thor 上的开集视觉感知与 6-DOF 机械臂安全操控运行时（AgileX Piper-L + 腕部 RealSense D435i），覆盖**软质外卖袋、密集透明水瓶、手持刚体充电器与 L 型门把手开门**全链路。

---

## 1. 解耦常驻视觉与操控架构

将高耗时 GPU 模型与独占 USB 相机彻底拆离，实现**零冷启动切换**与**空闲 0% GPU 占用**：

```mermaid
flowchart LR
    Cam["单一共享腕部相机流<br/>D435i RGB-D → /dev/shm"] --> Rigid["常驻独立 GPU Worker<br/>YOLO + MobileSAM + FoundationPose<br/>(0% GPU IDLE_WARM / ~150ms 1-shot 重锁)"]
    Cam --> GSAM["进程内常驻 Grounded-SAM2<br/>GroundingDINO + SAM 2.1<br/>(外卖袋 / 透明水瓶 / 门把手 / 通用物体)"]
    Cam --> Hand["PalmTracker 掌心深度跟踪<br/>+ 在线可达性预检"]
    Rigid --> Plan["6-DOF 运动学与轨迹规划器<br/>指尖偏置防怼手心 · 半程视觉伺服 · 防撞校验"]
    GSAM --> Plan
    Hand --> Plan
    Plan --> Arm["Piper-L 100Hz 闭环执行 + 5 态机管理<br/>FOLDED / OBSERVING / BUSY / HOLDING / HARD_FAULT"]
```

- **单一共享相机与零重开**：外卖架总览、小票特写、水瓶检测、开门感知、刚体抓取与掌心递交统一订阅同一份 `/dev/shm` 对齐 RGB-D 流，彻底消除 USB RealSense 反复停启导致的 EBUSY 与掉线。
- **跨管线互斥与状态可观测**：任一管线接管视觉前自动将刚体 GPU worker 置回 `IDLE_WARM`（不卸载显存、不杀进程），并通过 `GET /v1/vision/status` 统一暴露相机、刚体 Worker 与 Grounded-SAM2 的实时就绪状态。

---

## 2. 核心工程突破

### 2.1 手持刚体抓取：指尖偏置防怼手心 + `pre_mm` 半程视觉伺服
- **前景深度云剥离背景**：通过 MobileSAM 掩码对深度点云做前景聚簇与离群剔除，把手持充电器从后方人手掌心背景中干净剥离。
- **`+17.1 mm` 指尖超前显式补偿**：Piper-L 夹爪指尖实际伸出 TCP 中点 `+17.1 mm`（`tip_z_m = 0.1425` vs `tool_z_m = 0.1254`）；规划器基于实测物体厚度显式约束指尖停在物体背面内侧（保留 `2 mm` 掌心安全裕量），30 mm 薄型充电器既稳固夹持又绝不怼手心。
- **`pre_mm` 半程 1-shot 视觉伺服**：机械臂飞抵 `pre_mm`（距物体 ~12–13 cm）时，唤醒已常驻 GPU worker 做一次 ~150–250 ms 的单帧近景重锁（`YOLO → MobileSAM → 深度云`），对人手抖动产生的 `3–60 mm` 偏移自动在空中径向重对齐（`relock_align`）再死直切入，把开环盲飞窗口从 ~5.7s 压缩到 ~1.5s；异常或超限时无缝回退原规划。

### 2.2 全行程自适应掌心递交 & 递交专用拉力松爪
- **高位掌心先抬后进**：当接收人掌心高于机械臂默认持物高度时，自动规划先垂直抬升净空、绕开掌心 12 cm 水平保护圆柱、再平稳落位，杜绝撞手。
- **自适应手腕俯仰 + 找手在线预检**：固定水平姿态不可达时自动搜索 `-55° ~ +35°` 径向水平手腕俯仰，完整解锁 Piper-L 约 65 cm 真实工作空间；同时在 `detect_hand` 阶段即做在线逆解校验，不可达时直接给方向语音提示且不关闭相机，大幅减少无效停顿。
- **递交专用拉力松爪（`tug_arm` / `tug_disarm`）**：仅在底盘停稳并进入 `Handover` 节点后激活，先标定当前持物重力基线，再以持续轻拉触发自然松爪；行走途中完全关闭，杜绝抖动误放。

### 2.3 透明 PET 矿泉水瓶抓取（克服深度空洞 + 防撞邻瓶）
- 复用常驻 **Grounded-SAM2** 零样本检出密集立式水瓶（单帧 `1.02s`，前排掩码 **`IoU = 0.969`**）；
- 优先采样白色瓶盖/瓶肩与不透明标签区有效深度（28% 分位数前表面 + 瓶半径反推轴心），结合前排无遮挡选瓶、`52 mm` 瘦身夹爪开度、`13 cm` 垂直抬升与 `4.5 Nm` 持物防滑夹紧力。

<div align="center">
  <img src="../assets/transparent_bottle_sam2.png" alt="Grounded-SAM2 Transparent Water Bottle Detection" width="78%" />
  <br />
  <sub>Grounded-SAM2 在真实茶水间密集透明水瓶场景下的零样本检测分割效果（前排 IoU = 0.969）</sub>
</div>

### 2.4 软质外卖袋抓取 & L 型门把手自主开门
- **外卖架全链路**：支持广域总览编号（`/v1/shelf/survey`）→ 腕部自动逼近小票特写（`/v1/shelf/closeup`）→ 订单绑定目标袋抓取，带 `min_tcp_z_base_m` 桌面防撞保护。
- **门把手与门缝操作**：支持 3D L 型门把手检测（`/v1/door/detect`）、90° 下压转把与斜向推门（`/v1/door/stage1`），以及拉门 `pre_enter` 阶段腕部直立重锁门缝后旋腕勾门摆臂（`/v1/door/pull_sweep`）。

### 2.5 5 态硬件真值状态机与内部自愈
- 对外收敛为 **`FOLDED / OBSERVING / BUSY / HOLDING / HARD_FAULT`** 规范 5 态，以实时 CAN 夹爪反馈 + 唯一持物记录为真值；
- 空闲自动折臂期间收到新动作请求时内部自动取消折臂并平滑交权（不再向外抛 409），非致命软告警（如瞬态保持容差）在硬件无错误码时自动复位，重启后也能准确识别是否仍持物并走安全恢复流。

---

[← 返回 AetherBot 主页](../README.md) · [实机演示 →](./real-world-demos.md) · [下一篇：AetherBot Nav →](./aetherbot-nav.md)
