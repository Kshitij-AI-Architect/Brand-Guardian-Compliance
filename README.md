# Brand Guardian - AI-Powered Video Compliance Auditing System

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-green.svg)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Latest-orange.svg)](https://github.com/langchain-ai/langgraph)
[![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4.svg)](https://azure.microsoft.com/)

## 🎯 Overview

Brand Guardian is an intelligent video compliance auditing system that automatically analyzes YouTube videos to detect violations of brand guidelines and regulatory requirements (FTC disclosures, misleading claims, etc.). Built with a production-first mindset, it demonstrates that **AI is the helper, engineering is the centerpiece**.

### Key Features

- 🎥 **Automated Video Processing**: Downloads and analyzes YouTube videos using Azure Video Indexer
- 📝 **Multimodal Analysis**: Extracts speech transcripts, on-screen text (OCR), and video metadata
- 🔍 **RAG-Powered Compliance**: Semantic search through compliance documents using Azure AI Search
- 🤖 **AI-Driven Auditing**: GPT-4 powered analysis with structured violation detection
- 🚀 **Production-Ready API**: FastAPI with automatic OpenAPI documentation
- 📊 **Full Observability**: Azure Application Insights integration for telemetry
- 🔄 **State Machine Orchestration**: LangGraph-based workflow for maintainable business logic

## 🏗️ Architecture

```
┌─────────────────┐
│  YouTube Video  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│              VIDEO INGESTION PIPELINE                    │
│  ┌──────────────┐    ┌─────────────────────────────┐   │
│  │   yt-dlp     │───▶│  Azure Video Indexer API    │   │
│  │  Downloader  │    │  (Speech-to-Text + OCR)     │   │
│  └──────────────┘    └─────────────────────────────┘   │
└─────────────────────────────┬───────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│           LANGGRAPH WORKFLOW ORCHESTRATION               │
│                                                          │
│  ┌──────────────┐         ┌──────────────────────┐     │
│  │   INDEXER    │────────▶│      AUDITOR         │     │
│  │    NODE      │         │       NODE           │     │
│  │              │         │                      │     │
│  │ • Extract    │         │ • RAG Retrieval      │     │
│  │   Transcript │         │ • GPT-4 Analysis     │     │
│  │ • Extract    │         │ • Violation          │     │
│  │   OCR Text   │         │   Detection          │     │
│  └──────────────┘         └──────────────────────┘     │
└─────────────────────────────┬───────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│              KNOWLEDGE BASE (RAG)                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │         Azure AI Search (Vector Store)           │  │
│  │  • FTC Guidelines                                │  │
│  │  • Brand Compliance Rules                        │  │
│  │  • Semantic Search with Embeddings               │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────┐
│                    API LAYER                             │
│  ┌──────────────────────────────────────────────────┐  │
│  │              FastAPI Server                      │  │
│  │  • POST /audit - Trigger compliance audit        │  │
│  │  • GET /health - Health check                    │  │
│  │  • Auto-generated OpenAPI docs                   │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 🛠️ Technology Stack

### Core Framework
- **LangGraph**: State machine orchestration for workflow management
- **FastAPI**: Modern async web framework for API layer
- **Pydantic**: Runtime type validation and data modeling

### Azure Cloud Services
- **Azure Video Indexer**: Video processing, transcription, and OCR
- **Azure OpenAI**: GPT-4 for reasoning, text-embedding-3-small for embeddings
- **Azure AI Search**: Vector database for semantic search
- **Azure Application Insights**: Telemetry and monitoring

### Python Libraries
- `langchain` & `langchain-community`: RAG components
- `yt-dlp`: YouTube video downloading
- `uvicorn`: ASGI server
- `python-dotenv`: Environment variable management

## 📋 Prerequisites

- Python 3.11 or higher
- Azure subscription with the following services:
  - Azure Video Indexer account
  - Azure OpenAI Service (with GPT-4 and text-embedding-3-small deployments)
  - Azure AI Search instance
  - Azure Application Insights (optional, for telemetry)
- UV package manager (recommended) or pip

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Kshitij-AI-Architect/Brand-Guardian-Compliance.git
cd Brand-Guardian-Compliance
```

### 2. Install UV Package Manager (Recommended)

```bash
# Windows (PowerShell)
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 3. Install Dependencies

```bash
# Using UV (recommended)
uv sync

# Or using pip
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```bash
# Azure Video Indexer
AZURE_VI_ACCOUNT_ID=your_video_indexer_account_id
AZURE_VI_LOCATION=your_location  # e.g., eastus
AZURE_SUBSCRIPTION_ID=your_azure_subscription_id
AZURE_RESOURCE_GROUP=your_resource_group
AZURE_VI_NAME=your_video_indexer_name

# Azure OpenAI
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_KEY=your_openai_api_key
AZURE_OPENAI_API_VERSION=2024-02-01
AZURE_OPENAI_CHAT_DEPLOYMENT=gpt-4  # Your GPT-4 deployment name
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-3-small

# Azure AI Search
AZURE_SEARCH_ENDPOINT=https://your-search-service.search.windows.net
AZURE_SEARCH_API_KEY=your_search_api_key
AZURE_SEARCH_INDEX_NAME=compliance-knowledge-base

# Azure Application Insights (Optional)
APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=your_key;...
```

## 📚 Setup Knowledge Base

Before running audits, you need to index your compliance documents:

### 1. Add Compliance Documents

Place your PDF compliance documents in `backend/data/`:

```bash
backend/data/
├── 1001a-influencer-guide-508_1.pdf
├── youtube-ad-specs.pdf
└── your-brand-guidelines.pdf
```

### 2. Run the Indexing Script

```bash
# Using UV
uv run python backend/scripts/index_documents.py

# Or using Python directly
python backend/scripts/index_documents.py
```

This will:
- Load all PDFs from `backend/data/`
- Chunk documents into 1000-character segments
- Generate embeddings using Azure OpenAI
- Upload vectors to Azure AI Search

## 🎮 Usage

### Option 1: CLI Mode (Quick Test)

```bash
# Using UV
uv run python main.py

# Or using Python directly
python main.py
```

Edit `main.py` to change the video URL:

```python
initial_inputs = {
    "video_url": "https://youtu.be/YOUR_VIDEO_ID",
    "video_id": f"vid_{session_id[:8]}",
    "compliance_results": [],
    "errors": []
}
```

### Option 2: API Server (Production)

```bash
# Start the FastAPI server
uv run uvicorn backend.src.api.server:app --reload --host 0.0.0.0 --port 8000
```

Access the API:
- **Interactive Docs**: http://localhost:8000/docs
- **Health Check**: http://localhost:8000/health
- **Audit Endpoint**: POST http://localhost:8000/audit

#### Example API Request

```bash
curl -X POST "http://localhost:8000/audit" \
  -H "Content-Type: application/json" \
  -d '{
    "video_url": "https://youtu.be/dT7S75eYhcQ"
  }'
```

#### Example API Response

```json
{
  "session_id": "ce6c43bb-c71a-4f16-a377-8b493502fee2",
  "video_id": "vid_ce6c43bb",
  "status": "FAIL",
  "final_report": "Video contains 2 critical compliance violations...",
  "compliance_results": [
    {
      "category": "FTC Disclosure",
      "severity": "CRITICAL",
      "description": "Missing #ad disclosure in sponsored content at 00:32"
    },
    {
      "category": "Misleading Claims",
      "severity": "CRITICAL",
      "description": "Absolute guarantee statement detected without substantiation"
    }
  ]
}
```

## 📁 Project Structure

```
ComplianceQAPipeline/
├── backend/
│   ├── data/                      # Compliance PDFs for knowledge base
│   ├── scripts/
│   │   └── index_documents.py     # Knowledge base indexing script
│   └── src/
│       ├── api/
│       │   ├── server.py          # FastAPI application
│       │   └── telemetry.py       # Azure Application Insights setup
│       ├── graph/
│       │   ├── workflow.py        # LangGraph DAG definition
│       │   ├── nodes.py           # Indexer and Auditor nodes
│       │   └── state.py           # State schema (TypedDict)
│       └── services/
│           └── video_indexer.py   # Azure Video Indexer client
├── azure_functions/               # Azure Functions deployment (optional)
├── main.py                        # CLI entry point
├── pyproject.toml                 # UV project configuration
├── uv.lock                        # Dependency lock file
├── .env                           # Environment variables (create this)
└── README.md                      # This file
```

## 🔧 Key Engineering Decisions

### 1. State-Driven Architecture
Using LangGraph's `StateGraph` ensures:
- Predictable execution flow
- Easy debugging (inspect state at any node)
- Testable business logic

### 2. Separation of Concerns
- **Services Layer**: Handles external API interactions
- **Graph Layer**: Contains business logic and workflow
- **API Layer**: Manages HTTP concerns and validation

### 3. Type Safety
- Pydantic models for API validation
- TypedDict for graph state
- Runtime type checking catches bugs early

### 4. Observability
- Structured logging throughout
- Azure Application Insights integration
- Request tracing from API → Video Processing → AI Inference

### 5. Scalability
- Stateless design enables horizontal scaling
- Async processing support (FastAPI + async/await)
- Vector store acts as knowledge cache

## 🧪 Testing

```bash
# Run the CLI test
uv run python main.py

# Test the API health endpoint
curl http://localhost:8000/health

# Test the audit endpoint
curl -X POST "http://localhost:8000/audit" \
  -H "Content-Type: application/json" \
  -d '{"video_url": "https://youtu.be/dT7S75eYhcQ"}'
```

## 🚢 Deployment

### Docker Deployment

```bash
# Build the Docker image
docker build -t brand-guardian:latest -f backend/Dockerfile .

# Run the container
docker run -p 8000:8000 --env-file .env brand-guardian:latest
```

### Azure Functions (Serverless)

The `azure_functions/` directory contains the Azure Functions configuration for serverless deployment.

```bash
# Deploy to Azure Functions
func azure functionapp publish your-function-app-name
```

## 📊 Monitoring

Access Azure Application Insights to monitor:
- Request duration and throughput
- Error rates and exceptions
- Custom telemetry events
- Dependency tracking (Azure OpenAI, Video Indexer, AI Search)

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Azure Video Indexer for robust video processing
- LangChain and LangGraph for RAG and workflow orchestration
- FastAPI for the excellent web framework
- OpenAI for GPT-4 capabilities

## 📧 Contact

**Kshitij** - AI Architect  
GitHub: [@Kshitij-AI-Architect](https://github.com/Kshitij-AI-Architect)

---

**Built with ❤️ - Where AI is the helper, and engineering is the centerpiece.**
