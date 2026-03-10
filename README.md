# demo
## System Architecture

```mermaid
graph TB
    subgraph "Browser (React + Vite + Tailwind)"
        UI[Dashboard UI]
        Chat[AI Chatbot]
        WR[War Room Mode]
    end
    subgraph "Backend (Node.js + Express — Render/Railway)"
        API[REST API]
        SS[Stress Score Engine]
        AL[Alert Engine]
        DS[Mock Data Simulator]
        WS[WebSocket Server]
    end
    subgraph "Supabase (DB + Auth + Realtime)"
        AUTH[Auth]
        DB[(PostgreSQL)]
        RT[Realtime]
    end
    UI <--> API
    UI <--> RT
    Chat --> API
    API --> SS
    API --> AL
    DS --> DB
    API --> DB
    AUTH --> DB
```

---
