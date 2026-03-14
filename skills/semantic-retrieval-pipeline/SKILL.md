---
name: semantic-retrieval-pipeline
description: Build, validate, and operate a hybrid semantic search pipeline (query -> vector + bm25 -> merge (RRF) -> rerank -> answer) with configurable providers and production-safe defaults. Use when setting up retrieval systems, tuning relevance, running ingestion, or packaging search architecture for handoff/demo.
---

# Semantic Retrieval Pipeline

Use this skill to implement and present a production-style hybrid retrieval system.

## Do first

1. Identify target dataset/domain and query intent.
2. Confirm runtime mode: `fast` (cheap) or `quality` (custom + LLM rerank).
3. Confirm constraints: latency, budget, privacy, scale.

## Canonical pipeline

1. Query processor (normalize + filters)
2. Vector retrieval (embeddings + ANN/HNSW)
3. BM25 retrieval (lexical exactness)
4. Merge via RRF
5. Rerank (custom or LLM-assisted)
6. Final answer with citations (`chunk_id`, `path`)

## Mandatory output contract

Always return:
- top results (id + short snippet)
- why ranked (brief rationale)
- config used (topN/topM/RRF_k/rerank mode)
- known limitations

## Switching logic

- Use `fast` mode for bulk validation or low-cost runs.
- Use `quality` mode when precision matters (final reports, exec review).
- Use filters before retrieval whenever possible (dataset/date/ACL).

## Read references as needed

- Architecture + formulas: `references/architecture.md`
- Full service matrix by block: `references/services-matrix.md`
- Handoff checklist: `references/handoff-checklist.md`

## Security rules

- Never store keys in repo.
- Keep secrets only in runtime env or vault.
- Provide `.env.example` placeholders only.
