[← 返回 AetherBot 主页](../README.md)

# 🗺️ AetherBot Nav · 3D 建图定位与语义门控导航栈

> 基于 ROS 2 Humble、FAST-LIO / MapStack 与 Nav2 构建的室内自主导航与语义门控通行系统。

---

## 1. 语义门控导航（`DoorAssist`）工作原理

```mermaid
flowchart TD
    Nav["Nav2 正常导航至终点 G"] --> Watch["1Hz 并行监测<br/>路径是否穿过语义门框"]
    Watch --> Sample["采样实时 Costmap 门洞 ~70 栅格<br/>计算最大连续净宽 max_free_gap_m"]
    Sample -->|"< 0.55m 持续 1.0s (门关)"| Intercept["提前打断 Nav2<br/>防止盲目绕路/报错"]
    Intercept --> WaitPose["停到门前等待位<br/>(outside/inside_wait_pose)"]
    WaitPose --> Tier1["Tier 1: 派单空闲 open_door 队友"]
    Tier1 -->|"无队友或超时"| Tier2["Tier 2: 机载 TTS 语音 + 控制台求助"]
    Tier1 --> OpenCheck{"门洞净宽 ≥ 0.70m 持续 1.5s<br/>或收到 mark-open"}
    Tier2 --> OpenCheck
    OpenCheck -->|"已开门"| Resume["播报「谢谢，我现在通过」<br/>自动恢复原目标 G 导航"]
```

---

## 2. 核心特性

- **毫秒级局部 Costmap 门洞采样**：直接按门框线段（`portal_p1 → portal_p2`）与门厚做 5cm 切片采样，只检查 `cost ≥ 99` 的致命障碍（避开门框边缘 80–98 软膨胀误报），双开门只开一扇也能准确放行。
- **双通道自动恢复**：同时监听实时激光雷达/Costmap 自动感知与手动/队友 API 确认，谁先到达即刻无感续航。
- **精细桌沿逼近 (`AdvanceToClearance`)**：集成腕部/头部前向测距闭环逼近，配合四足步态防停顿最小速度下限（`0.11 m/s`），流畅贴近外卖架或茶水间桌沿至 `0.30–0.56m` 抓取工作空间。
- **机载语音交互**：集成 Piper 本地神经网络 TTS 与 ReSpeaker 硬件播报，在任务关键节点提供清晰现场语音反馈。

---

[← 返回 AetherBot 主页](../README.md) · [下一篇：AetherBot Gateway →](./aetherbot-gateway.md)
