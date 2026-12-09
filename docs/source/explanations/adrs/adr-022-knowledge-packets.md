# ADR-022: Leaver knowledge is stored as typed, linked knowledge packets

| Field | Value |
|---|---|
| **Status** | `Proposed` |
| **Date** | 2026-12-09 |
| **Deciders** | Full Team (AI Lead and Backend Lead for the contract) |
| **Supersedes** | - |
| **Superseded by** | - |

---

## Context

The exit interview produces answers that the interviewing agent records with `record_answer`. Stored as flat text and embedded like any other artifact, they cannot be told apart from repository text. The indexed `Chunk` knows its file, position, source system and projects, but not who knew it, what kind of knowledge it is, or what it relates to. Three questions the research project wants to answer have no good answer today:

- "What did this person know?" can only be asked as "which text is similar to this question?".
- A successor or agent that finds an answer cannot follow it to the related file, ticket, decision or person.
- Knowledge from an interview and knowledge exported from a leaver's own AI agent (`agent_memory` in the exit-interview benchmark) are not distinguishable by provenance, so they cannot be weighted or filtered.

Constraints in the current code:

- The AI service is deliberately never told who the leaver is. The backend sends files and findings only, and people appear as keyed, project-scoped pseudonyms (`P-` plus 12 hex digits, `Pseudonyms`). Names, emails and identity links (`person_alias`) stay in the backend.
- Retrieval is fail-closed on project: a chunk with no project is invisible.
- Chroma metadata holds flat scalars only. The AI service keeps ingestion metadata in SQLite. The backend (Postgres, Flyway) owns projects, members and permissions.
- No MCP server exists. The interview tools (`record_answer`, `check_records`, `departure_risk`, `knowledge_probes`, `interview_progress`) are named in the interview persona but not implemented in the backend.

## Decision Drivers

- A person's knowledge must be searchable as a unit, and every item must trace to where it came from.
- Items must link to the files, tickets, pages, decisions and other items they concern.
- The AI service must not learn identities; the pseudonym boundary stays.
- Existing retrieval, project filtering and deletion semantics must keep working.
- Deliverable within two weeks without new infrastructure to operate.
- The benefit of structure must be measurable against the flat baseline.

## Considered Options

- **Option A** - Flat chunks with richer metadata (`subject`, `kind`)
- **Option B** - Knowledge packets plus typed links in the existing stores (SQLite tables and the vector store)
- **Option C** - A graph database for packets and links

## Decision

**Proposed option: Option B.** A packet is one self-contained claim with a subject, kind, anchors, provenance and confidence. Links between packets, and from packets to files, tickets and pages, are rows in a link table. Each active packet is also embedded as a normal chunk so retrieval is unchanged. A person's "digital twin" is a view, the packets of one subject plus their one-hop neighbours, not a separate stored object.

## Rationale

Option B is the smallest change that gives per-person search, provenance and navigable links, because it reuses the retrieval path that already enforces project scope, hybrid ranking, citations and tombstoned deletion. Option C is the better shape for deep traversal, but the expected graph is one or two hops, and a new service would have to be run, secured and migrated. The link table is a clean migration source if that changes. Option A is cheapest but cannot express links, and Chroma metadata cannot hold a list of related ids.

## Pros and Cons of the Options

### Option A - Flat chunks with richer metadata

- ✅ No new tables, smallest change.
- ❌ No links, so nothing to navigate from an answer.
- ❌ "Twin" would be a metadata filter only; no confidence or supersession lifecycle.

### Option B - Packets and links in the existing stores

- ✅ Per-person search is a filter applied before `top_k`, as `VectorStore.query` already requires.
- ✅ Provenance, confidence and supersession are first-class.
- ✅ Existing retrieval, citations, revocation and project scoping apply unchanged.
- ❌ Adds two tables and a package to the AI service, and a cross-repo contract.
- ❌ Graph traversal beyond a few hops is awkward in SQLite.
- ❌ Packet quality depends on the extraction prompt (statement, kind, anchors).

### Option C - Graph database

- ✅ Native traversal and graph analytics.
- ❌ A new service to operate, secure and back up; new query language for the team.
- ❌ Packets would need synchronising with the vector store for retrieval.

