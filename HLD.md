# HLD - Financial Regulation RAG

## Technology Stack

LLM

* OpenAI GPT-4.1

Embeddings

* text-embedding-3-large

API

* FastAPI

Validation

* Pydantic

Vector Store

* Qdrant

Data

* Polars
* DuckDB
* Parquet

Evaluation

* Ragas
* DeepEval

Observability

* LangSmith

Deployment

* Docker

---

## Architecture

PDF
↓
Ingestion
↓
Chunking
↓
Embedding
↓
Qdrant
↓
Retriever
↓
OpenAI
↓
Structured Answer
↓
REST API

---

## Components

### Ingestion Service

Responsibilities:

* load PDFs
* clean text
* chunk text

Output:

Chunk objects

---

### Embedding Service

Responsibilities:

* generate embeddings
* batch processing

Output:

Embedding vectors

---

### Retrieval Service

Responsibilities:

* similarity search
* metadata filtering

Output:

Relevant chunks

---

### Generation Service

Responsibilities:

* answer generation
* citation creation

Output:

Structured response

---

### Evaluation Service

Responsibilities:

* benchmark execution
* metric reporting

Output:

Evaluation reports

---

### Observability

Track:

* latency
* token usage
* retrieval metrics
* hallucination metrics
