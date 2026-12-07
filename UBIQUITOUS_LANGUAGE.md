# Ubiquitous Language – PrepBuddy

This document defines the canonical domain terminology used across PrepBuddy's React frontend, Node.js/Express backend, MongoDB schemas, and Python FastAPI AI microservice.

---

## Core Domain Terms

### 1. Candidate
- **Definition:** An authenticated user who uploads documents, configures interview sessions, submits answers, and reviews evaluation reports.
- **Aliases to avoid:** `Client`, `Member`, `Player`, `AccountHolder`
- **Named in code at:**
  - `backend/src/models/User.js:3` (`UserSchema`)
  - `backend/src/controllers/interview.controller.js:168` (`userId` resolved from `req.user`)

### 2. Candidate Document (`Resume` / `JobDescription`)
- **Definition:** A private, user-owned source artifact (PDF resume or job description text/PDF) extracted into structured JSON and indexed as vector chunks for Retrieval-Augmented Generation.
- **Aliases to avoid:** `File`, `Upload`, `Attachment`, `Asset`
- **Named in code at:**
  - `backend/src/models/Resume.js:3` (`ResumeSchema`)
  - `backend/src/models/JobDescription.js:3` (`JobDescriptionSchema`)
  - `AIService/app/schemas/document.py:4` (`InterviewDocument`)

### 3. Document Chunk
- **Definition:** A semantically segmented piece of a `Resume` or `JobDescription` paired with its 384-dimensional embedding vector, persisted durably in MongoDB for idempotent ChromaDB rehydration and scoped strictly by `userId` and `documentId`.
- **Aliases to avoid:** `Snippet`, `Segment`, `TokenBlock`, `VectorItem`
- **Named in code at:**
  - `backend/src/models/DocumentChunk.js:4` (`DocumentChunkSchema`)
  - `AIService/app/services/vectorstore/chroma_store.py:76` (`ChromaStore.add_documents`)

### 4. Role Knowledge
- **Definition:** Global, curated engineering competency documents indexed in the `prepnova_role_kb` collection to ground interviews when a target role is selected.
- **Aliases to avoid:** `RoleGuide`, `GlobalDocs`, `BenchmarkText`
- **Named in code at:**
  - `AIService/app/services/vectorstore/chroma_store.py:49` (`role_collection` / `prepnova_role_kb`)
  - `AIService/app/services/vectorstore/chroma_store.py:349` (`add_role_documents`)

### 5. Context Mode
- **Definition:** The combination of grounding sources active for an `InterviewSession` (`resume_jd_role`, `resume_jd`, `resume_role`, `resume`, `role_jd`, `jd`, `role`).
- **Aliases to avoid:** `InterviewType`, `InputMode`, `SourceType`
- **Named in code at:**
  - `backend/src/controllers/interview.controller.js:225` (`validModes`)
  - `AIService/app/schemas/interview.py:6` (`InterviewMode`)

### 6. Practice Scope (`practiceMode`)
- **Definition:** Whether an `InterviewSession` runs a full 7-section mock interview (`complete`) or targets only candidate-selected topics (`selected_sections`).
- **Aliases to avoid:** `FlowType`, `TrackMode`, `SessionType`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:196` (`practiceMode`)
  - `AIService/app/schemas/interview.py:42` (`practice_mode`)

### 7. Section Budget Mode (`questionCountMode`)
- **Definition:** The per-section primary question allocation policy (`"3"`, `"6"`, `"10"`, or `"dynamic"`).
- **Aliases to avoid:** `LengthMode`, `SizeSetting`, `TurnLimit`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:191` (`questionCountMode`)
  - `AIService/app/schemas/interview.py:93` (`QuestionCountMode`)

### 8. Interview Blueprint
- **Definition:** The structured, per-section plan generated at session start specifying applicable sections, objectives, competencies, and planned primary question counts.
- **Aliases to avoid:** `Syllabus`, `Outline`, `Script`, `Agenda`
- **Named in code at:**
  - `AIService/app/schemas/interview.py:118` (`InterviewBlueprint`)
  - `AIService/app/services/interview/graph.py:1327` (`plan_interview_blueprint`)

