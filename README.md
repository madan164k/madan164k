# Madan Lal

**AI Engineer: agentic systems, RAG and real-time voice AI**

I build LLM systems with explicit control flow, structure-preserving retrieval and measurable quality, shipped as containerized FastAPI services.

AI Intern at Grands Digital (Jun-Sep 2026) | BS Information Technology, University of Sindh (2024-2027) | Open to AI Engineer roles and select freelance work

[Portfolio](https://madan-portfolio-azure.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/madanlal-agenticai/) | [Email](mailto:madanlalmegh2@gmail.com)

---

## Featured systems

### 1. AI Voice Agent

[Repo](https://github.com/madan164k/AI-Voice-Agent) | [Demo](TODO: demo video or GIF link)

TODO: one sentence. What does the agent do, for whom, and over which channel (browser, phone, SIP)?

**Stack:** Python, FastAPI, TODO: STT, TODO: LLM, TODO: TTS, TODO: audio transport (WebSocket / WebRTC / SIP)

```mermaid
flowchart LR
  A["Caller audio"] --> B["TODO: VAD / endpointing"]
  B --> C["TODO: STT"]
  C --> D["TODO: LLM + tools"]
  D --> E["TODO: TTS"]
  E --> F["Audio out"]
```

| Metric | Value |
|---|---|
| End-to-end latency (end of user speech to first audio byte), p50 / p95 | TODO ms / TODO ms |
| STT word error rate on TODO test utterances | TODO % |
| Task success rate on TODO scripted scenarios | TODO % |
| Concurrent sessions on TODO hardware | TODO |

**Design decisions:** TODO: why this STT/LLM/TTS combination, how turn-taking and interruptions are handled, how tool-call arguments are validated.

**Limitations:** TODO: be specific (accents, noisy audio, latency spikes, cost per minute).

---

### 2. Website-ChatBot: crawler and RAG microservice

[Repo](https://github.com/madan164k/Website-ChatBot) | [Demo](TODO: live URL or GIF)

Crawls a website and answers questions grounded in its content, with citations.

**Stack:** FastAPI, Playwright (Chromium), Qdrant, Redis 7, MySQL 8.4, Docker Compose (4 containers)

```mermaid
flowchart LR
  subgraph Ingest
    A["Sitemap + robots.txt"] --> B["Playwright crawl (SPA wait)"]
    B --> C["HTML to markdown (tables preserved)"]
    C --> D["SHA-256 dedup"]
    D --> E["Chunk + embed"]
    E --> F[("Qdrant")]
  end
  subgraph Query
    Q["Question"] --> R{"Redis cache"}
    R -- hit --> X["Answer"]
    R -- miss --> G["Retrieve from Qdrant"]
    G --> H["LLM"]
    H --> X
  end
  I["Re-index"] -. invalidates .-> R
```

| Metric | Value |
|---|---|
| Pages crawled / minute at TODO concurrency | TODO |
| Retrieval quality (RAGAS context precision / recall, TODO queries) | TODO / TODO |
| Answer faithfulness (RAGAS) | TODO |
| Cache hit rate on TODO-query test set | TODO % |

**Engineering notes**
- Waits for SPA DOM presence (`wait_for_selector`) before extraction, so JS-rendered pages are not indexed empty.
- Respects XML sitemaps and robots.txt.
- Tabular structure is preserved as markdown instead of being flattened into prose.
- Redis answer cache is invalidated automatically on re-index, so stale answers are never served.

**Limitations and next steps**
- Exact-match cache only hits on identical questions; a semantic cache is the next step.
- SHA-256 dedup removes exact duplicates only, not near-duplicate boilerplate.
- TODO: SSRF protection for user-supplied URLs (private IP ranges, redirects). State "implemented" or list it here as planned.

---

### 3. Document-Q-A-Agent: table-aware document RAG

[Repo](https://github.com/madan164k/Document-Q-A-Agent) | [Demo](TODO: live URL or GIF)

Question answering over PDF, DOCX and CSV where tables stay intact and every answer carries page-level citations.

**Stack:** FastAPI, Qdrant, HuggingFace embeddings, ChatGroq, Streamlit

```mermaid
flowchart LR
  U["PDF / DOCX / CSV"] --> M["Page-annotated markdown"]
  M --> T["Tables isolated as single chunks"]
  T --> E["Embed (HuggingFace)"]
  E --> Q[("Qdrant")]
  Ask["Question"] --> Ret["Retrieve"]
  Q --> Ret
  Ret --> S1["SSE event 1: citations"]
  S1 --> S2["SSE stream: Groq tokens"]
```

| Metric | Value |
|---|---|
| Time to first token, p50 / p95 | TODO ms / TODO ms |
| Table-question accuracy vs. plain recursive chunking, TODO questions | TODO % vs. TODO % |
| Citation correctness (cited page contains the claim) | TODO % |

**Engineering notes**
- Pages are annotated (`<!-- page:N -->`), so citations resolve to exact pages.
- Tables are indexed as indivisible vector points; citation metadata is streamed first, then tokens.

**Limitations and next steps**
- TODO: how tables larger than the embedding model's max token length are handled (row-group splitting with repeated headers, or table-summary embeddings).

---

## Stack

| Area | Tools |
|---|---|
| LLM and agents | LangGraph, LangChain (LCEL), Pydantic structured outputs |
| Retrieval | Qdrant, HuggingFace embeddings, Redis caching |
| Backend | Python 3.11+, FastAPI, SSE streaming |
| Data | MySQL 8.4, SQLite, Redis |
| Infra | Docker, Docker Compose, Playwright |
| Frontend | Next.js, React |
| ML | scikit-learn (K-Means, PCA) |

## Experience

**AI Intern, Grands Digital** (Jun-Sep 2026, onsite)
- Built TODO: feature, with TODO: measurable result.
- Tuned RAG retrieval: TODO: change that moved TODO: metric from TODO to TODO.
- Automated TODO: workflow in Python, saving TODO: time/cost.

## Earlier work

- Customer behavioral clustering (K-Means, PCA): [repo](TODO: repo URL, delete this line if there is no repo)
