# NetFix RAN Telco Platform

An end-to-end, enterprise-grade Telecom Radio Access Network (RAN) Drive-Test Data Processing, ML-Powered Anomaly Detection, Interactive Root Cause Analysis (RCA), 4G/5G Site Planning Intelligence, and Spatial GIS Visualization Platform.

The platform processes raw drive-test datasets and site planning workbooks, performs multi-stage statistical and deep learning anomaly detection, maps root-cause network degradation drivers using a deterministic rule engine, detects physical and frequency PCI clashes, and provides plain-language executive diagnostic narratives via local or cloud LLMs.

---

## 📋 Table of Contents

- [⚡ Quick Start Guide (From Clone to Launch)](#-quick-start-guide-from-clone-to-launch)
- [Overview & Architecture](#-overview--architecture)
- [Key Features](#-key-features)
- [Repository Structure](#-repository-structure)
- [Detailed Component Breakdown](#-detailed-component-breakdown)
  - [1. Web Frontend (`front_end/`)](#1-web-frontend-front_end)
  - [2. NetFix Orchestration Backend (`netfix-backend`)](#2-netfix-orchestration-backend-netfix-backend)
  - [3. Planning Intelligence Backend (`Platform/Planning Intelligence/backend`)](#3-planning-intelligence-backend)
  - [4. RAN Data Cleaning Service (`ran-cleaning-service`)](#4-ran-data-cleaning-service-ran-cleaning-service)
  - [5. RAN Anomaly Detection Service (`ran-anomaly-service`)](#5-ran-anomaly-detection-service-ran-anomaly-service)
  - [6. KPI Labeling & Reason Matching Services](#6-kpi-labeling--reason-matching-services)
- [System Data Flow](#-system-data-flow)
- [Prerequisites](#-prerequisites)
- [Deployment Options](#-deployment-options)
  - [Option A: Containerized Setup (Recommended)](#option-a-containerized-setup-recommended)
  - [Option B: Manual / Development Setup](#option-b-manual--development-setup)
- [API Reference](#-api-reference)
- [Configuration & Environment Variables](#-configuration--environment-variables)
- [Data Storage & MongoDB Collections](#-data-storage--mongodb-collections)
- [Troubleshooting & Logs](#-troubleshooting--logs)

---

## ⚡ Quick Start Guide (From Clone to Launch)

If you want to install, launch, and use the platform immediately without reading the full technical documentation, follow these simple steps:

### Step 1: Clone Repository
```bash
git clone https://github.com/mogahed22/NetFix-Platform.git
cd path/to/the/NetFix-Platform
```

### Step 2: Verify Prerequisites
Ensure **Docker** and **Docker Compose** are installed on your machine:
```bash
docker --version
docker compose version
```

### Step 3: Launch Platform
Run a single command to build and launch all 6 containerized microservices:
```bash
docker compose up -d
```
*This starts the Frontend (Nginx + React), Anomaly Backend (FastAPI), Planning Backend (FastAPI), MongoDB, Redis, and Ollama LLM engine.*

### Step 4: Open in Browser
Navigate to:
👉 **[http://localhost:5173](http://localhost:5173)**

### Step 5: Select Engineering Portal Role
When registering or signing in, select your role:
* 🚀 **Optimization Engineer (RAN Optimization Portal)**: Access drive-test dataset upload (`.pkl`), 19-stage anomaly detection, interactive Plotly visual QC, and DeepSeek-R1 / Llama 3.1 Root Cause Analysis (RCA).
* 📊 **Planning Engineer (Planning Intelligence Portal)**: Access site workbook reasoning, PCI/frequency clash detection, site expansion, Voronoi cell comparison, and the autonomous OCTO AI agent.

---

## 📡 Overview & Architecture

Modern cellular networks generate complex drive-test and telemetry data. Identifying performance bottlenecks, coverage holes, interference, and throughput degradation requires combining spatial analysis, statistical modeling, machine learning, and domain expert reasoning.

The **NetFix RAN Telco Platform** unifies these tasks into a seamless **Two-Phase Architecture** centered around a persistent **Analysis Session**:

```
 ┌────────────────────────────────────────────────────────────────────────────────────────┐
 │                               PHASE 1: AUTOMATIC INGESTION                             │
 │                                                                                        │
 │   Raw PKL Drive-Test   ──►   RAN Data Cleaning   ──►   Multi-Model Anomaly Detection   │
 │         Data                      (11 Stages)                  (19 Stages)             │
 │                                                                     │                  │
 │                                                                     ▼                  │
 │                                                         Persist Analysis Session       │
 │                                                              (MongoDB)                 │
 └──────────────────────────────────────────────────────────────────┬─────────────────────┘
                                                                    │
 ┌──────────────────────────────────────────────────────────────────▼─────────────────────┐
 │                              PHASE 2: INTERACTIVE RCA & DIAGNOSTICS                    │
 │                                                                                        │
 │   Custom KPI Thresholds   ──►   KPI Labeling   ──►   Deterministic Rule-Based        │
 │      (User Input)             (Good/Accept/Poor)        Cause Matching Engine        │
 │                                                                     │                  │
 │                                                                     ▼                  │
 │                                                           AI Diagnostic Narrative      │
 │                                                          (Ollama Llama3.1 / Claude)    │
 └────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Phase 1 (Automatic, runs once per upload):** Cleans drive-test pickle data, extracts spatial/temporal window features, runs statistical scoring, ML cross-validation (Histogram Gradient Boosting), PyTorch LSTM temporal models, and statistical-ML-LSTM fusion. Results are stored in MongoDB.
- **Phase 2 (Interactive, re-runnable):** Evaluates cellular KPI thresholds against network standards, applies deterministic rule-based root cause matching, and prompts an LLM to generate actionable troubleshooting steps and executive summaries.

---

## ✨ Key Features

- 🛰️ **Full RAN Data Pipeline:** 11-stage cleaning + 19-stage anomaly detection with zero data leakage.
- 📊 **Advanced Anomaly Fusion:** Blends robust z-scores, P75 expected throughputs, HGB ML models, and PyTorch LSTM sequence predictions.
- 🗺️ **Interactive GIS Map:** Real-time visualization of drive-test trajectories, cell tower locations (PCI/ECI), signal coverage (RSRP/RSRQ/SINR), and anomaly pinpoints.
- 🎯 **Rule-Based Root Cause Matching:** Deterministic matching against a 34-reason cellular degradation taxonomy without non-deterministic embedding errors.
- 🤖 **AI Copilot & Diagnostic Explanations:** Multi-mode assistant (Chat & Deep Reasoning) backed by local Ollama (`llama3.1`, `deepseek-r1`) or Anthropic Claude API.
- 📈 **Visualization Gallery:** Automatically renders and exports PNG and standalone interactive Plotly HTML quality plots, KPI boxplots, cumulative distribution functions, and anomaly heatmaps.
- 📐 **Planning Intelligence & OCTO Agent:** Site expansion planning, physical & modulo PCI clash detection, Voronoi cell coverage comparison, and autonomous workbook reasoning.
- 🐳 **100% Containerized Microservices:** Fully orchestrated via Docker Compose with dedicated containers for Frontend (Node.js + Nginx), NetFix Anomaly API, Planning API, MongoDB, Redis, and local Ollama runtime.

---

## 📂 Repository Structure

```
Platform/
├── docker-compose.yml                         # Unified 6-Service Docker Compose Orchestration
├── README.md                                  # Platform Documentation & Quick Start Guide
│
├── front_end/                                 # Web Frontend Application & Container Setup
│   └── Generate Deliverables/
│       ├── Dockerfile                         # Multi-Stage Build (Node 20 Builder -> Nginx Runtime)
│       ├── nginx.conf                         # Reverse Proxy (/api/ -> NetFix Backend, SPA fallback)
│       ├── src/
│       │   ├── App.tsx                        # Main Dual-Portal App (Optimization & Planning)
│       │   ├── InteractiveMapView.tsx         # Leaflet/Custom GIS Interactive Map
│       │   ├── api.ts                         # REST API integration layer
│       │   └── index.css                      # Tailwind CSS styling & theme setup
│       ├── package.json                       # React 18, Vite, Recharts, Lucide Dependencies
│       └── vite.config.ts                     # Vite bundler configuration
│
├── Planning Intelligence/                     # RAN Planning & OCTO Agent Module
│   ├── backend/                               # FastAPI Planning Intelligence Server & OCTO
│   └── frontend/                              # Planning Intelligence UI components
│
└── ran-telco-platform_tar_flag/
    └── ran-telco-platform/                    # Core Backend & Microservices
        ├── docker/
        │   └── netfix-backend/Dockerfile      # FastAPI NetFix Backend Dockerfile
        ├── netfix-backend/                    # Two-Phase FastAPI Orchestration Server & CLI
        │   ├── src/netfix_backend/
        │   │   ├── api/main.py                # REST API routers & auth controllers
        │   │   ├── domain/                    # AnalysisSession domain models
        │   │   ├── infra/                     # MongoDB & In-Memory session repositories
        │   │   ├── orchestration/             # Phase 1 & Phase 2 execution workflows
        │   │   ├── rules/                     # Deterministic cause-matching catalog
        │   │   └── services/                  # Business logic wrappers around subservices
        │   └── pyproject.toml
        │
        ├── ran-cleaning-service/              # 11-stage modular drive-test cleaning pipeline
        ├── ran-anomaly-service/               # 19-stage modular anomaly detection pipeline
        ├── ran-kpi-labeling-service/          # Threshold evaluation service (Good/Acceptable/Poor)
        └── ran-reason-matching-service/       # Root cause taxonomy matching
```

---

## 🔍 Detailed Component Breakdown

### 1. Web Frontend (`front_end/`)

Built with **React 18**, **TypeScript**, **Vite**, **Tailwind CSS**, **Recharts**, and **Lucide React**, fully containerized using **Node.js** and **Nginx**.

- **Containerized Architecture (`platform-frontend`):**
  - **Multi-stage Dockerfile**: Stage 1 uses `node:20-alpine` to build production Vite assets; Stage 2 bundles static assets into a lightweight `nginx:alpine` runtime.
  - **Nginx API Reverse Proxy**: `nginx.conf` proxies `/api/` requests directly to `platform-netfix-backend:8000/` and handles SPA client-side routing (`try_files $uri $uri/ /index.html`).
  - **Large File Support**: Configured `client_max_body_size 1000M` to support large drive-test telemetry datasets up to 1GB.
- **Dual-Portal Access & User Authentication:** Supports role-based access for **Optimization Engineers** and **Planning Engineers**.
- **Data Ingestion Portal:** Drag-and-drop file uploader accepting raw `.pkl`, `.pickle`, `.parquet`, and `.csv` telemetry files with live speed (MB/s) and progress tracking.
- **Executive Dashboard:** High-level overview of total anomalies, severity distribution, cellular KPI averages, and recent analysis sessions.
- **GIS Trajectory Map:** Interactive map displaying GPS drive-test trajectories, cell tower sites, PCI clusters, and pinpoint anomaly markers with detailed tooltip metadata.
- **Root Cause Analysis Inspector:** Deep-dive interface for inspecting specific incidents, viewing matched underlying network causes, reviewing key evidence metrics, and reading AI-generated mitigation strategies.
- **Interactive Visualizations:** Chart gallery displaying generated distribution plots, empirical CDFs, and standalone Plotly HTML figures.
- **AI Copilot Chat & OCTO Agent:** Embedded assistants for real-time natural language queries over telemetry datasets and site planning workbooks.

### 2. NetFix Orchestration Backend (`netfix-backend`)

The central coordination engine built with **FastAPI** and **Python 3.11**.

- Unifies data cleaning, anomaly detection, threshold evaluation, and AI explanations under a single **Analysis Session**.
- Exposes a **REST API** (`http://localhost:8000`) and an administrative **CLI** (`netfix-backend`).
- Implements deterministic rule-based root cause matching using the condition catalog (`rules/condition_catalog.py`), eliminating non-deterministic LLM classification errors.
- Connects to local **Ollama** instances (`llama3.1`, `deepseek-r1`) or **Anthropic Claude** for narrative generation.

### 3. Planning Intelligence Backend (`Platform/Planning Intelligence/backend`)

A specialized service for 4G/5G site planning, PCI clash detection, cell assignment, Voronoi coverage analysis, and workbook reasoning powered by the **OCTO** AI agent (`http://localhost:8001`).

### 4. RAN Data Cleaning Service (`ran-cleaning-service`)

Executes an 11-stage modular pipeline (`ran-clean`):

| Stage | Module | Description |
|---|---|---|
| **01** | `01_imports_and_settings.py` | Environment setup, directory allocation, headless matplotlib configuration. |
| **02-04** | Helper Modules | General utilities, data profiling, geo/time conversion helpers. |
| **05-06** | `05_load_raw_pickle.py`, `06_profile...` | Ingests raw drive-test pickle files, constructs cleaning plans. |
| **07-08** | Feature & Column Detection | Derives spatial/temporal attributes, detects canonical LTE throughput columns. |
| **09-10** | Filtering & Alias Mapping | Expands event/activity tables, filters LTE-DL records. |
| **11** | `11_quality_bins_flags...` | Computes quality bins, neighbor cell aggregates, and event-window features. |

### 5. RAN Anomaly Detection Service (`ran-anomaly-service`)

Executes a 19-stage statistical, ML, PyTorch LSTM, and multi-layer fusion engine (`ran-anomaly`):

| Stage Range | Focus Area | Key Algorithms & Methods |
|---|---|---|
| **01 - 04** | Statistical Scoring | Calculates z-scores, robust estimators, and group-based P75 expected throughputs. |
| **05 - 07** | Initial RCA & Visual QC | Combines statistical anomaly flags, severity levels, and builds initial handoff tables. Exports Plotly HTML figures. |
| **08 - 11** | Machine Learning Pipeline | Leakage-safe feature construction, cross-fitting using Histogram Gradient Boosting. |
| **12 - 14** | PyTorch LSTM Sequences | Sequence construction, PyTorch LSTM-Q50 cross-fitting for temporal anomaly detection. |
| **15 - 19** | Fusion & Final Incidents | Multi-layer Statistical-ML-LSTM fusion, candidate episode clustering, incident shortlist generation. |

### 6. KPI Labeling & Reason Matching Services

- **`ran-kpi-labeling-service`:** Evaluates network metrics against standard telecom thresholds:
  - **RSRP:** Good (> -90 dBm), Acceptable (-105 to -90 dBm), Poor (< -105 dBm)
  - **RSRQ:** Good (> -10 dB), Acceptable (-15 to -10 dB), Poor (< -15 dB)
  - **SINR:** Good (> 13 dB), Acceptable (0 to 13 dB), Poor (< 0 dB)
  - **BLER:** Good (< 5%), Acceptable (5 to 10%), Poor (> 10%)
- **`ran-reason-matching-service`:** Matches network evidence against a 34-reason taxonomy graph covering coverage holes, pilot pollution, high BLER, handover failures, and RB congestion.

---

## 🔄 System Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as RAN Engineer
    participant FE as Nginx / React SPA (5173)
    participant BE as NetFix Backend (8000)
    participant CS as Cleaning Service (11 Stages)
    participant AS as Anomaly Service (19 Stages)
    participant DB as MongoDB (ran_telco)
    participant LLM as Ollama / DeepSeek-R1

    User->>FE: Upload Drive-Test (.pkl)
    FE->>BE: POST /api/sessions (Multipart Upload via Nginx Proxy)
    BE->>CS: Trigger ran-clean pipeline
    CS-->>BE: Cleaned dataset & feature tables
    BE->>AS: Trigger ran-anomaly pipeline
    AS-->>DB: Write JSON outputs & update collections
    AS-->>BE: Anomaly shortlist & handover tables
    BE-->>DB: Save AnalysisSession (PHASE1_DONE)
    BE-->>FE: Return Session ID & Summary Data
    
    User->>FE: Adjust KPI Thresholds & Request RCA
    FE->>BE: POST /api/sessions/{id}/thresholds
    BE->>BE: Evaluate KPI labels (Good/Acceptable/Poor)
    BE->>BE: Apply Rule-Based Cause Matching Engine
    BE->>LLM: Generate Diagnostic Narratives & Actions
    LLM-->>BE: Markdown Executive Summary & Evidence Text
    BE-->>DB: Update AnalysisSession (PHASE2_DONE)
    BE-->>FE: Return Full Diagnostic Results & Recommendations
```

---

## 💻 Prerequisites

- **Operating System:** Linux (Ubuntu 20.04/22.04 recommended), macOS, or Windows WSL2.
- **Containerization:** Docker v24.0+ & Docker Compose v2.20+.
- **Hardware Recommendations:**
  - **CPU:** 8+ cores recommended for multi-stage ML/LSTM cross-fitting.
  - **RAM:** Minimum 16 GB (32 GB recommended for large pickle files).
  - **GPU:** Optional (PyTorch LSTM will utilize CUDA if available, falls back to CPU).

---

## 🚀 Deployment Options

### Option A: Containerized Setup (Recommended)

The entire stack—including Frontend, NetFix Anomaly Backend, Planning Intelligence Backend, MongoDB, Redis, and local Ollama LLM runtime—is launched using Docker Compose.

#### 1. Start Services
From the `Platform/` root directory:
```bash
docker compose up -d
```

#### 2. Verify Running Containers
```bash
docker compose ps
```
All 6 services will be running:
- `platform-frontend` (`Port 5173`)
- `platform-netfix-backend` (`Port 8000`)
- `platform-planning-backend` (`Port 8001`)
- `platform-ollama` (`Port 11435`)
- `platform-mongo` (`Port 27017`)
- `platform-redis` (`Port 6380`)

#### 3. Access Application
Open your browser at **[http://localhost:5173](http://localhost:5173)**.

---

### Option B: Manual / Development Setup

If you prefer to run services directly on your host machine during development:

#### 1. Frontend Development (`npm` / `pnpm`)
```bash
cd front_end/Generate\ Deliverables
npm install
npm run dev
```

#### 2. Install Microservices & Backend
```bash
cd ran-telco-platform_tar_flag/ran-telco-platform

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install Python packages in editable mode
pip install -e ran-cleaning-service
pip install -e ran-anomaly-service
pip install -e ran-kpi-labeling-service
pip install -e ran-reason-matching-service
pip install -e netfix-backend
```

#### 3. Run FastAPI Backend
```bash
uvicorn netfix_backend.api.main:app --host 0.0.0.0 --port 8000 --reload
```

---

## 🌐 API Reference

The backend exposes a RESTful API at `http://localhost:5173/api` (proxied to `http://platform-netfix-backend:8000/`).

### Authentication & Users
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Register a new user profile with role (**Optimization Eng.** or **Planning Eng.**). |
| `POST` | `/api/auth/login` | Authenticate user credentials and return role-based token. |
| `POST` | `/api/auth/verify` | Validate session token and check engineering portal permissions. |

### Session Management
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/sessions` | Upload raw `.pkl` drive-test dataset and trigger Phase 1 execution. |
| `GET` | `/api/sessions` | List all existing analysis sessions. |
| `GET` | `/api/sessions/{session_id}` | Retrieve summary or full data for a specific session (`?full=true`). |

### Anomaly & KPI Analysis
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/sessions/{session_id}/anomalies` | Fetch list of detected network anomaly incidents. |
| `GET` | `/api/sessions/{session_id}/anomalies/ids` | Retrieve array of anomaly incident IDs. |
| `GET` | `/api/sessions/{session_id}/thresholds` | Retrieve current or default KPI thresholds. |
| `POST` | `/api/sessions/{session_id}/thresholds` | Submit customized thresholds and trigger Phase 2 RCA matching. |

### Diagnostics & AI Chat
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/sessions/{session_id}/rca/analyze` | Execute deep RCA analysis on a specific anomaly ID. |
| `GET` | `/api/sessions/{session_id}/rca/{anomaly_id}` | Fetch cached RCA diagnostic report. |
| `GET` | `/api/sessions/{session_id}/plots` | Fetch metadata and URLs for generated visualization plots. |
| `POST` | `/api/chat` | Send queries to the embedded AI Copilot (supports `chat` and `reasoning` modes). |

---

## ⚙️ Configuration & Environment Variables

Key settings configured via `docker-compose.yml` or environment variables:

| Variable | Default Value | Purpose |
|---|---|---|
| `RAN_CLEAN_INPUT_FILE` | `/data/raw/Network_Drive_Test.pkl` | Path to raw input pickle file inside container. |
| `RAN_CLEAN_OUTPUT_DIR` | `/data/outputs` | Output root directory for cleaning artifacts. |
| `RAN_ANOMALY_OUTPUT_DIR` | `/data/outputs` | Output root directory for anomaly detection artifacts. |
| `MONGO_URI` | `mongodb://platform-mongo:27017` | MongoDB connection string. |
| `MONGO_DB` | `ran_telco` | MongoDB database name. |
| `LLM_PROVIDER` | `ollama` | Provider for AI explanations (`ollama` or `anthropic`). |
| `LLM_MODEL` | `llama3.1` | Model name for LLM explanations. |
| `EMBED_MODEL` | `nomic-embed-text` | Model name for vector embeddings. |
| `OLLAMA_BASE_URL` | `http://platform-ollama:11434` | Network URL for local Ollama container. |
| `VITE_API_BASE_URL` | `/api` | Base URL for API requests from the frontend client. |

---

## 🗄️ Data Storage & MongoDB Collections

The platform uses **MongoDB 7.0** for structured storage inside database `ran_telco`:

1. `users`: User registration credentials, roles, and engineering portal permissions.
2. `analysis_sessions`: Stores full state for each dataset analysis, thresholds, matched causes, and LLM narratives.
3. `rca_reasons`: Holds the 34-reason cellular degradation taxonomy graph.
4. `worst_performing_cells_rca_handoff`: Aggregated statistics for underperforming ECI/cell IDs.
5. `worst_performing_pci_rca_handoff`: Aggregated statistics for underperforming Physical Cell Identities (PCI).
6. `rca_anomaly_incidents_full_compact`: Complete list of candidate anomaly incidents and feature vectors.
7. `rca_anomaly_incidents_shortlist_diverse`: Filtered shortlist of high-priority operational incidents.

---

## 🛠️ Troubleshooting & Logs

### Checking Container Health
```bash
docker compose ps
```

### Inspecting Container Logs
```bash
# Frontend Nginx logs
docker compose logs -f platform-frontend

# NetFix Anomaly Backend logs
docker compose logs -f platform-netfix-backend

# Planning Intelligence Backend logs
docker compose logs -f platform-planning-backend
```

### Rebuilding a Specific Service
```bash
docker compose up -d --build platform-frontend
```

### Stopping & Resetting
```bash
# Stop all containers
docker compose down

# Stop and wipe database volumes
docker compose down -v
```

---

## 📄 License & Attribution

Developed for enterprise RAN optimization, drive-test analytics, 4G/5G site planning, and automated telecom network troubleshooting. Built using open-source Python, PyTorch, React, FastAPI, Nginx, MongoDB, Redis, and Ollama technologies.
