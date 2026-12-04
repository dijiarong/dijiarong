# Hi, I'm Dijiarong 👋 · Creator of **AetherBot**

**Embodied AI & Mobile Manipulation Engineer** — building end-to-end autonomous robot systems spanning multi-platform motion control, semantic navigation, open-vocabulary visual grasping, and edge VLM/OCR reasoning.

---

## 🤖 System Architecture

```mermaid
flowchart LR
    UI["Web Console / Voice / Testbench"] --> Brain["AetherBot Brain (Multi-Device Agent & Orchestrator)"]
    Brain --> Nav["Semantic Nav2 + DoorAssist<br/>(Live Costmap Portal Monitor)"]
    Brain --> Vision["Edge Perception<br/>(PP-OCRv6 + VLM Fallback / Spatial Memory)"]
    Brain --> Grasp["Open-Vocab 6-DOF Grasp<br/>(Grounded-SAM2 + Cartesian IK)"]
    Nav --> HW1["Quadruped + 6-DOF Arm<br/>(Unitree AS2 + Piper)"]
    Grasp --> HW1
    Brain --> HW2["Wheeled Dual-Arm Robot<br/>(Unitree R1-A7-D · 50Hz CycloneDDS)"]
```

---

## ✨ Highlighted Engineering Work

### 1. Autonomous Takeaway Shelf Inspection & Grasping
- **Spatial Memory & Minimum-Stop Planning**: Map-frame multi-bag tracking (`ShelfBagMemory`) with 1D interval-cover stop planning (reduces 5-bag shelf sweeps from 3 stops to 2, and 3-bag shelves to 1 stop).
- **Hybrid Local OCR + VLM Verification**: On-device **RapidOCR (PP-OCRv6)** with horizontal box stitching & center-priority anti-cross-bag filtering (**95.9%** local phone-tail hit rate on real thermal receipts, ~0.8s/bag) with automatic VLM fallback.
- **Closed-Loop Alignment & Grasp**: Bearing-aligned base approach + wrist D435i closeup inspection + Grounded-SAM2 & 6-DOF Piper MOVE-J grasp.

### 2. Transparent Water-Bottle Mobile Manipulation
- **Open-Vocabulary Detection on Transparent Objects**: Zero-shot **Grounded-SAM2** bottle segmentation (`IoU ~0.97`) with opaque cap/label front-surface depth filtering to overcome RealSense depth holes on clear PET bottles.
- **Cluster-Safe Picking**: Front-row occlusion-aware ranking + upper-neck slim-jaw grasp (`52mm` opening, `13cm` vertical lift) to extract single bottles from tightly packed clusters without toppling neighbors.

### 3. Semantic Door-Passing Navigation (`DoorAssist`)
- **Live Costmap Portal Monitoring**: Samples ~70 occupancy cells across configured doorway portals at 1 Hz to measure continuous passable gap (`max_free_gap_m`), intercepting Nav2 before blind detours.
- **Tiered Assistance & Auto-Resume**: Delegates to an idle `open_door`-capable teammate first, falls back to TTS + console notification, and auto-resumes original navigation as soon as LiDAR/costmap confirms the doorway stays clear.

### 4. Dual-Arm Humanoid Integration (Unitree R1-A7-D)
- **Real-Time Control**: Native CycloneDDS `/cmd_vel` + 50Hz `/lowcmd` upper-body cosine-ramp hold loop with Unitree CRC32, lift control, and interactive SVG joint map.
- **Kinematics & Vision**: Pure-NumPy 7-DOF damped-least-squares IK/FK from URDF, eye-in-hand calibration, and low-latency multicast RTP/H.264 head camera pipeline.

---

## 🛠️ Tech Stack

- **Robotics & Middleware**: ROS 2 (Humble), Nav2, CycloneDDS, MoveIt / Custom Cartesian IK, RealSense D435i / D455
- **AI & Vision**: GroundingDINO, SAM2, FoundationPose, RapidOCR (PP-OCRv6 / ONNX Runtime), Multimodal VLMs
- **Systems & Web**: Python, FastAPI, Asyncio, Docker, NVIDIA Jetson Thor (ARM64 / CUDA), WebRTC / MJPEG

---

## 📦 Core Repositories

- `dijiarong/robot-brain` *(Private)* — Multi-device autonomous agent, semantic navigation, OCR/VLM workflows, and live testbench.
- `dijiarong/robot-grasp` *(Private)* — Grounded-SAM2 open-vocabulary bag & water-bottle grasping runtime.
- `dijiarong/robot-gateway` *(Private)* — Remote WebRTC signaling, telemetry gateway, and cloud console.
