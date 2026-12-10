[← 返回 AetherBot 主页](../README.md)

# AetherBot Gateway · 低延迟 WebRTC 图传与远程控制网关

> 基于 Go 与 WebRTC 构建的机器人远程接入与云端信令服务，为浏览器控制台与原生移动端（[AetherBot App](./aetherbot-app.md)）提供公网低延迟图传、安全遥操与可靠任务消息通道。

---

## 1. 系统链路

```mermaid
flowchart LR
    Robot["机载端 (Thor / Orin)<br/>多路相机 RTP + Brain/Control 代理"] <-->|"WSS 信令 + TURN/STUN"| Cloud["Go 云端信令、鉴权与收件箱网关"]
    Cloud <-->|"WebRTC Video + DataChannel"| Web["Web 控制台 / 测试台"]
    Cloud <-->|"WebRTC + 认证收件箱 WSS"| App["AetherBot App (Android)"]
```

---

## 2. 核心工程特性

- **低延迟多路 WebRTC 图传**：机载头部视角（D455）与腕部抓取视角（D435i）经 H.264 / RTP 零拷贝注入 WebRTC 轨道，结合 TURN/STUN NAT 穿透，在跨网公网环境下保持低延迟流畅画面。
- **死人开关与租约化遥操（DataChannel）**：底盘遥控指令经带时效租约的 WebRTC DataChannel 下发，内建心跳看门狗（Deadman Watchdog）、单操控者互斥抢占与切后台/断网自动速度归零，确保远程遥控安全边界。
- **云端对话代理与持久化消息收件箱**：为移动端与 Web 端提供统一鉴权、任务请求幂等转发、以及支持游标补取的持久化通知收件箱（WebSocket 实时提醒 + 断线重连防漏消息）。
- **轻量运维与可观测性**：单二进制 Go 服务部署，支持设备密钥签名校验、会话隔离以及连接质量、视频帧率与延迟指标监控。

---

[← 返回 AetherBot 主页](../README.md) · [上一篇：AetherBot Nav](./aetherbot-nav.md) · [下一篇：AetherBot App →](./aetherbot-app.md)
