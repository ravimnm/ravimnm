# 👋 Ravi Sankar Manem

**Backend Engineer · Security & Applied AI**

Final-year B.Tech CSE student at RGUKT Nuzvid (graduating May 2027, CGPA 8.53). I build backend systems where **correctness, auditability and observability** are part of the architecture: payment processing, tamper-evident audit infrastructure, and retrieval-augmented AI systems.

Currently focused on backend engineering, distributed systems, database concurrency, JVM internals, and security-oriented software. Interested in building reliable systems that remain correct under concurrency, failure, and scale.

📫 [LinkedIn](https://linkedin.com/in/ravi-sankar-manem) · [LeetCode](https://leetcode.com/u/ravimnm28/) · `manemravisankar28@gmail.com`

---

## 🌍 Open Source

### ✅ Merged: NASA Planetary Data System

Merged contributions to [NASA-PDS/validate](https://github.com/NASA-PDS/validate), the Java tool NASA uses to validate PDS4 planetary-science data labels and products.

- **[#1683](https://github.com/NASA-PDS/validate/pull/1683) — Fixed a concurrency bug in the `ValidationTarget` cache** ([issue #1621](https://github.com/NASA-PDS/validate/issues/1621)). The cache was a `public static HashMap` with an unsynchronized check-then-act sequence, so two threads could race and overwrite each other. I made it private, replaced the check-then-act with `ConcurrentHashMap.computeIfAbsent`, and added regression tests for instance reuse and concurrent access. Shipped in [validate v5.0.0](https://github.com/NASA-PDS/validate/releases/tag/v5.0.0). Maintainer review of this PR also surfaced a separate, older cache-key bug, tracked in [#1684](https://github.com/NASA-PDS/validate/issues/1684).
- **[#1710](https://github.com/NASA-PDS/validate/pull/1710) — Removed an unused mutable-list getter**, shrinking the class's mutable surface.
- **[#26673](https://github.com/Graylog2/graylog2-server/pull/26673) — Fixed native system statistics configuration handling.** Fixed an issue where `NodeMetricPeriodical` continued creating and updating `CpuLoadGauge` even when `disable_native_system_stats_collector` was enabled. Updated the initialization logic to prevent unnecessary gauge creation and registration, and added unit tests covering both enabled and disabled configurations.


### 🔄 Open: submitted, awaiting maintainer review (not yet merged)

| PR | Project | What it fixes | Status |
|---|---|---|---|
| [**#1733**](https://github.com/NASA-PDS/validate/pull/1733) | NASA-PDS/validate | Thread safety in `AggregateManager` ([issue #1620](https://github.com/NASA-PDS/validate/issues/1620)) | Open; CI and quality gate passing, review requested |
| [**#45**](https://github.com/atlassian/openapi-request-validator/pull/45) | Atlassian openapi-request-validator | OpenAPI 3.1 exploded array parameter validation ([issue #40](https://github.com/atlassian/openapi-request-validator/issues/40)) | Open; CLA signed, awaiting review |

- **[NASA-PDS/validate #1733](https://github.com/NASA-PDS/validate/pull/1733) — Thread safety in `AggregateManager`.** The class held static mutable state and leaked `ArrayList` return types. I added a shared lock around modifications to the static ignore list, made `getIgnoreList()` return an unmodifiable snapshot so callers can't mutate it or iterate it unsafely during concurrent changes, declared `m_location` and `m_latestBundle` as `volatile` for cross-thread visibility, switched return types to the `List<Target>` interface (updating `Crawler` and `LocationValidator`), and added defensive copying in `Crawler`.
- **[Atlassian openapi-request-validator #45](https://github.com/atlassian/openapi-request-validator/pull/45) — OpenAPI 3.1 array parameters.** In 3.1, array schemas can arrive as generic `Schema` objects with their type stored in `getTypes()` instead of as `ArraySchema` instances, so array-specific validation was silently skipped for exploded query parameters. I added array detection that works for both 3.0 and 3.1 and added regression tests covering exploded query arrays, item validation and `maxItems` (9 new tests passing alongside 41 existing array tests). A related follow-up issue about whole-array keywords ([#48](https://github.com/atlassian/openapi-request-validator/issues/48)) was opened from this work.

---

## 🔬 Projects at a Glance

| Project | What it is | Stack | Highlight |
|---|---|---|---|
| [**FinCore**](#1--fincore--secure-payment-processing-platform) | Payment backend with wallets, ledger and Razorpay funding | Java 21, Spring Boot 4, PostgreSQL | 50,682 requests at up to 1,000 VUs, 0 failures (local) |
| [**SMTAP**](#2--smtap--secure-multi-tenant-audit-platform) | Multi-tenant audit platform with tamper-evident logs | Spring Boot, Angular, PostgreSQL | SHA-256 hash chain, 0.05 ms indexed audit query |
| [**ResearchPilot**](#3--researchpilot--agentic-research-intelligence-platform) | Agentic research intelligence platform | Python, LangGraph, FastAPI, Spring Boot, React, FAISS | 50 research tasks benchmarked; 90%+ completion, 95%+ tool reliability |
| [**ARP-GraphSAGE**](#4--adaptive-risk-aware-graphsage) | Illicit Bitcoin wallet detection with GNNs | PyTorch Geometric | 99.70 F1 vs 82.34 for GraphSAGE baseline (Elliptic++) |
| [**AI Log Investigation**](#5--ai-based-log-investigation) | ML triage of Windows security logs | scikit-learn, SHAP, Gradio | Anomaly detection + explainable risk scoring |

---

### 1. 💳 FinCore — Secure Payment Processing Platform

**Java 21 · Spring Boot 4 · Spring Security · PostgreSQL · JPA · Razorpay · Docker · GitHub Actions · Grafana k6**

A payment backend built around transaction correctness, idempotency and concurrency control, with two separate money-movement paths: internal wallet-to-wallet transfers and external wallet funding through Razorpay.

- JWT authentication and role-based access control, with modular separation of auth, wallets, payments, ledger and gateway integration.
- **Idempotent payments** so client retries never create duplicate transactions.
- **Pessimistic wallet locking with deterministic lock ordering** to keep balances consistent under concurrent transfers and avoid deadlocks; atomic debit/credit with rollback.
- **Double-entry-style ledger** for traceability and balance auditing.
- **Razorpay integration** (Test Mode): server-side order creation, HMAC-SHA256 signature verification before any wallet credit, persistent gateway-transaction tracking and gateway-level idempotency.
- **Benchmarks (local):** the internal transfer path handled 50,682 requests at up to 1,000 virtual users with 0 failures (281.56 req/s). Razorpay order creation completed 999/999 requests at a controlled 2 req/s with 256.87 ms P95. Pushing harder returned HTTP 429s from Razorpay, which showed the external gateway, not the app, was the bottleneck.
- Containerized and deployed with a **GitHub Actions → Docker → GitHub Container Registry → Render** pipeline.

**[Repository](https://github.com/ravimnm/fincore-payment-platform)** · **[Live API](https://fincore-aeg6.onrender.com)**

<details>
<summary>Architecture</summary>
<p align="center"><img src="./assets/FinCore_arc.png" alt="FinCore architecture" width="100%"></p>
</details>

---

### 2. 🛡️ SMTAP — Secure Multi-Tenant Audit Platform

**Java 21 · Spring Boot · Spring Cloud Gateway · Angular 20 · PostgreSQL · JWT · Docker Compose**

A microservices audit and compliance platform (auth, audit, security and agent services behind an API gateway) for multi-tenant environments that need tamper-evident trails.

- **SHA-256 hash-chained audit logs** with an integrity-verification engine and an integrity anchor to detect chain-rewrite attacks; integrity checks caught 100% of simulated database-level tampering.
- Tenant-aware authorization from JWT identity and tenant context.
- Investigation timelines (per user, tenant and device) correlating audit and security events.
- Agent service for ingesting application, Windows, Linux, Nginx and Apache logs.
- **Performance:** ~18 ms audit-write latency; 0.05 ms indexed audit query using a composite `(tenant_id, timestamp)` index confirmed by execution plans. A 1,000-user k6 stress test peaked at 316 req/s and exposed saturation (95% success, 3.76 s P95), which gives a baseline for scaling work.

**[Repository](https://github.com/ravimnm/secure-multi-tenant-audit-platform)**

<details>
<summary>Dashboard & architecture</summary>
<p align="center"><img src="./assets/smtap-dashboard.png" alt="SMTAP dashboard" width="100%"></p>
<p align="center"><img src="./assets/smtap-architecture.jpg" alt="SMTAP architecture" width="100%"></p>
</details>

---
### 3. 🔬 ResearchPilot — Agentic Research Intelligence Platform

**Python · LangGraph · LangChain · FastAPI · Java · Spring Boot · React · FAISS · BM25 · RRF · Cross-Encoder · Groq**

An agentic research intelligence platform designed to automate scholarly investigations through autonomous research planning, dynamic tool selection, hybrid retrieval, evidence analysis, and citation-grounded synthesis.

- **Agentic orchestration:** Stateful LangGraph workflows for research planning, question decomposition, dynamic tool selection, conditional execution, and bounded reflection.
- **Hybrid retrieval:** Combines dense vector search using FAISS, BM25, Reciprocal Rank Fusion, and cross-encoder reranking.
- **Multi-source discovery:** Integrates OpenAlex, arXiv, and Semantic Scholar for scholarly publication discovery and aggregation.
- **Evidence intelligence:** Extracts research methodologies, datasets, experimental findings, limitations, and contributions with claim-to-source attribution.
- **Research memory:** Maintains persistent research context, execution history, and workflow checkpoints for continuity across investigations.
- **Agent observability:** Tracks execution steps, tool-call reliability, retrieval effectiveness, latency, and token consumption.
- **Initial benchmark (50 research tasks):** 90%+ research task completion, 95%+ tool-call reliability, 85%+ citation correctness, and 80%+ Recall@10.

**[Repository](https://github.com/ravimnm/research-pilot)**

<details>
<summary>Architecture</summary>
<p align="center"><img src="./assets/rrre_arc.png" alt="RRRE architecture" width="100%"></p>
</details>

---

### 4. 🧠 Adaptive Risk-aware GraphSAGE

**Python · PyTorch · PyTorch Geometric · GNNExplainer · scikit-learn**

Graph learning for detecting illicit wallets in Bitcoin transaction networks (Elliptic++ dataset). Academic team project; I built the feature engineering, model, training and explainability pipeline.

- **Flow Dynamics Representation Module (FDRM):** engineered structural, transaction-flow, behavioral, temporal and connectivity features plus a composite flow-risk score.
- **Adaptive risk gate** (learned feature-wise gating), residual connections, L2-normalized embeddings, focal loss for class imbalance, neighbor sampling and mixed-precision training.
- Compared against GCN, GAT and GraphSAGE baselines:

| Model | Accuracy | F1 |
|---|---|---|
| GCN | 40.62 | 43.83 |
| GAT | 70.76 | 51.06 |
| GraphSAGE | 85.82 | 82.34 |
| **ARP-GraphSAGE** | **99.69** | **99.70** |

- **GNNExplainer** to surface influential neighbor wallets, edges and subgraphs behind each prediction.

**[Repository](https://github.com/ravimnm/blockchain-wallet-risk-prediction)**

<details>
<summary>Architecture</summary>
<p align="center"><img src="./assets/blockchain-architecture.png" alt="ARP-GraphSAGE architecture" width="100%"></p>
</details>

---

### 5. 🔍 AI-Based Log Investigation

**Python · scikit-learn · Isolation Forest · Random Forest · SHAP · LIME · Gradio**

An ML pipeline that helps SOC analysts triage Windows security logs, from ingestion to investigation output.

- Behavioral feature engineering: event frequency, rarity, burst activity, privilege-related behavior and temporal patterns.
- **Isolation Forest** for unsupervised anomaly detection, **Random Forest** for supervised risk classification, and a risk-scoring workflow that prioritizes events for investigation.
- **SHAP/LIME explanations** for why an event was flagged; Gradio interface for uploading logs and reviewing flagged entries.

**[Repository](https://github.com/ravimnm/ai_based_log_investigation)**

<details>
<summary>Architecture</summary>
<p align="center"><img src="./assets/ai-log-investigation-architecture.png" alt="Log investigation architecture" width="100%"></p>
</details>

---

## 🛠️ Technical Skills

**Backend & Systems:** Java · Spring Boot · Spring Security · REST APIs · JPA/Hibernate · Microservices · Concurrency & Thread Safety

**Databases & Infrastructure:** PostgreSQL · MongoDB · Redis · Docker · GitHub Actions · Linux · Maven

**Security & Observability:** JWT · RBAC · Audit Logging · Threat Detection · ELK Stack · Security Telemetry

**Machine Learning:** Python · scikit-learn · PyTorch · PyTorch Geometric · GraphSAGE · Random Forest · Isolation Forest · SHAP · LIME · GNNExplainer

**Information Retrieval & GenAI:** FAISS · BM25 · Reciprocal Rank Fusion · Cross-Encoder Reranking · Sentence Transformers · RAG · FastAPI · Groq

**CS Fundamentals:** DSA · OOP · DBMS · Operating Systems · Computer Networks · Concurrency

---

## 🎓 Certifications

- **Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate**
- **NPTEL — Large Language Models** (Silver)
- **NPTEL — Introduction to Deep Learning** (Elite)
- **NPTEL — AI: Search Methods for Problem Solving** (Elite)
- **NPTEL — Internet of Things** (Top 2%)

---

## 💻 Problem Solving

**LeetCode:** 250 problems solved · 76.82% acceptance · Easy 85 · Medium 149 · Hard 16

Strongest areas: Dynamic Programming, Backtracking, Hash Tables, Trees, Arrays, Two Pointers, Strings. [View profile](https://leetcode.com/u/ravimnm28/)

---

> **Engineering principle:** security, correctness, auditability and observability belong in the architecture, not in an afterthought.
