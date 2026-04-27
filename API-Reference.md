# API Reference

All endpoints are served by the Express backend. Base URL in development: `http://localhost:3001`.

---

## Clients

### `GET /api/clients`
Returns all client records.

**Response:**
```json
[
  {
    "id": "uuid",
    "name": "Acme Corp",
    "industry": "Manufacturing",
    "size": "Enterprise",
    "status": "active",
    "currentSession": 1,
    "notes": "",
    "agentBacklog": []
  }
]
```

---

### `POST /api/clients`
Create a new client.

**Request body:**
```json
{
  "name": "Acme Corp",
  "industry": "Manufacturing",
  "size": "Enterprise"
}
```

**Response:** The created client document.

---

### `PUT /api/clients/:id`
Update an existing client.

**Request body:** Any subset of client fields.

**Response:** The updated client document.

---

### `POST /api/clients/:id/agents`
Add an agent to the client's backlog.

**Request body:**
```json
{
  "name": "Invoice Processing Agent",
  "purpose": "Automate AP invoice matching and approval routing",
  "complexity": "medium",
  "pillar": "operations"
}
```

**Response:** The updated client document (with the agent appended to `agentBacklog[]`).

---

## Assessments

### `GET /api/assessments/:clientId/:pillar`
Retrieve scores for a specific pillar.

**Response:**
```json
{
  "id": "clientId-governance",
  "clientId": "uuid",
  "pillar": "governance",
  "scores": { "q1": 3, "q2": 2, "q3": 4 },
  "notes": ""
}
```

---

### `PUT /api/assessments/:clientId/:pillar`
Save scores for a pillar. Creates the document if it doesn't exist.

**Request body:**
```json
{
  "scores": { "q1": 3, "q2": 2, "q3": 4 },
  "notes": "Client has a draft policy but it hasn't been ratified."
}
```

**Response:** The saved assessment document.

---

## AI Chat

### `POST /api/chat`
Send a message to the AI Advisory Assistant.

**Request body:**
```json
{
  "message": "What are their top 3 AI gaps?",
  "clientContext": {
    "name": "Acme Corp",
    "industry": "Manufacturing",
    "size": "Enterprise",
    "scores": {
      "governance": 2.5,
      "risk": 1.8,
      "strategy": 3.2,
      "operations": 2.1,
      "enablement": 2.8
    }
  },
  "history": [
    { "role": "user", "content": "..." },
    { "role": "assistant", "content": "..." }
  ]
}
```

**Response:**
```json
{
  "reply": "Based on the scores...",
  "visuals": [
    {
      "type": "risk_heatmap",
      "data": { ... }
    }
  ],
  "showAgentStudio": false
}
```

**`showAgentStudio`** is `true` when the assistant detects an agent/automation discussion — triggers the ⚡ Agent Studio button in the chat UI.

**Visual type values:** `reference_architecture`, `maturity_journey`, `raci_matrix`, `risk_heatmap`, `process_flow`, `vendor_comparison`, `agent_spec`

---

## Agent Design Studio

### `POST /api/agents/discover`
Discover AI agents matching the client's profile.

**Request body:**
```json
{
  "clientName": "Acme Corp",
  "industry": "Manufacturing",
  "scores": {
    "governance": 2.5,
    "risk": 1.8,
    "strategy": 3.2,
    "operations": 2.1,
    "enablement": 2.8
  },
  "tools": ["Microsoft 365", "Azure", "SAP"],
  "focusAreas": ["q_gov_1", "q_ops_3"]
}
```

**Response:**
```json
[
  {
    "name": "Contract Review Agent",
    "purpose": "Automate legal contract review and risk flagging",
    "pillar": "risk",
    "complexity": "medium",
    "fitScore": 87,
    "fitReason": "High fit given low Risk score (1.8) and existing M365 environment.",
    "tools": ["Microsoft 365", "Azure AI"],
    "trigger": "New contract uploaded to SharePoint"
  }
]
```

---

### `POST /api/agents/design`
Generate a full implementation blueprint for a specific agent.

**Request body:**
```json
{
  "agentName": "Contract Review Agent",
  "agentPurpose": "Automate legal contract review and risk flagging",
  "clientName": "Acme Corp",
  "industry": "Manufacturing",
  "tools": ["Microsoft 365", "Azure"],
  "pillar": "risk",
  "scores": { ... }
}
```

**Response:**
```json
{
  "reply": "Here is the implementation blueprint for the Contract Review Agent...",
  "visuals": [
    { "type": "agent_spec", "data": { ... } },
    { "type": "reference_architecture", "data": { ... } },
    { "type": "process_flow", "data": { ... } },
    { "type": "raci_matrix", "data": { ... } }
  ]
}
```

---

## Error Responses

All endpoints return standard HTTP error codes with a JSON body:

```json
{
  "error": "Description of what went wrong"
}
```

| Code | Meaning |
|------|---------|
| 400 | Bad request — missing required fields |
| 404 | Resource not found |
| 500 | Server error — check backend logs |
