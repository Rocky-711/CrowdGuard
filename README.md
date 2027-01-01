# CrowdGuard – Real-Time AI Crowd Management Alerting System

> **Powered by YOLO11 (Ultralytics latest) · ByteTrack · Flask · OpenCV**

A production-ready, modular crowd analysis system that detects, tracks, and alerts on dangerous crowd conditions in real time — on GPU servers, edge devices (Raspberry Pi 5, Jetson Nano/Xavier), or standard laptops.

---

## ✨ Features

| Category | Capability |
|---|---|
| **Detection** | YOLO11n/s/m (latest Ultralytics) · FP16 GPU · Configurable conf & NMS |
| **Tracking** | ByteTrack · stable IDs · session unique count · no duplicates |
| **Zones** | N×M density grid · people/m² · overcrowding flags · colour overlay |
| **Heatmap** | Rolling Gaussian heatmap · decay · JET colormap blend |
| **Behavior** | Surge detection · rapid movement · panic cluster analysis |
| **Alerts** | Red overlay · sound alarm · SMS (Twilio) · Email (SMTP) · Telegram bot |
| **Dashboard** | Live MJPEG feed · Chart.js trend · zone grid · alert table · CSV export |
| **Deployment** | Windows · Linux · RPi 5 · Jetson Nano/Xavier |

---

## 📁 Folder Structure

```
Crowd/
├── core/
│   ├── detector.py        # YOLO11 person detection (CUDA/MPS/CPU)
│   ├── tracker.py         # ByteTrack multi-object tracking
│   ├── zone_analyzer.py   # Zone density analysis & overcrowding
│   ├── heatmap.py         # Rolling crowd heatmap overlay
│   └── behavior.py        # Surge / rapid movement / panic detection
│
├── alerts/
│   ├── alert_manager.py   # Threshold logic, red overlay, event logging
│   ├── notifier.py        # Twilio SMS · SMTP Email · Telegram Bot
│   └── sound_alert.py     # Cross-platform alarm (pygame / winsound)
│
├── utils/
│   ├── logger.py          # CSV + console event logger (IST timestamps)
│   └── video_source.py    # Thread-buffered webcam / RTSP / file reader
│
├── templates/
│   └── index.html         # Dark glassmorphism dashboard
├── static/
│   ├── style.css          # Dashboard styles
│   ├── dashboard.js       # Real-time polling, Chart.js, zone render
│   └── sounds/            # Auto-generated WAV alarm tones
│
├── models/                # YOLO weights (auto-downloaded first run)
├── logs/                  # events.csv alert log
│
├── config.py              # All tunable parameters
├── app.py                 # Flask web server
├── main.py                # CLI entry point
├── requirements.txt
└── .env.example
```

---

## ⚡ Quick Start

### 1. Clone / download and navigate into the project
```bash
cd Crowd
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux / macOS:
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```
> **GPU users:** install the CUDA-enabled PyTorch first (see [pytorch.org](https://pytorch.org/get-started/locally/)) then run pip install.

### 4. Configure secrets (optional for alerts)
```bash
cp .env.example .env
# Edit .env with your Twilio / SMTP / Telegram credentials
```

### 5. Run 🚀
```bash
# Webcam, small model, dashboard on
python main.py

# Specific options
python main.py --source 0 --model nano --threshold 8

# Video file, headless
python main.py --source crowd_video.mp4 --no-display

# With heatmap overlay
python main.py --heatmap

# Edge device (no OpenCV window)
python main.py --no-display --model nano
```

### 6. Open the dashboard
Navigate to **http://localhost:5000** in your browser.

---

## 🧠 Model Selection Guide

| Model | Weight | Speed | Accuracy | Best For |
|---|---|---|---|---|
| **nano** | `yolo11n.pt` | ~60 FPS (GPU) / ~15 FPS (CPU) | ★★☆ | RPi 5, Jetson Nano, low-power edge |
| **small** | `yolo11s.pt` | ~40 FPS (GPU) / ~8 FPS (CPU) | ★★★ | Jetson Xavier, laptops (**recommended**) |
| **medium** | `yolo11m.pt` | ~25 FPS (GPU) | ★★★★ | Workstations, cloud GPU |
| **large** | `yolo11l.pt` | ~15 FPS (GPU) | ★★★★★ | High-accuracy surveillance servers |

> **Why YOLO11?** YOLO11 is the latest Ultralytics architecture (2024), delivering better accuracy per FLOP than YOLOv8 with the same weight file interface. The system falls back to YOLOv8 if YOLO11 weights are unavailable — simply set `USE_YOLO11 = False` in `config.py`.

---

## ⚙️ Configuration Reference (`config.py`)

| Parameter | Default | Description |
|---|---|---|
| `MODEL_SIZE` | `"small"` | YOLO model variant |
| `CONFIDENCE_THRESHOLD` | `0.40` | Detection confidence floor |
| `IOU_THRESHOLD` | `0.45` | NMS IoU threshold |
| `CROWD_THRESHOLD` | `10` | People count → alert fires |
| `DENSITY_THRESHOLD` | `0.5` | people/m² → zone overcrowded |
| `ZONE_ROWS / COLS` | `3 / 4` | Zone grid dimensions |
| `FRAME_AREA_M2` | `50.0` | Real-world camera coverage (m²) |
| `ALERT_COOLDOWN_SEC` | `15` | Minimum seconds between alerts |
| `HEATMAP_DECAY` | `0.92` | Heatmap fade rate |
| `ENABLE_SMS/EMAIL/TELEGRAM` | `False` | Alert channel switches |

---

## 🔔 Alert Channels Setup

### Twilio SMS
1. Create account at [twilio.com](https://twilio.com)
2. Get Account SID, Auth Token, and a From number
3. Fill in `.env` → set `ENABLE_SMS = True` in `config.py`

### Gmail / SMTP Email
1. Enable 2FA on Gmail → create an **App Password**
2. Fill SMTP fields in `.env` → set `ENABLE_EMAIL = True`

### Telegram Bot
1. Message [@BotFather](https://t.me/BotFather) → `/newbot`
2. Get the bot token, then message your bot to get the Chat ID
3. Fill in `.env` → set `ENABLE_TELEGRAM = True`

---

## 📊 Dashboard Overview

| Panel | Description |
|---|---|
| **Live Feed** | MJPEG stream with bounding boxes, zone overlay, HUD |
| **Metrics** | Live count, session unique total, peak density/m², FPS |
| **Trend Chart** | 60-second rolling people count with alert threshold line |
| **Zone Grid** | Per-zone count and density (green → orange → red pulsing) |
| **Alert History** | Last 50 events with export to CSV |
| **Threshold Slider** | Adjust alert threshold live without restarting |

---

## 🖥️ Deployment Notes

### Raspberry Pi 5
```bash
# Use nano model, disable OpenCV window
python main.py --model nano --no-display --source 0
```

### NVIDIA Jetson Nano
```bash
# Install PyTorch for Jetson from NVIDIA JetPack
# Then run with nano or small model
python main.py --model small --source /dev/video0
```

### RTSP IP Camera
```bash
python main.py --source "rtsp://admin:password@192.168.1.64:554/stream"
```
