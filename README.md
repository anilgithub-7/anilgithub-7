## Anil Thapa

AI and backend engineer in Kathmandu, Nepal. I build retrieval systems, finetune
and quantise models, and ship them behind APIs that other people can actually
run.

B.E. Electronics and Communication Engineering, Kathford International College
of Engineering (2022). Previously backend developer at Routine of Nepal Banda.

### Published packages

| Package | What it does |
|---|---|
| [`ragforge-pdf`](https://pypi.org/project/ragforge-pdf/) | PDF extraction, chunking and SentenceTransformer embeddings for RAG, in one call |
| [`git-remind`](https://pypi.org/project/git-remind/) | CLI that reminds you to take breaks and to commit |

### What I work on

**Retrieval and RAG** — hybrid search across dense and lexical retrievers, rank
fusion, reranking, and grounding answers in citations rather than hoping the
model behaves.

**Models** — GPTQ and llama.cpp quantisation, finetuning vision and language
models, and the unglamorous part: getting them to run on hardware that exists.

**Backend** — FastAPI, gRPC, Celery, Postgres. Auth that holds up, migrations
that reverse, and tests that fail for real reasons.

### Selected work

- **[archivist](https://github.com/anilgithub-7/archivist)** — a self-hosted
  document notebook. Ask questions about your own PDFs and get answers cited to
  the page. Hybrid retrieval (FAISS + BM25 + TF-IDF fused with reciprocal rank
  fusion), PASETO auth with refresh-token reuse detection, Celery ingestion,
  182 tests.
- **[qwen3-quantization](https://github.com/anilgithub-7/qwen3-quantization)**
  — Qwen3-0.6B to 4-bit on a CPU-only machine: 68% smaller, 3.3x faster
  generation, at an 11% perplexity cost. Both pipelines documented end to end.
- **[ragforge-pdf](https://github.com/anilgithub-7/ragforge-pdf)** — the RAG
  preprocessing package above, published on PyPI.
- **[plant-doctor](https://github.com/anilgithub-7/plant-doctor)** — plant
  disease diagnosis: a finetuned CNN with a vision-language model as fallback
  for cases it has not seen.
- **[realtime-eyemate](https://github.com/anilgithub-7/realtime-eyemate)** —
  assistive object detection with spoken output: a FastAPI service that runs
  YOLOv8 on an uploaded image and speaks the labels aloud, with an Expo client.
  The backend works; the React Native app is still incomplete.
- **[stock-prediction-lstm](https://github.com/anilgithub-7/stock-prediction-lstm)**
  — LSTM price prediction with engineered technical indicators; RMSE under 8
  over five years of AAPL data.
- **[grpc-system-monitor](https://github.com/anilgithub-7/grpc-system-monitor)**
  — protobuf-defined gRPC service for remote CPU and memory monitoring.

### Elsewhere

[Portfolio](https://portfolio-ad-ruby.vercel.app) ·
[LinkedIn](https://linkedin.com/in/anil.thapa7)
