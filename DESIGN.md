# System Design – PrepNova

All terminology in this document follows [UBIQUITOUS_LANGUAGE.md](UBIQUITOUS_LANGUAGE.md).

---

## 1. Five Business Rules Enforced by PrepNova

1. **Candidate and Document Isolation:** A `Candidate` must never read, search, rehydrate, delete, or start an `InterviewSession` using another `Candidate`'s `Resume`, `JobDescription`, `DocumentChunk`, or `InterviewSession` (`backend/src/controllers/resume.controller.js:238-244`, `backend/src/controllers/interview.controller.js:175-193`, `AIService/app/services/vectorstore/chroma_store.py:240-246`).
2. **Context-Grounded Question Generation:** Every `SectionBatch` and `PrimaryQuestion` must be grounded in the active `ContextMode` sources (`Resume`, `JobDescription`, and/or `RoleKnowledge`) retrieved from ChromaDB (`AIService/app/services/interview/graph.py:2280-2332`).
3. **Sequential Interview Progression:** An `InterviewSession` must advance one `PrimaryQuestion` or `FollowUpQuestion` at a time while `status === "in_progress"`; `Non-Answer` and skipped turns must never trigger a `FollowUpQuestion`, and completed or evaluating sessions must reject further answer or skip submissions (`backend/src/controllers/interview.controller.js:1063-1126`, `1233-1244`).
4. **Consistent, Tamper-Resistant Evaluation:** Every `Answer` in an `InterviewSession` must be paired by `questionIndex` to its corresponding question, evaluated against the 5-dimension rubric (`correctness`, `clarity`, `depth`, `relevance`, `completeness`) with `Resume`/`JobDescription` context when available, and any skipped turn or `Non-Answer` must receive `0` regardless of LLM output (`backend/src/controllers/interview.controller.js:647-735`, `AIService/app/services/interview/graph.py:2805-2879`).
5. **Valid Completion & Idempotent Final Report Generation:** A `FinalReport` may only be generated after at least one question has been answered or skipped, and once an `InterviewSession` reaches `completed` with a `FinalReport`, subsequent completion or retry requests must return the persisted `FinalReport` without regenerating or overwriting it (`backend/src/controllers/interview.controller.js:1312-1357`).

---

## 2. Three Design Decisions

### Decision 1: Section-Wise `InterviewBlueprint` + `SectionBatch` Generation with Runtime `FollowUpQuestion` Separation
- **Principle Applied:** Single Responsibility Principle (SRP) & Separation of Concerns.
- **Exact Code Location:** `AIService/app/services/interview/graph.py:1327` (`plan_interview_blueprint`), `AIService/app/services/interview/graph.py:2234` (`generate_section_batch`), `AIService/app/services/interview/graph.py:2488` (`decide_runtime_follow_up`), and `backend/src/controllers/interview.controller.js:295-315`, `908-1190`.
- **Previous Implementation:** Earlier iterations used turn-by-turn single-question generation (`generate_next_turn` in `graph.py`), invoking the LLM synchronously on every candidate answer to decide and draft the next question.
- **Current Implementation & Why Changed:** Refactored (commits `0176096`, `91f8b3e`, `5190d2b`) into four distinct responsibilities: (1) planning the `InterviewBlueprint`, (2) pre-generating an ordered `SectionBatch` per `InterviewSection` with deduplication and filler removal, (3) making a lightweight runtime `decide_runtime_follow_up` check after each `Answer`, and (4) running `evaluate_full_session` once at the end. This eliminates per-turn question-generation latency, guarantees exact `SectionBudgetMode` adherence, and prevents duplicate questions within a section.

### Decision 2: Pluggable OAuth/OIDC Provider Adapter & Registry
- **Principle Applied:** Open/Closed Principle (OCP) & Strategy Pattern.
- **Exact Code Location:** `backend/src/oauth/providers/base.provider.js:6-48` (`BaseOAuthProvider`) and `backend/src/oauth/providers/index.js:5-38` (`getProvider`, `registerProvider`).
- **Previous Implementation:** Designed during OAuth introduction (commit `d35bd8a`) to avoid coupling `oauth.controller.js` and `oauth.service.js` to provider-specific URL construction, PKCE token exchange, and JWKS verification branches.
- **Current Implementation & Why Changed:** `oauth.service.js` interacts solely with the `BaseOAuthProvider` contract (`getAuthorizationUrl`, `exchangeCode`, `verifyIdToken`, `getUserIdentity`), while concrete adapters (`GoogleOAuthProvider`, `GitHubOAuthProvider`) are registered in `providers/index.js`. New identity providers can be added without modifying the OAuth controller or state/PKCE orchestration.

