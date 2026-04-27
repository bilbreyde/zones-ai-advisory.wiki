# Features

## Dashboard

The landing page after client selection. Provides a real-time view of the client's AI maturity across all five pillars.

**Components:**
- **Radar chart** (Recharts) — Spider chart showing pillar scores overlaid on a 1–5 scale
- **Overall maturity score** — Weighted average with named stage badge (AI Unaware → AI Leader)
- **KPI tiles** — Average score, highest/lowest pillar, total questions answered
- **Pillar score breakdown** — Individual scores with color-coded progress bars
- **Session notes** — Free-text area saved to the client record

---

## Assessment (Per-Pillar Scoring)

Navigate to any pillar via the sidebar. Each pillar contains 4–5 questions with a 1–5 rating scale.

**Pillars:**
| Pillar | Color | Icon |
|--------|-------|------|
| Governance | Blue (#4A9FE0) | Shield |
| Risk & Compliance | Amber (#E8A838) | AlertTriangle |
| AI Strategy | Purple (#8B5CF6) | Lightbulb |
| Operations | Green (#3DBA7E) | Settings |
| Enablement | Pink (#EC4899) | Zap |

**Each question includes:**
- Score buttons (1–5) with color feedback
- Discovery conversation prompts
- Hover tooltips explaining score levels

Scores auto-save to Cosmos DB on click. No manual save required.

---

## AI Advisory Assistant (Chat Panel)

Persistent right-panel chat available on every page. Context-aware — knows the active client's scores, industry, and current page.

**Chat outputs:**
- **Text narrative** — Executive summaries, gap analysis, strategic recommendations
- **6 rich visual types** — Rendered inline in the chat thread
- **Agent Studio trigger** — Blue ⚡ action button when agents are discussed

**Visual types the chat can produce:**

| Type | Trigger phrase examples |
|------|------------------------|
| Reference Architecture | "show me a reference architecture", "AI platform diagram" |
| Maturity Journey | "maturity journey", "show progression from their stage" |
| RACI Matrix | "RACI", "responsibility assignment" |
| Risk Heatmap | "risk heatmap", "show risks", "risk assessment" |
| Process Flow | "process flow", "workflow", "show how X works" |
| Vendor Comparison | "compare vendors", "Azure vs AWS", "platform comparison" |

**Visual modal:** Click any visual to open it full-screen for presentation mode.

---

## Results Page

Aggregates all pillar scores into executive-ready outputs.

### Maturity Score Block
- Large numeric score (e.g., "3.2 / 5")
- Named stage badge
- Stage description
- Radar chart (same as Dashboard)

### Prioritized Recommendations
AI-generated list of recommendations sorted by priority. Each card shows:
- Priority number badge (color-coded)
- Recommendation title and pillar tag
- Timeline tag (e.g., "30 Days", "90 Days")
- Effort and impact tags
- Description

**Clicking a recommendation card** opens the Action Plan panel.

### Next Steps Roadmap
Four phase cards (Now / 30 Days / 90 Days / 12 Months) with AI-generated initiatives.

**Clicking a next-step card** opens the Action Plan panel anchored to that timeframe.

### Agent Studio CTA
Banner at the bottom of Results linking to the Agent Design Studio with the active client pre-loaded.

---

## Action Plan Panel

Slide-over panel (React portal) triggered by clicking any recommendation or next-step card.

**AI-generated content:**
- **Plan summary** — Context block with headline, why this matters, and key actions callout
- **Gantt chart** — Timeline anchored exactly to the clicked card's timeframe (30 days, 90 days, etc.)
- **RACI matrix** — Responsibility assignment for plan tasks
- **Risk heatmap** — Risk grid specific to the initiative
- **Architecture diagram** — Relevant Mermaid diagram (if applicable)

**Between each visual:** Narrative context block explaining the "why" for that visual.

**PDF export:** Section-by-section html2canvas capture → jsPDF pagination with:
- Cover page (navy background, client name, plan title, date)
- Header bar on each subsequent page
- Correct pagination with overflow detection

---

## Agent Design Studio

Three-state flow for discovering and blueprinting AI agents.

### State 1: Configure
- **Industry** dropdown (auto-populated from client record)
- **Tool chips** — Select tools already in the client's environment:
  - Microsoft: M365, Teams, Azure, Power Platform, Dynamics 365
  - Enterprise: Salesforce, ServiceNow, SAP, Workday, Jira
  - Data & Analytics, Cloud & Infra, Security tools
- **Focus areas** — Checkboxes for each assessment question (pre-filtered to lowest scores)

### State 2: Discover
AI returns a ranked list of agent recommendations grouped by complexity:

| Complexity | Meaning |
|------------|---------|
| Quick Win | Low complexity, immediate ROI, uses existing tools |
| Medium | Moderate integration, 60–90 day implementation |
| Strategic | High impact, requires new infrastructure or governance |

Each **agent card** shows:
- Fit score badge (0–100, color-coded)
- Complexity tag
- Pillar tag
- Agent name and purpose
- Fit rationale (why this agent fits this client)
- Required tool pills
- "Design →" button

**Backlog sidebar:** Saved agents from previous Design sessions. Clicking a backlog item re-opens its Design panel.

**Filter bar:** Filter by complexity, pillar, or tool category.

### State 3: Design (Agent Design Panel)
Slide-over panel generating a full implementation blueprint:

- **Agent Spec table** — Trigger, Inputs, Outputs, Tools Required, Integrations, Human-in-Loop, Latency, Data Required
- **Architecture diagram** — Mermaid diagram of the agent's system interactions
- **Implementation flow** — Step-by-step Mermaid flowchart
- **RACI matrix** — Responsibility grid for implementation

Narrative context blocks appear between each visual.

**Add to Backlog:** Saves the agent to the client's `agentBacklog[]` array in Cosmos DB.

**PDF export:** Same section-by-section export as Action Plan panel.

---

## Clients Page

Client management interface.

**Features:**
- List all clients with status badges and session counts
- **+ New Client** modal — Name, industry, size
- **Edit** modal — Update all fields
- **Start Session** — Sets the active client in ClientContext
- Demo data seed for testing

---

## Help & User Guide

In-app documentation page accessible from the sidebar.

**Structure:**
- **Sticky left TOC** (220px) with 9 items
- **Active section tracking** via IntersectionObserver
- **Real-time search** — Filters TOC items and hides non-matching sections

**9 sections:**
1. Introduction
2. 6-Stage Engagement Model
3. Before Your Client Meeting
4. Running the Assessment
5. AI Advisory Assistant
6. Results Page & Deliverables
7. Agent Design Studio
8. Quick Reference
9. Troubleshooting
