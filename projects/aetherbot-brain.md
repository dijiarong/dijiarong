[← 返回 AetherBot 主页](../README.md)

# 🧠 AetherBot Brain · 多机具身智能大脑

> 面向异构移动操作平台（四足 + 机械臂 / 轮式双臂人形）的统一任务编排、语义感知、空间记忆与端侧推理中枢。

---

## 1. 核心架构

```mermaid
flowchart LR
    User["自然语言 / 语音 / Web 测试台"] --> Loop["Agent Orchestrator & Safety Gate"]
    Loop --> Mem["ShelfBagMemory<br/>地图坐标系多目标空间记忆"]
    Loop --> OCR["Hybrid Receipt OCR<br/>PP-OCRv6 + VLM Fallback"]
    Loop --> Door["DoorAssist Coordinator<br/>1Hz Costmap 门洞通行状态机"]
    Loop --> Devices["Multi-Device Actuation"]
    Devices --> AS2["Unitree AS2 + Piper 6-DOF"]
    Devices --> R1["Unitree R1-A7-D 轮式双臂"]
```

---

## 2. 核心技术模块

### 2.1 多外卖袋空间记忆与最小停靠规划 (`ShelfBagMemory`)
- **痛点**：外卖架往往摆放 3–5 个紧邻外卖袋，机械臂特写视野有限，盲目逐袋逼近耗时且容易重复拍同一袋。
- **解法**：
  - 将相机观测到的每个袋子投影到全局地图坐标系建立持久 track，支持**三视角广域扫视（正中 → 左偏 22° → 右偏 22°）**并按空间近邻自动去重；
  - 用 **1D 最小区间覆盖算法**提前一次性规划停靠站（3 袋只需 1 站、5 袋只需 2 站），每个站点逼近后仅对未检袋执行腕部高清特写，已检袋自动跳过。

### 2.2 端侧 RapidOCR (PP-OCRv6) + VLM 混合核单
- **痛点**：纯云端 VLM 单次识别耗时 `1.5–4s` 且受网络抖动和 JSON 格式漂移影响；纯轻量 OCR 在热敏纸折痕、反光和串袋场景下容易漏检。
- **解法**：
  - 本地加载 **RapidOCR v3（PP-OCRv6 Small ONNX）**，加入**同行相邻文本框自动拼接**（修复热敏纸折痕把 `156****95` 与 `71` 拆框的问题）和**画面水平中心优先排序**（防止宽特写误读旁边袋子的小票）；
  - 设置高精度门控：仅当本地成功提取到 `phone_last4`（4 位手机尾号）时直出，否则无缝回退云端 VLM 兜底。
- **实测表现**：73 张真实热敏小票实拍集上，手机尾号本地命中率从 PP-OCRv4 的 `89.0%` 提升至 **`95.9%`**（单张 `~0.8–1.1s`），实现速度与召回率双赢。

### 2.3 异构多机统一接入（AS2 + R1-A7-D）
- **Unitree R1-A7-D 原生适配**：
  - CycloneDDS Domain 0 实时接入 `/lf/lowstate`、`/cmd_vel` 与 `50Hz` `/lowcmd`（带 Unitree CRC32 与余弦平滑插值保持回路），支持轮式底盘、升降柱、双 7-DOF 机械臂与夹爪协同；
  - 基于官方 URDF 构建纯 NumPy **7-DOF 阻尼最小二乘（DLS）逆运动学/正运动学**与手眼标定一致性校验；
  - 低延迟多播 RTP/H.264 头部相机解码管线 + Web 交互式 SVG 关节映射测试台。

---

### 2.4 四层可控长程任务引擎（`MissionEngine`）与断点自愈
- **确定性状态机默认接管**：LLM 仅在入口将自然语言解析为结构化 `MissionSpec`（支持取水 `fetch`、外卖核单 `takeaway`、指定人跨房递物 `deliver`、跨楼层乘梯 `cross_floor_takeaway` 等，自动提取品牌/手机尾号/前三位/收件人，同时对观察汇报与家居复合句精确放行给通用 Agent 循环）；后续全程由确定性 `MissionEngine` 驱动节点流转，SQLite WAL 持久化检查点。
- **统一原子技能库 = 主任务与测试台唯一入口**：收拢为 8 个标准闭环 Skill（`NavToPose`、`OpenDoor`、`ApproachSurface`、`PickObject`、`LocatePerson`、`Handover`、`PressButton`、`RideElevator`），统一返回 `OK | RETRYABLE | FALLBACK_HUMAN | ABORT`；`/testbench` 测试台代码瘦身 60%+，与主任务共用完全一致的物理执行入口。
- **薄硬安全红线 + 节点级局部自愈**：严守 4 条物理红线（E-STOP、未确认空爪禁止开门/二次抓取、无 `MapPose` 禁止盲走、未确认门开禁止直行穿门）；遇到瞬态定位闪断、深度有效点偏低或暂态导航拒收时仅在当前节点局部重试/降级请人协助，完成后原断点无缝续跑，并同步输出实时任务 Trace 与双目录屏 HUD。

### 2.5 多机器人团队协同与智能家居联动
- **异构多机 Team 协同**：
  - 维护实时团队状态快照（在线成员、当前位姿、忙闲状态、能力标签如 `open_door` / `fetch_object`）；
  - 支持基于能力的自动跨机委派与并发等待（例如 AS2 四足导航被门阻挡时，自动向空闲的 R1 队友派发开门协作任务，同时本机持续用雷达监听门洞并在开门瞬间自动续航）。
- **智能家居与全屋 IoT 联动**：
  - 深度接入 **Home Assistant** 与局域网设备控制（灯光、空调、窗帘、华为智慧屏/电视等），将「语音理解 + 室内移动感知 + 全屋设备控制」统一在同一套 Agent 工具链下，实现如「去客厅看看空调有没有关，没关就帮我关掉」「打开电视并把水拿过来」等跨模态复合指令。

## 3. 实机闭环演示

- **AS2 + Piper-L 52 秒跨房移动操作递物（一镜到底）** 与更多真机录屏见专区：[查看实机演示模块 →](./real-world-demos.md)

---

[← 返回 AetherBot 主页](../README.md) · [下一篇：AetherBot Grasp →](./aetherbot-grasp.md)
