# Intelligent AI-Powered Copilot for Academic Literature Analysis and Citation-Aware Knowledge Discovery

A full-stack, citation-aware academic research copilot built with **React, TypeScript, Tailwind CSS, FastAPI, PostgreSQL, Neo4j, ChromaDB, PyMuPDF, spaCy, Sentence Transformers, and LangChain**.

---

## Core Capabilities

- **Academic PDF Ingestion & NLP Pipeline:** PyMuPDF extraction, noise cleaning, scanned-PDF detection (with optional OCR hook), section-aware chunking, and spaCy entity extraction (titles, authors, topics, methodologies, algorithms, datasets, findings, limitations).
- **Semantic Vector Search:** `sentence-transformers/all-MiniLM-L6-v2` embeddings indexed in **ChromaDB** with cosine similarity, duplicate-free upserts, page/document provenance, and similar-paper discovery.
- **Knowledge Graph Construction:** **Neo4j** schema with 7 node types (`Paper`, `Author`, `Topic`, `Method`, `Dataset`, `Institution`, `Citation`), 7 relationship types, entity alias normalization, and strict document/page/excerpt evidence provenance.
- **Citation-Aware Hybrid RAG:** Query planning, hybrid ChromaDB + Knowledge Graph retrieval, section reranking, prompt-injection sanitization, LangChain LLM synthesis (with deterministic grounded fallback), and `[CIT-n]` citation validation.
- **Advanced Research Modules:** AI Research Copilot, Automated Literature Review Drafts, Research Gap Analysis (labeled as hypotheses), Cross-Domain Synthesis, Multi-Paper Comparison, Research Insights Dashboard, and Ethical & Veracity Checker.

---

## Project Structure

```text
main project/
├── Academic_AI_Copilot_Complete_Project_Report.docx
├── .env.example
├── .gitignore / .gitattributes
├── docker-compose.yml               # Local PostgreSQL + Neo4j dev services
├── docker-compose.prod.yml          # Full-stack production Compose with persistent volumes
├── scripts/                         # Backup scripts (backup.sh, backup.ps1)
├── docs/                            # Complete technical & user documentation
├── backend/                         # FastAPI, Alembic, AI/NLP, RAG, Graph, Tests
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── alembic/                     # Database migrations (0001, 0002)
│   ├── app/
│   │   ├── api/                     # Auth, Users, Documents, QA, Vectors, Graph, Advanced
│   │   ├── core/                    # Config, security (bcrypt + JWT), logging
│   │   ├── db/                      # PostgreSQL, Neo4j, ChromaDB clients
│   │   ├── models/                  # 8 SQLAlchemy ORM tables
│   │   ├── schemas/                 # Pydantic v2 contracts
│   │   └── services/                # PDF, NLP, Embeddings, Vector, Graph, RAG, Advanced
│   └── tests/                       # Automated pytest suite (15 tests)
└── frontend/                        # React + TypeScript + Vite + Tailwind CSS
    ├── Dockerfile
    ├── nginx.conf                   # Production SPA + API reverse proxy + HTTPS template
    └── src/
        ├── components/              # Layout shell, UI primitives, HealthStatusCard
        ├── context/                 # Auth & workspace state
        ├── data/                    # Phase 2 UI preview dataset
        └── pages/                   # All 12 application pages
```

---

## Quick Start (Local Development)

### 1. Environment Configuration
Copy `.env.example` to `.env` and fill in your database credentials, `JWT_SECRET_KEY`, and optional `OPENAI_API_KEY`.

### 2. Backend (Python 3.12)
```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
- Swagger API Docs: `http://127.0.0.1:8000/docs`
- Health Check: `http://127.0.0.1:8000/api/health`

### 3. Frontend (Node.js)
```powershell
cd frontend
npm install
npm run dev
```
- Web Application: `http://127.0.0.1:5173/`

### 4. Run Automated Tests
```powershell
cd backend
.\.venv\Scripts\pytest.exe -v
```

---

## Documentation Index

1. [Project Architecture](docs/01_architecture.md)
2. [Installation & Setup Guide](docs/02_installation_setup.md)
3. [Backend API Documentation](docs/03_backend_api.md)
4. [Database Documentation](docs/04_database.md)
5. [Knowledge Graph Documentation](docs/05_knowledge_graph.md)
6. [AI & RAG Workflow Documentation](docs/06_ai_rag_workflow.md)
7. [Testing & Evaluation Report](docs/07_testing_evaluation.md)
8. [User Manual](docs/08_user_manual.md)
9. [Deployment Guide](docs/09_deployment_guide.md)
10. [Known Limitations & Future Enhancements](docs/10_limitations_future_scope.md)