### 9. Interview Section & Section Batch
- **Definition:** A logical stage or technical topic of an `InterviewSession` (e.g., `introduction`, `projects`, `system_design`, `custom_*`) together with its ordered batch of generated `PrimaryQuestion` items.
- **Aliases to avoid:** `Category`, `Module`, `Stage`, `TopicGroup`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:43` (`SectionBatchSchema`)
  - `AIService/app/services/interview/graph.py:2234` (`generate_section_batch`)

### 10. Primary Question & Follow-Up Question
- **Definition:** A `PrimaryQuestion` is a planned question pre-generated inside a `SectionBatch`; a `FollowUpQuestion` is a runtime-generated probing question triggered by a substantive `Answer` (never on skipped or non-answers).
- **Aliases to avoid:** `Prompt`, `Query`, `SubQuestion`, `Probe`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:15` (`questionType: ["primary", "follow_up"]`)
  - `AIService/app/services/interview/graph.py:2488` (`decide_runtime_follow_up`)

### 11. Interview Session
- **Definition:** The stateful, user-owned lifecycle record (`in_progress`, `evaluating`, `completed`) tracking the `InterviewBlueprint`, `SectionBatch` items, `PrimaryQuestion`/`FollowUpQuestion` list, submitted `Answer` records, and `FinalReport`.
- **Aliases to avoid:** `Room`, `Attempt`, `Meeting`, `TestRun`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:137` (`InterviewSessionSchema`)
  - `backend/src/controllers/interview.controller.js:163` (`startInterview`)

### 12. Answer & Non-Answer
- **Definition:** A candidate's submitted response (or explicit skip) bound to a specific `questionIndex`; a `Non-Answer` is an empty, skipped, or explicit "don't know" response (e.g., `"idk."`, `"pass"`) that receives a `0` score and triggers no `FollowUpQuestion`.
- **Aliases to avoid:** `Reply`, `Submission`, `TranscriptEntry`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:59` (`AnswerItemSchema`)
  - `AIService/app/services/interview/graph.py:82` (`is_non_answer`)

### 13. Final Report
- **Definition:** The post-interview evaluation artifact containing the overall `finalScore`, 5-dimension rubric `categoryScores` (`correctness`, `clarity`, `depth`, `relevance`, `completeness`), `introEvaluation`, `sectionSummaries`, `strengths`, `areasOfImprovement`, and `preparationPlan`.
- **Aliases to avoid:** `ResultSheet`, `GradeCard`, `SummaryDoc`
- **Named in code at:**
  - `backend/src/models/InterviewSession.js:101` (`FinalReportSchema`)
  - `AIService/app/services/interview/graph.py:2805` (`evaluate_full_session`)

---

## Flagged Ambiguities & Precedence Rules

1. **Overloading of `"mode"` (`mode` vs. `practiceMode` vs. `questionCountMode`):**
   - *Ambiguity:* The codebase uses `"mode"` for three unrelated concepts: context source combination (`mode` / `interviewMode`), interview scope (`practiceMode`), and per-section question count (`questionCountMode` / `generationMode`).
   - *Winning Convention:* In documentation and new code, **`ContextMode`** refers to source combinations, **`PracticeScope`** (`practiceMode`) refers to `complete` vs. `selected_sections`, and **`SectionBudgetMode`** (`questionCountMode`) refers to `"3" | "6" | "10" | "dynamic"`. Existing API fields are preserved for backward compatibility.

2. **`"section"` vs. `"category"` vs. `"topic"`:**
   - *Ambiguity:* `frontend/src/constants/sections.js` and `README.md` refer to practice items as "categories" or "topics", while `QuestionItemSchema` has both `sectionId` (`"react_frontend"`) and `category` (`"Technical Concept"`).
   - *Winning Convention:* **`Interview Section`** (`sectionId`) is the canonical identifier across backend and AI service; `"category"` is reserved solely for display grouping in the UI.

3. **`"difficulty"` vs. `"level"` vs. `"difficultyLevel"`:**
   - *Ambiguity:* Request payloads accept `level`, Mongoose persists `difficulty`, and `getInterviewReport` returns both `difficulty` and `difficultyLevel`.
   - *Winning Convention:* **`difficulty`** (`beginner` | `intermediate` | `advanced`) wins across schemas and AI contracts.

4. **`"areasOfImprovement"` vs. `"weaknesses"` & `"sectionSummaries"` vs. `"sectionWiseEvaluations"`:**
   - *Ambiguity:* `FinalReportSchema` stores `areasOfImprovement` and `sectionSummaries`, while `getInterviewReport` also emits `weaknesses` and `sectionWiseEvaluations` for legacy UI consumers.
   - *Winning Convention:* **`areasOfImprovement`** and **`sectionSummaries`** are the canonical stored fields in `FinalReport`.
