[← 返回 AetherBot 主页](../README.md)

# AetherBot Nav · 3D 建图重定位与语义门控导航栈

> 基于 ROS 2 Humble、Super-LIO / GICP `scan_lock`、Nav2 与 SpatialMind 构建的统一单仓室内三维语义导航栈（已整合 `NavStack`、`SpatialMind`、`interfaces` 与机载 `tts-docker`，零外部 submodule 依赖）。

---

## 1. 统一单仓架构

| 模块目录 | 职责与核心组件 |
| :--- | :--- |
| `src/NavStack` | LiDAR-惯性里程计、3D 点云定位（`scan_lock`）、Nav2 MPPI 局部规划、跨楼层路由、`unitree_sport_bridge_node` 运动门禁桥接 |
| `src/SpatialMind` | 开放词汇视觉感知、实例融合语义地图、SQLite 世界模型、CLIP 关键帧检索、24 工具 `mind_mcp` 边缘服务与 `/viewer` 检查器 |
| `src/interfaces` | 跨层强契约接口包（`nav_interfaces`，NavStack 是 `/cmd_vel` 唯一写者） |
| `tts-docker` | 机载 ReSpeaker + Piper / 云端语音播报容器 |

---

## 2. 语义门控导航（`DoorAssist`）工作原理

```mermaid
flowchart TD
    Nav["Nav2 正常导航至终点 G"] --> Watch["1Hz 并行监测<br/>路径是否穿过语义门框"]
    Watch --> Sample["采样实时 Costmap 门洞 ~70 栅格<br/>计算最大连续净宽 max_free_gap_m"]
    Sample -->|"< 0.55m 持续 1.0s (门关)"| Intercept["提前打断 Nav2<br/>防止盲目绕路或原地卡死"]
    Intercept --> WaitPose["停到门前等待位<br/>(outside/inside_wait_pose)"]
    WaitPose --> Tier1["Tier 1: 自主开门 (OpenDoor)<br/>或派单空闲队友协助"]
    Tier1 -->|"无空闲队友或持物不可自开"| Tier2["Tier 2: 机载 TTS 语音 + 控制台求助"]
    Tier1 --> OpenCheck{"门洞净宽 ≥ 0.70m 持续 1.5s<br/>或收到人工/队友确认"}
    Tier2 --> OpenCheck
    OpenCheck -->|"已开门"| Resume["播报「谢谢，我现在通过」<br/>自动恢复原目标 G 导航"]
```

---

## 3. 关键工程优化（真机排障沉淀）

- **即时 `/initialpose` 重定位 + 机器人中心防跳变校验（`scan_lock.cpp`）**
  - 下发 `/initialpose` 后首帧 LiDAR 到达即刻触发一次高频 GICP 配准（告别最长 5s 空等周期）；
  - 修复大里程计杠杆臂（`||odom_T_imu|| ≈ 90m`）下小偏航角修正被放大成 `7–12m` 假跳变的问题：改用 **`map` 坐标系下机器人本体实际位移**判定跳变，并为显式全局重定位放宽门限，秒级锁定收敛；
  - `mind_mcp/ros_bridge.py` 改为单次 `RELIABLE` 发布 + 状态跳变计数 + `3.5s` 有界返回，消除重定位期间 30s HTTP 阻塞。
- **运动门禁空闲防误动（`unitree_sport_bridge_node.cpp`）**
  - 门禁关闭（`finish_transition_locked`）时仅在确有活跃运动指令、面板接管或定时移动时下发 `StopMove (api_id=1003)`，避免遥控器让四足趴下待机时被空闲门禁意外唤醒站立。
- **常驻门区深度感知与精细桌沿逼近（`AdvanceToClearance`）**
  - 头部 D455 门洞红线与净距检测已改造为进程内常驻 ROS 2 订阅（`ClearanceDepthSource`），彻底消灭每次临时起子进程 `rclpy.init()` 的 2–4 秒抖动；
  - 逼近桌沿/货架时先对准朝向再闭环微调至 `0.30–0.56m` 工作空间，退离时执行闭环直线后撤，避免原地 180° 掉头扫碰桌沿。
- **强类型位姿隔离与瞬断重收敛**
  - 严格区分全局 `MapPose` 与局部 `OdomPose`，定位瞬断时自动停机等待重收敛（最多 5s），严禁拿纯里程计坐标盲走。

---

[← 返回 AetherBot 主页](../README.md) · [上一篇：AetherBot Grasp](./aetherbot-grasp.md) · [下一篇：AetherBot Gateway →](./aetherbot-gateway.md)
