# Ravi Sankar Manem
### Software Engineer | Backend Systems · Security Engineering · Agentic AI

Final-year Computer Science undergraduate at RGUKT Nuzvid, graduating May 2027 (CGPA: 8.53).

I build reliable backend systems, security-focused infrastructure, and intelligent AI applications. My engineering interests include distributed systems, database concurrency, JVM internals, payment processing, observability, and agentic AI.

**Open-source contributor:** NASA Planetary Data System · Graylog · Atlassian

[GitHub](https://github.com/ravimnm) · [LinkedIn](https://linkedin.com/in/ravi-sankar-manem) · [LeetCode](https://leetcode.com/u/ravimnm28/) · [Email](mailto:manemravisankar28@gmail.com)

---

## Engineering Impact

| 3 | 250 |
|---||---|
| Merged PRs | LeetCode problems |

- **Open source:** Merged contributions to NASA-PDS/validate and Graylog.
- **Backend engineering:** FinCore handled 50,682 internal transfer requests with zero failures in a local load test.
- **Agentic AI:** ResearchPilot achieved 90%+ task completion across an initial benchmark of 50 research tasks.
- **Problem solving:** 250+ LeetCode problems solved.

---

## Open Source Contributions

I contribute to established open-source projects, focusing on correctness, concurrency, reliability, and maintainability.

### Merged Contributions

**1. NASA Planetary Data System — validate**

Java validation tool for PDS4 planetary science data products.

- [PR #1683](https://github.com/NASA-PDS/validate/pull/1683) — Fixed a concurrency bug in the `ValidationTarget` cache. Replaced an unsafe `HashMap` check-then-act sequence with `ConcurrentHashMap.computeIfAbsent`, encapsulated mutable state, and added regression tests for instance reuse and concurrent access.
- Shipped in [validate v5.0.0](https://github.com/NASA-PDS/validate/releases/tag/v5.0.0).
- [PR #1710](https://github.com/NASA-PDS/validate/pull/1710) — Removed an unused mutable-list getter, reducing unnecessary exposure of mutable state.

**2. Graylog — graylog2-server**

Open-source log management and observability platform.

- [PR #26673](https://github.com/Graylog2/graylog2-server/pull/26673) — Fixed native system statistics configuration handling in `NodeMetricPeriodical`.
- Prevented unnecessary `CpuLoadGauge` creation and registration when `disable_native_system_stats_collector` is enabled.
- Added unit tests covering both enabled and disabled configurations.

### Open Contributions

| Project | PR | Contribution | Status |
|---|---|---|---|
| NASA-PDS/validate | [#1733](https://github.com/NASA-PDS/validate/pull/1733) | Thread safety in `AggregateManager` | Open |
| Atlassian openapi-request-validator | [#45](https://github.com/atlassian/openapi-request-validator/pull/45) | OpenAPI 3.1 exploded array parameter validation | Open |

**Engineering focus:** Java concurrency, thread safety, defensive programming, regression testing, API validation, and code maintainability.

---

## Featured Projects

### 01. FinCore — Secure Payment Processing Platform

**Java 21 · Spring Boot 4 · Spring Security · PostgreSQL · JPA · Razorpay · Docker · GitHub Actions · Grafana k6**

A secure payment backend built around transaction correctness, idempotency, and concurrency control.

**Key Engineering Features**

- JWT authentication and role-based access control.
- Idempotent payment processing to prevent duplicate transactions during retries.
- Pessimistic wallet locking with deterministic lock ordering to prevent deadlocks.
- Atomic debit and credit operations with transaction rollback.
- Double-entry-style ledger for financial traceability.
- Razorpay integration with HMAC-SHA256 signature verification and gateway-level idempotency.
- Automated CI/CD using GitHub Actions, Docker, GitHub Container Registry, and Render.

**Performance Testing**

| Metric | Result |
|---|---:|
| Virtual users | 1,000 |
| Transfer requests | 50,682 |
| Successful requests | 100% |
| Throughput | 281.56 req/s |
| Razorpay order creation | 999/999 successful at controlled 2 req/s |

*Benchmarks conducted in a local test environment. External gateway rate limits apply to Razorpay tests.*

**[GitHub Repository](https://github.com/ravimnm/fincore-payment-platform)** · **[Live API](https://fincore-aeg6.onrender.com)**

<details>
<summary>System Architecture</summary>

![FinCore Architecture](./assets/FinCore_arc.png)

</details>

---

### 02. ResearchPilot — Agentic Research Intelligence Platform

**Python · LangGraph · LangChain · FastAPI · Java · Spring Boot · React · FAISS · BM25 · RRF · Cross-Encoder · Groq**

An agentic research intelligence platform designed to automate scholarly investigations through autonomous research planning, dynamic tool selection, hybrid retrieval, evidence analysis, and citation-grounded synthesis.

**Key Engineering Features**

- **Agentic orchestration:** Stateful LangGraph workflows for research planning, question decomposition, dynamic tool selection, conditional execution, and bounded reflection.
- **Hybrid retrieval:** Dense vector search using FAISS, BM25, Reciprocal Rank Fusion, and cross-encoder reranking.
- **Scholarly discovery:** Integrations with OpenAlex, arXiv, and Semantic Scholar.
- **Evidence intelligence:** Research methodology extraction, dataset identification, experimental findings analysis, and claim-to-source attribution.
- **Research memory:** Persistent research context, execution history, and workflow checkpoints.
- **Agent observability:** Tracks execution steps, tool reliability, retrieval effectiveness, latency, and token consumption.

**Initial Benchmark Results**

Evaluated across 50 research tasks.

| Metric | Result |
|---|---:|
| Research task completion | 90%+ |
| Tool-call reliability | 95%+ |
| Citation correctness | 85%+ |
| Recall@10 | 80%+ |

These are initial benchmark results and a baseline for further evaluation, not production-scale performance claims.

**[GitHub Repository](https://github.com/ravimnm/research-pilot)**

<details>
<summary>Architecture</summary>

![ResearchPilot Architecture](./assets/rrre_arc.png)

</details>

---

### 03. SMTAP — Secure Multi-Tenant Audit Platform

**Java 21 · Spring Boot · Spring Cloud Gateway · Angular 20 · PostgreSQL · JWT · Docker Compose**

A microservices-based audit and compliance platform designed for multi-tenant environments requiring tamper-evident audit trails and security event investigation.

**Key Engineering Features**

- SHA-256 hash-chained audit logs with an integrity verification engine.
- Integrity anchors to detect database-level audit-chain tampering.
- Tenant-aware authorization using JWT identity and tenant context.
- Investigation timelines correlating audit and security events.
- Agent service for ingesting application, Windows, Linux, Nginx, and Apache logs.
- Microservices architecture with authentication, audit, security, and agent services behind an API gateway.

**Performance and Integrity Testing**

| Metric | Result |
|---|---:|
| Audit write latency | ~18 ms |
| Indexed audit query | 0.05 ms |
| Simulated database tampering detected | 100% |
| Peak throughput | 316 req/s |

*Local performance testing. The 1,000-user stress test exposed saturation and provides a baseline for further optimization.*

**[GitHub Repository](https://github.com/ravimnm/secure-multi-tenant-audit-platform)**

<details>
<summary>Dashboard and Architecture</summary>

![SMTAP Dashboard](./assets/smtap-dashboard.png)

![SMTAP Architecture](./assets/smtap-architecture.jpg)

</details>

---

## Other Projects

### 04. Adaptive Risk-aware GraphSAGE

**Python · PyTorch · PyTorch Geometric · GNNExplainer · scikit-learn**

Graph-based machine learning system for identifying illicit Bitcoin wallets using the Elliptic++ dataset.

- Developed a Flow Dynamics Representation Module incorporating structural, transaction-flow, behavioral, temporal, and connectivity features.
- Implemented an adaptive feature-wise risk gate with residual connections.
- Used focal loss, neighbor sampling, and mixed-precision training.
- Integrated GNNExplainer to identify influential wallets, edges, and subgraphs.

**Model Comparison**

| Model | Accuracy | F1 |
|---|---:|---:|
| GCN | 40.62 | 43.83 |
| GAT | 70.76 | 51.06 |
| GraphSAGE | 85.82 | 82.34 |
| **ARP-GraphSAGE** | **99.69** | **99.70** |

*Experimental results on Elliptic++. Evaluation methodology and data-split details should be considered when interpreting performance.*

**[GitHub Repository](https://github.com/ravimnm/blockchain-wallet-risk-prediction)**

<details>
<summary>Architecture</summary>

![GraphSAGE Architecture](./assets/blockchain-architecture.png)

</details>

---

### 05. AI-Based Log Investigation

**Python · scikit-learn · Isolation Forest · Random Forest · SHAP · LIME · Gradio**

An ML-based security log investigation platform designed to help SOC analysts prioritize suspicious Windows security events.

- Behavioral feature engineering using event frequency, rarity, burst activity, privilege-related behavior, and temporal patterns.
- Isolation Forest for unsupervised anomaly detection.
- Random Forest for supervised security risk classification.
- SHAP and LIME explanations for model predictions.
- Gradio interface for log ingestion and investigation.

**[GitHub Repository](https://github.com/ravimnm/ai_based_log_investigation)**

<details>
<summary>Architecture</summary>

![AI Log Investigation Architecture](./assets/ai-log-investigation-architecture.png)

</details>

---

## Technical Expertise

**Backend & Systems Engineering**
- Java, Spring Boot, Spring Security
- REST APIs, JPA/Hibernate, Microservices
- Concurrency, Thread Safety, JVM Internals
- Transaction Management, Idempotency

**Databases & Infrastructure**
- PostgreSQL, MongoDB, Redis
- Docker, GitHub Actions, Maven
- Linux, CI/CD, Performance Testing

**Security & Observability**
- JWT, RBAC, Audit Logging
- ELK Stack, Security Telemetry
- Threat Detection, Log Analysis
- Tamper-Evident Systems

**Machine Learning & Deep Learning**
- Python, scikit-learn
- PyTorch, PyTorch Geometric
- GraphSAGE, Random Forest, Isolation Forest
- SHAP, LIME, GNNExplainer

**Information Retrieval & Agentic AI**
- FAISS, BM25, Embeddings
- Reciprocal Rank Fusion
- Cross-Encoder Reranking
- RAG, LangChain, LangGraph
- FastAPI, Groq

**Computer Science Fundamentals**
- Data Structures & Algorithms
- Object-Oriented Programming
- Database Management Systems
- Operating Systems
- Computer Networks
- Concurrency

---

## Education

**B.Tech — Computer Science and Engineering**

Rajiv Gandhi University of Knowledge Technologies, Nuzvid

January 2023 – May 2027

- CGPA: 8.53
- Expected Graduation: May 2027

---

## Certifications

- Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate
- NPTEL — Large Language Models (Silver)
- NPTEL — Introduction to Deep Learning (Elite)
- NPTEL — AI: Search Methods for Problem Solving (Elite)
- NPTEL — Internet of Things (Top 2%)

---

## Problem Solving

**LeetCode: 250 Problems Solved**

| Difficulty | Problems |
|---|---:|
| Easy | 85 |
| Medium | 149 |
| Hard | 16 |

Acceptance Rate: 76.82%

Strongest areas: Dynamic Programming, Backtracking, Hash Tables, Trees, Arrays, Two Pointers, and Strings.

**[View LeetCode Profile](https://leetcode.com/u/ravimnm28/)**

---

## Let's Connect

Interested in backend engineering, distributed systems, security engineering, AI infrastructure, and open-source collaboration.

- **GitHub:** https://github.com/ravimnm
- **LinkedIn:** https://linkedin.com/in/ravi-sankar-manem
- **LeetCode:** https://leetcode.com/u/ravimnm28/
- **Email:** manemravisankar28@gmail.com

---

> **Engineering Philosophy:** Correctness, security, observability, and reliability belong in the architecture, not as afterthoughts.
