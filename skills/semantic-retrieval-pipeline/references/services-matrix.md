# Services Matrix by Pipeline Block

## 1) Query processor

Options:
- App backend (FastAPI/Node)
- Rule-based rewrite
- LLM rewrite (optional)

## 2) Embeddings / Vector retrieval

### API providers
- OpenAI embeddings
- Voyage embeddings
- Cohere embeddings
- Jina embeddings
- Vertex AI embeddings
- Bedrock Titan embeddings

### Local providers
- bge family
- e5 family
- gte family
- jina local models

### Vector stores
- Qdrant
- pgvector (Postgres)
- Weaviate
- Milvus
- Pinecone
- OpenSearch kNN

## 3) BM25 retrieval

- OpenSearch
- Elasticsearch
- Postgres FTS
- Meilisearch (alternative lexical engine)

## 4) Merge

- RRF (recommended default)
- Weighted score fusion
- Learned fusion (advanced)

## 5) Rerank

### Custom/heuristic
- Feature-weighted reranker (CPU)

### API rerankers
- Cohere Rerank
- Voyage Rerank
- Jina Reranker

### Local rerankers
- bge-reranker v2/m3
- cross-encoder variants

### LLM rerank
- Any LLM API or local LLM on shortlist only

## 6) Answer generation

- Claude / GPT / Kimi / Minimax / local LLM
- Always cite source ids and paths

## 7) Observability

- Logs + metrics (P50/P95)
- Recall@K / NDCG@K / MRR
- Cost per query tracking

## 8) Security/Secrets

- Vault / secret manager / env vars
- Never commit secrets
- `.env.example` placeholders only
