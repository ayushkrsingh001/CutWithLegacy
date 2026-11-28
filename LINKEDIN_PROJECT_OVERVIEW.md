# Project Overview & Case Study: Cut With Legacy (PeakCut)

> **Document Purpose:** This document contains the end-to-end technical, product, and architectural breakdown of **Cut With Legacy**. Feed this entire file into ChatGPT, Claude, or any AI tool to generate high-engagement LinkedIn posts, technical case studies, carousel slide decks, or Twitter/X build-in-public threads.

---

## 1. Executive Summary & Elevator Pitch

- **Project Name:** Cut With Legacy (formerly PeakCut)
- **Tagline:** Automated AI-Powered Live Stream & Long-Form Video Clipping Engine
- **Category:** Generative AI, Video Processing, Social Media Automation, Creator Economy
- **Core Value Proposition:** An open-source, self-hosted web platform that monitors live streams (Twitch, Kick, YouTube) and long-form videos in real-time, extracts high-impact moments using local speech transcription and LLM semantic analysis, reframes them into 9:16 vertical shorts with dynamic animated captions, and directly publishes them to YouTube Shorts, Instagram Reels, and TikTok.
- **Key Differentiator:** 100% self-hosted or cloud-deployable, zero vendor lock-in (Bring Your Own AI key or run 100% locally with Ollama), private local speech-to-text (audio never leaves your machine), and live clipping while the creator is still streaming.

---

## 2. Problem Statement & The "Why" (The Hook for Creators)

### The Pain Point
Short-form vertical video (YouTube Shorts, TikTok, Instagram Reels) is the #1 organic growth channel for creators today. However, repurposing long-form content is brutally inefficient:
1. **Manual Scrubbing:** A streamer or editor must watch back 4–8 hours of VOD footage to spot 3–5 interesting moments.
2. **Repetitive Editing Work:** Manually cropping 16:9 to 9:16, tracking faces, transcribing speech, timing word-by-word subtitles, and adding styling takes 1–2 hours per short.
3. **Distribution Bottlenecks:** Uploading, writing hooks/titles, tagging, and posting across 3 different platform dashboards every single day leads to creator burnout.
4. **SaaS Exploitation & Privacy:** Existing commercial SaaS clipping tools (Opus Clip, Munch, Klap) charge steep recurring monthly subscriptions, impose harsh minute limits, watermark exports, and upload creators' private audio/video to third-party servers.

### The Solution: Cut With Legacy
Cut With Legacy solves this by providing a completely autonomous, free/open-source alternative that runs on your own PC or server. It automates the entire lifecycle:
`Ingest Link / Stream` ➔ `Local Transcription` ➔ `LLM Highlight Scoring` ➔ `FFmpeg 9:16 Reframing & Kinetic Subtitles` ➔ `One-Click Social Publishing`.

---

## 3. Core Features & Capabilities

### 🎥 1. Intelligent Stream Ingest & Live Monitoring
- **Live Stream Listening:** Add a streamer’s Twitch, Kick, or YouTube channel once. The engine polls streamer status and starts recording into a rolling memory/disk buffer the second they go live.
- **In-Stream Real-Time Clipping:** Finds and renders clips **while the streamer is still broadcasting**. Highlights can be posted before the stream even ends!
- **Universal Long-Form Ingest:** Supports direct YouTube URLs, Twitch VODs, Kick replays, or direct video file uploads (MP4, MOV, MKV, WebM).

### 🎙️ 2. Privacy-First Local Speech-to-Text (ASR)
- **Zero Audio Leakage:** Audio is transcribed locally using `sherpa-onnx` and the offline Parakeet speech model (~480 MB). Audio data is never transmitted to any third-party cloud.
- **High-Speed Execution:** Transcribes speech at ~10x real-time speed on 4 CPU cores.
- **Optional GPU Offloading:** Supports dedicated remote GPU transcription workers via Docker for ultra-low latency enterprise setups.

### 🧠 3. Dual-Engine Highlight Detection
- **Acoustic & Chat Volume Peak Detection:** Detects sudden bursts in loudness, laugher, shouting, and high chat activity to catch hype moments even without an AI key.
- **Deep Semantic LLM Analysis:** Splits transcribed dialogue into semantic narrative chunks and passes them to the AI to score:
  - Viral Hook Potential (first 3 seconds retention score)
  - Storytelling arc (clear beginning, middle, and punchline)
  - Emotional intensity, humour, or controversy
  - Standalone comprehension (can a stranger understand this out of context?)

### ✂️ 4. Automated 9:16 Framing & Kinetic Captions
- **Adaptive Video Reframing:** Converts 16:9 widescreen footage into 9:16 vertical shorts:
  - *Full frame + blurred fill* (keeps entire video visible with aesthetic blurred padding)
  - *Zoomed in + blurred fill*
  - *Center crop / Speaker lock*