### Decision 3: Multi-Collection `ChromaStore` Isolation with Durable MongoDB `DocumentChunk` Rehydration
- **Principle Applied:** Separation of Concerns & Ephemeral-Infrastructure Resilience.
- **Exact Code Location:** `AIService/app/services/vectorstore/chroma_store.py:21-220` (`ChromaStore`), `backend/src/models/DocumentChunk.js:4-45`, and `backend/src/controllers/resume.controller.js:76-102`, `314-374`.
- **Previous Implementation:** Initially (commit `944d937`), all vectors were stored in a single `prep_nova` ChromaDB collection without durable embedding backup in MongoDB.
- **Current Implementation & Why Changed:** Evolved (commits `de87ab0`, `7324b0a`) into three dedicated ChromaDB collections (`prepnova_resumes`, `prepnova_jds`, `prepnova_role_kb`) plus durable storage of `DocumentChunk` records (including 384-d embeddings) in MongoDB. When an ephemeral AI container restarts and loses local `data/chroma`, `rehydrateResume` restores vectors idempotently via `/rag/rehydrate` without re-invoking the HuggingFace embedding model.

---

## 3. Architectural Boundary

- **Core Business Logic:** Lives in the Node.js/Express domain layer (`backend/src/controllers/interview.controller.js`, `backend/src/validators/interview.validator.js`, `backend/src/models/InterviewSession.js`) and the AI interview domain workflows (`AIService/app/services/interview/graph.py`).
- **External Dependencies:** Python FastAPI microservice transport, Groq LLM API (`langchain_groq`), HuggingFace `BAAI/bge-small-en-v1.5` embeddings, ChromaDB vector storage, and PyMuPDF/Tesseract OCR.
- **Boundary Interface:**
  1. `AiServiceClient` (`backend/src/services/aiService.client.js:58-534`) is the sole HTTP boundary between Express domain controllers and the Python AI microservice. It enforces `X-AI-Service-Key` authentication, timeouts, request/response contract translation, and `normalizeAiServiceError` (`backend/src/services/aiService.client.js:26-56`), which converts `ECONNREFUSED`, timeouts, and Python exceptions into clean `503`/`504`/4xx errors without leaking Python tracebacks.
  2. Inside `AIService`, `LLMClient` (`AIService/app/services/llm/client.py:4-16`) isolates Groq API configuration (`groq_model`, `groq_api_key`, retries) from `graph.py`.
- **Protected Dependency:** This boundary protects the Express interview orchestration and MongoDB persistence from LLM provider outages, Python/LangGraph runtime changes, and vector-store implementation details.

---

## 4. AI Usage Disclosure

- **AI Tools Used & Purpose:**
  - **Antigravity (AI Coding Assistant):** Used for codebase auditing, identifying business-rule edge cases, generating unit test scaffolding, and drafting technical documentation.
  - **Groq LLM (`ChatGroq` in runtime product):** Used inside `AIService` for structured resume/JD extraction, `SectionBatch` generation, runtime `FollowUpQuestion` decisions, and `FinalReport` evaluation.
- **Rejected AI Suggestion & Reason:**
  - **Rejected Suggestion:** Creating a separate controller and `InterviewSession` flow exclusively for `selected_sections` topic practice (duplicating session creation, turn advancement, and evaluation endpoints) instead of extending the unified `InterviewBlueprint` + `SectionBatch` pipeline.
  - **Reason for Rejection:** Duplicating the interview lifecycle would have violated DRY, split `InterviewSession` persistence into incompatible schemas, and doubled maintenance of progression and evaluation rules. Instead, both `complete` and `selected_sections` `PracticeScope` modes share the same `InterviewBlueprint` and `SectionBatch` state machine.
