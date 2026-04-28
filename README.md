# 🛡️ StreamGuard Nexus
### Real-Time Decentralized Cybersecurity Engine for Live Sports Media
> Google Solution Challenge — Digital Asset Protection Theme

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        LIVE BROADCAST                           │
│                    (Official Sports Stream)                      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                    ┌───────▼────────┐
                    │  PILLAR 1      │
                    │  AI Fingerprint│  ← Vertex AI + Perceptual Hash
                    │  + Watermark   │  ← Steganographic pixel injection
                    └───────┬────────┘
                            │
          ┌─────────────────▼──────────────────┐
          │           FastAPI Backend            │
          │         (Cloud Run / Docker)         │
          └──────┬──────────────┬───────────────┘
                 │              │
        ┌────────▼──────┐  ┌───▼──────────────┐
        │   PILLAR 2    │  │    PILLAR 3       │
        │  Graph Engine │  │  Algo Tarpit      │
        │  Sybil Detect │  │  Retaliation      │
        │  (NetworkX +  │  │  (Garbage Feed)   │
        │   Custom BFS) │  │                   │
        └────────┬──────┘  └───┬───────────────┘
                 │              │
          ┌──────▼──────────────▼──────┐
          │       Firestore DB          │
          │  (Merkle Audit + Sessions)  │
          └──────────────┬─────────────┘
                         │
                  ┌──────▼──────┐
                  │  PILLAR 3   │
                  │  Command    │
                  │  Center     │
                  │  Dashboard  │
                  │  React+D3   │
                  └─────────────┘
```

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | FastAPI (Python 3.11) |
| Graph Engine | NetworkX + custom algorithms |
| AI/ML | Google Vertex AI, Video Intelligence API |
| Watermarking | OpenCV steganographic LSB injection |
| Database | Google Firestore |
| Messaging | Google Pub/Sub |
| Frontend | React 18 + D3.js + WebSockets |
| Deployment | Docker + Google Cloud Run |
| Auth | Firebase Auth |

## Quickstart

```bash
# Clone and setup
git clone <repo>
cd streamguard-nexus

# Backend
cd backend
pip install -r requirements.txt
cp .env.example .env   # Fill in your GCP credentials
uvicorn api.main:app --reload --port 8000

# Frontend
cd ../frontend
npm install
npm run dev
```

## Folder Structure

```
streamguard-nexus/
├── backend/
│   ├── api/              # FastAPI routes
│   ├── core/
│   │   ├── fingerprint/  # Pillar 1: AI fingerprinting + watermark
│   │   ├── graph/        # Pillar 2: Sybil bot detection graph engine
│   │   └── tarpit/       # Pillar 3: Algorithmic tarpit / retaliation
│   ├── models/           # Pydantic schemas
│   └── utils/            # Helpers, logging, config
├── frontend/
│   └── src/
│       ├── components/   # Dashboard, Graph viz, Alert panels
│       ├── hooks/        # WebSocket hooks, data fetching
│       └── utils/        # D3 helpers
├── gcp/                  # GCP service wrappers
├── infra/                # Docker + deployment configs
└── docs/                 # Architecture diagrams
```