- **Word-by-Word Kinetic Subtitles:** Generates synced, high-retention animated subtitles in 3 signature styles:
  - **Bounce:** Energetic, pop-in word animation with highlighted keyword accents.
  - **Hype:** Bold, fast-paced, high-contrast dynamic text.
  - **Clean:** Minimalist, sleek typographic captions.
- **AI Hook & Title Generation:** Automatically crafts click-worthy headlines and video captions engineered for algorithm retention.

### 📲 5. Direct Multi-Platform Social Publishing
- **1-Click OAuth Connection:** Direct native integration with:
  - **YouTube Shorts** (Google Cloud YouTube Data API v3)
  - **Instagram Reels** (Meta Graph API / Instagram Business & Creator Login)
  - **TikTok** (TikTok for Developers Content Posting API)
- **Smart Queue & Scheduling:** Sets daily posting caps, inter-post delays, and scheduling queues to prevent algorithmic spam penalties.

### 🏢 6. Multi-Creator Workspaces & Fair Queue Architecture
- **Creator Workspaces:** Manage multiple client channels, custom clip styles, and target social accounts separately.
- **Fair Multi-User Queue:** Round-robin video processing ensures that a user submitting a 5-hour video doesn't block another user's quick 10-minute clip.
- **Adaptive Load Protection:** Real-time hardware monitoring (CPU, RAM, Disk). Automatically throttles or queues jobs if host system resources exceed safety thresholds.

### 🔑 7. Complete "Bring Your Own AI" (BYO-AI) Freedom
- Works out-of-the-box with any AI provider:
  - **Google Gemini** (Gemini 2.5 Flash, 3.5 Flash - ultra fast & cost-efficient)
  - **OpenAI** (GPT-4o, GPT-4o-mini)
  - **Anthropic Claude** (Claude 3.5 Sonnet / Haiku)
  - **xAI Grok, Groq, DeepSeek, OpenRouter**
  - **100% Free & Local:** Run local LLMs via **Ollama** (e.g. Llama 3, Mistral, Qwen) with zero API costs.
- **Built-in Token & Cost Analytics:** Tracks exact API requests, input/output tokens, and estimated cost per video.

---

## 4. Technical Architecture & Tech Stack

```mermaid
flowchart TD
    A[Input: Twitch/Kick/YouTube Stream or Video File] --> B[Media Ingest: yt-dlp & FFmpeg Audio Demux]
    B --> C[Local Speech-to-Text: sherpa-onnx / Parakeet]
    C --> D[Dialogue Chunking & Audio Peak Analysis]
    D --> E[LLM Semantic Analysis: Gemini / OpenAI / Claude / Ollama]
    E --> F[Highlight Timestamps + Viral Hook Generation]
    F --> G[Video Rendering Engine: FFmpeg + PIL]
    G --> H[9:16 Crop + Kinetic Subtitle Burn-In]
    H --> I[Web Dashboard Preview & Clip Editor]
    I --> J[One-Click Auto Publisher: YouTube / Instagram / TikTok]
```

### Full-Stack Specifications

| Layer | Technologies Used | Key Responsibilities |
|---|---|---|
| **Backend Framework** | Python 3.10+, FastAPI, Uvicorn | Async ASGI server, RESTful API endpoints, background worker management, security gates. |
| **Database & ORM** | SQLAlchemy Core (SQLite / PostgreSQL) | Accounts, job states, creator profiles, video metadata, social tokens, AI usage tracking. |
| **Media Processing** | FFmpeg, yt-dlp, Pillow (PIL), Soundfile | Video stream ingest, audio extraction, loudness profiling, 9:16 layout composition, subtitle burning. |
| **Speech Recognition** | Sherpa-ONNX, Parakeet ASR | On-premise word-level timestamped transcription without external API dependencies. |
| **AI Orchestration** | Custom Multi-Provider Gateway (`studio/ai.py`) | Standardized prompt schema, token normalization, automatic multi-model fallback chain. |
| **Frontend UI/UX** | Vanilla JS, Modern CSS3, HTML5 (Zero-Build) | High-speed, responsive dashboard, real-time `/api/sync` state polling, clean Pentatech-inspired warm gold & midnight navy palette. |
| **DevOps & Infra** | Docker, Docker Compose, Caddy (Automatic HTTPS) | Multi-container production deployment, reverse proxy, SSL certification, Cloudflare CDN support. |

---

## 5. Engineering Challenges & Technical Triumphs

When discussing this project on LinkedIn, highlight these real-world engineering hurdles and how they were solved:

1. **Handling Windows & OneDrive File Locking (`[WinError 5] Access is Denied`):**
   - *Challenge:* When rendering clips on Windows machines synced with OneDrive or real-time antivirus software, background processes placed temporary read-locks on newly generated `.mp4` and `.json` files, causing atomic file renames (`shutil.move`, `os.replace`) to crash with permission errors.
   - *Solution:* Engineered a custom `_safe_move()` utility featuring exponential backoff retry loops, file handle clearance, and safe fallback copy-and-unlink strategies to guarantee 100% pipeline reliability.

