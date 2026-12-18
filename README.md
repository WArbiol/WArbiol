# Walter Arbiol Melhado

**Applied AI & Backend Software Engineer** · Python, FastAPI, LangGraph, RAG & Data Pipelines  
EU Citizen (Spain) · English / Spanish / Portuguese · [LinkedIn](https://www.linkedin.com/in/walter-a-818656211/) · [Ask Gnosis](https://gnosischat.com) · [walterarbiol@gmail.com](mailto:walterarbiol@gmail.com)

---

Software engineer focused on production Python backends, data/telemetry pipelines, and agentic AI systems. Currently a Python Developer at **Delfos Energy** (working remotely in English with the Barcelona engineering team) building backend services, Dagster/PostgreSQL telemetry pipelines for multi-gigawatt renewable energy assets, and internal AI automation workflows.

Previously built Python/FastAPI credit disbursement services and state machines on GCP/AWS at **QI Tech** (regulated Brazilian fintech) and shipped TDD-backed Python/Django/GraphQL work at **Revelo**. B.Sc. in Aerospace Engineering from **ITA** and Professional Certificate in Agentic AI from **Johns Hopkins University** (GPA 4.33).

---

## Featured Production System

### [Ask Gnosis](https://gnosischat.com) · [Backend](https://github.com/WArbiol/Gnosis-Chat-Backend) · [Frontend](https://github.com/WArbiol/Gnosis-Chat-Front)

Multi-user, multilingual (**EN / ES / PT**) Agentic RAG platform running in production over **170+ books (~50k+ chunks)** with mandatory source citations (`[Book, p. X]`), SSE streaming, Supabase Auth/RLS, Stripe + RevenueCat billing, and cross-platform Flutter clients (Web, iOS, Android).

**Architecture (FastAPI + LangGraph on Google Cloud Run):**
`Orchestrator` → `Researcher` (parallel Qdrant dense vector search + boolean metadata filters + Vertex AI Cross-Encoder reranking with Round-Robin merge) → `Critique` (evidence check, up to 2 retrieval loops) → `Writer` (4-tier Gemini cascade over SSE).

**Production engineering notes:**
- **~70% token cost reduction:** separated model tiers by node role, running `Orchestrator` and `Critique` on `gemini-3.5-flash-lite` and reserving larger models for final synthesis.
- **Failover cut from ~11–18s to ~300ms:** production stack traces showed hidden exponential retries inside `google-genai`; disabling them via `HttpRetryOptions(attempts=1)` handed failover control back to a 4-tier Gemini cascade with an explicit 11s TTFT ceiling (typical TTFT ~2–6s) and mid-stream SSE reset recovery (`on_stream_reset`).
- **On-demand Policy Wiki (AI Safety with zero extra latency):** versioned Markdown policies cached in memory (`@lru_cache`) and triggered conditionally by the existing `Critique` node (semantic classification + deterministic keyword fallback), avoiding prompt dilution on normal queries while meeting App Store / Google Play compliance.
- **Retrieval & quality trade-offs:** A/B-tested per-subquery reranking + Round-Robin merge against global reranking (preserving secondary sub-question coverage), calibrated `thinking_level` (`LOW` vs `HIGH`/`MINIMAL`), resolved multilingual *Language Gravity* via explicit `response_language` routing, and evaluated/discarded GraphRAG for dense prose.
- **Test coverage:** 98+ automated Pytest tests covering graph routing, retrieval, policies, and API flows.

---

## Experience & Other Projects

- **Delfos Energy** *(Feb 2026 – Present)* · Python backend (PostgreSQL/SQLAlchemy), multi-datasource solar telemetry ingestion & validation orchestrated with **Dagster**, AI onboarding automation, and multi-session agentic coding harnesses (`Claude Code`, `herdr`).
- **Revelo** *(Aug 2025 – Feb 2026)* · Maintenance, TDD, Docker image optimization, and CI/CD improvements across international Python/Django/GraphQL/Pandas/SciPy repositories.
- **Embraer** *(Sep 2024 – Feb 2025)* · Embedded aerospace software support, legacy-to-Python automation scripts, and engineering KPI dashboards.
- **QI Tech** *(Sep 2022 – Dec 2023)* · Short-term credit volume forecasting, decoupled CCB disbursement state machines, and high-throughput FastAPI APIs on hybrid **GCP & AWS** with Pytest TDD.
- **[AgenticAI-Salary-Negotiator](https://github.com/WArbiol/AgenticAI-Salary-Negotiator)** · Multi-agent LangGraph workflow combining live market research (Tavily) and offer analysis to draft compensation negotiation strategies.

---

## Core Stack

| Area | Technologies |
| --- | --- |
| **Backend & Languages** | Python (FastAPI, Pydantic v2, SQLAlchemy, Pytest, Django), Go (base), Node.js, REST, GraphQL |
| **Applied AI & Agents** | LangGraph, Agentic RAG, Qdrant, Vertex AI Ranking API, MCP, Tool Calling, LLM Eval, SSE Streaming, Claude Code |
| **Data & Messaging** | PostgreSQL, Qdrant, MongoDB, MySQL, Dagster, Airflow, RabbitMQ, Pandas, SciPy |
| **Cloud & Infra** | GCP (Cloud Run, Vertex AI), AWS, Docker, GitHub Actions, Cloudflare Pages/Workers, Supabase, Linux |
