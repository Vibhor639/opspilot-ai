
# 🚀 OpsPilot AI

### An AI-powered cloud infrastructure intelligence platform for cost optimization, asset discovery, utilization analysis, and intelligent infrastructure investigations.

OpsPilot AI is an intelligent infrastructure operations platform designed to help engineering and DevOps teams understand their cloud infrastructure, identify cost inefficiencies, investigate operational issues, and make data-driven decisions through AI-powered analysis.

It combines **AI agents, Retrieval-Augmented Generation (RAG), cloud asset intelligence, cost analysis, utilization monitoring, and human approval workflows** into a unified platform.

---

## 🌐 Live Demo

| Component | Link |
|---|---|
| Frontend | https://opspilot-ai-vercel-qs95zhe61-vibhor639.vercel.app |
| Backend API | https://opspilot-ai-8m6x.onrender.com |
| API Health | https://opspilot-ai-8m6x.onrender.com/health |
| API Documentation | https://opspilot-ai-8m6x.onrender.com/docs |

> **Note:** The live deployment currently operates using synthetic/demo infrastructure data. Cloud integrations and AI execution capabilities are intentionally restricted to demonstrate the platform safely.

---

## 📸 Screenshots

### Dashboard

The dashboard provides a centralized overview of infrastructure assets, operational health, utilization, cost, and system activity.

![Dashboard](screenshots/dashboard.png)

### AI Investigations

Investigate infrastructure-related questions using an AI-driven workflow that analyzes assets, utilization, costs, and operational context.

![AI Investigations](screenshots/investigations.png)

### Cost Intelligence

Identify cost inefficiencies, potential savings opportunities, and optimization recommendations.

![Cost Intelligence](screenshots/cost-intelligence.png)

---

# ✨ Features

## 📊 Infrastructure Dashboard

A unified dashboard providing visibility into infrastructure operations.

- Infrastructure asset overview
- Cloud resource inventory
- Operational metrics
- Infrastructure health indicators
- Cost and utilization insights
- System activity overview

---

## 🤖 AI Infrastructure Investigations

OpsPilot AI allows users to investigate infrastructure-related questions through an AI-powered investigation workflow.

Users can ask questions such as:

- Which infrastructure resources are underutilized?
- Where can cloud costs be reduced?
- Which resources may require attention?
- What infrastructure optimization opportunities exist?
- What are the potential causes of operational inefficiencies?

The investigation workflow analyzes available infrastructure information and generates structured findings and recommendations.

### Investigation Capabilities

- Natural-language investigation queries
- Multi-step AI reasoning workflow
- Infrastructure context analysis
- Cost and utilization analysis
- Recommendation generation
- Agent execution traces
- Investigation results and findings

---

## 💰 Cost Intelligence

The Cost Intelligence module analyzes infrastructure costs and identifies potential optimization opportunities.

### Capabilities

- Infrastructure cost analysis
- Cost distribution insights
- Identification of inefficient resources
- Potential savings recommendations
- Cost optimization opportunities
- Resource-level cost context

The goal is to help engineering teams understand where infrastructure spending can be optimized without compromising operational requirements.

---

## ⚙️ Infrastructure Intelligence

OpsPilot AI provides infrastructure-level intelligence through asset inventory and utilization analysis.

### Capabilities

- Cloud asset discovery architecture
- Infrastructure inventory
- Asset metadata analysis
- Utilization analysis
- Resource health insights
- Infrastructure recommendations

The platform is designed to support cloud infrastructure environments and can be extended to integrate with cloud providers and enterprise asset management systems.

---

## 🧠 AI Agent Architecture

OpsPilot AI uses a structured AI investigation workflow rather than relying on a single LLM response.

The architecture separates investigation into specialized stages:

1. **Investigation Intake** — Understand the user's question and identify the investigation objective.
2. **Context Retrieval** — Retrieve relevant infrastructure information and contextual knowledge.
3. **Infrastructure Analysis** — Analyze assets, utilization, cost, and operational context.
4. **Reasoning** — Evaluate potential findings and optimization opportunities.
5. **Recommendation Generation** — Generate actionable recommendations.
6. **Human Review** — Present recommendations for review and approval.

This modular architecture allows investigation workflows to be extended with additional agents, tools, and integrations.

---

## 🔎 Retrieval-Augmented Generation (RAG)

OpsPilot AI incorporates a knowledge retrieval architecture to provide infrastructure investigations with contextual information.

### Components

- Document ingestion
- Text processing
- Embedding generation
- Vector storage
- Semantic retrieval
- Context-aware investigation

### Technology

- Qdrant
- Embedding models
- LangChain
- Retrieval pipelines

The RAG architecture is designed to enable infrastructure investigations to use relevant knowledge rather than relying exclusively on general model knowledge.

---

## 🔗 MCP Integration

OpsPilot AI incorporates the Model Context Protocol (MCP) architecture to support modular integrations between AI agents and external tools.

MCP enables the platform to be extended with additional infrastructure tools, data sources, and operational capabilities.

---

## 🛡️ Human-in-the-Loop Safety

Infrastructure operations can have significant operational and financial consequences.

OpsPilot AI therefore incorporates a human approval-oriented architecture.

### Safety Principles

