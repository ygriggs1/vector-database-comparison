# Vector Database Comparison

> Empirical benchmarking of vector database systems for production retrieval-augmented generation pipelines.

## Overview

This project systematically evaluates vector database candidates — including Pinecone, Weaviate, Qdrant, Chroma, and pgvector — across dimensions critical for LLM retrieval workloads: query latency, recall at k, index build time, and operational complexity. Results inform database selection for production RAG deployments where retrieval quality directly impacts generation faithfulness.

## Architecture

- Standardized benchmark harness for consistent cross-system comparison
- Configurable embedding models and dataset sizes for reproducible experiments
- Metric aggregation across index types (HNSW, IVF, flat) and distance functions

## Key Technical Highlights

- Controlled evaluation methodology with fixed query sets and embedding models
- Latency distributions (p50/p95/p99) under simulated production retrieval workloads
- Cost-performance trade-off analysis across managed and self-hosted deployments

## Stack

Python, vector DB SDKs (Pinecone, Weaviate, Qdrant, Chroma), NumPy, Pandas

## Getting Started

```bash
git clone https://github.com/ygriggs1/vector-database-comparison.git
cd vector-database-comparison

pip install -r requirements.txt
cp .env.example .env
# Add your vector DB API keys to .env
```

## Author

**Yurick "Yg" Griggs** — AI Systems Researcher & Agentic Infrastructure Architect

- [GitHub](https://github.com/ygriggs1)
- [LinkedIn](https://linkedin.com/in/yurick-griggs)
- [Speaker Portfolio](https://sites.google.com/view/yurick-griggs-speaker)
