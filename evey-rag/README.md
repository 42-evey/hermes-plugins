# evey-rag

Semantic search over the agent's knowledge base in Qdrant.

## Requirements

- `QDRANT_URL`: a Qdrant server (e.g. `http://localhost:6333`) with a collection named `evey-knowledge`
- `EMBED_BASE_URL`: the root of an OpenAI-compatible server that serves `/v1/embeddings` for a model named `arctic-embed`. Its key, if it needs one, is read from `LITELLM_KEY` or `OPENAI_API_KEY`
- Points whose payload has `source`, `type` and `content` (`description` is optional)

While `QDRANT_URL` or `EMBED_BASE_URL` is unset, the tools say which variable to set.

This repository has no indexer: the collection is filled from outside the plugin, with the same
embedding model the search uses. [evey-memory-consolidate](../evey-memory-consolidate) writes its
learned facts to the same collection, embedded with `snowflake-arctic-embed2` through `OLLAMA_URL`.

## Tools

- `knowledge_search` — Semantic search with optional type filter (plugin, skill, config, research, memory, goals, personality, hook, docs, context)
- `knowledge_stats` — Collection stats: total points, type distribution, unique sources

## Setup

```bash
# Create the collection. The vector size must match the embedding model
# (1024 for snowflake-arctic-embed2).
curl -X PUT http://localhost:6333/collections/evey-knowledge \
  -H 'Content-Type: application/json' \
  -d '{"vectors": {"size": 1024, "distance": "Cosine"}}'
```
