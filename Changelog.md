# Changelog

All notable changes to the Zones AI Advisory Framework are documented here.

See also: [CHANGELOG.md](https://github.com/bilbreyde/zones-ai-advisory/blob/main/CHANGELOG.md) in the repository root.

---

## [Unreleased]

_Changes on `main` not yet formally versioned._

---

## [0.6.0] — 2026-04-26

### Added
- **Help & User Guide page** — In-app documentation at `/help`, accessible from the sidebar
  - 9 content sections covering the full engagement workflow
  - Sticky left TOC (220px) with 9 navigation items
  - Active section tracking via IntersectionObserver
  - Real-time search that filters TOC items and hides non-matching sections
  - Step lists, pillar cards, score badges, help tables, and tip callout boxes
  - `HelpCircle` icon in sidebar with nav-divider separator

---

## [0.5.0] — 2026-04-26

### Added
- **Agent Design Studio** — New page at `/agents` with three-state flow:
  - **Configure** — Industry, tool chips (6 categories), focus area checkboxes pre-filtered to low scores
  - **Discover** — AI-ranked agent cards grouped by complexity (Quick Win / Medium / Strategic) with fit scores, rationale, and tool pills
  - **Design** — Slide-over blueprint panel with agent spec table, architecture diagram, implementation flow, and RACI matrix
- **Agent backlog** — "Add to Backlog" saves agents to the client's Cosmos DB record; backlog sidebar in Discover view
- **Agent Studio sidebar nav item** — Zap icon under Outputs section
- **Results page Agent Studio CTA** — Banner with "Design Agents for this Client →" link
- **AI chat Agent Studio trigger** — ⚡ button in chat when agents are discussed (`showAgentStudio` flag)
- **`agent_spec` visual type** — Two-column spec table renderer in `ChatVisual.jsx`
- **`POST /api/agents/discover`** — Backend endpoint returning ranked agent list (GPT-4o, max_tokens 3000)
- **`POST /api/agents/design`** — Backend endpoint returning full agent blueprint (GPT-4o, max_tokens 8000)
- **`POST /api/clients/:id/agents`** — Backend endpoint appending agents to client backlog

### Fixed
- `extractVisualFromResponse` now uses `parsed.reply ?? parsed.text ?? ""` — resolves design endpoint returning no visuals when GPT-4o used `reply` key instead of `text`
- `max_tokens` increased to 8000 on design endpoint to prevent mid-JSON truncation on full blueprints

---

## [0.4.0] — 2026-04-26

### Added
- **Narrative context blocks** between each visual in the Action Plan panel — headline, context paragraph, and key-actions callout; structured for PDF-ready standalone documents

### Fixed
- **PDF export** — Replaced single full-panel html2canvas screenshot with section-by-section element capture:
  - Cover page rendered via jsPDF text/rect calls (no screenshot)
  - Each `.narrative-block` and `.chat-visual-wrapper` captured individually
  - Overflow detection adds new page with header bar when content exceeds page height
  - Correct pagination for multi-visual plans

---

## [0.3.0] — 2026-04-26

### Added
- **Action Plan Panel** — Slide-over React portal triggered by clicking recommendation or next-step cards on the Results page
  - AI-generated Gantt chart, RACI matrix, risk heatmap, and architecture diagram
  - Narrative context blocks between visuals
  - PDF export (section-by-section, paginated)
  - Retry button on error
  - Plan summary block with icon

### Fixed
- **Timeline anchor** — Action plan Gantt chart now inherits the exact timeframe from the clicked card (e.g., "30 Days", "Q2") instead of generating its own arbitrary timeline; explicit time-unit constraints injected into GPT prompt

---

## [0.2.0] — 2026-04-25

### Added
- **Visual AI chat responses** — Chat panel can produce 6 rich visual types inline:
  - Reference Architecture (Mermaid)
  - Maturity Journey (custom React)
  - RACI Matrix (HTML table)
  - Risk Heatmap (CSS grid)
  - Process Flow (Mermaid)
  - Vendor Comparison (HTML table)
- **Visual popout modal** — Click any visual to expand full-screen
- **Executive narrative dashboard** — KPI tiles, session notes, and improved radar chart
- **Mermaid diagram rendering** — Architecture and flow diagrams via mermaid.js

### Fixed
- Scorecard JSON parsing for multi-visual responses
- Improved Gantt chart rendering
- Robust JSON extraction for visual chat responses with explicit system prompt

---

## [0.1.0] — 2026-04-25

### Added
- **Initial framework** — Full React + Vite frontend, Node.js/Express backend
- **5-pillar assessment** — Governance, Risk & Compliance, AI Strategy, Operations, Enablement
- **Cosmos DB persistence** — Client records and assessment scores
- **Client selection flow** — Context provider, client list, create/edit modals, demo seed
- **Results page** — Maturity score, recommendations, next-step roadmap, PDF export
- **AI Advisory Assistant** — GPT-4o chat panel with client context
- **Dashboard** — Radar chart, pillar scores, KPI tiles
- **GitHub Actions CI/CD** — Azure App Service zip deploy on push to main
- **Azure infrastructure** — Azure OpenAI GPT-4o + Cosmos DB NoSQL
