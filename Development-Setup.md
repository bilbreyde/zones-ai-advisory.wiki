# Development Setup

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Node.js | 22.x | Required for backend |
| npm | 10.x | Bundled with Node 22 |
| Git | Any | For cloning |
| Azure subscription | — | For OpenAI + Cosmos DB |

---

## Clone & Install

```bash
git clone https://github.com/bilbreyde/zones-ai-advisory.git
cd zones-ai-advisory

# Install backend dependencies
cd backend && npm install

# Install frontend dependencies
cd ../frontend && npm install
```

---

## Environment Variables

Create `backend/.env`:

```env
# Azure OpenAI
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY=your-api-key
AZURE_OPENAI_DEPLOYMENT=gpt-4o

# Azure Cosmos DB
COSMOS_CONNECTION_STRING=AccountEndpoint=https://your-account.documents.azure.com:443/;AccountKey=...
COSMOS_DATABASE=zones-advisory

# Server
PORT=3001
```

> **Note:** Never commit `.env` to version control. It is in `.gitignore`.

---

## Azure Resource Setup

### Azure OpenAI

1. Create an Azure OpenAI resource in the Azure Portal
2. Deploy a `gpt-4o` model — note the deployment name
3. Copy the endpoint and key to `.env`

### Azure Cosmos DB

1. Create a Cosmos DB account with the **NoSQL API**
2. Create a database named `zones-advisory`
3. Create two containers:
   - `clients` — partition key: `/id`
   - `assessments` — partition key: `/clientId`
4. Copy the connection string to `.env`

---

## Running Locally

### Start the backend

```bash
cd backend
npm start
# Runs on http://localhost:3001
```

### Start the frontend

```bash
cd frontend
npm run dev
# Runs on http://localhost:5173
```

Open [http://localhost:5173](http://localhost:5173) in Chrome or Edge.

### Seed demo data

```bash
cd backend
node src/seed.js
```

This creates a sample client ("Contoso Manufacturing") with pre-populated assessment scores for testing.

---

## Project Structure

```
zones-ai-advisory/
├── backend/
│   ├── src/
│   │   ├── index.js          # Express app + all routes + OpenAI integration
│   │   ├── db.js             # Cosmos DB client
│   │   ├── seed.js           # Demo data seeder
│   │   └── routes/
│   │       ├── clients.js    # Client CRUD + agent backlog
│   │       └── assessments.js# Score read/write
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx           # Routes
│   │   ├── ClientContext.jsx # Global active-client state
│   │   ├── components/
│   │   │   ├── Layout.jsx    # Sidebar + chat panel wrapper
│   │   │   ├── AIChat.jsx    # Chat panel
│   │   │   ├── ChatVisual.jsx# Visual renderer
│   │   │   └── ActionPlanPanel.jsx # Slide-over panel
│   │   └── pages/
│   │       ├── Dashboard.jsx
│   │       ├── Assessment.jsx
│   │       ├── Results.jsx
│   │       ├── Clients.jsx
│   │       ├── AgentStudio.jsx
│   │       └── Help.jsx
│   ├── index.html
│   └── vite.config.js
├── .github/
│   └── workflows/
│       └── deploy.yml        # GitHub Actions CI/CD
└── CHANGELOG.md
```

---

## Recommended Browser

**Chrome or Edge (Chromium)** — The PDF export uses html2canvas, which produces the most reliable output in Chromium-based browsers. Firefox may produce blank or clipped PDFs.

---

## Common Dev Issues

| Issue | Fix |
|-------|-----|
| `CORS error` in browser | Confirm backend is running on port 3001; check `VITE_API_URL` in frontend |
| `Cosmos DB 401` | Verify `COSMOS_CONNECTION_STRING` includes the full AccountKey |
| `OpenAI 404` | Check the deployment name matches exactly (case-sensitive) |
| `Mermaid syntax error` | Ask the AI to regenerate — GPT-4o occasionally returns invalid Mermaid |
| `PDF export blank` | Close DevTools; ensure the panel is fully scrolled to top before exporting |
