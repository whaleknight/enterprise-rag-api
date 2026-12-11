# Enterprise RAG API

Production-oriented Retrieval-Augmented Generation (RAG) service built with FastAPI and Python for querying internal technical documentation with cited answers.

## Tech Stack
- **API Framework:** FastAPI, Uvicorn, Pydantic
- **Vector Store:** Qdrant / pgvector (Planned)
- **LLM Orchestration:** Python + Structured JSON Outputs (Planned)

## Quick Start
```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
pip install -r requirements.txt
uvicorn main:app --reload
```
