# Handoff: offboarding and exit interview (2026-12-09)

Where the work stands, and what to do next on a machine with Docker.

## Branches and PRs

| Repo | Branch | State |
|---|---|---|
| Wiki | `adr-knowledge-packets` | PR #331, ADR-022 (knowledge packets), base `main` |
| Wiki | `adr-interview-sessions` | PR #332, ADR-023 (interview sessions), stacked on #331; retarget to `main` after #331 merges |
| sprintstart-ai | `feat/benchmark-packet-metrics` | PR #242, packet metrics for the exit-interview benchmark |
| sprintstart-ai | `feat/interview-agent-mode` | PR #243, `interviewMode` on the buddy agent request |
| sprintstart-frontend | `fix/e2e-backend-ref` | PR #343, e2e picks the backend branch from the PR base |
| sprintstart-frontend | `wip/offboarding-prototype` | No PR. Prototype on demo data, see below |

## Run the frontend prototype (no backend, no Keycloak)

```bash
cd sprintstart-frontend
git checkout wip/offboarding-prototype
npm install
VITE_DEMO=true npx vite --port 5173 --host 127.0.0.1
```

- `/offboarding`: tabs Leaving, History, Team map. Test data: `src/features/leaving/data.ts`.
- `/interview`: the leaver's chat with a scripted interviewer: `src/demo/demoInterview.ts`.
- `/pm-dashboard`: a compact Leaving card.
- Demo mode stubs sign-in as a project manager and answers `/api` calls in `src/demo/`. State is in memory; a reload resets it.
- The service in `src/services/interviewService.ts` already follows the ADR-023 endpoints.

Before it can be a real PR: fix the lint limits (functions over 60 lines, `autoFocus`, one unassociated label, a stringification warning in `src/demo/installDemo.ts`), add tests, decide whether demo mode stays in the repo, and replace the in-memory leaving store with the backend `departure` endpoints.

## To do, in order

1. Get ADR-023 reviewed. Its five open questions are the team's decision: transcript access, retention, retracting answers, telling the leaver about the model provider, a second session.
2. Backend `interview` module (Kotlin, Spring Modulith) per ADR-023:
   - Flyway migration for `departure`, `interview_session`, `interview_message`, `interview_answer`.
   - Leaver endpoints under `/api/v1/me/interview` and PM endpoints under `/api/v1/projects/{projectId}/offboarding/departures`.
   - The five tools: `departure_risk`, `knowledge_probes`, `check_records`, `record_answer`, `interview_progress`. Tool results must never contain the leaver's identity.
   - Reuse `BuddyAgentLoop` and `AgentAiClient`; send `interviewMode: true` on every hop (needs PR #243 merged or the branch checked out in the AI service).
   - Update the module's `package-info.java` allowed dependencies.
3. Run it for real: Docker for Postgres and Keycloak, backend on 8080, Keycloak on 8081, AI service running. The frontend dev server proxies `/api` and `/v1` to 8080 and `/auth` to 8081. Then turn off `VITE_DEMO` and try the interview against the real stack.
4. Frontend: switch the Leaving list and team map from demo data to the backend, then clean up and open the PR.
5. Later: knowledge packets (ADR-022) and MCP for outside agents, which would reuse the same five tools.

## Notes

- Repo rules apply: ADR before a new table (R16), tests first, no lint suppressions.
- The AI test suite has 4 image-ingest failures (`no such column: source_id`) that fail the same way on `dev`.
- Pushing over HTTPS here worked with `git -c credential.helper='!gh auth git-credential' push`; pushing workflow files needs the `workflow` scope (`gh auth refresh -h github.com -s workflow`).
- Design canvases: the Claude Design artifact `d2f9a9cf-a413-4ddd-a884-59e76eef2127` (departure hub, leaver interview, successor search, PM workspace).