- Recommendations are separated from execution.
- Human review is required for approval workflows.
- Infrastructure changes are not automatically executed.
- The current demo environment operates in a safe, read-only mode.
- Execution capabilities are intentionally disabled.

This approach demonstrates how AI-powered infrastructure automation can incorporate governance and safety controls.

---

# 🏗️ Architecture

```mermaid
flowchart TD

    A[User] --> B[React Frontend]

    B --> C[FastAPI Backend]

    C --> D[API Layer]

    D --> E[AI Investigation Workflow]

    E --> F[LangGraph Orchestration]

    F --> G[Infrastructure Analysis]

    F --> H[Cost Intelligence]

    F --> I[Utilization Analysis]

    F --> J[RAG Knowledge Retrieval]

    J --> K[Qdrant Vector Database]

    G --> L[Infrastructure Asset Inventory]

    H --> L

    I --> L

    E --> M[Recommendation Engine]

    M --> N[Human Approval Workflow]

    N --> O[Read-Only Demo Environment]
```

---

# 🧰 Tech Stack

## Frontend

- React
- TypeScript
- Vite
- Modern responsive UI

## Backend

- Python
- FastAPI
- Pydantic
- REST APIs

## AI & Agent Systems

- LangGraph
- LangChain
- AI agent workflows
- Deterministic reasoning fallback
- Retrieval-Augmented Generation (RAG)

## Vector Database

- Qdrant

## Infrastructure & Cloud

- AWS architecture support
- Cloud infrastructure discovery concepts
- AWS Lambda architecture
- GCP Cloud Functions architecture
- Cloud asset inventory
- Infrastructure monitoring concepts

## Testing

- Pytest
- Automated backend tests
- API testing
- Frontend TypeScript validation
- Production build verification

## Deployment

- Render — Backend
- Vercel — Frontend
- GitHub — Source control

---

# 🔄 Investigation Workflow

```mermaid
flowchart TD

    A[User submits investigation] --> B[Query Processing]

    B --> C[Investigation Planning]

    C --> D[Context Retrieval]

    D --> E[Infrastructure Analysis]

    E --> F[Cost Analysis]

    F --> G[Utilization Analysis]

    G --> H[AI Reasoning]

    H --> I[Generate Findings]

    I --> J[Generate Recommendations]

    J --> K[Human Review]

    K --> L[Final Investigation Report]
```

---

# 🔐 Security & Safety

OpsPilot AI follows a safety-first approach for AI-assisted infrastructure operations.

- Read-only infrastructure analysis
- No automatic infrastructure modifications
- Human approval architecture
- Restricted execution capabilities
- Demo infrastructure data
- Separation between recommendations and actions

The deployed demonstration is designed to showcase AI infrastructure intelligence without performing potentially destructive cloud operations.

---

# 🧪 Testing

The backend currently includes automated tests covering core application functionality and API behavior.

### Backend

```bash
pytest
```

**Current test status:**

- ✅ 44 tests passing

### Frontend

```bash
npm run build
```

The production build includes TypeScript validation and Vite compilation.

---

# 🚀 Getting Started

## Prerequisites

- Python 3.11+
- Node.js
- npm
- Git

---

## 1. Clone the Repository

```bash
git clone https://github.com/Vibhor639/opspilot-ai.git

cd opspilot-ai
```

---

# 🐍 Backend Setup

## Create a Virtual Environment

```bash
python3 -m venv .venv
```

Activate it:

### macOS / Linux

```bash
source .venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Environment

Create a `.env` file in the project root.

Example configuration:

```env
CLOUD_MODE=demo

QDRANT_PATH=./qdrant_data

EMBEDDING_MODEL=BAAI/bge-small-en-v1.5

AGENT_REASONING_MODE=deterministic
```

---

## Start the Backend

```bash
uvicorn app.main:app --reload --port 8000
```

Backend:

```text
http://localhost:8000
```

API Documentation:

```text
http://localhost:8000/docs
```

---

# 💻 Frontend Setup

Open a new terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a `.env.local` file:

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

Start the frontend:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

# 📁 Project Structure

```text
opspilot-ai/
│
├── app/
│   ├── api/
│   ├── agents/
│   ├── services/
│   ├── core/
│   ├── models/
│   └── main.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── public/
│   └── package.json
│
├── tests/
│
├── screenshots/
│   ├── dashboard.png
│   ├── investigations.png
│   └── cost-intelligence.png
│
├── requirements.txt
├── README.md
└── .env.example
```

---

# 🎯 Project Goals

OpsPilot AI explores how AI can improve infrastructure operations by combining:

- AI-assisted infrastructure analysis
- Intelligent cloud cost optimization
- Infrastructure asset visibility
- Utilization intelligence
- Retrieval-Augmented Generation
- Agent-based investigation workflows
- Human-in-the-loop operational governance

The long-term vision is to build an intelligent infrastructure operations platform that helps engineering teams make better infrastructure decisions through automation, contextual intelligence, and explainable recommendations.

---

# 👨‍💻 Author

**Vibhor Tyagi**

Software Engineer | AI & Cloud | Backend Development | Infrastructure Automation

GitHub: [@Vibhor639](https://github.com/Vibhor639)

---

⭐ If you find this project interesting, feel free to explore the repository and connect!
