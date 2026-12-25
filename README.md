# Intelligent-Vehicle-Detection-System (IVDS) — Enforcement Console

> Full-stack AI-powered traffic surveillance, optical character recognition (ANPR), optical speed tracking, and automated violation enforcement console.

![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/Frontend-React%2019-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Bundler-Vite%208-646CFF?logo=vite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Streaming-Redis-DC382D?logo=redis&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Ant Design](https://img.shields.io/badge/UI-Ant%20Design%206-1677FF?logo=antdesign&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Application Showcase](#application-showcase)
  - [Login](#login)
  - [Dashboard (Dark & Light Themes)](#dashboard)
  - [Vehicle Detail & Motion Clip](#vehicle-detail--motion-clip)
  - [Traffic Velocity & Pattern Analytics](#traffic-velocity--pattern-analytics)
  - [Live Camera Feeds](#live-camera-feeds)
  - [Camera Node Management](#camera-node-management)
  - [ROI & Speed Zone Calibration](#roi--speed-zone-calibration)
  - [Operator & Role Management](#operator--role-management)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#1-backend-setup)
  - [Frontend Setup](#2-frontend-setup)
  - [Environment Variables](#3-environment-variables)
- [API & WebSocket Reference](#api--websocket-reference)
- [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
- [Connecting Your Camera & OCR Pipeline](#connecting-your-camera--ocr-pipeline)
- [Production Build & Deployment](#production-build--deployment)

---

## Overview

The **Intelligent-Vehicle-Detection-System (IVDS)** is a full-stack traffic enforcement platform built with **FastAPI**, **React 19**, **PostgreSQL**, and **Redis**. It ingests real-time detections from edge camera/OCR pipelines (e.g., YOLO + PaddleOCR/EasyOCR), computes and stores vehicle telemetry, streams live camera frames over WebSockets, supports interactive ROI and speed-zone calibration, and provides rich analytics with Excel report exports.

---

## Key Features

- **Real-Time Enforcement Dashboard**: Paginated vehicle capture feed with camera counts, total captures, collapsible telemetry filters (camera, vehicle type, license plate, speed range, date/time), instant search, and one-click **XLSX export**.
- **Vehicle Capture Inspection & Motion Replay**: Full-scene snapshot, cropped license plate inspection, raw neural OCR readout, editable telemetry attributes, and **motion video clip replay**.
- **Traffic Velocity & Pattern Analytics**: Interactive charts (vehicle classification breakdown, velocity distribution spectrum, daily enforcement volume trend, and camera throughput density) with multi-filter controls.
- **Live Camera Streaming**: Low-latency WebSocket streaming powered by Redis frame buffers (`WS /cameras/{camera_id}/ws` and batch `WS /cameras/ws/stream`).
- **Camera Node & Zone Calibration**: Add/toggle/manage RTSP camera nodes and draw polygonal **ROI** and speed-gate zones on camera snapshots using Konva.
- **Dynamic Theme System**: 3-way **Dark / Light / System** mode switcher with zero-flicker `localStorage` persistence.
- **Full-Screen AI Vision Login**: Animated perspective highway simulation, multi-vehicle tracking visuals, optical laser ANPR scanner, and Doppler radar effects.
- **Role-Based Access Control**: JWT-authenticated API and UI gated across **Admin**, **Operator**, and **Viewer** roles, plus a sign-out confirmation dialog and route transition progress bar.

---

## System Architecture

```mermaid
flowchart LR
    Edge["Edge Camera / OCR Pipeline\n(YOLO + OCR)"] -->|POST /vehicles\nmultipart/form-data| API["FastAPI Backend\n(backend/app/)"]
    RTSP["RTSP Camera Streams"] -->|frame & fps buffers| Redis["Redis\n(Live Frames)"]
    Redis --> API
    API <--> DB["PostgreSQL\n(users, camera, zones, vehicle_data)"]
    API <--> Media["Local Media Store\n(backend/media/)"]
    API -->|REST + JWT & WebSockets| UI["React 19 + Vite Console\n(frontend/src/)"]
```

---

## Application Showcase

### Login

Full-screen AI vision login screen featuring an animated highway surveillance backdrop and operator authentication.

![AI Vision Login Screen](docs/assets/login.png)

---

### Dashboard

Central enforcement telemetry console with live capture counts, collapsible filters, license plate badges, velocity indicators, and Excel report export.

#### Dark Mode (Default)
![Enforcement Dashboard - Dark Mode](docs/assets/dashboard.png)

#### Light Mode
![Enforcement Dashboard - Light Mode](docs/assets/dashboard-light.png)

---

### Vehicle Detail & Motion Clip

Inspect individual vehicle capture records with full-scene snapshot, cropped license plate image, editable telemetry attributes, and motion video playback.

![Vehicle Capture Detail Record](docs/assets/vehicle-detail.png)

**Motion Video Clip (Converted to GIF)** — Sample capture (`MH49BW2973`, Car, `24.6 km/h`, Main Gate):

<div align="center">
  <img src="docs/assets/vehicle-motion.gif" alt="Vehicle Motion Video Clip - MH49BW2973" width="720" />
</div>

---

### Traffic Velocity & Pattern Analytics

Monitor vehicle classification breakdown, velocity distribution brackets, daily capture trends, and throughput across camera nodes.

![Traffic Velocity and Pattern Analytics](docs/assets/analysis.png)

---

### Live Camera Feeds

Real-time surveillance grid fed by Redis-backed WebSocket streams. *(Requires Redis and an active stream producer populating `frame:<camera_id>` keys.)*

![Live Camera Feeds](docs/assets/live-feeds.png)

---

### Camera Node Management

Register, activate/disable, and manage RTSP camera nodes connected to the detection pipeline.

![Camera Node Management](docs/assets/camera-manager.png)

---

### ROI & Speed Zone Calibration

Interactive canvas built with Konva for drawing and managing polygonal ROI and speed-gate zones directly on camera snapshots.

![ROI and Speed Zone Calibration](docs/assets/zone-manager.png)

---

### Operator & Role Management

Admin-only panel for creating operators, managing roles, toggling active status, and revoking access.

![Operator and Role Management](docs/assets/admin.png)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, SQLAlchemy 2, Pydantic Settings, OpenCV, OpenPyXL |
| **Authentication** | JWT (`python-jose`), bcrypt (`passlib`), OAuth2 Password Bearer |
| **Database & Cache** | PostgreSQL (`psycopg2-binary`), Redis (`redis` async client for live frame streaming) |
| **Frontend** | React 19, Vite 8, React Router 7, Axios, Ant Design 6, Tailwind CSS 3 |
| **Charts & Canvas** | Recharts 3, Konva / React-Konva, Lucide React, NProgress |

---

## Project Structure

```text
speed_ocr/
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   │   ├── auth.py          # Login, current user profile, logout
│   │   │   ├── cameras.py       # Camera node CRUD
│   │   │   ├── users.py         # Admin operator/user management
│   │   │   ├── vehicles.py      # Telemetry query, ingest, stats, analysis, export, live WS
│   │   │   └── zones.py         # ROI & speed-gate zone CRUD
│   │   ├── config.py            # Pydantic environment configuration
│   │   ├── database.py          # SQLAlchemy engine & session management
│   │   ├── deps.py              # Auth & RBAC dependencies
│   │   ├── main.py              # FastAPI app, Redis WS streaming, /cameras/{id}/snapshot
│   │   ├── models.py            # SQLAlchemy ORM models (User, Camera, VehicleData, Zone)
│   │   ├── schemas.py           # Pydantic request/response schemas
│   │   └── security.py          # Password hashing & JWT helpers
│   ├── media/                   # Uploaded screenshots, plate crops, and video clips
│   ├── .env.example
│   ├── requirements.txt
│   └── seed_admin.py            # CLI script to seed the initial admin operator
├── frontend/
│   ├── public/                  # Static icons & favicon
│   ├── src/
│   │   ├── api/client.js        # Axios client & base URL config
│   │   ├── components/          # Layout, ThemeSwitcher, PlateBadge, SpeedReadout, modals
│   │   ├── context/             # AuthContext, ThemeContext
│   │   ├── pages/               # Login, AutoLogin, Dashboard, VehicleDetail, Live, Analysis, CameraManager, ZoneManager, Admin
│   │   ├── theme/antdTokens.js  # Ant Design light/dark theme tokens
│   │   └── App.jsx              # Code-split routes & guards
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
├── docs/
│   └── assets/                  # README screenshots & vehicle-motion.gif
├── speed_ocr.sql                # PostgreSQL schema
└── start.sh                     # Linux startup script for backend & orchestrator
```

---

## Getting Started

### Prerequisites

- **Python 3.11+**
- **Node.js 18+** & **npm**
- **PostgreSQL** (with schema from `speed_ocr.sql` applied)
- **Redis** *(optional for REST/UI pages; required for live camera WebSocket frame streaming)*

### 1. Backend Setup

```bash
cd backend
python3 -m venv venv
# Windows (PowerShell): .\venv\Scripts\Activate.ps1
# Linux / macOS:        source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# Edit .env with your DATABASE_URL, SECRET_KEY, CORS_ORIGINS, REDIS_HOST, and REDIS_PORT

# Create the initial admin operator account:
python seed_admin.py admin YourStrongPassword123

# Run development server (port 8001 matches frontend/.env):
uvicorn app.main:app --reload --port 8001
```

- **Swagger UI**: `http://localhost:8001/docs`
- **ReDoc**: `http://localhost:8001/redoc`
- **Health Check**: `http://localhost:8001/health`

### 2. Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
# Ensure VITE_API_BASE matches your backend URL (e.g., http://localhost:8001)
npm run dev
```

Open the URL printed by Vite (e.g., `http://localhost:5178` or `http://localhost:5173`) and sign in with your seeded credentials. Make sure that origin is listed in `backend/.env` under `CORS_ORIGINS`.

### 3. Environment Variables

#### Backend (`backend/.env`)

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `DATABASE_URL` | PostgreSQL connection URI | `postgresql://user:pass@localhost:5432/speed_ocr` |
| `SECRET_KEY` | JWT signing secret | *(strong random string)* |
| `ALGORITHM` | JWT signing algorithm | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime in minutes | `480` |
| `SPEED_LIMIT_KMH` | Global violation threshold | `60.0` |
| `MEDIA_ROOT` | Directory for uploaded media files | `./media` |
| `CORS_ORIGINS` | Comma-separated allowed frontend origins | `http://localhost:5178` |
| `REDIS_HOST` | Redis server hostname | `localhost` |
| `REDIS_PORT` | Redis server port | `6379` |

#### Frontend (`frontend/.env`)

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `VITE_API_BASE` | FastAPI backend base URL | `http://localhost:8001` |
| `VITE_SPEED_OCR` | Frontend public URL | `http://localhost:5178/` |
| `VITE_DEFAULT_THEME` | Initial UI theme (`dark`, `light`, or `system`) | `dark` |

---

## API & WebSocket Reference

### Auth & Operators

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth/login` | Authenticate operator credentials and return JWT access token |
| `GET` | `/auth/me` | Retrieve active operator profile and role |
| `POST` | `/auth/logout` | Clear active session token |
| `GET` | `/users` | List all operators *(admin only)* |
| `POST` | `/users` | Create a new operator *(admin only)* |
| `PATCH` | `/users/{user_id}` | Update operator role, password, or active state *(admin only)* |
| `DELETE` | `/users/{user_id}` | Delete an operator *(admin only)* |

### Vehicle Telemetry

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/vehicles` | Paginated, filtered telemetry (`camera_id`, `vehicle_type`, `license_plate`, `min_speed`, `max_speed`, `overspeed_only`, `date_from`, `date_to`, `page`, `page_size`) |
| `GET` | `/vehicles/stats` | Summary metrics, daily totals, and overspeed counts |
| `GET` | `/vehicles/analysis` | Aggregated datasets for classification, velocity brackets, and daily trends |
| `GET` | `/vehicles/types` | Distinct detected vehicle types |
| `GET` | `/vehicles/camera-counts` | Capture counts grouped by camera node |
| `GET` | `/vehicles/export` | Download filtered telemetry report as `.xlsx` |
| `GET` | `/vehicles/{vehicle_id}` | Fetch single vehicle capture record |
| `POST` | `/vehicles` | Multipart ingest endpoint for OCR pipelines (screenshot, plate crop, optional video) |
| `PATCH` | `/vehicles/{vehicle_id}` | Update vehicle classification, plate text, or velocity |
| `DELETE` | `/vehicles/{vehicle_id}` | Delete a capture record |

### Cameras & Zones

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/cameras` | List registered camera nodes (`active_only` filter supported) |
| `GET` | `/cameras/{camera_id}` | Retrieve a single camera node |
| `POST` | `/cameras` | Register a new RTSP camera node |
| `PUT` | `/cameras/{camera_id}` | Update camera metadata or active status |
| `DELETE` | `/cameras/{camera_id}` | Remove a camera node (cascades its zones) |
| `GET` | `/cameras/{camera_id}/snapshot` | Capture a JPEG snapshot frame from the camera RTSP source |
| `GET` | `/zones` | List calibration zones (`camera_id`, `active_only` filters supported) |
| `GET` | `/zones/{zone_id}` | Retrieve a single calibration zone |
| `POST` | `/zones` | Create an ROI or speed-gate zone |
| `PUT` | `/zones/{zone_id}` | Update zone geometry, type, distance, or status |
| `DELETE` | `/zones/{zone_id}` | Delete a calibration zone |

### WebSockets

| Endpoint | Description |
| :--- | :--- |
| `WS /vehicles/ws/live?token=<jwt>` | Broadcasts newly ingested vehicle captures in real time |
| `WS /cameras/{camera_id}/ws?token=<jwt>` | Streams binary JPEG frames for a single camera from Redis |
| `WS /cameras/ws/stream?token=<jwt>` | Batch-streams base64 frames and FPS metadata for all active cameras |

*Uploaded media files are stored under `backend/media/` (`screenshots/`, `plates/`, `videos/`) and served at `/media/...`.*

---

## Role-Based Access Control (RBAC)

| Role | Permissions |
| :--- | :--- |
| **Admin** | Full system control: operator management, camera node setup, speed zone calibration, telemetry editing/deletion, and exports. |
| **Operator** | Telemetry inspection, live surveillance feeds, capture editing, camera/zone management, search, and XLSX export. |
| **Viewer** | Read-only access to dashboard statistics, telemetry search, analytics, capture details, and live camera streams. |

---

## Connecting Your Camera & OCR Pipeline

Any external detection script, camera node, or edge inference device (e.g., YOLO + PaddleOCR / EasyOCR) can ingest captures via multipart `POST /vehicles`:

```python
import requests

url = "http://localhost:8001/vehicles"
payload = {
    "vehicle_type": "car",
    "license_plate_text": "MH31GG4082",
    "license_plate_raw_ocr": "MH 31 GG 4082",
    "speed": 40.1,
}
files = {
    "screenshot": open("frame_capture.jpg", "rb"),
    "license_plate_image": open("plate_crop.jpg", "rb"),
    # Optional motion verification video clip:
    # "video": open("vehicle_clip.mp4", "rb"),
}

response = requests.post(url, data=payload, files=files)
print(response.json())
```

---

## Production Build & Deployment

Build the optimized, code-split frontend bundle:

```bash
npm --prefix frontend run build
```

Output is generated in `frontend/dist/`. On Linux hosts, [start.sh](start.sh) provides a reference startup script for running the FastAPI backend alongside your detection orchestrator.
