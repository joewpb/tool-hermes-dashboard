# Memory Providers — Full Comparison

All 8 memory providers available in Hermes, as of May 2026.

## Built-in Default

Two Markdown files at `~/.hermes/memories/`:
- **MEMORY.md** — agent notes: environment facts, conventions, lessons (2,200 char limit)
- **USER.md** — user profile: preferences, style, pet peeves (1,375 char limit)

Injected into system prompt at session start. Zero setup, works offline.

---

## External Providers

### Local / Self-Hosted (No Cloud Dependency)

| Provider | Storage | Dependencies | Setup Effort | Key Features |
|----------|---------|-------------|-------------|--------------|
| **Holographic** | SQLite (`memory_store.db`) | None | `hermes config set memory.provider holographic` | FTS5 search, trust scoring, entity resolution, HRR vector algebra |
| **ByteRover** | Local CLI DB | `npm install -g byterover-cli` | Install + `hermes memory setup` | Hierarchical knowledge tree, tiered retrieval (fuzzy → LLM) |
| **OpenViking** | Local server | `pip install openviking` + run `openviking-server` | Most involved | ByteDance context DB, filesystem-style hierarchy, auto-extraction |
| **Hindsight** (local embedded) | Local vector DB | Needs LLM API key for extraction; embeddings/reranking run locally | Moderate | Knowledge graph, entity resolution, multi-strategy retrieval |
| **Honcho** (self-hosted) | Docker | `pip install honcho-ai` + Docker | Heavy | Deep user modeling, dialectic reasoning, session summaries |

### Cloud API (Free Tiers Available)

| Provider | Cost | Key Feature |
|----------|------|-------------|
| **Mem0** | Free tier | LLM fact extraction, semantic search, reranking, auto-deduplication |
| **Supermemory** | Free tier | Profile-aware recall, conversation ingest at session end |
| **RetainDB** | $20/mo | Hybrid search (Vector + BM25 + Reranking), 7 memory types |
| **Honcho** (cloud) | Free tier | Same as self-hosted but managed |
| **Hindsight** (cloud) | Free tier | Same as local but managed |

---

## Decision Matrix

| Constraint | Best Pick |
|------------|-----------|
| Free + self-hosted + no deps | **Holographic** |
| Free + self-hosted + knowledge graph | **Hindsight** (local embedded) |
| Free + AI-powered semantic search | **Mem0** (cloud free tier) |
| Deepest user modeling | **Honcho** (cloud or self-hosted) |
| Simplest cloud option | **Mem0** |
