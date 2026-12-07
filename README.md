# As-salamu alaykum 👋

I'm **Fahim** — Tech Lead for AI Platform & Infrastructure at **base360.ai**. I build scalable distributed systems and applied-LLM platforms, and lead the engineers who ship them.

I own backend architecture end to end, from APIs down to the data layer, for multi-tenant SaaS systems, with a focus on latency, reliability, and cloud efficiency. I set technical direction, review designs, and mentor engineers. I care about empirical results, clean systems, and writing code that holds up in production.

- 🔭 Tech Lead, AI Platform & Infrastructure at **base360.ai** (sister company of The Flex, London)
- 🧠 Interests: distributed systems, SRE, applied LLMs (RAG, agents, evals), and ML research
- 📄 First-author **IEEE** publication on knowledge distillation & model compression
- 🌍 Based in Dhaka, Bangladesh — working remotely
- 📫 Reach me at **faahim06@gmail.com**

---

## 🛠️ Tech Stack

**Languages**
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**Infrastructure & Systems**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-4285F4?style=flat&logo=google&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat&logo=opentelemetry&logoColor=white)

**Data & Platform**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat&logo=redis&logoColor=white)

**AI Systems**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)

> RAG · tool-calling · agent orchestration · prompt & context engineering · eval harnesses · guardrails · knowledge distillation

---

## 💼 Experience

**Tech Lead, AI Platform & Infrastructure** (joined as Founding Engineer) — base360.ai · *Sep 2024 – Present*
- Architect and own 12–15 backend services (TypeScript/FastAPI, Go on latency-critical paths) for a multi-tenant SaaS serving 40K+ users at ~2.4K peak RPS, p99 <210ms, and 99.95% uptime.
- Led a zero-downtime monolith → event-driven (Kafka, gRPC) migration, moving 60M+ records at full parity while cutting deploy time 35m → 6m and production incidents 64%.
- Cut P99 latency 940ms → 190ms (4.9×) and cloud spend $24K → $9.5K/month (60%) through query optimization, Redis caching (91% hit), and autoscaling.
- Shipped a 0→1 LLM agent platform (RAG, tool-use, eval harness), lifting task completion 41% → 87% and cutting inference cost 58%.

**Full-Stack Engineer** — Doin Tech · *Jun 2023 – Feb 2024*
- Owned checkout, payments, and identity flows for a B2C marketplace serving 250K+ MAU and ~120K monthly transactions at 99.9% crash-free sessions.
- Cut checkout P99 latency 1.4s → 220ms (6×) and payment-failure rate 9% → 2% via N+1 elimination, read-through caching, and async write pipelines.

---

## 🧱 Systems Built From Scratch

Deep-dive projects on the fundamentals behind large-scale systems — each with a design doc, chaos/property-based tests, and measured benchmarks.

| Project | What it is | Stack |
|---|---|---|
| [**raft-kv**](https://github.com/insertfahim/raft-kv) | Linearizable, fault-tolerant key-value store on a from-scratch Raft implementation (elections, replication, snapshots, ReadIndex) with partition/crash chaos tests and a linearizability checker | `Go` `TCP RPC` `Prometheus` |
| [**sentinel-gateway**](https://github.com/insertfahim/sentinel-gateway) | API gateway with distributed rate limiting (token bucket, sliding window, GCRA via atomic Redis Lua), circuit breakers, consistent-hash load balancing | `Go` `Redis` `Grafana` |
| [**weave**](https://github.com/insertfahim/weave) | Real-time collaborative editor on a from-scratch sequence CRDT, with property-based convergence tests, presence, and offline delta sync · [**live demo**](https://weave-wh19.onrender.com/?room=demo) | `TypeScript` `React` `WebSocket` |
| [**ledgerline**](https://github.com/insertfahim/ledgerline) | Double-entry payments ledger: idempotency keys, two-phase holds, deadlock-free concurrent transfers, transactional outbox, reconciliation · [**live API**](https://ledgerline-wcjx.onrender.com/docs) | `Python` `FastAPI` `PostgreSQL` |
| [**quiver**](https://github.com/insertfahim/quiver) | Embeddable vector database: from-scratch HNSW, BM25 hybrid search with RRF, WAL + crash recovery, recall-vs-QPS benchmarks · [**live API**](https://quiver-3i48.onrender.com/docs) | `Python` `NumPy` `FastAPI` |

## 🚀 Applied AI Projects

**[IntelliMail](https://github.com/insertfahim/IntelliMail) — AI Email Client (RAG, Tool-Use)**
`Next.js` `tRPC` `OpenAI` `PostgreSQL`
LLM email client with hybrid retrieval (BM25 + embeddings) over 100K+ emails at <300ms p95, structured tool calls for compose/reply/search/scheduling, and confidence-based routing (+31% answer accuracy).

**[Variant Analysis Evo2](https://github.com/insertfahim/variant-analysis-evo2) — Serverless GPU Inference**
`FastAPI` `React` `H100 GPU` `Evo2`
Genomic variant-exploration app over Evo2's 1M+ base-pair context, with serverless H100 inference, batching/cold-start tuning (4.2s → 900ms), and 92% accuracy on a ClinVar slice.

---

## 📚 Research

**An Efficient Deep Learning Framework for Diabetic Retinopathy Classification using Generative Data Augmentation and Knowledge Distillation** — *IEEE STI 2025 (first author)*
Distilled an EfficientNet-V2-S + ViT-B/16 ensemble (95.8% accuracy) into MobileNetV2 (108M → 3.5M params, 96.8% smaller), retaining 90% of ensemble accuracy.
[IEEE Xplore](https://doi.org/10.1109/STI64495.2025.11367503)

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=insertfahim&theme=vue-dark&show_icons=true&hide_border=true&count_private=true&include_all_commits=true" alt="Fahim's GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=insertfahim&theme=vue-dark&show_icons=true&hide_border=true&layout=compact" alt="Fahim's Top Languages" />
</p>

<p align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=insertfahim&theme=vue-dark&hide_border=true" alt="Fahim's GitHub Streak" />
</p>

---

## 🤝 Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white)](https://www.itsfahim.tech/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/insertfahim)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=WztCAdgAAAAJ)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:faahim06@gmail.com)

<sub>Thanks for visiting 🎉</sub>
