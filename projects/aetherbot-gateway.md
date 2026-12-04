[← 返回 AetherBot 主页](../README.md)

# 🌐 AetherBot Gateway · 低延迟音视频流与远程控制网关

> 基于 Go 与 WebRTC 构建的机器人远程接入层，实现公网跨网络低延迟图传、双向语音与安全遥控。

---

## 1. 系统链路

```mermaid
flowchart LR
    Robot["机载端 (Thor / Orin)<br/>相机 RTP + 机器人控制代理"] <-->|"WSS 信令 + TURN/STUN"| Cloud["Go 云端信令与控制台服务"]
    Cloud <-->|"WebRTC Video + DataChannel"| Browser["浏览器 / 手机端控制台"]
```

---

## 2. 核心特性

- **低延迟 WebRTC 图传**：支持机载多路相机（头部视角 / 腕部抓取视角）经 RTP 零拷贝注入 WebRTC 轨道，在公网环境下保持低延迟流畅预览。
- **双向实时控制通道**：通过 WebRTC DataChannel 传输归一化底盘速度与状态心跳，带死人开关（Deadman Watchdog）与控制门锁鉴权，断网自动急停归零。
- **安全隔离与运维可观测**：支持设备密钥签名认证、TURN/STUN NAT 穿透、以及 Prometheus 连接质量与帧率指标导出。

---

[← 返回 AetherBot 主页](../README.md) · [回到第 1 篇：AetherBot Brain →](./aetherbot-brain.md)
