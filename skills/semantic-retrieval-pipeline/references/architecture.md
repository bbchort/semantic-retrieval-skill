# Architecture Reference (Detailed)

## Canonical retrieval topology

1. Query Processor
2. Parallel Retrieval:
   - semantic/vector
   - lexical/BM25
3. Merge (RRF)
4. Rerank
5. Final answer with citations

## Stage contracts

### Query Processor
Input: raw query + filters
Output: normalized query + validated filters

### Vector retrieval
Input: normalized query
Output: `(chunk_id, vector_score)` topN

### BM25 retrieval
Input: normalized query
Output: `(chunk_id, bm25_score)` topM

### Merge (RRF)
Input: two ranked lists
Output: merged shortlist

### Rerank
Input: shortlist + query
Output: refined shortlist with high precision@k

### Answer layer
Input: final top-k chunks
Output: answer + citations + confidence notes

## Equations

Cosine:
`cos(q, x) = (q · x) / (||q|| ||x||)`

RRF:
`RRF(d) = Σ_i 1 / (k + rank_i(d))`

Custom weighted rerank:
`Score(d) = Σ_j w_j * f_j(d, q)`

## Default tuning

- RRF k = 60
- vector topN = 200
- bm25 topM = 200
- merged top = 100
- rerank depth = 50
- final topK = 10

## Mode policy

- fast: RRF + custom rerank
- quality: RRF + custom rerank + LLM rerank
