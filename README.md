# PiStreamBridge 🌉📡

**PiStreamBridge** is a robust and lightweight continuous video relay solution (24/7), designed to run on a **Raspberry Pi 4**. The system captures a feed from an IP camera (via RTSP), transcodes it with text/graphic overlays, and broadcasts it live to YouTube (via RTMP).

The project focuses on **resilience**, **automation**, and **monitoring**, ensuring the stream remains active at all times with minimal manual intervention.

---

## 🎯 Objectives

*   **24/7 Streaming:** Stable conversion from RTSP to RTMP.
*   **Auto-Recovery:** Automatic restart of failed processes (via `autoheal`).
*   **Efficiency:** Optimized for ARM hardware (Raspberry Pi), with low resource consumption.
*   **Observability:** Complete monitoring of system metrics and stream status (Prometheus + Grafana).

## 🏗️ Architecture

The system is entirely "dockerized," facilitating deployment and management.

### Tech Stack
*   **Hardware:** Raspberry Pi 4 (4GB RAM recommended)
*   **OS:** Raspberry Pi OS Lite (64-bit)
*   **Core:** Docker Engine + Docker Compose
*   **Transcoding:** `ffmpeg` (LinuxServer.io image)
*   **Monitoring:**
    *   `Prometheus` (Metrics collection and alert rules)
    *   `Grafana` (Visualization and Dashboards)
    *   `cAdvisor` (Container metrics)
    *   `node-exporter` (Host metrics)
*   **Resilience:** `willfarrell/autoheal` (Monitors Docker healthchecks and restarts "unhealthy" containers)

---

## 🚀 Features

### 1. Video Transcoding (`yt-bridge`)
The main container uses **FFmpeg** to:
*   Receive RTSP input from the camera (e.g., Imou).
*   Apply *overlays* (text, logos, clocks).
*   Encode audio (AAC) and video (H.264) efficiently.
*   Push to the YouTube Live RTMP endpoint.

### 2. Autoheal
A dedicated container watches the *health* status of other services. If `ffmpeg` fails or the connection drops, `autoheal` detects the `unhealthy` state and automatically restarts the container.

### 3. Monitoring and Alerts
Prometheus collects metrics every 10 seconds.
*   **Key Metrics:** CPU Usage, Memory, Disk I/O, Container Status (UP/DOWN).
*   **Alert Rules (Configured):**
    *   `YTBridgeContainerDown`: Fires if the stream goes down (container not detected > 2m).
    *   `YTBridgeHighCPU`: Fires if CPU consumption is excessive (>90% for 5m).
    *   `YTBridgeHighMemory`: Fires if RAM usage exceeds 2GB.
    *   `YTBridgeRestarted`: Logs when the service restarts.

*🚧 **Coming Soon:** Alert integration via Telegram Bot.*

## ⚙️ Configuration

Copy the `.env.example` file to `.env` and customize these variables:

*   **`RTSP_URL`**: Your IP Camera source URL (e.g., `rtsp://user:pass@192.168.1.100:554/...`).
*   **`YT_RTMP`**: Your YouTube Live ingestion URL (e.g., `rtmp://a.rtmp.youtube.com/live2/YOUR-KEY`).
*   **`OVERLAY_TEXT`**: Text to display on top of the video.
    *   Examples: `My Live Stream`, `Cam 1 - %{localtime}`.

---

## 📂 File Structure (Example)

```plaintext
/home/user/homelab/
├── docker-compose.yml       # Orchestration of all services
├── Monitoring/
│   ├── prometheus/
│   │   ├── prometheus.yml   # Scrape configuration
│   │   └── alert_rules/     # Alert rules
│   │       └── ytbridge_alerts.yml
│   └── grafana/             # Persistent Grafana data
└── .env                     # Secrets (RTSP URL, Stream Key)
```

## 📊 Grafana Dashboards

The system integrates imported dashboards for quick visualization:
1.  **Docker & cAdvisor Overview:** General view of all containers.
2.  **Node Exporter Full:** Raspberry Pi health (temperature, load, disk).
3.  **FFmpeg / Stream Metrics:** Focused on the specific resource consumption of the stream process.

### Screenshot Gallery

| Dashboard Overview | Metrics Detail | Stream Status |
|:---:|:---:|:---:|
| ![Dashboard Overview](Screenshots/dashboard_overview.png) | ![Metrics Detail](Screenshots/grafana_metrics.png) | ![Stream Status](Screenshots/stream_status.png) |

## 🛠️ Useful Commands

**Check container status:**
```bash
docker ps -a
```

**View stream logs:**
```bash
docker logs -f yt-bridge
```

**Restart monitoring services:**
```bash
docker restart prometheus
```

---

## 📝 Implementation Notes

*   **Network:** Containers communicate via an internal bridge network (`monitoring`), isolating traffic.
*   **Security:** Critical ports are not exposed to the public internet (access via WireGuard VPN or local network).

---
**Author:** Ricardo Guimarães
**Version:** 1.0 (Dec 2025)
