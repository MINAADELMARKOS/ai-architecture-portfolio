# Banking AI Platform | Capstone
Mina Adel Markos • AI Architecture Design • MLOps MENA Academy

**Proposed architecture, not an implemented bank platform.** A single Saudi banking domain: consented debit-card reactivation and internal marketing policy Q&A. Session 1 business case and three original ADRs retained. RAG is only for approved policies; never customer data. No payment, credit decision, autonomous agent or actual messaging.

## Deliverables
- [Architecture document (8 pages)](capstone/architecture-document.pdf)
- [Walkthrough deck (9 slides)](capstone/walkthrough-slides.pdf)
- [Editable C1, C2 and C3 diagrams](diagrams/) (draw.io and SVG)
- [Runnable PoC](poc/) and [ten-case evidence](poc/eval-results.json)
- [Demo walkthrough](capstone/banking-demo-new.mp4) — automated walkthrough using actual captured terminal output; not a personal live recording. Replace with your own screen recording if required.
- [Course mapping and existing design gaps](review/course-map.md)

## Run locally
Python 3.10+ only; no install, API keys or paid services. From `capstone/`:
```bash
cd poc
python app.py
python eval.py
```
Demo uses synthetic policies, SQLite, deterministic hashed-vector + lexical retrieval, extractive mock generation, local role fixtures, and mock dispatch. The test suite exits nonzero on failure. No real customer records, network calls or real banking integrations. Production multilingual semantic embeddings, PostgreSQL/pgvector, authentication, judge calibration, load/security testing, banking approvals and supplier assessment are proposed only. Optional local Ollama adapter is available; not exercised in recorded tests.

## Submission status
This package is published for review; instructor/custom-domain approval and portal submission are not verified. These folders are included in the existing repository without replacing Session 1. Verify the public GitHub URLs and submit the repository link before 25 Dec 2026 23:59 EET. The public repository must contain synthetic data only. If a personal 3–5-minute screen recording is mandatory, replace the automated demo link with your personal screen recording. Do not claim production compliance or live LLM evaluation.

### Known PoC limits
The local guard is intentionally a narrow regex heuristic, not full DLP; the local role fixture is not SSO. The mock dispatch models current flags, exact version, dual approval and duplicate campaign IDs; cross-campaign contact-frequency enforcement, approval expiry, real-time consent integration, and transactional outbox/recovery are production requirements, not proven by this demo. Retrieval gold assertions verify exact synthetic passage and source; multilingual semantic retrieval and judge-based generation quality are not demonstrated.
