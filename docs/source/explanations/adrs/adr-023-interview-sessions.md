# ADR-023: The exit interview is a backend-owned session driven by the stateless agent loop

| Field | Value |
|---|---|
| **Status** | `Proposed` |
| **Date** | 2026-12-09 |
| **Deciders** | Full Team (Backend Lead and AI Lead for the contract) |
| **Supersedes** | - |
| **Superseded by** | - |

---

## Context

The AI service can already plan an interview (`/offboarding/interview-questions`), find lines worth asking about (`/offboarding/knowledge-probes`), check the records (`/offboarding/records-check`) and serve the interview prompt (`/offboarding/interview-prompt`). The backend plans the interview for the project manager, but nothing lets the leaving person *take* it:

- There is no record of who is leaving and when. The leaving list in the frontend is demo data.
- There is no interview session, no chat endpoint, and nowhere to keep what the leaver says.
- The five tools named in the interview prompt (`departure_risk`, `knowledge_probes`, `check_records`, `record_answer`, `interview_progress`) are not served by the backend.
- The agent endpoint always used the onboarding buddy's persona. The AI change that adds `interviewMode` (sprintstart-ai, `feat/interview-agent-mode`) lets the same stateless loop run the interview.

Constraints: the AI service never learns who the leaver is (ADR-022, `Pseudonyms`); every new table needs an ADR (R16); the backend already runs a streaming agent loop for the buddy (`BuddyAgentLoop`) that executes backend tools on behalf of the caller.

## Decision Drivers

- The leaver can start, pause and resume an interview in the app, and sees the agent's questions as they are written.
- What the leaver confirms is stored once, in a form ADR-022's knowledge packets can be built from.
- The pseudonym boundary holds: the AI service receives files, findings and the leaver's own words, never their identity.
- Reuse the streaming loop instead of a second one.
- The project manager sees progress without having to read transcripts.

## Considered Options

- **Option A** - Reuse buddy sessions with a `kind` column
- **Option B** - A new `interview` backend module with its own tables, reusing the agent loop (chosen)
- **Option C** - A stateless interview: the frontend keeps the transcript, nothing is stored but answers

## Decision

**Option B.** A new Spring Modulith module `interview`, depending on `offboarding`, `ingestion :: api`, `user :: api`, `assistant :: external` and `shared`.

### Tables (Flyway)

| Table | Columns |
|---|---|
| `departure` | `id`, `project_id`, `member_id`, `last_day`, `step` (`MARKED`, `INTERVIEW_READY`, `KNOWLEDGE_ADDED`, `COMPLETE`), `created_at`, `created_by` |
| `interview_session` | `id`, `departure_id`, `status` (`OPEN`, `ENDED`), `summary`, `started_at`, `ended_at` |
| `interview_message` | `id`, `session_id`, `ordinal`, `role` (`USER`, `ASSISTANT`), `content`, `created_at` |
| `interview_answer` | `id`, `session_id`, `probe_ref` (file, line), `question`, `answer`, `confidence` (`CONFIRMED`, `STATED`), `recorded_at` |

`interview_answer` is what ADR-022 turns into packets (`kind`, `anchors` from `probe_ref`, provenance `interview`). Until that ADR is accepted, answers stay here and are not indexed.

### Endpoints

Leaver side, authorised by the signed-in user being the departing member:

| Endpoint | Purpose |
|---|---|
| `GET /api/v1/me/interview` | Their open departure and its session, if any |
| `POST /api/v1/me/interview/sessions` | Start, or resume the open session; the agent's opening message is already in the returned session |
| `GET /api/v1/me/interview/sessions/{id}` | Messages, answers and progress |
| `POST /api/v1/me/interview/sessions/{id}/messages` | Send a message; the reply streams as server-sent events in the buddy's event format (`token`, `tool_use`, `done`) |
| `POST /api/v1/me/interview/sessions/{id}/end` | End the session; moves the departure to `KNOWLEDGE_ADDED` |

Project-manager side (PM or ADMIN of the project):

| Endpoint | Purpose |
|---|---|
| `GET /api/v1/projects/{projectId}/offboarding/departures` | Departures with step and interview progress |
| `POST /api/v1/projects/{projectId}/offboarding/departures` | Mark a member as leaving with a last day |
| `PATCH /api/v1/projects/{projectId}/offboarding/departures/{id}` | Change the last day or step |
| `GET /api/v1/projects/{projectId}/offboarding/departures/{id}/answers` | The confirmed answers, without the transcript |

### Tools

The backend serves the five tools to the agent loop. Tool results never contain the leaver's identity:

| Tool | Backend does |
|---|---|
| `departure_risk` | Reads the risk map for the leaver's pseudonym; returns areas and files only |
| `knowledge_probes` | Reads the files from ingestion and calls AI `/offboarding/knowledge-probes` |
| `check_records` | Calls AI `/offboarding/records-check` |
| `record_answer` | Inserts an `interview_answer` |
| `interview_progress` | Counts probes asked, answered and open for the session |

The turn calls the AI agent endpoint with `interviewMode: true` on every hop and the five tools as `backendTools`.

### Frontend

A page at `/interview` for a user with an open departure: a chat with the agent, a progress side panel (answered, open, not known), a pause control, and an end button. The page streams replies and shows what was recorded as it happens.

## Consequences

**Positive:** one agent loop for both conversations; answers are structured from the first day; the PM sees progress and answers without reading private conversation; the AI service stays identity-free.

**Negative:** four tables and a module to maintain; the transcript of a leaver is personal data and needs a retention rule; duplicated message and session shapes next to the buddy's.

## Open Questions

1. Who may read the transcript: only the leaver, or also the PM on request?
2. Retention of `interview_message` after the departure is `COMPLETE`.
3. May the leaver edit or retract a recorded answer afterwards? ADR-022 asks the same about packets.
4. The leaver's own words reach the model provider. Is the provider terms review enough, or does the leaver need to be told explicitly before starting?
5. Is a second session after `ENDED` allowed, for a leaver who remembers more later?
