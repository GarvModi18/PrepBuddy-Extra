# Testing Documentation – PrepNova

All rule names and domain terms in this document follow [UBIQUITOUS_LANGUAGE.md](UBIQUITOUS_LANGUAGE.md) and [DESIGN.md](DESIGN.md).

---

## Business Rules to Test Mapping

| # | Business Rule | Test `file:line` | Verification Scope / Blockers |
|---|---|---|---|
| 1 | **Candidate & Document Isolation** | `AIService/tests/test_durability_and_security.py:34-62`, `171-200`<br>`backend/tests/unit/documentChunk.test.js:90-140`<br>`backend/tests/unit/interview.isolation_and_state.test.js:34-68`<br>`backend/tests/integration/interview_flow.test.js:320-330` | Unit & ChromaDB isolation tests pass. Integration test (`interview_flow.test.js`) requires a running MongoDB instance at `127.0.0.1:27017`. |
| 2 | **Context-Grounded Question Generation** | `AIService/tests/test_section_batch.py:110-182`<br>`AIService/tests/test_contracts.py:1-90`<br>`backend/tests/unit/interview.contracts.test.js:1-60` | Verified with mocked `LLMClient` and `ChromaStore` (`search_role` & topic-only blueprint scoping). Live Groq LLM calls are mocked in unit tests to avoid network/API-key dependency. |
| 3 | **Sequential Interview Progression** | `backend/tests/unit/interview.isolation_and_state.test.js:70-104`<br>`backend/tests/unit/interview.followup.test.js:1-120`<br>`AIService/tests/test_followup_decision.py:1-120`<br>`backend/tests/unit/interview.batches.test.js:88-141` | Controller state guards (`completed`/`evaluating` rejection), `Non-Answer` follow-up suppression, and batch state transitions pass in unit tests. Full DB persistence tested in `interview_flow.test.js` (blocked without MongoDB). |
| 4 | **Consistent, Tamper-Resistant Evaluation** | `backend/tests/unit/interview.scoring.test.js:39-131`<br>`AIService/tests/test_section_batch.py:184-209` | Verified `finalizeSessionEvaluation` zeroing `Non-Answer`/skipped turns, overriding inflated LLM overall scores, and `evaluate_full_session` injecting `Resume`/`JobDescription` context with mocked `LLMClient` and `ChromaStore`. |
| 5 | **Valid Completion & Idempotent Final Report** | `backend/tests/unit/interview.scoring.test.js:133-167`<br>`backend/tests/integration/interview_flow.test.js:335-377` | Verified `endInterview` rejecting 0-answer sessions and `retryReport` returning cached `FinalReport` idempotently. End-to-end DB persistence in `interview_flow.test.js` requires MongoDB. |

---

## Summary Metrics

- **Rules Tested:** **5 of 5** business rules have automated unit test coverage (with live MongoDB integration tests blocked when `127.0.0.1:27017` is not running, and live Groq LLM responses mocked in unit tests).
- **Weak Test Identified:** `backend/tests/unit/interview.batches.test.js:6-86` — it constructs static JavaScript object literals (`introBatch`, `projectsBatch`) inside the test and passes them only to `validateSectionBatch(...)`, which validates static schema shape rather than exercising real `getOrGenerateSectionBatch` or `InterviewSession` persistence behavior.
