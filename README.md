<div align="center">

# 🚀 YOLO IPC

### High-Performance Object Detection with Inter-Process Communication


**Efficient real-time object detection by leveraging cross-language communication using POSIX shared memory**

[Features](#features) • [Setup Instructions](#setup-instructions) • [Usage Guide](#usage-guide) • [System Architecture](#system-architecture) • [Detailed Docs](#detailed-docs)

</div>

---

## 📋 Project Overview

YOLO IPC is a project showcasing **inter-process communication** (IPC) between C and Python for advanced object detection. Using **POSIX shared memory**, the system transfers YOLOv4-Tiny object detection results in real-time, ensuring zero-copy overhead, enabling efficient performance in cross-language environments.

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🔄 IPC Design
- **Zero-copy data transfer** using POSIX shared memory
- **Lock-free operation** to optimize throughput
- **Cross-language structure mapping** ensuring type safety

</td>
<td width="50%">

### 🎯 Object Detection
- **YOLOv4-Tiny** integration
- **Real-time detection** on images
- **Configurable** thresholds for confidence and NMS

</td>
</tr>
<tr>
<td width="50%">

### 🐍 Python Integration
- **OpenCV** for visualization
- **ctypes** to access C data structures
- **Efficient memory-mapped I/O**

</td>
<td width="50%">

### 🛠️ Developer Experience
- **Simple API** for easy integration
- **Comprehensive documentation** for clarity
- **Flexible** to extend with custom models

</td>
</tr>
</table>

## 🏗️ System Architecture

```mermaid
graph LR
    A[C Program<br/>yolo_ipc.c] -->|Write| B[Shared Memory<br/>/dev/shm/yolo_ipc_shm]
    B -->|Read| C[Python Script<br/>visualize.py]
    A -->|YOLO Inference| D[Detection Results]
    D -->|Serialize| B
    C -->|Deserialize| E[Bounding Boxes]
    E -->|Visualize| F[Annotated Image]
    
    style A fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    style C fill:#50C878,stroke:#2E7D4E,stroke-width:2px,color:#fff
    style B fill:#FFD700,stroke:#B8860B,stroke-width:3px,color:#000
    style F fill:#FF6B6B,stroke:#C92A2A,stroke-width:2px,color:#fff
