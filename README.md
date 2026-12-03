# Uendi RAG: knowledge system for a banking chatbot

RAG chatbot that answers questions about a Paraguayan digital bank from its official help center and cites the article it used. Built for the itti academy Generative AI program as a technical proposal to move **Uendi**, the chatbot of **Banco Ueno**, to a retrieval-augmented architecture.

![Uendi chat: answer with sources](frontend/image/captura_uendi2.png)

## The problem

Banking chatbots often have their knowledge baked into the model or into hand-written flows. Every new product, rate or condition means someone has to reconfigure the bot by hand.

This project keeps the knowledge outside the model:

1. **Scrapes** the official help center (`ayuda.ueno.com.py`).
2. **Indexes** the articles in a vector database.
3. **Answers** by injecting only the relevant fragments into the LLM prompt, with the source cited.

When the bank updates its documentation, you rerun the ingestion. No retraining.

## How it works

```mermaid
flowchart LR
    subgraph Ingestion["Ingestion (run once)"]
        H["ayuda.ueno.com.py<br/>561 articles"] --> S["Scraper<br/>BeautifulSoup"]
        S --> C["Chunker<br/>1,500 chars, 200 overlap"]
        C --> E["Embeddings<br/>sentence-transformers, local CPU"]
        E --> DB[("ChromaDB<br/>597 chunks")]
    end
    subgraph Query["Query (every request)"]
        U["User question"] --> Q["Query embedding"]
        Q --> R["Top 4 chunks<br/>cosine distance < 0.7"]
        DB --> R
        R --> X["build_context()<br/>numbered documents with URLs"]
        X --> L["Llama 3.1 8B on Groq"]
        L --> A["Answer + cited source"]
    end
```

The FastAPI scaffold in `backend/` adds input guardrails (length limits and prompt-injection patterns) before the LLM call; the Streamlit MVP does not use them yet.

Example:

```
User:  What is the virtual debit card?
Uendi: (answer in Spanish, grounded in the retrieved article)
       Source: ¿Qué es una tarjeta de débito virtual? - ayuda.ueno.com.py
```

More screenshots: [first message](frontend/image/captura_uendi1.png), [banking product question](frontend/image/capturauendi3.png).

## Numbers

| Metric | Value |
|---|---|
| Articles scraped | 561 |
| Chunks indexed | 597 |
| Embedding model | `paraphrase-multilingual-MiniLM-L12-v2` (384 dimensions, ~118 MB, CPU, Spanish support) |
| Chunk size / overlap | 1,500 / 200 characters (~375 / ~50 tokens) |
| Retrieval | top 4 chunks, cosine distance below 0.7 |
| Conversation memory | last 6 turns |

## Stack

| Piece | Technology | Cost |
|---|---|---|
| Embeddings | sentence-transformers, `paraphrase-multilingual-MiniLM-L12-v2` | $0, local CPU |
| Vector DB | ChromaDB, embedded | $0, in process |
| LLM | Groq API, `llama-3.1-8b-instant` | $0, free tier |
| Alternative LLM | Google AI Studio, Gemini 1.5 Flash | $0, free tier |
| MVP UI | Streamlit | |
| Production scaffold | FastAPI backend, Next.js 14 + Tailwind frontend | |
| Deployment | Docker + Docker Compose | |

## Repository layout

```
mvp/        Working MVP: ingest.py (scrape, chunk, embed, store), rag.py (RAGEngine), app.py (Streamlit UI)
backend/    FastAPI scaffold for production: ingestion/, retrieval/, generation/ (+ tests/)
frontend/   Next.js 14 scaffold: chat interface with source citations, admin panel
scripts/    Standalone utilities
data/       Generated locally, not in git (scraped articles and the ChromaDB index)
```

## Run it

You need Python 3.12 and a free [Groq](https://console.groq.com) API key.

```bash
git clone https://github.com/nicolasvargaszz/itti_academy.git
cd itti_academy
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r mvp/requirements.txt
cp .env.example .env            # add your GROQ_API_KEY
python mvp/ingest.py            # first time only, about 15 minutes
streamlit run mvp/app.py        # http://localhost:8501
```

With Docker, `docker compose up app` runs the ingestion automatically on first start if `data/chroma_db/` does not exist. To run it separately: `docker compose --profile ingest up ingest`, then `docker compose up app`.

## Tests

```bash
cd backend
pip install fastapi langchain-text-splitters==0.2.2 pytest
pytest -q
```

The tests cover the pure pieces of the pipeline: chunk size and citation metadata, the numbered context the LLM cites from, top-k reranking, and the guardrails that reject empty, oversized and prompt-injection queries. They run in CI without the embedding model or an API key.

## How it was built

Developed with Claude Code as a coding agent: it read the project spec from Google Drive through MCP, wrote the three-level scraper and the ingestion pipeline, monitored the ingestion of the help center in the background, fixed a `groq==0.9.0` + `httpx>=0.28` incompatibility, and verified the Streamlit app end to end. The full spec is in [`uendi.md`](uendi.md).

## Roadmap

- [x] Working MVP with Streamlit
- [x] Three-level scraper for `ayuda.ueno.com.py`
- [x] Full ingestion pipeline
- [x] RAG engine with ChromaDB + Groq
- [x] Docker deployment
- [ ] FastAPI backend with `/chat` and `/admin` endpoints
- [ ] Next.js 14 UI with the full design system
- [ ] Migration to Qdrant for production
- [ ] Semantic reranker (cross-encoder)
- [ ] Hybrid search (dense + BM25)
- [ ] Admin panel to re-ingest without restarting
