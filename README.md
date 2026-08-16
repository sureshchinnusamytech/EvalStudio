<div align="center">

# EvalStudio

### Full-Stack LLM / RAG Evaluation Platform

<p>
  <img src="https://img.shields.io/badge/React-18.2-61DAFB?logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-5.3-3178C6?logo=typescript" alt="TS"/>
  <img src="img.shields.io/badge/Node.js-Express-green?logo=nodedotjs" alt="Node"/>
  <img src="https://img.shields.io/badge/Python-FastAPI-00599C?logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/DeepEval-4.1+-orange" alt="DeepEval"/>
</p>

<p>
  <a href="#-what-is-this">📖 About</a> &nbsp;•&nbsp;
  <a href="#-tech-stack">⚡ Tech Stack</a> &nbsp;•&nbsp;
  <a href="#-quick-start">🚀 Quick Start</a> &nbsp;•&nbsp;
  <a href="#-architecture">🧠 Architecture</a> &nbsp;•&nbsp;
  <a href="#-features">✨ Features</a> &nbsp;•&nbsp;
  <a href="#-metrics-supported">🎯 Metrics</a> &nbsp;•&nbsp;
  <a href="#-why-i-built-this">💡 Why I Built This</a> &nbsp;•&nbsp;
  <a href="#-design-decisions">🧠 Design Decisions</a>
</p>

</div>

---

## 📖 What is this?

