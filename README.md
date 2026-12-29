## Siraj Rahal

Backend developer working on applied AI. I build retrieval systems and self-hosted inference
for organisations that can't send their data to a third-party API, along with the backend,
tooling and interfaces around them.

[siraj-rg.com](https://siraj-rg.com) · [LinkedIn](https://www.linkedin.com/in/rahalgharbisiraj/) · contact@siraj-rg.com

---

### Current work

An internal retrieval stack: three-arm hybrid search over PostgreSQL and pgvector, RRF fusion
and cross-encoder reranking, served by self-hosted llama.cpp and vLLM. Every change is checked
against a measured baseline (recall, MRR).

Alongside it, a deterministic alert scoring engine over Elasticsearch that reads the shape of
network traffic rather than its volume.

### Selected projects

- **[Konsolai](https://github.com/SniksaX/Konsolai)**: coding agent in Go, in the browser or the terminal, on local models or API keys. On Linux it tries changes in a sandboxed copy and you approve the result.
- **[Konsolai Router](https://github.com/SniksaX/konsolai-router)**: LoRA fine-tuning and evaluation of the agent's intent router. 81.9% intent accuracy against 58.5% for keyword rules, on a frozen test set.
- **[OpenWard](https://github.com/SniksaX/OpenWard)**: zone-based Zero Trust network on WireGuard. A Go API on the gateway owns `wg0.conf`, `iptables` enforces six zones, and device keys are generated in the browser. Optional deterministic monitoring runs in shadow mode.
- **[cpcode](https://github.com/SniksaX/Cpcode)**: zero-dependency Go CLI that packages a codebase into a single LLM context. Concurrent walk, token estimation, Markdown/XML output, cross-platform clipboard.
- **[AgenticAI](https://github.com/SniksaX/AgenticAI)**: Python agent that generates and validates documentation with executable examples from source.
- **[httz](https://github.com/SniksaX/httz)**: minimal Node.js/TypeScript web framework on the native `http` module: routing, streams, request parsing.

---

### Languages

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-plain.svg" alt="TypeScript" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" alt="Python" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original-wordmark.svg" alt="Go" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" alt="C" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" alt="C++" width="48" height="48"/> &nbsp;
</div>

### AI &amp; Retrieval

RAG · Hybrid search (dense + full-text + trigram) · Reciprocal Rank Fusion · Cross-encoder reranking ·
Embeddings (bge-m3, TEI) · llama.cpp · vLLM · Quantisation &amp; GPU sizing · LoRA fine-tuning · Agents · STT/TTS

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytorch/pytorch-original.svg" alt="PyTorch" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" width="48" height="48"/> &nbsp;
</div>

### Backend

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" alt="Express" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" alt="FastAPI" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/graphql/graphql-plain.svg" alt="GraphQL" width="48" height="48"/> &nbsp;
</div>

### Data

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/elasticsearch/elasticsearch-original.svg" alt="Elasticsearch" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlite/sqlite-original.svg" alt="SQLite" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" alt="MySQL" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sanity/sanity-original.svg" alt="Sanity" width="48" height="48"/> &nbsp;
</div>

pgvector · Qdrant

### Infrastructure

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" alt="Linux" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" alt="Nginx" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" alt="Docker" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" alt="Bash" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vercel/vercel-original.svg" alt="Vercel" width="48" height="48"/> &nbsp;
</div>

systemd · iptables · WireGuard · CI/CD

### Frontend

<div align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" alt="React" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" alt="Next.js" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" width="48" height="48"/> &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redux/redux-original.svg" alt="Redux" width="48" height="48"/> &nbsp;
</div>
