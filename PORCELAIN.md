# Porcelain: Creative System Architecture

**Porcelain** is the complete creative suite for handcrafted, artisan work. It ships as one unified system but is built from three carefully separated components.

## The Three Pillars

```
                     ┌─────────────────┐
                     │   Your iPhone   │
                     │  (Tailscale)    │
                     └────────┬────────┘
                              │ HTTPS
                              ▼
                     ┌─────────────────┐
                     │     LOCUS       │
                     │ Creative Space  │
              ┌──────│ (Port 11435)    │──────┐
              │      └─────────────────┘      │
              │          Python/FastAPI       │
              │                               │
              │  • Code editing              │
              │  • Tweet composition         │
              │  • Art & music tools         │
              │  • Therapy journaling        │
              │                               │
              │      ┌──────────────┐        │
              │      │  File I/O    │        │
              │      │  Ollama (RAG)│        │
              │      └──────┬───────┘        │
              │             │                │
              │             ▼                │
              ├─────────────────────────────┤
              │                             │
              │      CHIMERA (Gateway)     │
              │  Intelligent Routing &     │
              │    Memory Layer            │
              │   (Go, Port 3000)          │
              │                             │
              │  • Token management        │
              │  • Model routing           │
              │  • RAG + Qdrant search     │
              │  • Tenant isolation        │
              │  • Sequential fallback     │
              │                             │
              └──────────────┬──────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
        ┌──────────────┐            ┌──────────────┐
        │   BiFrost    │            │    Qdrant    │
        │ (Inference)  │            │ (Vector DB)  │
        └──────────────┘            └──────────────┘
        • OpenAI-compatible
        • Multi-provider routing
        • Local models + APIs
```

## Component Details

### Locus (Creative Workspace Server)
- **Language:** Python (FastAPI)
- **Port:** 11435
- **Location:** `D:\Rebirth\pwa\` + `D:\Previously Claudia Core\Scripts\`
- **Purpose:** Mobile-first creative interface
- **What it does:**
  - Serves PWA UI (code editor + creative tools)
  - File operations (read/write Windows files)
  - Bridges to Chimera for AI inference
  - Manages multi-user sessions (Ruby, Lynn, Raven)
  - Stores conversations locally
- **Startup:** `python pwa/tools/run_mobile_orchestrator.py` → "Locus online"

### Chimera (Intelligent Routing & Memory Layer)
- **Language:** Go
- **Port:** 3000 (gateway), 6333 (Qdrant), 8090 (BiFrost)
- **Location:** `D:\Rebirth\claudia-gateway\`
- **Purpose:** Intelligent request routing and memory management
- **What it does:**
  - Routes requests from Locus to the best model
  - Manages Qdrant vector database for RAG
  - Handles authentication tokens + client sessions
  - Supervises BiFrost (inference engine)
  - Sequential fallback on rate limits / errors
  - Indexes and retrieves memory context
- **Startup:** `claudia serve` → orchestrates all three components

### Supporting Infrastructure
- **BiFrost:** OpenAI-compatible inference router (provider abstraction)
- **Qdrant:** Vector database for semantic search and memory retrieval
- **Moto X Pipeline:** Separate audio transcription system (future bridge to Chimera)

## How They Talk

```
Locus                           Chimera                         BiFrost
┌─────────────────────┐    ┌──────────────────┐         ┌─────────────────┐
│ POST /api/chat      │───▶│ Route to model   │────────▶│ Send to provider│
│ User: "..."         │    │ Get memory ctx   │         │ (Groq, Gemini)  │
└─────────────────────┘    │ Search Qdrant    │         └─────────────────┘
                           │ Build prompt     │
                           │ Send to BiFrost  │◀────────┐
                           │ Stream reply     │    Response
                           └──────────────────┘
                                   │
                                   ▼
                           (Reply sent back to Locus)
```

## Design Philosophy

**Handcrafted, not mass-produced.** Porcelain rejects hollow optimization. Every surface is intentional.

**Artisan aesthetic.** Like fine ceramics, Porcelain is built with care. Quiet interactions, deliberate features, systems that serve the artist—not the ad network.

**Personal, not exploitative.** Locus runs locally or via Tailscale. Memory lives in Chimera under your control. No tracking, no dark patterns, no "engagement metrics."

## Multi-User Support

Both Locus and Chimera support multiple users via Tailscale:
- **Audrey (Ruby)** — Primary creative user
- **Lynn** — Memory/gateway administrator
- **Raven** — Secondary or guest access

Each user has their own identity context and memory thread, isolated by token/tenant.

## Development Setup

```bash
# Terminal 1: Start Chimera (gateway + BiFrost + Qdrant)
cd D:\Rebirth\claudia-gateway
make up

# Terminal 2: Start Locus (creative workspace server)
cd D:\Rebirth\pwa
python tools/run_mobile_orchestrator.py

# On iPhone: Add to Home Screen
# URL: https://<your-PC-IP>:11435/web
# (Tailscale IP when away from Wi-Fi)
```

## Related Docs

- **[docs/NAMING.md](docs/NAMING.md)** — Detailed naming, vision, philosophy
- **[REBIRTH_MAP.md](REBIRTH_MAP.md)** — Workspace orientation
- **[claudia-gateway/README.md](claudia-gateway/README.md)** — Chimera setup and config
- **[Previously Claudia Core/Scripts/README.md](Previously%20Claudia%20Core/Scripts/README.md)** — Locus server details

---

**Last updated:** 2026-05-06
