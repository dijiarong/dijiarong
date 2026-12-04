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

## 3. 实机闭环演示（待补充视频/GIF）

> *后续将陆续补充实机外卖核单抓取、茶水间取水、R1 双臂控制演示视频。*

---

[← 返回 AetherBot 主页](../README.md) · [下一篇：AetherBot Grasp →](./aetherbot-grasp.md)