## Schema

**Packet**

| Field | Type | Notes |
|---|---|---|
| `id` | `pkt-` + sha256 of project, subject, kind and normalised statement | Deterministic: recording the same fact again updates it. |
| `project_id` | project key | Required; retrieval stays fail-closed. |
| `subject_ref` | opaque string | The pseudonym or member id of whose knowledge it is. Never an email or name. |
| `kind` | enum | `decision`, `rationale`, `process`, `gotcha`, `system`, `contact`, `workaround`, `open_issue`. |
| `statement` | text | One self-contained claim; this is what is embedded. |
| `detail` | text, optional | Longer answer, quote or steps. |
| `anchors` | list | What it is about; may be empty for knowledge with no trace. |
| `provenance` | object | `origin` (`interview`, `agent_memory`, `upload`, `derived`), session and question ids. |
| `confidence` | enum | `confirmed` (leaver confirmed the read-back), `stated`, `inferred` (derived from artifacts, never from the person). |
| `status` | enum | `active`, `superseded`, `retracted`. Corrections supersede; nothing is deleted silently. |
| `visibility` | enum | `project` or `managers`. |

**Anchor:** `system` (existing `SourceSystem`), and any of `repository`, `path`, `line`, `artifact_id`, `external_id`. It reuses the vocabulary of `Chunk`, so a packet resolves to the citations the Buddy already renders.

**Link:** `from_id`, `to_id` (a packet id or `entity:<kind>:<id>`), `type` (`about`, `explains`, `depends_on`, `contradicts`, `supersedes`, `owned_by`, `see_also`), `created_by` (`interview`, `extraction`, `manual`). Files, tickets, pages and people are not copied into the AI service; they stay anchors and refs.

**Storage:** `knowledge_packet` and `knowledge_link` tables beside `artifacts` in the AI service's metadata store, indexed by `(project_id, subject_ref)` and `(project_id, kind)`. Each active packet is also stored as one chunk (`artifact_type = knowledge_packet`) with `subject_ref`, `kind` and `confidence` in its metadata. Superseding or retracting uses the existing tombstoned delete.

## Contract (cross-repo)

AI service REST, project-scoped and called by the backend: `POST /knowledge/packets` (upsert with links), `POST /knowledge/search` (`query`, optional `subject_ref`, `kind`, `anchor`), `GET /knowledge/packets/{id}`, `GET /knowledge/packets/{id}/related`, `GET /knowledge/subjects/{ref}` (the twin view).

MCP tools, served through the backend so authorisation stays in one place: `search_knowledge`, `get_knowledge`, `get_related`, `knowledge_about`, `person_knowledge`, `record_knowledge`. The interview's `record_answer` becomes `record_knowledge` with `origin = interview`.

## Consequences

- Positive: per-person and per-topic search, provenance on every item, navigable links, the same project isolation as the rest of retrieval.
- Positive: the interview planner can search packets before asking, so people are not asked what they already told.
- Negative: a new contract (R12) needing contract tests on both sides, and an extraction prompt that needs its own evaluation.
- Negative: SQLite limits the graph to shallow traversal. The link table is the migration source if a graph database is needed later.
- Privacy: the AI service stores only `subject_ref`. Pseudonyms are project-scoped, so one person cannot be joined across projects through packets. `person_knowledge` and `visibility = managers` require PM or Admin.

## Evaluation

Extend the exit-interview benchmark, which already has an answer key: **packet fidelity** (share of recorded packets whose statement matches a fact), **anchor accuracy** (share anchored to the fact's file and line), and **per-person recall** (facts held by one persona found through `search_knowledge(person)` versus flat-chunk retrieval). This gives a measured answer to whether the structure is worth its cost.

## Open Questions

1. Is `subject_ref` the pseudonym or a stable member id? The pseudonym keeps research exports consistent; the member id is simpler for the UI.
2. May a successor see packets about their own tasks without being a PM?
3. Who may retract or edit a packet, and does moving `stated` to `confirmed` require the leaver?
4. Do packets live in the AI service (proposed, because search and embedding are there) or in the backend database?
5. How are agent-memory exports ingested: file upload, or the agent calls `record_knowledge`?
