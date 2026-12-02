<div align="center">

<img src="web/brand/logo.svg" alt="Cut With Legacy Logo" width="460">

# Cut With Legacy 🎬⚡
### Autonomous AI Live Stream Clipping, Reframing & Auto-Publishing Engine

**Transform long live streams and videos into viral 9:16 vertical shorts with kinetic animated subtitles — completely automated, open-source, and self-hosted.**

[![Python Version](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![Sherpa-ONNX](https://img.shields.io/badge/Speech--to--Text-Sherpa--ONNX-FF6F00?style=for-the-badge&logo=onnx&logoColor=white)](https://github.com/k2-fsa/sherpa-onnx)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

[Key Features](#-key-features) • [System Architecture](#-system-architecture) • [Workflow Diagram](#-pipeline-workflow) • [Comparison](#-cut-with-legacy-vs-commercial-saas) • [Quickstart](#-quickstart) • [Directory Structure](#-directory-structure) • [AI Providers](#-bring-your-own-ai)

</div>

---

## 🌟 Why Cut With Legacy?

Short-form video (**YouTube Shorts, TikTok, Instagram Reels**) is the undisputed engine of audience growth. But finding the best 45 seconds from a 6-hour live stream, manually cropping to 9:16, tracking subjects, and syncing dynamic word-by-word subtitles takes hours every single day.

Commercial SaaS tools charge **$30 to $100+/month**, watermark exports, throttle resolution, and upload private audio to closed servers. 

**Cut With Legacy** is an enterprise-grade, 100% self-hosted, private pipeline that does everything autonomously:
1. **Listens to Streams Live:** Monitors Twitch, Kick, and YouTube channels. The moment a creator goes live, it records and starts finding highlights **in real time while they are still streaming**.
2. **Offline Local Transcription:** Uses `sherpa-onnx` and the Parakeet model locally. **Audio never leaves your machine.**
3. **Dual Highlight Detection:** Volume peak / laughter / acoustic velocity detection coupled with LLM semantic analysis.
4. **Kinetic Caption Generator:** Renders word-by-word animated subtitles in custom styles (*Bounce*, *Hype*, *Clean*) with zero external editing software.
5. **Direct Auto-Publishing:** Connects to YouTube Shorts, Instagram Reels, and TikTok via native OAuth APIs to publish directly on schedule.

---

## ⚡ Key Features

| Feature | Description |
|---|---|
| 🔴 **Live Stream Clipping** | Monitors channels and clips moments *while the streamer is still broadcasting*. Never wait for a stream to end. |
| ✂️ **Universal Ingest** | Paste any YouTube, Twitch, Kick URL, or upload local video files (`.mp4`, `.mov`, `.mkv`, `.webm`). |
| 🔒 **100% Private ASR** | High-speed local speech-to-text (~10x real-time on 4 CPU cores). Optional remote GPU worker container for enterprise scaling. |
| 🎨 **Kinetic Subtitles** | Syncs animated word-by-word subtitles with active word highlights across 3 kinetic presets (*Bounce*, *Hype*, *Clean*). |
| 📐 **Smart 9:16 Reframing** | Adaptive vertical cropping: *Full Frame + Blurred Fill*, *Zoomed + Blurred Fill*, or *Center Focus*. |
| 🚀 **Direct Social Publishing** | Native OAuth integration with **YouTube Shorts**, **Instagram Reels**, and **TikTok** with automated queues and daily pacing. |
| 🤖 **Bring Your Own AI (BYO-AI)** | Plug in Google Gemini, OpenAI, Claude, xAI Grok, Groq, DeepSeek, or run **100% free locally via Ollama**. |
| 👥 **Creator Workspaces** | Independent channels, clipping rules, social accounts, and activity history per creator. |
| ⚖️ **Fair Round-Robin Queue** | Multi-user fair job scheduling prevents large video uploads from starving smaller jobs. |
| 🛡️ **Adaptive Hardware Guard** | Live monitors host CPU, RAM, and disk storage; throttles or pauses tasks gracefully under heavy load. |

---

## 🏛 System Architecture

The following diagram illustrates the complete modular architecture of **Cut With Legacy**, spanning client interfaces, backend orchestration, media pipelines, AI gateways, and external social distribution networks:

```mermaid
flowchart TB
    subgraph INGEST ["📥 Ingest & Capture Layer"]
        YT["YouTube / Twitch / Kick URL"]
        LIVE["Live Stream Monitor (Twitch / Kick / YT)"]
        UPLOAD["Direct Video Upload (MP4 / MOV)"]
    end

    subgraph CORE ["⚙️ Backend Studio Core (FastAPI)"]
        SRV["FastAPI Web Server (studio/server.py)"]
        QUEUE["Fair Round-Robin Work Queue (studio/jobs.py)"]
        BUFFER["Rolling Live Buffer (studio/live.py)"]
        AUTH["Auth & Multi-User RBAC (studio/auth.py)"]
        DB[(SQLAlchemy Core: SQLite / PostgreSQL)]
    end

    subgraph PIPELINE ["🎞️ Media & Audio Processing Engine"]
        YTDLP["yt-dlp Stream Extractor"]
        FFMPEG_AUDIO["FFmpeg 16kHz Audio Demuxer"]
        ASR["Sherpa-ONNX / Parakeet Local ASR"]
        VAD["Voice Activity & Volume Peak Detector"]
    end

    subgraph AI_GATEWAY ["🧠 Intelligent AI Orchestrator (studio/ai.py)"]
        PROMPT["Semantic Narrative & Hook Chunking"]
        AI_ROUTER{"AI Gateway Router"}
        GEMINI["Google Gemini (2.5 / 3.5 Flash)"]
        OAI["OpenAI (GPT-4o / mini)"]
        CLAUDE["Anthropic Claude (3.5 Sonnet)"]
        OLLAMA["Local LLM (Ollama: Llama-3 / Mistral)"]
        FALLBACK["Sequential Model Failover Chain"]
    end

    subgraph RENDER ["🎨 Video Compositor (studio/render.py)"]
        CROP["16:9 ➔ 9:16 Adaptive Frame Scaler"]
        SUB_ENGINE["Pillow + FFmpeg Kinetic Caption Renderer"]
        STYLES["Presets: Bounce | Hype | Clean"]
    end

    subgraph DISTRIBUTION ["🚀 Distribution & Publishing Engine (studio/posting.py)"]
        PUB_QUEUE["Scheduled Publishing Queue"]
        IG_API["Instagram Reels (Meta Graph API)"]
        YT_API["YouTube Shorts (Data API v3)"]
        TT_API["TikTok (Content Posting API)"]
    end

    INGEST --> YTDLP
    YTDLP --> BUFFER
    BUFFER --> QUEUE
    UPLOAD --> QUEUE
    QUEUE --> FFMPEG_AUDIO
    FFMPEG_AUDIO --> ASR
    FFMPEG_AUDIO --> VAD
    ASR & VAD --> PROMPT
    PROMPT --> AI_ROUTER
    AI_ROUTER --> GEMINI & OAI & CLAUDE & OLLAMA
    GEMINI & OAI & CLAUDE & OLLAMA -. Failover .-> FALLBACK
    FALLBACK --> RENDER
    AI_ROUTER --> RENDER
    RENDER --> CROP --> SUB_ENGINE --> STYLES
    SUB_ENGINE --> PUB_QUEUE
    PUB_QUEUE --> YT_API & IG_API & TT_API
    SRV <--> AUTH & DB & QUEUE
```

---

## 🔄 Pipeline Workflow

How raw footage moves from the initial stream URL to an optimized, captioned vertical short ready for millions of views:

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Creator / Streamer
    participant Dashboard as Cut With Legacy UI
    participant Server as FastAPI Server
    participant AudioEngine as FFmpeg & Sherpa ASR
    participant AI as LLM (Gemini / Claude / Ollama)
    participant Compositor as FFmpeg Render Compositor
    participant Social as YouTube / IG / TikTok

    Creator->>Dashboard: Input Stream URL or Upload Video
    Dashboard->>Server: POST /api/jobs (Submit Video)
    Server->>AudioEngine: Extract 16kHz Mono Audio & Run Sherpa-ONNX ASR
    AudioEngine-->>Server: Return Timestamped Transcript (Word-by-word)
    Server->>AI: Send Segmented Dialogue + Peak Loudness Metrics
    Note over AI: Identifies Emotional Spikes, Punchlines & Viral Hooks
    AI-->>Server: JSON Highlight Coordinates (Start, End, Hook, Title)
    Server->>Compositor: Trigger Vertical 9:16 Layout & Subtitle Burn
    Note over Compositor: Calculates Kinetic Scales, Font Bumps & Blur Padding
    Compositor-->>Server: Render Complete (High-Def MP4)
    Server->>Dashboard: Clip Ready (Bumps /api/sync)
    Creator->>Dashboard: One-Click Post or Schedule
    Dashboard->>Social: Direct OAuth Dispatch to Shorts/Reels/TikTok
```

---

## 📊 Cut With Legacy vs. Commercial SaaS

| Metric / Capability | Cut With Legacy 🎬 | Opus Clip / Munch | Traditional Manual Editing |
|---|:---:|:---:|:---:|
| **Cost** | **100% Free & Open-Source** | $19 – $99 / month | $50 – $200 per video (Editor cost) |
| **Data Privacy** | **Private Local Machine / Self-Hosted** | Closed 3rd-Party Cloud Servers | Manual NDA dependent |
| **Live Stream Capture** | **Real-Time (Clips while live)** | Post-stream VOD only | Post-stream VOD only |
| **Speech-to-Text** | **Local Offline Sherpa-ONNX** | Cloud Whisper API | Manual Transcribing |
| **AI Freedom** | **Gemini, OpenAI, Claude, Ollama, Local** | Locked to proprietary models | Human judgment |
| **Usage Limits** | **Unlimited (Limited only by hardware)** | Strict minute quotas | Manual time-budget |
| **Direct Social Publishing**| **Built-in (YouTube, IG, TikTok)** | Premium tier only | Manual platform uploading |
| **Watermarks** | **Zero Watermarks Ever** | Free tiers watermarked | None |

---

## 📁 Directory Structure

A clean, modular Python codebase engineered for high throughput and zero client build steps:

```bash
Cut-With-Legacy/
├── 📁 studio/                     # Core Backend Engine
│   ├── 🐍 server.py               # FastAPI entrypoint, HTTP gates, security & API routes
│   ├── 🐍 jobs.py                 # Multi-user fair round-robin job processor & state machine
│   ├── 🐍 live.py                 # Real-time Twitch, Kick & YouTube live capture buffer
│   ├── 🐍 ai.py                   # Multi-LLM provider gateway (Gemini, OpenAI, Claude, Ollama)
│   ├── 🐍 brain.py                # Prompt engineering: hook generation, scoring & dialogue chunking
│   ├── 🐍 render.py               # FFmpeg compositor: 9:16 reframing, blur fills & kinetic captions
│   ├── 🐍 transcribe.py           # Sherpa-ONNX local speech-to-text runner
│   ├── 🐍 media.py                # yt-dlp wrapper, stream probe & audio demuxing
│   ├── 🐍 accounts.py             # YouTube, Instagram, and TikTok OAuth token managers
│   ├── 🐍 posting.py              # Social distribution worker, queues, and platform rate caps
│   ├── 🐍 usage.py                # Token consumption & AI expense tracking per video
│   ├── 🐍 db.py                   # SQLAlchemy Core database schemas (SQLite / PostgreSQL)
│   └── 📁 fonts/                  # Open-source typography (Anton, Archivo Black, Poppins)
├── 📁 web/                        # Zero-Build Modern Frontend Studio
│   ├── 📄 index.html              # Complete signed-in creator app (Single-file vanilla JS/CSS)
│   ├── 📄 landing.html            # High-conversion public landing page
│   ├── 📄 auth.html               # Sign-in, sign-up & Google OAuth portal
│   ├── 📄 admin.html              # Server admin metrics & account management dashboard
│   ├── 📁 brand/                  # Vector logos, SVGs, favicon & sample preview assets
│   ├── 📄 ascii.js                # Interactive lightweight background canvas animation
│   └── 📄 gradient-ascii.js       # Gradient ASCII field background animation
├── 📁 deploy/                     # Production Deployment Configs
│   ├── 📄 Caddyfile               # Caddy HTTPS reverse-proxy configuration
│   ├── 📄 Caddyfile.origin        # Caddy config for Cloudflare origin certs
│   ├── 📄 docker-compose.traefik.yml # Traefik reverse-proxy compose override
│   ├── 📄 nginx-peakcut.conf      # Nginx virtual host config
│   └── 📁 gpu/                    # Dedicated NVIDIA CUDA ASR worker Dockerfile
├── 📁 tests/                      # Automated Test Suite (runs in throwaway sandbox)
│   └── 🐍 run.py                  # Permission, load, and queue verification suite
├── 🐳 Dockerfile                  # Production container build
├── 🐳 docker-compose.yml          # Caddy (HTTPS) + PostgreSQL + Studio app bundle
├── 📄 .env.example                # Documented configuration parameters template
├── 📄 requirements.txt            # Python dependencies
└── 📄 README.md                   # You are here
```

---

## 🚀 Quickstart

### Prerequisites
1. **Python 3.10+**
2. **FFmpeg** installed and accessible on system `PATH` ([Download FFmpeg](https://ffmpeg.org/download.html))

### 1. Clone the Repository
```bash
git clone https://github.com/ayushkrsingh001/CutWithLegacy.git
cd CutWithLegacy
```

### 2. Set Up Virtual Environment & Dependencies
```bash
python -m venv .venv

# On Linux/macOS:
source .venv/bin/activate

# On Windows (PowerShell):
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### 3. Fetch Offline Speech Model (One-Time ~480MB)
```bash
python -m studio.fetch_model
```

### 4. Start the Application
```bash
python -m studio.server
```

Open your browser and navigate to:
👉 **`http://127.0.0.1:8765`**

> [!NOTE]
> On a local machine, authentication is off by default (`PEAKCUT_ACCOUNTS=0`). It opens straight into your personal studio dashboard.

---

## 🤖 Bring Your Own AI

Cut With Legacy supports all major AI providers. Configure your keys directly inside the dashboard under **Settings ➔ AI**, or set them in your `.env` file:

```ini
# Google Gemini (Recommended: ultra fast & economical)
PEAKCUT_AI_PROVIDER=gemini
PEAKCUT_AI_MODELS=gemini-2.5-flash
PEAKCUT_AI_KEY=your_gemini_api_key

# OpenAI
PEAKCUT_AI_PROVIDER=openai
PEAKCUT_AI_MODELS=gpt-4o-mini,gpt-4o
PEAKCUT_AI_KEY=your_openai_api_key

# Anthropic Claude
PEAKCUT_AI_PROVIDER=anthropic
PEAKCUT_AI_MODELS=claude-3-5-sonnet-latest
PEAKCUT_AI_KEY=your_anthropic_api_key

# 100% Free Local Ollama (Zero API Costs)
PEAKCUT_AI_PROVIDER=ollama
PEAKCUT_AI_MODELS=llama3.1
PEAKCUT_AI_BASE_URL=http://localhost:11434/v1
```

> [!TIP]
> You can pass multiple model names separated by commas (e.g. `gemini-2.5-flash,gemini-1.5-flash`). The engine will automatically failover to the secondary model if rate limits are hit!

---

## 🐳 Docker & Server Deployment

For a 24/7 public production deployment with automatic HTTPS via Caddy and PostgreSQL:

```bash
# Copy example configuration
cp .env.example .env

# Edit domain, database passwords and AI keys
nano .env

# Launch containers
docker compose up -d --build
```

Make yourself an admin:
```bash
docker compose exec app python -m studio.admin grant your-email@example.com
```

---

## 📱 Connecting Social Media Platforms

Direct publishing to social networks is managed via OAuth 2.0 in **Settings ➔ Connected Apps**:

- **YouTube Shorts:** Requires a Google Cloud Project with `YouTube Data API v3` enabled.
- **Instagram Reels:** Connects via Meta for Developers using an Instagram Business/Creator Account.
- **TikTok:** Connects via TikTok for Developers using the Content Posting API.

*Refer to [DEPLOY.md](DEPLOY.md#connecting-youtube-instagram-and-tiktok) for step-by-step developer portal instructions.*

---

## 🔒 Security & Load Handling

- **Zero Outside Access in Desktop Mode:** With sign-in disabled, the server binds strictly to `127.0.0.1` and denies cross-origin manipulations.
- **Session Security:** Passwords hashed with salted `scrypt`. Sessions use cryptographic random tokens over HTTP-only secure cookies.
- **Memory-Cached Synchronization:** The client polls `/api/sync` every few seconds; if user state hasn't moved, the response is delivered instantly from RAM cache without querying the database.
- **Hardware Circuit Breakers:** Evaluates CPU, RAM, and Disk pressure every second; new background renders automatically wait if host resources exceed safety limits.

---

## 🤝 Contributing

Contributions make the open-source community thrive!
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

<div align="center">

**Built with passion for streamers, podcasters, and content creators worldwide.**

⭐ Star this repository if you find it helpful!

</div>
