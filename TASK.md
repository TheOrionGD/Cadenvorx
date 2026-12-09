# Development Task Tracking — Cadenvorx

## 1. Completed Tasks
- [x] **Project Initialization & Renaming:** Renamed codebase to **Cadenvorx** (`8f3bb75`, `2430d54`).
- [x] **Database Schema:** Implemented multi-tenant PostgreSQL schema in `prisma/schema.prisma` with `WorkspaceRole`, `TaskStatus`, and `TaskCategory` enums.
- [x] **Authentication & RBAC:** Implemented Clerk middleware (`src/middleware.ts`) and tRPC `protectedProcedure` / `createWorkspaceProcedure` (`src/server/trpc.ts`).
- [x] **tRPC Routers:** Implemented `workspacesRouter`, `tasksRouter`, `aiRouter`, and merged `appRouter` (`src/server/routers/`).
- [x] **App Router Views:** Created `/login`, `/workspaces`, and 10+ workspace sub-routes under `src/app/workspaces/[workspaceId]/`.
- [x] **Services & Agents:** Implemented `TriageAgent`, `ReassignmentAgent`, `SecondBrainAgent`, `SandboxRunner`, `notifications.ts`, and `time-tracker.ts`.
- [x] **Test Scaffolding:** Added `tests/integration/assignment.test.ts` (Vitest) and `tests/e2e/login.spec.ts` (Playwright).

## 2. In-Progress Tasks
- [ ] **Documentation Alignment:** Maintaining synchronized, contradiction-free documentation across the 16-file root suite.

## 3. Pending Tasks
- [ ] **Real Container Sandboxing:** Replace simulated Docker/Vitest execution in `src/server/sandbox/runner.ts` with isolated container execution.
- [ ] **Live AI Provider Integration:** Replace mock Claude/Groq/Gemini responses in `src/server/routers/ai.ts` with live Vercel AI SDK calls.
- [ ] **CI/CD Pipeline:** Add `.github/workflows` for automated linting, Vitest, Playwright, and `next build` checks.
- [ ] **Test Scripts:** Add `test` and `test:e2e` scripts to `package.json`.

## 4. Known Bugs and Defects
- `tests/e2e/login.spec.ts` requires a manually started dev server on `http://localhost:3000` and relies on `#btn-bypass-auth`.

## 5. Technical Debt
- `createWorkspaceProcedure` in `src/server/trpc.ts` uses `(input as any)` to extract `workspaceId`.
- `SandboxRunner` performs basic string matching for dangerous patterns (`require('net')`, `socket.connect`, `process.kill`) rather than AST or OS-level isolation.

## 6. Feature-Wise Implementation Status
| Feature | Status | Verification Evidence |
|---|---|---|
| Multi-Tenant Workspaces & RBAC | Implemented | `src/server/trpc.ts`, `src/server/routers/workspaces.ts` |
| Task Lifecycle & Auto-Assignment | Implemented | `src/server/routers/tasks.ts`, `tests/integration/assignment.test.ts` |
| AI Agents (`aiRouter`) | Partially Implemented | Mocked responses in `src/server/routers/ai.ts` |
| Sandbox Validation | Partially Implemented | Simulated runner in `src/server/sandbox/runner.ts` |

## 7. Suggested Next Actions
1. Add `"test": "vitest run"` and `"test:e2e": "playwright test"` to `package.json`.
2. Connect live PostgreSQL and Clerk credentials in `.env` to run end-to-end verification.
3. Implement real LLM calls in `src/server/routers/ai.ts`.
