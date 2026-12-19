# Course-to-project traceability | 14 Dec 2026
Source: actual study-guide text retrieved from the six course folders; not recordings or a complete visual inspection of the diagram books. Page references follow the study-guide tables of contents. Do not publish proprietary course material; links and original summary only.

| Session | Source / chapters | AS-IS gap | Capstone response |
|---|---|---|---|
| 1 | [Architecture Views, Steps and Process](https://drive.google.com/file/d/13-Abw_khXPYcJMpi1zc1oT-1fAQGJ8Yc/view), ch 3–9 | Goals, four principles and three ADRs exist; rank NFRs and scope C4 | Section A, C1; approval pending |
| 2 | [AI System Building Blocks](https://drive.google.com/file/d/1UfyhwDvfb7bHmqQKUomJuxIfdgQUW0m0/view), parts 3–9 | No deployment, capacity, SLO or API contracts | Sections B/C; bank boundary, SQL, managed LLM only if approved |
| 3 | [Building Blocks in Motion](https://drive.google.com/file/d/1YOyc-uRSObF0FzvNA6vveDYRtcA9JPh7/view), parts 3–10 | Single campaign flow; no online retrieval | C3 split offline ingestion/batch vs online Q&A; 30-day threshold configurable |
| 4 | [LLM and RAG Architecture](https://drive.google.com/file/d/1SBF43uK0PREs920wfIBip7dtK5ngjqED/view), pp 13–24 | No document pipeline or retrieval guardrails | Policy-only RAG, input and output checks, no GraphRAG/fine-tuning |
| 5 | [From One Box to Services](https://drive.google.com/file/d/1Hy_de9xOxv9SL9pVG_IV1amD7jpcf9F1/view), pp 9–31 | No model gateway, SQL chat state or compaction | Shared pinned encoder, one app + worker, gateway fallback, last five turns and bounded summary |
| 6 | [Orchestration, Evaluation and GPU Capacity](https://drive.google.com/file/d/1vqMlYeEulK1IO-QJZkbQszROso54yRsY/view), pp 5–30 | Checklist but no actual regression harness or sizing | Existing scheduler, replayable manifest, golden cases, independent judge plan, latency/token/KV cost |

Original project: [Session 1 governance pack](https://github.com/MINAADELMARKOS/ai-architecture-portfolio/tree/main/assignments/session-01/Banking_AI_Design_Assignment). The original diagram shows bank CRM/transactions, daily inactivity check, offer list, marketer, generic AI draft, approval, final consent gate, SMS/push, results. It is a proposed system, not an existing bank implementation. The Python configuration check is not runtime evidence. Only Session 1 exists under assignments on main as inspected. Original ADR-02 remains valid for structured offers; new ADR-04 enables RAG exclusively for approved unstructured policies. Instructor approval of this extension has not been verified.
