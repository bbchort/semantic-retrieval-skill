# Architecture (Hybrid Retrieval)

## Flow

`query -> (vector topN + bm25 topM) -> RRF merge -> rerank -> topK context -> answer`

## Core formulas

### Cosine similarity (vector retrieval)

`score(q, x) = (q · x) / (||q|| ||x||)`

### RRF merge

`RRF(d) = Σ_i 1 / (k + rank_i(d))`

Recommended start: `k = 60`.

### Final custom rerank (feature weighted)

`final_score = Σ_j (w_j * feature_j)`

Typical features:
- token overlap
- exact phrase hit
- number match
- recency bonus
- tag/domain match
- retrieval priors (bm25/vector/rrf)

## Recommended defaults

- chunk_size: 500
- chunk_overlap: 75
- topN_vector: 200
- topM_bm25: 200
- top_merged: 100
- rerank_depth: 50
- final_topK: 10
- rrf_k: 60

## Mode profiles

### fast
- RRF + custom rerank only
- lower cost, lower latency

### quality
- RRF + custom rerank -> LLM rerank on shortlist
- higher precision, higher cost/latency
