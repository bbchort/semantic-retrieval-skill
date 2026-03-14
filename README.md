# Semantic Retrieval Skill (OpenClaw)

Полный skill-пакет для построения и эксплуатации **гибридного семантического поиска**:

`Query -> Vector Retrieval + BM25 -> Merge (RRF) -> Rerank -> Answer with citations`

Репозиторий предназначен для передачи в команду как готовая методология + operational skill для OpenClaw.

---

## 1) Что делает этот skill

Skill описывает и стандартизирует весь retrieval pipeline:

1. **Подготовка данных** (ingest/chunking/metadata)
2. **Семантический поиск** (embeddings + ANN/HNSW)
3. **Лексический поиск** (BM25)
4. **Fusion** (RRF)
5. **Rerank** (custom и/или LLM)
6. **Финальный ответ** с источниками

Также skill задаёт:
- параметры по умолчанию,
- режимы `fast` / `quality`,
- список альтернативных сервисов по каждому блоку,
- handoff-чеклист для передачи в прод.

---

## 2) Для каких задач

Использовать skill, когда нужно:
- поднять retrieval систему с нуля,
- улучшить релевантность текущего поиска,
- объяснить архитектуру поиска для команды,
- провести сравнительные тесты провайдеров,
- подготовить систему к handoff/аудиту/демо.

Не использовать как замену предметному корпусу данных (skill описывает **процесс**, а не даёт ваши данные).

---

## 3) Полный пайплайн (детально)

### Блок A. Query processor

Функции:
- нормализация текста,
- фильтры (dataset/date/ACL/tenant),
- при необходимости query rewrite.

Выход:
- canonical query + filters.

### Блок B1. Vector retrieval

Функции:
- `query -> embedding vector`,
- поиск nearest neighbors в vector index (ANN/HNSW),
- выдача `topN_vector`.

Ключевые настройки:
- embedding model,
- ANN index params (M, efConstruction, efSearch),
- topN.

### Блок B2. BM25 retrieval

Функции:
- match по словам/терминам/числам,
- ранжирование BM25,
- выдача `topM_bm25`.

Ключевые настройки:
- analyzer/tokenizer,
- полнотекстовый индекс,
- topM.

### Блок C. Merge (RRF)

Функции:
- объединение двух ранжированных списков.

Формула:

`RRF(d) = Σ_i 1 / (k + rank_i(d))`

Где `k` обычно 60.

Почему важно:
- не требует совмещения score-шкал vector/BM25,
- стабильный baseline для прода.

### Блок D. Rerank

Варианты:
- `custom` (feature-weighted, CPU, дешёвый),
- `LLM` (качественнее, дороже),
- `hybrid` (custom -> shortlist -> LLM).

Рекомендуемый каскад:
- merge top100 -> rerank top50 -> final top10.

### Блок E. Answer

LLM получает только top-k контекст и обязан вернуть:
- ответ,
- citations (`chunk_id`, `path`),
- ограничения/неуверенность при необходимости.

---

## 4) Режимы эксплуатации

### fast

- RRF + custom rerank
- минимум стоимости и latency
- подходит для bulk/мониторинга/интерактивных дашбордов

### quality

- RRF + custom rerank + LLM rerank на shortlist
- максимум precision@k
- подходит для decision-grade ответов

---

## 5) Формулы и scoring

### Cosine similarity (vector)

`score(q, x) = (q · x) / (||q|| ||x||)`

### RRF

`RRF(d) = Σ_i 1 / (k + rank_i(d))`

### Custom rerank

`final_score = Σ_j (w_j * feature_j)`

Примеры feature_j:
- token overlap,
- exact phrase hit,
- numeric match,
- recency bonus,
- tag/domain match,
- retrieval priors (bm25/vector/rrf).

---

## 6) Поддерживаемые сервисы (по блокам)

### Embeddings
- OpenAI
- Voyage
- Cohere
- Jina
- Vertex AI
- Bedrock Titan
- local bge/e5/gte

### Vector DB
- Qdrant
- pgvector
- Weaviate
- Milvus
- Pinecone
- OpenSearch kNN

### BM25
- OpenSearch
- Elasticsearch
- Postgres FTS
- Meilisearch (lexical alternative)

### Rerank
- custom feature-based
- Cohere/Voyage/Jina rerank APIs
- local cross-encoder (bge-reranker)
- LLM rerank on shortlist

### Generation
- Claude / GPT / Kimi / Minimax / local LLM

---

## 7) Что приходит на вход и что выходит на выход

### Input
- query (string)
- mode (`fast|quality`)
- filters (dataset/date/ACL/tenant)
- optional config overrides

### Output
- final ranked chunks (id + snippet + scores)
- answer text (optional)
- citations (`chunk_id`, `path`)
- telemetry (latency/cost/mode)

---

## 8) Production defaults (safe start)

- chunk_size: 500
- chunk_overlap: 75
- topN_vector: 200
- topM_bm25: 200
- top_merged: 100
- rerank_depth: 50
- final_topK: 10
- rrf_k: 60

---

## 9) Quality + observability

Обязательные метрики:
- Recall@K
- NDCG@K
- MRR
- Citation accuracy
- P50/P95 latency per stage
- Cost per query

Логи по этапам:
- query_ms
- vector_ms
- bm25_ms
- merge_ms
- rerank_ms
- llm_ms

---

## 10) Security policy

- Никогда не хранить ключи в git.
- Только `.env.example` с placeholder.
- Runtime secrets через vault/env/secret manager.

---

## 11) Структура skill

- `skills/semantic-retrieval-pipeline/SKILL.md`
- `skills/semantic-retrieval-pipeline/references/architecture.md`
- `skills/semantic-retrieval-pipeline/references/services-matrix.md`
- `skills/semantic-retrieval-pipeline/references/handoff-checklist.md`

---

## 12) Handoff-ready checklist

Перед передачей в команду:
1. Проверить, что секретов в истории нет.
2. Приложить demo runbook.
3. Приложить архитектурную схему.
4. Указать режимы `fast/quality`.
5. Указать known limitations и roadmap.

---

## 13) Результат для бизнеса

Этот skill позволяет быстро и повторяемо развернуть retrieval-контур,
получать объяснимую выдачу и готовить систему к production-внедрению
без vendor lock-in в одном провайдере.
