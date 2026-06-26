# Hi, I am Utkarsh Sinha 

> Building backend systems with modern AI infrastructure.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Backend engineering graduate passionate about distributed systems, scalable APIs, and AI-powered applications. I enjoy building end-to-end projects and deploying them using modern cloud technologies.

---

## Live Projects

### AI Operations Copilot

**Live Application**

[![Live Demo](https://img.shields.io/badge/Live-Demo-22C55E?style=for-the-badge&logo=vercel&logoColor=white)](https://utkarsh-ai-copilot.netlify.app/)

Production-grade AI operations platform featuring semantic search, retrieval augmented generation, document ingestion, multi-tenant authentication, streaming AI responses, and background processing.

**Repositories**

Frontend

[![Frontend Repository](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://github.com/UtkarshSinha8/ai-copilot-ui)

Backend

[![Backend Repository](https://img.shields.io/badge/Backend-NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://github.com/UtkarshSinha8/ai-copilot-backend)

---

### Distributed AI Inference Gateway

[![Inference Gateway](https://img.shields.io/badge/Distributed_AI_Gateway-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/UtkarshSinha8/distributed-ai-gateway-go)

High-performance inference gateway written in Go supporting concurrent LLM routing, Server Sent Events streaming, Redis-backed queues, worker pools, and production observability.

---

## Production Infrastructure

```
                        Internet
                            │
                            ▼
                 Netlify (React + Vite)
                            │
                            ▼
                 Render (NestJS Backend)
                            │
      ┌─────────────────────┼─────────────────────┐
      ▼                     ▼                     ▼
 Upstash Redis      Neon PostgreSQL        OpenRouter
  Cache + Queue       pgvector RAG         LLM Gateway
      │                     │
      └──────────────┬──────┘
                     ▼
               BullMQ Workers
                     │
                     ▼
          Background AI Processing
```

---

## Production Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, Vite, TailwindCSS |
| Backend | NestJS, TypeScript |
| Database | PostgreSQL, pgvector |
| Cache | Upstash Redis |
| Queue | BullMQ |
| AI | OpenRouter |
| Authentication | JWT + Refresh Tokens |
| Deployment | Render |
| Frontend Hosting | Netlify |
| Database Hosting | Neon |
| Containerization | Docker |
| CI/CD | GitHub Actions + DockerHub |

---

# The Number That Matters

```
RAG Query Latency

1740ms
   │
   │ Redis embedding cache
   ▼
24ms

72× Faster
```

### Root Cause

Repeated vector embedding lookups for identical queries.

### Solution

Introduced a Redis caching layer before pgvector to eliminate redundant embedding generation and unnecessary database round trips.

### Result

• 72× lower retrieval latency

• Faster semantic search

• Reduced database load

• Improved end-user response time

---

# Featured Project

# AI Operations Copilot

Enterprise AI platform for operational intelligence, semantic search, document retrieval, and incident analysis.

## Highlights

✔ Multi-tenant SaaS architecture

✔ JWT Authentication

✔ Refresh Token Rotation

✔ Role Based Access Control

✔ Semantic Search using pgvector

✔ Redis Embedding Cache

✔ BullMQ Background Workers

✔ AI Copilot

✔ Knowledge Base

✔ Document Upload

✔ Vector Search

✔ Production Deployment

✔ Dockerized Services

✔ CI/CD using GitHub Actions

---

## Key Features

### AI Copilot

Server Sent Events powered AI assistant providing token-by-token streaming responses similar to ChatGPT.

Features

- Persistent SSE connections
- Streaming responses
- Conversation history
- Multi-session support
- Low latency inference

---

### RAG Chat

Retrieval Augmented Generation powered assistant.

Features

- Semantic Search
- Context Retrieval
- Grounded Responses
- pgvector Similarity Search
- Redis Cache Acceleration

---

### Knowledge Base

Upload internal documentation and query it using natural language.

Supports

- PDF
- DOCX
- TXT

Pipeline

Upload

↓

Chunking

↓

Embedding

↓

pgvector Storage

↓

Semantic Retrieval

↓

LLM Response

---
## Live Demo

Experience the production deployment here:

**AI Operations Copilot**

[![Live Demo](https://img.shields.io/badge/Live-Demo-22C55E?style=for-the-badge&logo=vercel&logoColor=white)](https://utkarsh-ai-copilot.netlify.app/)

The platform includes:

- AI Copilot with Server Sent Events (SSE) streaming
- RAG Chat powered by pgvector semantic search
- Knowledge Base document ingestion
- Multi-tenant authentication with RBAC
- Background document processing using BullMQ
- Redis embedding cache with 72× latency improvement

## System Architecture

```
                     Client
                        │
                        ▼
            React Frontend (Netlify)
                        │
                        ▼
             NestJS API (Render)
                        │
          JWT Authentication Layer
                        │
     ┌──────────────────┼──────────────────┐
     ▼                  ▼                  ▼
 Redis Cache      PostgreSQL          BullMQ Queue
 (Upstash)      + pgvector (Neon)      Background Jobs
     │                  │                  │
     └────────────┬─────┘                  ▼
                  ▼                Worker Processes
           Semantic Search               │
                  │                      ▼
                  └──────────► OpenRouter LLM
```

---

## Why This Project?

Most AI demos stop after calling an LLM API.

This platform focuses on production engineering.

It demonstrates

- distributed backend design
- retrieval augmented generation
- asynchronous job processing
- vector search
- authentication
- multi-tenancy
- streaming responses
- production deployment
- cloud infrastructure
- CI/CD automation

rather than simply integrating an AI model.

---

# Featured Project

# Distributed AI Inference Gateway

High performance inference gateway built in Go for routing concurrent LLM requests with streaming responses, worker pools, distributed queues, and production-grade observability.

Repository

https://github.com/UtkarshSinha8/distributed-ai-gateway-go

---

## Why I Built It

Most LLM applications send requests directly to a provider.

This project introduces the infrastructure layer sitting between clients and model providers.

It focuses on

- concurrency
- scalability
- streaming
- observability
- rate limiting
- fault tolerance
- graceful shutdown
- provider abstraction

instead of prompt engineering.

---

## Architecture

```
CLIENT
   │
HTTP Request
   │
   ▼
GIN API
   │
──────────────────────────────────────────
Middleware

• Structured Logging

• Redis Rate Limiter

• Prometheus Metrics

──────────────────────────────────────────
        │
        ▼

 ┌───────────────┐
 │ POST /chat    │
 └───────────────┘

 ┌───────────────┐
 │ GET /stream   │
 │ SSE Endpoint  │
 └───────────────┘

        │
        ▼

Redis Queue

        │

Concurrent Worker Pool

        │

AI Provider Layer

        │

OpenRouter

Claude

OpenAI

Gemini
```

---

## Streaming Pipeline

```
Client

↓

Persistent HTTP Connection

↓

Server Sent Events

↓

OpenRouter

↓

Token Streaming

↓

Incremental Response

↓

Browser
```

---

## Observability

Metrics exposed through Prometheus and visualized using Grafana.

Collected Metrics

- HTTP Requests
- Request Duration
- Queue Depth
- Active Workers
- Rate Limited Requests
- Error Rate
- Goroutine Count
- P50
- P95
- P99

---

## Gateway Features

✔ Concurrent Worker Pool

✔ Goroutines

✔ Redis Queue

✔ SSE Streaming

✔ Token Streaming

✔ Rate Limiting

✔ Graceful Shutdown

✔ Structured Logging

✔ Prometheus Metrics

✔ Grafana Dashboards

✔ Docker Support

✔ Provider Abstraction Layer

✔ Production Ready Architecture

---

# Backend Engineering Experience

## Backend Engineering Intern

### Brigosha Technologies

**April 2026 – Present**

Building an AI powered timetable automation platform using Google OR Tools constraint satisfaction algorithms.

Key contributions

- Designed the complete relational schema in PostgreSQL.
- Built the backend architecture using NestJS.
- Integrated Google OR Tools scheduling engine into production APIs.
- Implemented scheduling state persistence and incremental recomputation.
- Designed REST APIs consumed by frontend applications.
- Built conflict detection and structured validation responses.
- Ensured backward compatibility with existing platform APIs.

---

# Research

## AI Borewell Detection System

Published in Springer ICICC 2025

Built a CNN based computer vision model capable of detecting uncovered borewells from captured images.

Highlights

- 94 percent classification accuracy
- Firebase alert pipeline
- Edge to cloud communication
- Automated image classification
- Less than 3 second alert generation

Publication

https://doi.org/10.1007/978-981-96-7131-1_20

---

# Technology Stack

## Languages

- Go
- TypeScript
- Python
- SQL

---

## Backend

- NestJS
- Gin
- REST APIs
- Server Sent Events
- BullMQ
- Worker Pools
- JWT Authentication
- RBAC

---

## Databases

- PostgreSQL
- pgvector
- Redis
- Prisma
- TypeORM

---

## AI Infrastructure

- Retrieval Augmented Generation
- Semantic Search
- Vector Embeddings
- OpenRouter
- Multi Provider Routing
- Prompt Orchestration

---

## Cloud & DevOps

- Docker
- GitHub Actions
- DockerHub
- Render
- Netlify
- Neon
- Upstash
- Linux

---

# Engineering Interests

Currently exploring

- Distributed Systems

- AI Infrastructure

- Large Scale Backend Systems

- LLM Inference

- Vector Databases

- Retrieval Augmented Generation

- Go

- High Performance APIs

- Cloud Native Architecture

---

# Current Focus

Building backend systems that emphasize

- scalability

- low latency

- distributed architecture

- observability

- reliability

- production deployment

rather than prototype level applications.

---

# Repository Highlights

| Project | Description |
|---------|-------------|
| AI Operations Copilot | Production RAG platform with semantic search, streaming AI, document ingestion and background processing |
| Distributed AI Gateway | Concurrent inference gateway built in Go using worker pools and Redis |
| AI Copilot UI | React frontend for enterprise AI operations platform |

---

# Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Utkarsh_Sinha-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/utkarsh-sinha07)

[![GitHub](https://img.shields.io/badge/GitHub-UtkarshSinha8-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/UtkarshSinha8)

[![Gmail](https://img.shields.io/badge/Gmail-utkarshsinha0804%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:utkarshsinha0804@gmail.com)

[![Springer Publication](https://img.shields.io/badge/Springer-ICICC_2025-4CAF50?style=for-the-badge)](https://doi.org/10.1007/978-981-96-7131-1_20)

---

# Looking For

Backend Engineer

Distributed Systems Engineer

Platform Engineer

AI Infrastructure Engineer

Software Engineer

---

> I enjoy building production systems where infrastructure, scalability, distributed computing, and AI intersect.