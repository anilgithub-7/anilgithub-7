## Anil Thapa

AI engineer in Kathmandu, Nepal. I build agent, retrieval and backend systems,
and I put the controls where a model cannot argue with them — authorisation
enforced in SQL rather than in a system prompt, answers checked mechanically
against the sources they cite, and safety classifiers that fail closed.

Currently AI engineer at Sarthi Technology. Previously two and a half years as
an AI engineer at Innovate Nepal Group, building NLP services, an MCP server
exposing internal tools to LLM agents, and real-time pipelines on WebSockets
and Redis.

B.E. Electronics and Communication Engineering, Kathford International College
of Engineering (2022).

**Open to remote roles worldwide and to relocation with visa sponsorship
(EU, Singapore).**

### Published packages

| Package | What it does |
|---|---|
| [`ragforge-pdf`](https://pypi.org/project/ragforge-pdf/) | PDF extraction, chunking and SentenceTransformer embeddings for RAG, in one call |
| [`git-remind`](https://pypi.org/project/git-remind/) | CLI that reminds you to take breaks and to commit |

### What I work on

**Agents and safety** — LLM tool calling where the tools cannot express an
unauthorised query, two-layer guardrails that fail closed, and mechanical
grounding checks rather than prompt instructions.

**Retrieval and RAG** — hybrid search across dense and lexical retrievers, rank
fusion, reranking, and grounding answers in citations rather than hoping the
model behaves.

**Models** — GPTQ and llama.cpp quantisation, finetuning vision and language
models, and the unglamorous part: getting them to run on hardware that exists.

**Backend** — FastAPI, Django, gRPC, Celery, Postgres. Auth that holds up,
migrations that reverse, and tests that fail for real reasons.

### Selected work

- **[chikitsa](https://github.com/anilgithub-7/chikitsa)** — a clinic assistant
  where the authorisation is structural. Ten tools the model can call, none of
  which takes a parameter meaning *whose records*, so a prompt injection has
  nothing to travel through. Two-layer guardrail failing closed: 0 false
  positives on 26 ordinary clinical questions, 13 of 13 harmful ones refused
  before any model runs. 171 tests.
- **[archivist](https://github.com/anilgithub-7/archivist)** — a self-hosted
  document notebook. Ask questions about your own PDFs and get answers cited to
  the page. Hybrid retrieval (FAISS + BM25 + TF-IDF fused with reciprocal rank
  fusion), PASETO auth with refresh-token reuse detection, Celery ingestion,
  182 tests.
- **[aarogya](https://github.com/anilgithub-7/aarogya)** — hospital appointment
  booking with a live queue. Tokens issued under a row lock so two patients
  cannot take the same number, and waits estimated from the measured median of
  each doctor's recent consultations rather than from an average. 95 tests.
- **[qwen3-quantization](https://github.com/anilgithub-7/qwen3-quantization)**
  — Qwen3-0.6B to 4-bit on a CPU-only machine: 68% smaller, 3.3x faster
  generation, at an 11% perplexity cost — measured, with the limits of the
  perplexity test stated.
- **[ragforge-pdf](https://github.com/anilgithub-7/ragforge-pdf)** — the RAG
  preprocessing package above, published on PyPI.
- **[plant-doctor](https://github.com/anilgithub-7/plant-doctor)** — plant
  disease diagnosis behind a FastAPI service: ONNX serving with a
  vision-language model fallback for inputs outside the label set, plus
  accounts and diagnosis history. The bundled classifier is a training
  scaffold, not a trained model.
- **[realtime-eyemate](https://github.com/anilgithub-7/realtime-eyemate)** —
  assistive object detection with spoken output: a FastAPI service that runs
  YOLOv8 on an uploaded image and speaks the labels aloud, with an Expo client.
  The backend works; the React Native app is still incomplete.
- **[grpc-system-monitor](https://github.com/anilgithub-7/grpc-system-monitor)**
  — protobuf-defined gRPC service for remote CPU and memory monitoring, using
  server-side streaming so the client subscribes once instead of polling.

### Elsewhere

[Portfolio](https://portfolio-ad-ruby.vercel.app) ·
[LinkedIn](https://linkedin.com/in/anil.thapa7)
