## System Architecture

### Architecture Overview

OpsPulse follows a **3-tier cloud-native SaaS architecture** with a decoupled frontend, a stateless REST + WebSocket backend, and a managed Supabase data layer. Real-time metric updates are pushed over WebSocket channels, while AI-powered features call the Google Gemini API via the backend (keeping the API key server-side). The system scales horizontally — the Node.js backend can be replicated behind a load balancer without shared state, since all persistent state lives in Supabase.

```mermaid
graph TB
    %% ── CLIENT LAYER ──────────────────────────────────────
    subgraph CLIENT["🖥️  Client Layer  (Browser)"] 
        direction TB
        subgraph REACT["React 18 + Vite + Tailwind CSS"]
            LP["🔐 Login / Register Page"]
            OD["📊 Owner Dashboard"]
            OM["⚙️  Ops Manager Dashboard"]
            WRM["🚨 War Room Mode"]
            CB["🤖 Chatbot Drawer"]
            PG["💳 Pricing / Plan Page"]
        end
        subgraph STATE["Client State"]
            AC["AuthContext — JWT + User Profile"]
            PC["PlanContext — Free / Premium Gate"]
            RQ["React Query — Cache + Polling"]
        end
        subgraph HOOKS["Custom Hooks"]
            HM["useMetrics() — data polling"]
            HS["useStressScore()"]
            HA["useAlerts()"]
        end
    end

    %% ── NETWORK LAYER ─────────────────────────────────────
    subgraph NET["🌐  Network & Transport Layer"]
        direction LR
        AX["Axios HTTP Client\n(REST calls)"]  
        WSC["WebSocket Client\n(real-time feed)"]
        SBC["Supabase JS Client\n(Auth + Realtime)"]
    end

    %% ── BACKEND LAYER ─────────────────────────────────────
    subgraph BACKEND["⚙️  Backend Layer  (Node.js + Express — Render / Railway)"]
        direction TB
        subgraph MW["Middleware Pipeline"]
            CORS["CORS"]
            JWTm["JWT Auth\n(Supabase verify)"]
            RL["Rate Limiter"]
            LOG["Request Logger"]
        end
        subgraph ROUTES["REST API Routes"]
            RM["/api/metrics/*\nsales · inventory\nsupport · cashflow"]
            RSS["/api/stress-score"]
            RA["/api/alerts"]
            RCB["/api/chatbot"]
            RREC["/api/recommendations"]
            RPRED["/api/predictions"]
            RSIM["/api/simulate/tick"]
            RPLAN["/api/plan"]
        end
        subgraph ENGINES["Business Logic Engines"]
            SSE["📐 Stress Score Engine\nweighted 4-component\nalgorithm (0–100)"]
            ALE["🔔 Alert Engine\ncrisis · opportunity\nanomaly classification"]
            REC["💡 Recommender Engine\nrule-based action\nsuggestions"]
            PRED["📈 Predictor Engine\n7-day linear trend\nextrapolation"]
        end
        subgraph SIM["Mock Data Simulator"]
            DG["dataGenerator.js\nperiodic tick writer\n(configurable interval)"]
        end
        WSS["🔌 WebSocket Server\n(ws library)\nbroadcast on every tick"]
    end

    %% ── AI LAYER ──────────────────────────────────────────
    subgraph AI["🤖  AI / LLM Layer"]
        GEM["Google Gemini API\n(gemini-1.5-flash, free tier)\n@google/generative-ai SDK"]
    end

    %% ── DATA LAYER ────────────────────────────────────────
    subgraph SUPA["🗄️  Data Layer  (Supabase — managed cloud)"]
        direction TB
        subgraph AUTH_SVC["Auth Service"]
            AU["Supabase Auth\n(JWT, email/password,\nOAuth providers)"]
        end
        subgraph DB_SVC["Database Service"]
            PG[("PostgreSQL 15\nprofiles\nsales_metrics\ninventory_metrics\nsupport_metrics\ncashflow_metrics\nstress_scores\nalerts")]
            RLS["Row-Level Security\nPolicies (per user_id)"]
        end
        subgraph RT_SVC["Realtime Service"]
            RT["Supabase Realtime\n(Phoenix channels)\nLISTEN on INSERT"]
        end
        subgraph STOR["Storage (optional)"]
            FS["Supabase Storage\nexport reports (CSV/PDF)"]
        end
    end

    %% ── OBSERVABILITY LAYER ───────────────────────────────
    subgraph OBS["📡  Observability"]
        direction LR
        RND["Render Logs\n(stdout/stderr)"]
        ENV[".env config\nSUPABASE_URL, GEMINI_KEY\nJWT_SECRET, PORT"]
    end

    %% ── DATA FLOW EDGES ───────────────────────────────────

    %% Client ↔ Network
    OD & OM & WRM & CB -->|REST calls| AX
    OD & OM -->|subscribe| WSC
    LP -->|sign-in / sign-up| SBC

    %% Network ↔ Backend
    AX -->|HTTPS JSON| ROUTES
    WSC <-->|ws://| WSS
    SBC <-->|Realtime sub| RT

    %% Auth flow
    SBC -->|validate token| AU
    AU --- PG
    AU -->|JWT| JWTm

    %% Middleware → Routes
    MW --> ROUTES

    %% Routes → Engines
    RSS --> SSE
    RA --> ALE
    RREC --> REC
    RPRED --> PRED
    RCB -->|prompt + context| GEM
    GEM -->|generated response| RCB

    %% Engines → DB reads
    SSE & ALE & REC & PRED -->|SELECT| PG

    %% Routes → DB
    RM -->|SELECT / INSERT| PG

    %% Simulator → DB
    DG -->|INSERT every tick| PG
    DG -->|notify| WSS

    %% DB → Realtime push
    PG -->|NOTIFY| RT
    RT -->|push event| SBC

    %% Row-level security
    PG --- RLS

    %% Observability
    BACKEND -.->|logs| RND
    BACKEND -.->|reads| ENV

    %% Plan gating on client
    PC -->|controls| WRM & CB & RREC & RPRED
    AC -->|provides token| AX & WSC & SBC

    %% Hooks consume state
    HM & HS & HA -->|update| RQ
    RQ -->|cached data| OD & OM & WRM
```

---
