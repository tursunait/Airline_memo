AI Compliance Copilot — Ingestion & Knowledge Pipeline

Overview
- Crawls regulatory websites, discovers PDFs/CSVs, filters by compliance keywords.
- Downloads files with SHA256 dedup, saves metadata as JSONL.
- Extracts content (PDF/CSV), redacts PII, and normalizes into atomic obligations.
- Builds a knowledge base: NetworkX graph + local vector index (TF‑IDF fallback, FAISS optional).
- Exposes query functions and a CLI, with human‑in‑the‑loop review and full citations.

Quick Start
1) Create a virtualenv and install requirements:
   - python -m venv .venv && source .venv/bin/activate
   - pip install -r requirements.txt

2) Configure sources in `config/sources.yaml`.

3) Run the pipeline:
   - python bin/run_pipeline.py --config config/sources.yaml

4) Query obligations:
   - python -c "from compliance_copilot.query import query_obligations; print(query_obligations('List suspicious activity reporting obligations under FinCEN.', top_k=5))"

Data Locations
- Raw downloads: `data/raw/`
- Metadata JSONL: `data/meta/metadata.jsonl`
- Processed obligations: `data/processed/obligations.jsonl`
- Vector index: `data/index/vector/`
- Graph index: `data/index/graph.gpickle`
- Audit log: `logs/ingestion_audit.jsonl`

Notes
- PDF text uses pdfplumber (falls back to PyPDF2 if unavailable).
- Vector search defaults to scikit‑learn TF‑IDF + cosine similarity; attempts FAISS if installed.
- PII redaction covers emails, phone numbers, SSNs, and credit cards via regex.
- The crawler respects a simple keyword filter and domain→institution mapping heuristics.
- Network access must be available for crawling/downloading; otherwise, run on local files in `data/raw/`.

# Airline_memo