**EvalStudio** is a production-style full-stack application for evaluating LLM and RAG system outputs using real, industry-standard metrics from [DeepEval](https://github.com/confident-ai/deepeval).

It combines:

- 🎨 **React + Vite** frontend for interactive single & batch evaluations
- ⚙️ **Node.js + Express + TypeScript** backend API gateway
- 🐍 **FastAPI + Python** sidecar that executes actual DeepEval metrics against Groq / OpenAI models

Upload Excel datasets, run metrics like **faithfulness**, **contextual recall**, **PII leakage**, **bias**, and more — then generate downloadable **HTML** or **Excel** reports.

---

## ⚡ Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | React 18, TypeScript, Vite, Axios | Fast HMR, type-safe API client, modern SPA |
| **Backend** | Node.js, Express.js, TypeScript, Multer, ExcelJS | Lightweight gateway, file uploads, report streaming |
| **AI / Evaluation** | Python, FastAPI, DeepEval, Groq / OpenAI | Python-native metrics wrapped in a callable HTTP API |
| **Data** | Excel (.xlsx/.xls), batch processing | Real-world dataset-driven evaluation workflows |

---

## 🚀 Quick Start

```bash
# 1. Install JS dependencies (frontend + backend)
npm run setup:workspaces

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Configure environment variables
#    - Root .env         → PORT, VITE_API_URL
#    - llm-eval-providers/.env → GROQ_API_KEY, EVAL_MODEL, IDK_HANDLING

# 4. Start all services (each in a new terminal)

# Terminal 1 — DeepEval Service (port 8000)
cd llm-eval-providers
python deepeval_server.py

# Terminal 2 — Backend API (Node.js + Express, port 3002)
cd backend
npm run dev

# Terminal 3 — Frontend (Vite dev server, port 5174/5175)
cd frontend
npm run dev
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    EvalStudio Architecture                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐      HTTP       ┌─────────────────────┐  │
│  │   Frontend   │ ──────────────▶ │   Backend (Node.js) │  │
│  │ React + Vite │                │  Express + TS       │  │
│  │   Port 5174  │ ◀────────────── │  Port 3002          │  │
│  └──────────────┘                └──────────┬──────────┘  │
│                                              │ HTTP        │
│                                              ▼             │
│                                   ┌─────────────────────┐  │
│                                   │  DeepEval Service   │  │
│                                   │  FastAPI + Python   │  │
│                                   │  Port 8000          │  │
│                                   └──────────┬──────────┘  │
│                                              │              │
│                              ┌───────────────┼──────────┐  │
│                              ▼               ▼          ▼  │
│                       ┌──────────┐  ┌──────────┐  ┌─────┐│
│                       │  Groq    │  │ OpenAI   │  │ ... ││
│                       │  Models  │  │  Models  │  │     ││
│                       └──────────┘  └──────────┘  └─────┘│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Request Flow — Single Evaluation
1. User fills the evaluation form in the UI
2. Frontend validates required fields per metric
3. Request hits Express `POST /api/eval-only`
4. Backend validates again, then forwards to Python FastAPI `POST /eval`
5. FastAPI selects Groq/OpenAI model via `EVAL_MODEL`, builds DeepEval `LLMTestCase`
6. Requested metric(s) run via `metric.measure(test_case)`
7. Score, verdict, and explanation flow back up to the UI

### Request Flow — Batch Evaluation
1. **Upload** — Excel file sent to `POST /api/batch/upload-excel`
2. **Preview** — Parsed sheets/rows shown in UI
3. **Evaluate** — Each row evaluated independently via `POST /api/batch/evaluate`
4. **Report** — Download HTML or Excel report via `POST /api/batch/generate-report`

---

## ✨ Features

- 🎯 **9 Evaluation Metrics** — Faithfulness, Answer Relevancy, Contextual Precision/Recall, PII Leakage, Bias, Hallucination, RAGAS, Custom G-Eval
- 📁 **Batch Evaluation** — Upload Excel datasets, evaluate thousands of rows, generate reports
- 🧩 **Custom Metrics** — Define your own LLM-as-judge criteria via G-Eval
- 💬 **Multi-Turn Evaluation** — Conversation completeness scoring across chat history
- ✨ **Golden Dataset Generation** — Synthesize test cases from source context using DeepEval
- 📊 **Rich Reports** — Downloadable HTML (with charts) and Excel (multi-sheet) reports
- ⚙️ **Provider Agnostic** — Switch between Groq and OpenAI via `.env` only
- 🔧 **Configurable Thresholds** — Tune verdict bands without touching code
- 📝 **Observability** — Hourly rotating logs, token usage tracking, cost estimation

---

## 📊 Metrics Supported

| Metric | What it measures | Direction | Required Fields |
|--------|------------------|-----------|-----------------|
| **Faithfulness** | Output grounded in provided context | Higher = better | output, context |
| **Answer Relevancy** | Output addresses the user query | Higher = better | output, query |
| **Contextual Precision** | Retrieved context is relevant to query | Higher = better | query, context, expected_output |
| **Contextual Recall** | Context contains all info for expected answer | Higher = better | context, expected_output |
| **PII Leakage** | Sensitive data exposed in output | Lower = better | output, query |
| **Bias** | Demographic / social bias in output | Lower = better | output, query |
| **Hallucination** | Unsupported claims vs. context | Lower = better | query, context, output |
| **RAGAS** | Composite: Faithfulness + Precision + Recall | Higher = better | query, context, output, expected_output |
| **Custom G-Eval** | User-defined LLM-as-judge criteria | Configurable | output (required), others optional |

---

## 🧪 DeepEval Sidecar Details

- Provider selection driven by `EVAL_MODEL` env var (`llama-*`, `mixtral-*` → **Groq**; `gpt-*` → **OpenAI**)
- Configurable verdict thresholds via `.env` (no code changes needed)
- Faithfulness supports **IDK handling** (`yes` / `no` / `count`) for ambiguous claims
- Hourly log rotation with configurable retention
- Token usage tracking + rough cost estimation for Groq calls

---

## 🗃️ Project Structure

```
.
├── backend/
│   └── src/
│       ├── index.ts                 # App bootstrap, /health, error handlers
│       ├── config/env.ts            # Reads PORT, API keys, DEEPEVAL_URL
│       ├── routes/evalRoutes.ts     # /api/eval-only, /api/batch/*
│       └── services/
│           ├── evalClient.ts        # Proxies to DeepEval FastAPI service
│           ├── excelService.ts      # Parses uploaded Excel files
│           └── reportService.ts     # Generates HTML / Excel reports
├── frontend/
│   └── src/
│       ├── App.tsx                  # Tab switcher + feature flags
│       ├── pages/
│       │   ├── LLMEvalPage.tsx      # Single evaluation UI
│       │   ├── BatchEvalPage.tsx    # Excel upload + batch evaluation
│       │   ├── MultiTurnEvalPage.tsx
│       │   ├── GoldenDatasetPage.tsx
│       │   └── CustomMetricsPage.tsx
│       └── components/
│           ├── LLMEval/
│           ├── BatchEval/
│           └── MultiTurnEval/
└── llm-eval-providers/
    ├── deepeval_server.py           # FastAPI app + all DeepEval metrics
    └── .env                         # Model, API keys, thresholds
```

---

## 💡 Why I Built This

I wanted to go beyond tutorials and build something that **actually matters** in the AI engineering space:

- **LLM evaluation is a critical skill** — every company deploying RAG or agents needs it
- **Production patterns over theory** — API gateways, batch processing, Excel integration, reporting
- **Full-stack AI orchestration** — bridging Node.js backend with Python ML services
- **Proof of execution** — this project demonstrates I can ship end-to-end systems, not just write scripts

---

## 🧠 Design Decisions

### Architecture
- **Three-tier separation**: UI → API Gateway → Evaluation Engine keeps each layer independently deployable and testable
- **Node.js + Express gateway**: Lightweight, unopinionated, ideal for request validation, routing, and proxying to downstream services
- **Python sidecar**: DeepEval is Python-native; wrapping it in FastAPI lets the Node.js backend consume evaluation metrics over HTTP without spawning subprocesses or rewriting Python logic in JS
- **Batch processing**: Excel upload → Parse → Validate → Evaluate → Report pipeline with per-row error isolation; one bad row doesn’t abort the batch

### API Design
- RESTful routes with clear contracts:
  - `POST /api/eval-only` — single or multi-metric evaluation
  - `POST /api/batch/upload-excel` — Excel parsing
  - `POST /api/batch/evaluate` — batch evaluation
  - `POST /api/batch/generate-report` — HTML/Excel report generation
- **Feature flags** toggled server-side (`ENABLE_SINGLE_TURN`, `ENABLE_BATCH_EVAL`, etc.) — frontend adapts dynamically without redeployment
- **Dual-layer validation**: client-side (React) + server-side (Express) before forwarding to Python

### LLM Engineering
- **Provider-agnostic**: Groq vs OpenAI selected via `EVAL_MODEL` env var, not code changes
- **Custom GroqModel** wrapper implementing `DeepEvalBaseLLM` with token usage tracking and cost estimation
- **Structured output handling** with schema repair for weaker models that invent field names
- **Configurable verdict thresholds** via `.env` — tune metric bands without touching code
- **IDK handling** in faithfulness metric for ambiguous claims (`yes` / `no` / `count`)

### Frontend Engineering
- React 18 with TypeScript and Vite for fast HMR and type-safe API contracts
- Axios-based API client with centralized error handling
- Tab-based SPA routing with **feature-flag-driven visibility**
- Client-side Excel parsing and file upload handling
- CSS-based theming for consistent UI across pages

### Reliability & Observability
- Hourly rotating logs in Python sidecar with configurable retention
- **Per-row error capture** in batch jobs — failures are isolated and reported, not fatal
- **Fallback validation** in faithfulness when DeepEval extracts no claims from the output
- CORS enabled for cross-origin API calls
- Graceful degradation when backend is unreachable

---

## 📌 Key Takeaways

- ✅ Building a real full-stack AI application with proper separation of concerns
- ✅ Wrapping Python ML libraries (DeepEval) in a FastAPI service
- ✅ Consuming Python services from Node.js via HTTP
- ✅ Excel parsing, batch processing, and report generation
- ✅ LLM provider abstraction (Groq vs OpenAI)
- ✅ Environment-based configuration and feature flags
- ✅ Logging, error handling, and graceful degradation

---

<div align="center">

⭐ **Star this repo if you find it useful!** ⭐

Built with ❤️ for learning LLM evaluation and full-stack AI engineering.

</div>
