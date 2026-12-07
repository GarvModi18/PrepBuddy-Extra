# PrepNova – IT643 Audit & Implementation Record

This document records all fixes, test additions, and documentation deliverables implemented during the IT643 compliance remediation (excluding deployment, external user evidence, and the `project-final` Git tag).

---

## 1. Business Rule & Code Quality Fixes

| Area | Issue Resolved | File(s) Modified |
|---|---|---|
| **Rule 1: Document Isolation** | `startInterview` previously stored an explicitly passed `resumeId` or `jdId` without rejecting foreign/missing documents. Added `404` (not found) and `403` (not owned by `userId`) checks. | `backend/src/controllers/interview.controller.js` |
| **Rule 1: AI Service Auth** | `POST /rag/search/user` in FastAPI lacked `verify_ai_service_key`. Added `dependencies=[Depends(verify_ai_service_key)]`. | `AIService/app/api/routes/rag.py` |
| **Rule 2: Role KB Grounding** | `generate_section_batch` skipped `prepnova_role_kb` when `resume_id` and `jd_id` were absent. Added `store.search_role(...)` fallback retrieval. | `AIService/app/services/interview/graph.py` |
| **Rule 3: Progression Guards** | `skipQuestion` did not reject `completed` sessions, and neither `followup` nor `skipQuestion` guarded against `evaluating` state. Added `400` state guards while preserving active interview flow. | `backend/src/controllers/interview.controller.js` |
| **Rule 4: Evaluation Context** | `finalizeSessionEvaluation` did not pass `userId`, and `evaluate_full_session` did not retrieve `resume_id`/`jd_id` chunks. Added `user_id` to `EvaluateSessionRequest` and context retrieval in `evaluate_full_session`. | `backend/src/controllers/interview.controller.js`, `backend/src/services/aiService.client.js`, `AIService/app/schemas/interview.py`, `AIService/app/services/interview/graph.py` |
| **Rule 5: Completion & Idempotency** | `endInterview` allowed report generation on 0-answer sessions, and `retryReport` could overwrite already-completed reports. Added minimum-answer check (`>= 1` answered/skipped) and idempotent completed-report return. | `backend/src/controllers/interview.controller.js` |
| **Code Smell Cleanup** | Removed duplicate `is_non_answer` function definition in `graph.py` (consolidated into one canonical implementation). | `AIService/app/services/interview/graph.py` |

---

## 2. Automated Test Additions

- **`backend/tests/unit/interview.scoring.test.js`:** Expanded from 2 basic assertions to full unit coverage of `finalizeSessionEvaluation` (index alignment, forced `0` score on `Non-Answer`/skipped turns, deterministic average overriding inflated LLM score), `endInterview` 0-answer guard, and `retryReport` idempotency.
- **`backend/tests/unit/interview.isolation_and_state.test.js`:** Added unit tests for `startInterview` cross-user `resumeId` rejection (`403`), missing `jdId` rejection (`404`), `skipQuestion` on `completed` session (`400`), and `followup` on `evaluating` session (`400`).
- **`AIService/tests/test_durability_and_security.py`:** Added `test_rag_search_user_requires_api_key` verifying `401` when `AI_SERVICE_API_KEY` is configured and header is missing.
- **`AIService/tests/test_section_batch.py`:** Added `test_generate_section_batch_queries_role_kb_when_no_docs` and `test_evaluate_full_session_injects_context`.

---

## 3. IT643 Root Documentation Deliverables

- **`UBIQUITOUS_LANGUAGE.md`:** Canonical domain glossary with `file:line` references, aliases to avoid, and flagged ambiguities (`mode` overloading, `section` vs `category`, `difficulty` vs `level`, `areasOfImprovement` vs `weaknesses`).
- **`DESIGN.md`:** 5 plain-English business rules, 3 design decisions with Git-verified before/after rationale and `file:line` citations, architectural boundary (`AiServiceClient` & `LLMClient`), and AI usage disclosure.
- **`TESTING.md`:** 5-rule-to-test mapping table, rule coverage summary (`5 of 5` unit tested), and weak test identification (`interview.batches.test.js:6-86`).
- **`README.md`:** Condensed local startup to 3 commands (`<= 5`), added live deployment header placeholder, and updated test counts.

---

## 4. Code Smell Remediation (Non-Breaking)

| Code Smell | Fix Applied | File(s) Modified |
|---|---|---|
| **Silent `catch` blocks** | Replaced empty `} catch (e) { /* ignore */ }` blocks in `startInterview` role resolution with `console.warn(...)` so DB lookup failures are observable without altering control flow. | `backend/src/controllers/interview.controller.js` |
| **Silent `except Exception: pass`** | Added `logger = logging.getLogger(__name__)` and replaced silent `pass` blocks in legacy mirror upsert and collection delete with `logger.debug(...)`. | `AIService/app/services/vectorstore/chroma_store.py` |
| **Deprecated `@app.on_event("startup")`** | Migrated FastAPI startup seeding to `@asynccontextmanager` `lifespan` handler, eliminating FastAPI `DeprecationWarning`. | `AIService/main.py` |
| **Stale bytecode cache** | Removed orphaned `AIService/app/services/context/__pycache__/planner.cpython-311.pyc` left behind after `planner.py` was removed. | `AIService/app/services/context/` |
| **Preserved Compatibility Items** | Intentionally retained `EvaluationItemSchema` and `getInterviewReport` legacy response aliases (`weaknesses`, `sectionWiseEvaluations`, etc.) and existing module exports so no frontend or integration consumers break. | Documented in `UBIQUITOUS_LANGUAGE.md` |

