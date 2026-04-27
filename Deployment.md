# Deployment

The application runs on **Azure App Service** (backend) with the frontend served as a static Vite build. CI/CD is handled by GitHub Actions on every push to `main`.

---

## Azure Resources Required

| Resource | SKU | Purpose |
|----------|-----|---------|
| Azure App Service Plan | B1 or higher | Hosts the Node.js backend |
| Azure App Service | Node 22 LTS (Linux) | Runs Express server |
| Azure OpenAI | Standard | GPT-4o inference |
| Azure Cosmos DB | Serverless | Client and assessment persistence |

---

## GitHub Secrets Required

Set these in **Settings → Secrets and variables → Actions** of the repo:

| Secret | Description |
|--------|-------------|
| `AZURE_CLIENT_ID` | Service principal App ID |
| `AZURE_CLIENT_SECRET` | Service principal secret |
| `AZURE_TENANT_ID` | Azure AD tenant ID |
| `AZURE_SUBSCRIPTION_ID` | Azure subscription ID |
| `AZURE_WEBAPP_NAME` | App Service name (e.g., `zones-ai-advisory`) |
| `AZURE_OPENAI_ENDPOINT` | Full endpoint URL |
| `AZURE_OPENAI_KEY` | API key |
| `AZURE_OPENAI_DEPLOYMENT` | Deployment name (e.g., `gpt-4o`) |
| `COSMOS_CONNECTION_STRING` | Full Cosmos DB connection string |
| `COSMOS_DATABASE` | Database name (`zones-advisory`) |

---

## CI/CD Pipeline

The `.github/workflows/deploy.yml` workflow runs on every push to `main`:

```
push to main
    │
    ├── Build frontend (npm run build → dist/)
    │
    ├── Zip backend + frontend dist together
    │
    ├── Azure CLI login (service principal)
    │
    └── az webapp deploy (zip deploy to App Service)
```

### Key workflow settings

- **Node.js version:** 22
- **Deploy method:** Azure CLI zip deploy (`az webapp deploy`)
- **Startup command:** `node src/index.js`
- **Timeout:** Set explicitly to avoid GitHub Actions 6-minute limit on large zip deploys

---

## App Service Configuration

Set these **Application settings** (environment variables) in the Azure Portal → App Service → Configuration:

```
AZURE_OPENAI_ENDPOINT     = https://your-resource.openai.azure.com/
AZURE_OPENAI_KEY          = your-key
AZURE_OPENAI_DEPLOYMENT   = gpt-4o
COSMOS_CONNECTION_STRING  = AccountEndpoint=...
COSMOS_DATABASE           = zones-advisory
NODE_ENV                  = production
PORT                      = 8080
WEBSITE_NODE_DEFAULT_VERSION = ~22
```

---

## Manual Deploy (without CI/CD)

```bash
# Build frontend
cd frontend && npm run build

# From repo root:
cd ..
zip -r deploy.zip backend/ frontend/dist/ -x "*.git*"

# Deploy via Azure CLI
az login
az webapp deploy \
  --resource-group your-rg \
  --name zones-ai-advisory \
  --src-path deploy.zip \
  --type zip
```

---

## Production Notes

- The Express server serves the Vite `dist/` build as static files when `NODE_ENV=production`
- All API calls from the frontend use a relative `/api` prefix — no CORS issues in production
- Cosmos DB uses the serverless tier; no throughput provisioning needed for typical advisory session volumes
