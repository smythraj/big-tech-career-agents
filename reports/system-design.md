# System Design Coach

Generated: 2026-12-10T05:33:48+00:00 UTC

> Free deterministic coaching mode. No OpenAI API key is needed. Tasks and examples are prepared from a built-in curriculum; progress is only personalized when private Gist sync is configured.

## Interview exercise: Design a file storage service

**Requirements:** Upload, download and share large files safely.

## 45-minute interview structure

1. **5 min — Clarify:** functional and non-functional requirements, scope, traffic, latency and availability targets.
2. **5 min — Estimate:** requests/second, storage growth, bandwidth and hot-key risks. State assumptions.
3. **8 min — API and data model:** define core endpoints, identifiers, indexes, partition keys and consistency needs.
4. **12 min — Architecture:** draw clients, load balancer, services, database, cache, queue and dependencies.
5. **10 min — Deep dive:** choose one bottleneck and describe failure handling, scaling and operational visibility.
6. **5 min — Trade-offs:** state what you chose, alternatives, and why.

## Starting design

Multipart upload, metadata, download URL; object storage, metadata DB, CDN, permissions.

## Risks you must discuss

Discuss resumable uploads, integrity, versioning, access control, replication and lifecycle.

## Self-score (0–4 each)

- Requirements and assumptions: __ / 4
- API and data model: __ / 4
- Architecture and scale: __ / 4
- Reliability, security and observability: __ / 4
- Trade-offs and communication: __ / 4

**Readiness target:** 16/20 or higher on two different designs, with no category below 2. Record the score and the one weakest category in your dashboard.
