# IT Support Knowledge Assistant

A domain-specific RAG prototype for university IT support. It contains 30 original synthetic knowledge documents across five categories and five file formats (PDF, DOCX, TXT, CSV, Markdown).

## Features
- Multi-format document ingestion and metadata
- RecursiveCharacterTextSplitter (600 chunk size, 100 overlap)
- Sentence Transformers embeddings (`all-MiniLM-L6-v2`)
- Persistent Chroma vector store
- Dense, BM25, and RRF hybrid retrieval
- Configurable top-k and category filtering
- Evidence-labelled RAG response interface and citation metadata
- Basic input validation and prompt-injection pattern checks
- FastAPI endpoints: `/health`, `/ask`, `/sources`, `/upload`, `/metrics`
- Streamlit frontend
- 60-item evaluation set: 20 direct, 10 paraphrased, 10 multi-topic, 10 unanswerable, 10 security tests

## Setup
Python 3.10+ recommended.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## Build the index
From the project root:

```bash
python -c "from src.rag_pipeline import get_components; get_components(rebuild=True); print('Index built')"
```

## Run the API
Set strong `USER_TOKEN` and `ADMIN_TOKEN` environment variables. The example defaults are for local demonstration only.
To enable local answer generation, also set `LOAD_GENERATION_MODEL=true`. The API then lazily downloads
`Qwen/Qwen2.5-1.5B-Instruct` on the first ask request; this requires sufficient RAM/VRAM. If disabled,
the API returns retrieved evidence and source metadata without claiming a generated answer.

```bash
uvicorn api.main:app --reload
```

Health check: `http://127.0.0.1:8000/health`

Example ask:
```bash
curl -X POST http://127.0.0.1:8000/ask ^
  -H "Content-Type: application/json" ^
  -H "Authorization: Bearer change-this-user-token" ^
  -d "{\"question\":\"How can I reset my university password?\",\"top_k\":3}"
```

## Run the frontend
In a second terminal:
```bash
streamlit run frontend/app.py
```

## Evaluation
Run:
```bash
python evaluation/evaluate_retrieval.py
```
This script measures retrieval Hit@1, Hit@3, and MRR@3 on answerable evaluation items. It does not claim unrun answer-generation metrics. Record actual answer accuracy, abstention accuracy, citation validity, and latency separately after executing the full evaluation.

## Security limitations
This is an educational prototype, not a production security system. The API uses simple bearer tokens as a demonstration. Replace them with institution-managed authentication, enforce per-document RBAC before retrieval, use HTTPS, rotate secrets, validate uploads, scan files, limit request rates, and audit access before production deployment. The included prompt-injection patterns are not a complete defense.

## Dataset
All documents are original synthetic examples for coursework. They are not official university policies. Verify and adapt procedures before real deployment.
