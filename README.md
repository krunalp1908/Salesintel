# SalesIntel AI — AI-Powered Company Research for Sales Intelligence
A production-ready, local-first Python application that researches companies and generates sales briefs using a deterministic multi-agent workflow. Built with **FastAPI**, **LangGraph**, and **OpenAI**, with configurable demo and live modes via the Treg research API.
> 📄 *Ideal for showcasing on a résumé: multi-agent orchestration, API integration, input validation/sanitization, cost controls, and production-grade error handling.*
---
## 🚀 Tech Stack
| Layer | Technology |
|-------|------------|
| Language | Python 3.11 |
| Web Framework | FastAPI (async, Pydantic validation) |
| Agent Orchestration | LangGraph (stateful graph, deterministic supervisor) |
| LLM | OpenAI (gpt-4o-mini, structured prompting) |
| External Data | Treg API (web search, extract, company, people) |
| Templating | Jinja2 |
| Config | python-dotenv |
| HTTP Client | requests |
| ASGI Server | uvicorn |
---
## ✨ Key Features
- **Multi-Agent Research Graph** — Four specialist nodes (`web` → `company` → `people` → `writer`) coordinated by a deterministic supervisor with no uncontrolled loops.
- **Demo & Live Modes** — Offline demo with fictional data for safe demos; live mode with real Treg + OpenAI API keys.
- **Input Validation & Sanitization** — Company name validation (2–100 chars, safe charset) and PII redaction (emails, phones, addresses, tokens stripped from evidence).
- **Cost & Budget Controls** — Per-run USD budget cap, max 4 API calls, cost headers on every request, automatic blocking on limit breach.
- **Citation-Validated Reports** — Every factual claim in the generated sales brief is cited with evidence IDs; URLs and contact details are stripped from the final report.
- **REST API** — `/research` POST endpoint returning structured evidence, warnings, cost, and call log; `/health` for status.
- **Browser UI** — Simple HTML/CSS/JS frontend to enter a company name, view results, and download reports.
---
## 📂 Project Structure
```
Salesintel/
├── main.py              # FastAPI app, routes, static files, templates
├── graph.py             # LangGraph state graph + 4 specialist nodes
├── treg_tools.py        # Treg API client (auth, budget, cost headers, retries)
├── guardrails.py        # Input validation, URL safety, PII redaction
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variable template
├── templates/
│   └── index.html       # Browser UI
├── static/
│   ├── style.css
│   └── script.js        # Frontend fetch + download logic
└── README.md
```
---
## 🛠️ Installation
```powershell
# Clone and enter the folder
cd Salesintel
# Create virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1     # Windows
# source .venv/bin/activate      # macOS/Linux
# Install dependencies
pip install -r requirements.txt
# Configure environment
Copy-Item .env.example .env      # Windows
# cp .env.example .env           # macOS/Linux
```
Edit `.env` and set at minimum:
```
DEMO_MODE=true          # Set to "false" for live mode
TREG_API_KEY=your_key   # Required for live mode
OPENAI_API_KEY=your_key # Required for live mode
```
---
## ▶️ Usage
### Start the server
```powershell
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```
### Open the app
- **UI:** http://127.0.0.1:8000
- **API docs:** http://127.0.0.1:8000/docs
- **Health check:** http://127.0.0.1:8000/health
### API: POST /research
**Request:**
```json
{
  "company_name": "Acme Corp"
}
```
**Response:**
```json
{
  "company": "Acme Corp",
  "website": "https://example.com",
  "evidence": [...],
  "completed": ["web", "company", "people", "writer"],
  "warnings": [],
  "report": "# Acme Corp — ...",
  "demo": true,
  "treg_cost_usd": 0.0,
  "calls": [...],
  "status": "success"
}
```
---
## 🏗️ Architecture
```
┌─────────────┐     ┌─────────────────────────────────────┐
│   Client    │────▶│         FastAPI (main.py)           │
│ (Browser)   │     │  GET /  ·  POST /research  ·  /health│
└─────────────┘     └──────────────┬──────────────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────────────┐
                    │   LangGraph StateGraph (graph.py)   │
                    │  supervisor → web → company →       │
                    │         → people → writer → END     │
                    └──────────────┬──────────────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          ▼                        ▼                        ▼
   ┌─────────────┐         ┌──────────────┐       ┌──────────────┐
   │ treg_tools.py│         │ guardrails.py│       │   OpenAI     │
   │ (Treg API   │         │ (validation, │       │ (report      │
   │  client)    │         │  PII redaction)│       │  writer)     │
   └─────────────┘         └──────────────┘       └──────────────┘
```
---
## ⚠️ Limitations & Security
- The supervisor is deterministic (not LLM-driven) to keep routing predictable and auditable.
- Website selection is evidence-assisted, not a guarantee of company identity.
- Citation validation checks evidence IDs, not factual entailment — always review sources.
- Contact fields (email, phone, address, tokens) are stripped from evidence before LLM consumption.
- No authentication or rate limiting on the backend — **do not expose publicly**.
- No automatic retry after timeout.
- Demo mode uses fictional data and is not evidence about any real company.
---
## 📜 Official Docs
- Treg LLM docs: https://treg.to/llms.txt
- Treg integration guide: https://treg.to/integrate.md
- Treg skill docs: https://treg.to/skill.md
---
## 🎯 Résumé Highlights
- **Multi-Agent Systems:** Built a deterministic LangGraph workflow with supervisor-worker pattern for reliable, auditable task routing.
- **API Integration:** Integrated with third-party REST APIs (Treg, OpenAI) with auth headers, idempotency keys, cost tracking, and error handling.
- **Data Sanitization:** Implemented PII redaction and input validation to protect sensitive data before LLM processing. 
- **FastAPI Backend:** Production-style REST API with Pydantic models, static file serving, and Jinja2 templating.
- **Cost Governance:** Per-run budget caps, call limits, and cost-header propagation to prevent runaway API spend. 
- **Full-Stack:** Connected a Python backend with a vanilla HTML/CSS/JS frontend using fetch API.   