2. **Bypassing Windows 260-Character Path Limits in FFmpeg:**
   - *Challenge:* FFmpeg’s subtitle filter on Windows crashes when file paths exceed 260 characters (common in deep nested workspace directories).
   - *Solution:* Designed an isolated, short temporary rendering directory (`tempfile.mkdtemp()`) where processing occurs, followed by an atomic safe transfer into the user’s permanent data store.

3. **High-Performance Memory-Based State Polling:**
   - *Challenge:* Frequent client dashboard polling can overwhelm databases with redundant queries.
   - *Solution:* Implemented user-specific counter bumping (`ctx.bump()`). The `/api/sync` route answers directly from volatile memory cache when a user's revision counter has not incremented, saving thousands of database queries.

4. **Zero-Build Vanilla Frontend Architecture:**
   - *Challenge:* Modern web tooling often involves heavy node_modules, build pipelines (Vite/Webpack), and deployment friction.
   - *Solution:* Built the entire signed-in studio application in pure HTML/CSS/Vanilla JavaScript across single-file structures. Instant zero-compilation loading with a bespoke, polished design system.

---

## 6. How the Video Pipeline Works (Step-by-Step)

1. **Submission:** Creator pastes a link (e.g. 2-hour podcast or gaming stream) or drops a video file.
2. **Audio Extraction & ASR:** FFmpeg extracts a 16kHz mono audio stream. `sherpa-onnx` transcribes speech with microsecond-level word timestamps.
3. **Dialogue Segmentation:** Audio transcript is parsed into coherent conversation blocks with sentence-level boundaries.
4. **AI Highlight Extraction:** LLM identifies peak moments: generates an engaging hook, punchy title, social media caption, and exact `start_time` / `end_time` bounds (typically 30–60s).
5. **Kinetic Caption Generation:** Word timestamps are converted into formatted subtitle overlays with active-word color highlights, scale bumps, and animations.
6. **FFmpeg Render:** Video is cropped/reframed to vertical 1080x1920 (9:16), audio is normalized, and captions are burned directly into the video stream.
7. **Preview & Publish:** The final video appears in the user's dashboard ready for playback, manual trimming, or instant one-click posting to social accounts.

---

## 7. Sample LinkedIn Angles & ChatGPT Prompts

Copy-paste this document into ChatGPT along with any of the following prompts to get tailored LinkedIn content:

### Option A: The "Founder / Builder Journey" Story
> *"Act as an expert tech content creator on LinkedIn. Read the attached project document for 'Cut With Legacy'. Write an engaging, story-driven LinkedIn post about why I built this project. Focus on the frustration creators face spending 8 hours editing clips, how existing SaaS tools charge $30+/month for basic features, and how I built a free, open-source AI system that automates the entire process from live stream to TikTok/Reels. Use concise, punchy paragraphs, a strong hook, and clear bullet points showing the tech stack."*

### Option B: The "Deep-Dive Technical Architecture" Post
> *"Act as a Principal Software Engineer writing on LinkedIn. Using the technical specifications in this document, write an architecture breakdown post. Highlight: 1) How we handle local offline transcription with sherpa-onnx, 2) Solving Windows file-lock race conditions with exponential backoff, 3) Real-time live stream buffering with yt-dlp/FFmpeg, 4) The fair round-robin worker queue. Make it appealing to senior engineers, tech leads, and AI developers."*

### Option C: The "Carousel / 10-Slide Deck" Outline
> *"Create a 10-slide outline for a LinkedIn PDF carousel about 'How to Build an Autonomous AI Video Editor'. Use the Cut With Legacy architecture document. For each slide, provide: Slide Title, Key Visual Concept, and 2-3 concise bullet points explaining the step."*

### Option D: The "Product Launch / Demo" Announcement
> *"Write a high-converting launch post for LinkedIn introducing 'Cut With Legacy'. Highlight key features: live stream clipping while live, BYO-AI key (Gemini/OpenAI/Ollama), dynamic kinetic captions (Bounce/Hype), and 1-click social posting. Include clear calls-to-action inviting feedback, stars, and comments."*

---

## 8. Key Metrics & Talking Points Summary

- **100% Free & Open-Source:** No hidden subscriptions, watermarks, or usage artificial caps.
- **Privacy First:** Speech transcription runs locally; zero customer audio uploaded to third-party clouds.
- **Ultra Cost-Effective:** Processing a 1-hour video via Gemini 2.5 Flash costs less than $0.02 in API tokens.
- **Speed:** ~10x real-time transcription; full clip rendering with animated subtitles in under 45 seconds.
- **Multi-Platform:** Simultaneous publishing to YouTube Shorts, Instagram Reels, and TikTok.
- **Universal AI Compatibility:** Gemini, OpenAI, Claude, Grok, DeepSeek, and local Ollama.
