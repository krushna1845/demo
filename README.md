## System Architecture

### Architecture Overview
```mermaid
graph TD

    subgraph BROWSER[Browser - React 18 + Vite + Tailwind CSS]
        LP[Login / Register Page]
        OD[Owner Dashboard]
        OM[Ops Manager Dashboard]
        WRM[War Room Mode - Premium]
        CBD[Chatbot Drawer - Premium]
        PP[Pricing Page]
        AC[AuthContext - JWT Session]
        PC[PlanContext - Free or Premium]
        RQ[React Query - Cache and Polling]
        HM[useMetrics Hook]
        HS[useStressScore Hook]
        HA[useAlerts Hook]
    end

    subgraph TRANSPORT[Transport Layer]
        AX[Axios - REST HTTP Client]
        WSC[WebSocket Client - Live Feed]
        SBC[Supabase JS Client]
    end

    subgraph BACKEND[Backend - Node.js + Express - hosted on Render or Railway]
        subgraph MIDDLEWARE[Middleware Pipeline]
            MW_CORS[CORS]
            MW_JWT[JWT Auth - Supabase verify]
            MW_RL[Rate Limiter]
            MW_LOG[Request Logger]
        end
        subgraph API[REST API Layer]
            R_METRICS[GET /api/metrics - sales inventory support cashflow]
            R_SCORE[GET /api/stress-score]
            R_ALERTS[GET /api/alerts]
            R_CHAT[POST /api/chatbot]
            R_REC[GET /api/recommendations]
            R_PRED[GET /api/predictions]
            R_SIM[POST /api/simulate/tick]
            R_PLAN[GET /api/plan]
        end
        subgraph ENGINES[Business Logic Engines]
            E_SCORE[Stress Score Engine - weighted 4-component score 0 to 100]
            E_ALERT[Alert Engine - crisis opportunity anomaly]
            E_REC[Recommender Engine - rule-based action suggestions]
            E_PRED[Predictor Engine - 7-day linear trend extrapolation]
        end
        subgraph SIMULATOR[Mock Data Simulator]
            DG[dataGenerator.js - periodic tick every 5 seconds]
        end
        WSS[WebSocket Server - broadcasts on each tick]
    end

    subgraph GEMINI[AI Layer - Google Gemini API]
        GEM[gemini-1.5-flash - free tier via @google/generative-ai]
    end

    subgraph SUPABASE[Data Layer - Supabase - managed cloud PostgreSQL]
        subgraph SUPA_AUTH[Auth]
            AU[Supabase Auth - JWT email password and OAuth]
        end
        subgraph SUPA_DB[Database - PostgreSQL 15]
            DB[(profiles - sales_metrics - inventory_metrics - support_metrics - cashflow_metrics - stress_scores - alerts)]
            RLS[Row-Level Security - policies per user_id]
        end
        subgraph SUPA_RT[Realtime]
            RT[Supabase Realtime - Phoenix channels - LISTEN on INSERT]
        end
        subgraph SUPA_STORE[Storage]
            ST[Supabase Storage - PDF and CSV export reports]
        end
    end

    subgraph INFRA[Observability and Config]
        LOGS[Render Logs - stdout and stderr]
        ENV[.env - SUPABASE_URL - GEMINI_KEY - JWT_SECRET - PORT]
    end

    OD --> AX
    OM --> AX
    WRM --> AX
    CBD --> AX
    OD --> WSC
    OM --> WSC
    LP --> SBC

    AX -->|HTTPS REST| MIDDLEWARE
    WSC <-->|WebSocket| WSS
    SBC <-->|Realtime subscription| RT

    MIDDLEWARE --> API

    R_SCORE --> E_SCORE
    R_ALERTS --> E_ALERT
    R_REC --> E_REC
    R_PRED --> E_PRED
    R_CHAT -->|prompt plus context| GEM
    GEM -->|response text| R_CHAT

    E_SCORE -->|SELECT| DB
    E_ALERT -->|SELECT| DB
    E_REC -->|SELECT| DB
    E_PRED -->|SELECT| DB
    R_METRICS -->|SELECT and INSERT| DB

    DG -->|INSERT tick data| DB
    DG -->|trigger broadcast| WSS

    SBC -->|verify JWT| AU
    AU --> DB
    AU -->|JWT token| MW_JWT

    DB -->|NOTIFY on INSERT| RT
    RT -->|push to client| SBC
    DB --- RLS

    BACKEND -.->|stdout logs| LOGS
    BACKEND -.->|reads secrets| ENV

    AC -->|token| AX
    AC -->|token| WSC
    AC -->|token| SBC
    PC -->|gates access| WRM
    PC -->|gates access| CBD
    PC -->|gates access| R_REC
    PC -->|gates access| R_PRED

    HM -->|polls| RQ
    HS -->|polls| RQ
    HA -->|polls| RQ
    RQ -->|fresh data| OD
    RQ -->|fresh data| OM
    RQ -->|fresh data| WRM
```
