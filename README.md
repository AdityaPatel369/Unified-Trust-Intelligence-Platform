# UTIP — Unified Trust Intelligence Platform

A cybersecurity trust intelligence platform that evaluates URLs and other digital entities using deterministic security rules, threat-intelligence providers, reputation analysis, and explainable scoring.

The platform produces:

* Trust Score
* Confidence Score
* Risk Categories
* Evidence Report
* Score Breakdown
* Explainability Report

The system is designed around a security-first principle:

> Deterministic rules always execute before any machine learning component.

---

# Architecture Goals

* Explainable decisions
* Auditable scoring
* Provider-independent design
* Horizontal scalability
* API-first architecture
* Future AI/ML integration
* Enterprise-ready observability

---

# Monorepo Structure

```text
apps/
  dashboard/               React + TypeScript Dashboard
  extension/               Browser Extension (MV3)

services/
  gateway/                 API Gateway
  analyzer/                Analysis Worker
  evidence-store/          Evidence Persistence Service
  reputation-engine/       Historical Reputation Engine

packages/
  shared-types/            Shared JSON Schemas

  threat-intel/            Provider Adapters
  normalization/           Provider Result Normalization
  rules-engine/            Deterministic Security Rules
  scoring-engine/          Trust Scoring Logic
  explainability/          Evidence & Report Generation

infra/
  docker/
  github-actions/

docs/
  architecture.md
  api-contracts.md
  threat-model.md
  risk-taxonomy.md
  scoring-specification.md
  explainability-specification.md

migrations/
```

---

# Core Analysis Pipeline

```text
URL
 ↓
Gateway
 ↓
Cache Lookup
 ↓
Threat Intelligence Providers
 ↓
Normalization Layer
 ↓
Rules Engine
 ↓
Scoring Engine
 ↓
Explainability Engine
 ↓
Evidence Storage
 ↓
Response
```

---

# Future Scalable Pipeline

```text
Gateway
 ↓
Queue
 ↓
Analyzer Workers
 ↓
Evidence Storage
 ↓
PostgreSQL
```

Supported queues:

* RabbitMQ
* Redis Streams
* Kafka (future)

---

# Risk Taxonomy

Every provider must map findings into standardized categories.

```text
PHISHING
MALWARE
SCAM
SPAM
BOTNET
PUP
FAKE_STORE
CRYPTO_FRAUD
DATA_HARVESTING
SUSPICIOUS_REDIRECT
DOMAIN_ABUSE
BRAND_IMPERSONATION
```

---

# Trust Score

Represents overall trustworthiness.

```text
0-20    Critical Risk
21-40   High Risk
41-60   Moderate Risk
61-80   Low Risk
81-100  Trusted
```

---

# Confidence Score

Represents certainty of assessment.

Examples:

Trust = 85
Confidence = 20

Meaning:

Appears safe but limited evidence exists.

Trust = 20
Confidence = 95

Meaning:

Strong evidence indicates malicious activity.

---

# Explainability Requirements

Every result must include:

* Evidence sources
* Triggered rules
* Risk categories
* Score deductions
* Confidence factors

Example:

```json
{
  "trust_score": 68,
  "confidence_score": 91,
  "risk_categories": [
    "PHISHING"
  ],
  "rules_triggered": [
    "NEWLY_REGISTERED_DOMAIN",
    "SUSPICIOUS_REDIRECT"
  ],
  "score_breakdown": [
    {
      "rule": "NEWLY_REGISTERED_DOMAIN",
      "impact": -15
    }
  ]
}
```

---

# Storage

PostgreSQL stores:

* Scan history
* Provider responses
* Rule triggers
* Score history
* User accounts
* API quotas

Redis stores:

* Analysis cache
* Session cache
* Rate-limit state
* Deduplication keys

---

# Milestones

## Phase 1 — Foundation

1. Repository Structure
2. Backend Foundation
3. API Contracts
4. Shared Types
5. Docker Infrastructure

## Phase 2 — Analysis Engine

6. Threat Intelligence Interfaces
7. Normalization Layer
8. Rules Engine
9. Scoring Engine
10. Explainability Engine

## Phase 3 — Persistence

11. PostgreSQL Models
12. Evidence Storage
13. Scan History

## Phase 4 — API Layer

14. Analysis Endpoints
15. Authentication
16. Rate Limiting
17. Quota Management

## Phase 5 — User Interfaces

18. Browser Extension
19. React Dashboard

## Phase 6 — Production Readiness

20. Logging
21. Metrics
22. Tracing
23. Security Hardening
24. CI/CD

## Phase 7 — Intelligence Expansion

25. Reputation Engine
26. Historical Analysis
27. ML-Based Risk Detection
28. Entity Analysis Beyond URLs

```
```
