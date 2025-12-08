# Enterprise KB App

This is a minimal end-to-end example of an enterprise knowledge base app:

- FastAPI backend
- Neo4j graph for documents/pages/figures
- Postgres + pgvector for semantic search
- React frontend (file upload, graph view, chat)

## Backend

### Setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

Set environment variables (or use a .env loader if you prefer):

```bash
export NEO4J_URI=test
export NEO4J_USER=test
export NEO4J_PASS=test

export PG_HOST=test
export PG_PORT=5433
export PG_DB=test
export PG_USER=test
export PG_PASS=test

export EMBEDDING_URL=https://api.euron.one/api/v1/euri/embeddings
export ANSWER_URL=https://api.euron.one/api/v1/euri/chat/completions
export EURON_API_KEY=your_api_key_here
export EMBEDDING_MODEL=ai-ultra
export ANSWER_MODEL=ai-ultra-infer
export VECTOR_DIM=1024
```

Run the API:

```bash
uvicorn main:app --reload
```

The API will be on `http://localhost:8000`.

Key endpoints:

- `POST /upload_pdf` – upload a PDF, extract into Neo4j + pgvector.
- `GET /documents` – list known `doc_id`s.
- `GET /graph/{doc_id}` – simple graph JSON for React.
- `POST /ask` – RAG question; returns answer + figures + docs.

Static images (extracted from PDFs) are served under `/static/...`.

## Frontend

A minimal React app is included under `frontend/`.

```bash
cd frontend
npm install
npm start
```

python.exe -m uvicorn main:app --reload

npm run dev


step 1 : extract_raw_pdf.py --pdf_path 7m.pdf --output raw_7m.json --assets_dir ./uploads/7m/assets
step 2 : python build_rag_graph.py --raw_json raw_7m.json --enriched_json enriched_7m.json --neo4j_uri neo4j+s://e8452459.databases.neo4j.io --neo4j_user neo4j --neo4j_password Z84_fzAbecAayk_Bk3UMjXPsucpsphdM8kg8JqzMqf0
step 3 : python generate_ontology_config.py --raw_json raw_7m.json --doc_id 7m
step 4 : python build_ontology_layer.py --neo4j_uri neo4j+s://e8452459.databases.neo4j.io --neo4j_user neo4j --neo4j_password Z84_fzAbecAayk_Bk3UMjXPsucpsphdM8kg8JqzMqf0 --doc_id 7m --with_spec_items
step 5 : python index_chunks_pgvector.py --neo4j_uri neo4j+s://e8452459.databases.neo4j.io --neo4j_user neo4j --neo4j_password Z84_fzAbecAayk_Bk3UMjXPsucpsphdM8kg8JqzMqf0 --pg_host localhost --pg_port 5433 --pg_dbname postgres --pg_user postgres --pg_password 522771708@Sbi --doc_id 7m

