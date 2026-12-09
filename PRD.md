# Product Requirements Document (PRD) — Cadenvorx

## 1. Product Overview and Vision
**Cadenvorx** (`v0.1.0`) is a multi-tenant, AI-assisted engineering workspace platform built with Next.js 16, React 19, tRPC 11, Prisma 5 (PostgreSQL), Clerk, and the Vercel AI SDK. Its vision is to unify task lifecycle management, skill-based workload allocation, AI-assisted triage, and sandboxed code validation inside a single tenant-isolated platform.

For system architecture and data modeling, see [ARCHITECTURE.md](ARCHITECTURE.md) and [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md).

## 2. Problem Statement and Objectives
Engineering and data-processing teams often manage tasks, code validation, skill progression, and audit logs across disconnected tools. Cadenvorx addresses this by:
1. Enforcing workspace-level multi-tenancy and 8-role RBAC (`WorkspaceRole`).
2. Tracking tasks through an 8-stage `TaskStatus` lifecycle across 6 `TaskCategory` types.
3. Automating triage, reassignment, and documentation sync via modular AI agents.
4. Providing a `SandboxRunner` and `SandboxTerminal` for code submission validation.

## 3. Target Users and User Personas
- **Workspace Owner / Admin:** Configures workspaces, manages members and `WorkspaceRole` permissions, and reviews `/audit` logs.
- **Engineering Manager / QA Reviewer:** Triages tasks, reviews `/approvals`, monitors `/portfolio` and `/timeline` views, and triggers auto-assignment.
- **Developer / Contributor:** Executes assigned tasks, submits code in `SandboxTerminal`, and earns XP/levels via `SkillProfile`.
- **Client / Viewer / Guest:** Observes workspace progress with restricted read-only permissions.

## 4. Functional Requirements
| ID | Requirement | Module | Status |
|---|---|---|---|
| **FR-01** | Multi-tenant workspaces, member invites, and 8-role RBAC | `src/server/routers/workspaces.ts`, `src/server/trpc.ts` | Implemented |
| **FR-02** | 8-stage `TaskStatus` lifecycle & 6 `TaskCategory` types | `src/server/routers/tasks.ts`, `prisma/schema.prisma` | Implemented |
| **FR-03** | Skill-based auto-assignment & XP leveling | `src/server/routers/tasks.ts` (`ingestFileAndAssign`) | Implemented |
| **FR-04** | AI Agents (`TriageAgent`, `ReassignmentAgent`, `SecondBrainAgent`) | `src/server/agents/`, `src/server/routers/ai.ts` | Implemented (Mocked LLM responses) |
| **FR-05** | Sandboxed code validation & `SandboxTerminal` | `src/server/sandbox/runner.ts`, `src/components/sandbox-terminal.tsx` | Partially Implemented (Simulated Docker/Vitest) |
| **FR-06** | Governance views (`/approvals`, `/audit`, `/skills`, `/settings`) | `src/app/workspaces/[workspaceId]/` | Implemented |

## 5. Non-Functional Requirements
- **Security:** Clerk authentication gating on `/workspaces(.*)` and `/api/trpc(.*)` (`src/middleware.ts`), Zod input validation, and `workspaceId` query scoping.
- **Type Safety:** End-to-end TypeScript (`^5`) inference from Prisma to tRPC to React Query.
- **Maintainability:** Modular separation of routers, agents, sandbox runner, and services (`notifications.ts`, `time-tracker.ts`).

## 6. User Stories and Use Cases
- As an **Owner**, I can create a workspace and invite members with specific `WorkspaceRole` permissions.
- As a **Manager**, I can run `prioritizeTasks` or `ingestFileAndAssign` to allocate work based on member `collaborationScore` and `SkillProfile` scores.
- As a **Developer**, I can submit code snippets to `SandboxRunner` and inspect pass/fail assertions in `SandboxTerminal`.

See [USER_FLOW.md](USER_FLOW.md) and [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) for detailed journeys and test criteria.

## 7. Product Scope and Limitations
- **In Scope:** Multi-tenant schema, tRPC API, Next.js App Router views, simulated sandbox validation, and Vitest/Playwright test scaffolding.
- **Limitations:** `SandboxRunner` simulates Docker execution in-process; `aiRouter` uses mock Claude/Groq/Gemini responses; no CI/CD pipeline is configured.

## 8. Dependencies and Constraints
Requires Node.js 20+, PostgreSQL (`DATABASE_URL`), and Clerk API keys (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`). See [.env.example](.env.example).

## 9. Success Criteria
- All protected routes enforce Clerk authentication.
- `workspaces`, `tasks`, and `ai` tRPC routers compile cleanly under `npm run build` and `npm run lint`.
- Integration and E2E test suites execute against mocked/local environments.

## 10. Current Implementation Status vs. Planned Requirements
- **Implemented:** Core Prisma schema, Clerk middleware, tRPC routers, 12+ App Router pages, notification/time-tracker services.
- **Partially Implemented:** `SandboxRunner` (simulated), `aiRouter` (mocked LLM payloads).
- **Planned:** Real ephemeral container sandboxing, live LLM provider calls, and GitHub Actions CI/CD.
