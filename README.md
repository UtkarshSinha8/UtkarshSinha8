# I build backend systems that handle scale, not just traffic.

> Backend Engineer · Distributed Systems · AI Infrastructure
> VIT 2026 · Bengaluru
> Published @ Springer ICICC 2025

## The number that matters

```
RAG query latency:   1740ms  ──────────────────────────────► 24ms
                                        72x faster
                     
Root cause:  repeated embedding lookups on identical queries
Fix:         Redis caching layer over pgvector in PostgreSQL
Result:      eliminated the round-trip entirely
```


## What I've built

### Distributed AI Inference Gateway · Go · [GitHub →](https://github.com/UtkarshSinha8/distributed-ai-gateway-go)

```
CLIENT
  │
  ▼
[ HTTP / SSE Layer ]  ←── chunked transfer, sub-second TTFT
  │
  ▼
[ Redis Queue ]  ←── decoupled ingestion, backpressure handling
  │
  ▼
[ Goroutine Worker Pool ]  ←── concurrent, bounded concurrency
  │
  ├──► OpenAI
  ├──► Claude  
  └──► Gemini
  │
  ▼
[ Prometheus + Grafana ]  ←── p99 latency, queue depth, error rate
```

**What it does:**
Routes concurrent LLM inference requests across OpenAI, Claude, and Gemini
SSE token streaming with persistent HTTP connections, same UX as ChatGPT
Redis token-bucket rate limiting per client IP
Full observability: request rate, p99 latency, queue depth, error rate
SIGTERM graceful shutdown with in-flight request draining

**Stack:** Go · Gin · Redis · Goroutines · Prometheus · Grafana · OpenTelemetry · Docker


### AI Operations Copilot · NestJS · [GitHub →](https://github.com/UtkarshSinha8/ai-copilot-backend)

```
REQUEST
  │
  ▼
[ NestJS API ]  ←── JWT auth, RBAC, NestJS Guards
  │
  ├──► [ Redis Cache ]  ←── embedding lookup cache (72x speedup)
  │         │
  │         └──► [ PostgreSQL + pgvector ]  ←── vector store fallback
  │
  └──► [ BullMQ Queue ]  ←── async LLM jobs (10–30s workloads)
            │
            ▼
      [ Worker Process ]  ←── keeps P99 API latency < 200ms
            │
            ▼
      [ AWS EC2 · Docker Compose ]
```

**What it does:**
Multi-tenant SaaS backend with tenant-scoped data isolation
RAG pipeline with Redis caching over pgvector, 72x latency reduction
Async LLM inference via BullMQ so heavy workloads never block the request path
JWT + refresh token rotation, RBAC enforced via Guards
Deployed on AWS EC2 with isolated Docker containers

**Stack:** NestJS · TypeScript · PostgreSQL · pgvector · Redis · BullMQ · Docker · AWS EC2


## Current work

**Backend Engineering Intern @ Brigosha Technologies** *(Apr 2026 – Present)*

Building an AI-powered timetable automation system using Google OR-Tools constraint satisfaction engine. The system handles multi-variable scheduling across departments, rooms, and faculty availability with conflict resolution built into the core logic.

Owned the full backend architecture from scratch: database schema design, ER modelling, scheduling state management, and constraint logic. Designed the PostgreSQL schema to persist scheduling states, handle partial conflicts, and support incremental re-scheduling without full recomputation.

Integrated the OR-Tools scheduling engine into the production NestJS backend via new REST API endpoints, with full backward compatibility with existing platform APIs. The integration layer translates scheduling domain logic into API contracts that the frontend and other services consume cleanly.

Also responsible for DB integration design: how scheduling entities map to relational tables, how constraint violations surface as structured API errors, and how scheduling runs are persisted and retrievable for audit.


## Research

**AI Borewell Detection System**
Springer ICICC 2025 · CNN-based image classifier · 94% accuracy · IoT edge to Firebase alerting under 3s
[doi.org/10.1007/978-981-96-7131-1_20](https://doi.org/10.1007/978-981-96-7131-1_20)


## Stack

```
Languages     Go (primary)  TypeScript  Python  SQL
Backend       Gin  NestJS  gRPC  REST  SSE  Worker Pools  BullMQ
Data          PostgreSQL  pgvector  Redis  TypeORM  Prisma
AI Infra      RAG Pipelines  LLM Routing  Vector Search  OpenRouter
Observability Prometheus  Grafana  OpenTelemetry
DevOps        Docker  AWS EC2  GitHub Actions  Linux
```


## Where to find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-utkarsh--sinha07-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/utkarsh-sinha07)
[![Email](https://img.shields.io/badge/Email-utkarshsinha0804@gmail.com-D14836?style=flat&logo=gmail)](mailto:utkarshsinha0804@gmail.com)
[![Paper](https://img.shields.io/badge/Springer-ICICC%202025-brightgreen?style=flat)](https://doi.org/10.1007/978-981-96-7131-1_20)


*Open to Backend Engineer and AI Infrastructure roles · Bengaluru · Available June 2026*

