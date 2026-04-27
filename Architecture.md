# Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Browser Client                           │
│   React + Vite SPA  ·  React Router v6  ·  Lucide Icons        │
│   Recharts  ·  Mermaid.js  ·  jsPDF  ·  html2canvas            │
└──────────────────────┬──────────────────────────────────────────┘
                       │ HTTP/JSON
┌──────────────────────▼──────────────────────────────────────────┐
│                    Express Backend (Node.js)                     │
│   /api/chat       — AI Advisory Assistant                       │
│   /api/clients    — Client CRUD + session management            │
│   /api/assessments— Score storage and retrieval                 │
│   /api/agents/discover — AI agent recommendation               │
│   /api/agents/design   — AI agent blueprint generation         │
└────────────┬──────────────────────────┬────────────────────────┘
             │                          │
┌────────────▼──────────┐  ┌────────────▼──────────────────────┐
│   Azure OpenAI        │  │   Azure Cosmos DB (NoSQL)          │
│   GPT-4o deployment   │  │   clients container                │
│   chat completions    │  │   assessments container            │
│   max_tokens: 8000    │  │   Document per client/assessment   │
└───────────────────────┘  └───────────────────────────────────┘
```

## Frontend Architecture

### Component Tree

```
App
└── Layout (sidebar + chat panel)
    ├── Dashboard       — Radar chart, pillar scores, KPI tiles
    ├── Assessment      — Per-pillar question scoring
    ├── Results         — Maturity score, recommendations, roadmap
    │   └── ActionPlanPanel (slide-over portal)
    ├── Clients         — Client list, create/edit modals
    ├── AgentStudio     — Configure → Discover → Design flow
    │   └── AgentDesignPanel (slide-over)
    └── Help            — In-app guide with TOC + search
        └── AIChat      — Persistent right-panel chat (all pages)
            └── ChatVisual — Visual renderer for all 7 visual types
```

### State Management

- **ClientContext** — React Context providing active client across all pages
- **Local component state** — All other state; no Redux or Zustand
- **No client-side cache** — All data fetched fresh on navigation

### Visual Types (`ChatVisual.jsx`)

| Type key | Renderer | Description |
|----------|----------|-------------|
| `reference_architecture` | Mermaid | AI platform layer diagram |
| `maturity_journey` | Custom React | Phase milestone roadmap |
| `raci_matrix` | HTML table | Responsibility assignment grid |
| `risk_heatmap` | CSS grid | Severity × likelihood heatmap |
| `process_flow` | Mermaid | Workflow flowchart |
| `vendor_comparison` | HTML table | Feature comparison grid |
| `agent_spec` | Custom React | Two-column agent blueprint table |

## Backend Architecture

### Key Files

| File | Role |
|------|------|
| `backend/src/index.js` | Main Express app, all route definitions, OpenAI integration |
| `backend/src/db.js` | Cosmos DB client initialization |
| `backend/src/routes/clients.js` | Client CRUD, agent backlog management |
| `backend/src/routes/assessments.js` | Score read/write per pillar |

### `extractVisualFromResponse` Function

The backbone parsing function that handles GPT-4o's JSON envelope. Processes four cases in order:

1. **Multi-visual array** — `{reply, visuals:[...]}` — returns all visuals
2. **Single visual object** — `{text, visual:{...}}` — wraps in array
3. **Bare visual object** — `{type, data}` at root — wraps in array
4. **Fallback** — returns `{summaryText: raw, visuals: []}` with no visuals

### System Prompts

- **`CHAT_SYSTEM_PROMPT`** — Main advisory assistant; knows pillar context, can produce all 6 chat visual types; triggers `showAgentStudio` flag
- **`DISCOVER_SYSTEM_PROMPT`** — Agent discovery; returns JSON array of agent objects with fit score, complexity, pillar, tools
- **`DESIGN_SYSTEM_PROMPT`** — Agent blueprint; returns `{reply, visuals:[...]}` with agent_spec + architecture + flow + RACI visuals

## Data Model

### Client Document (Cosmos DB)

```json
{
  "id": "uuid",
  "name": "Acme Corp",
  "industry": "Manufacturing",
  "size": "Enterprise",
  "status": "active",
  "currentSession": 1,
  "notes": "",
  "agentBacklog": [
    {
      "name": "Invoice Processing Agent",
      "purpose": "...",
      "status": "backlog",
      "addedAt": "2026-04-26T..."
    }
  ]
}
```

### Assessment Document (Cosmos DB)

```json
{
  "id": "clientId-pillar",
  "clientId": "uuid",
  "pillar": "governance",
  "scores": { "q1": 3, "q2": 2, "q3": 4 },
  "notes": ""
}
```

## Deployment Architecture

See [Deployment](Deployment) for full Azure setup details.

- **Frontend** — Azure Static Web Apps (or Azure App Service serving Vite build)
- **Backend** — Azure App Service (Node.js 22 on Linux)
- **CI/CD** — GitHub Actions workflow on push to `main`
- **Secrets** — GitHub repo secrets → App Service environment variables
