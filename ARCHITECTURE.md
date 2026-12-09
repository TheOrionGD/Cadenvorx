# System Architecture — Cadenvorx

## 1. Architecture Overview
Cadenvorx is a full-stack, multi-tenant Next.js 16 application using the App Router for UI rendering, Clerk for authentication middleware, tRPC 11 for type-safe RPC APIs, and Prisma 5 with PostgreSQL for persistence.

See [TECH_STACK.md](TECH_STACK.md) for package versions and [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for the data model.

## 2. Architecture Style and Design Decisions
- **Monorepo Full-Stack TypeScript:** Frontend and backend share types directly through `AppRouter` (`src/server/routers/_app.ts`).
- **Tenant Isolation:** Workspace-scoped queries and `createWorkspaceProcedure` RBAC middleware (`src/server/trpc.ts`) enforce `WorkspaceRole` permissions.
- **Modular Agent & Sandbox Layer:** AI workflows (`src/server/agents/`) and code validation (`src/server/sandbox/runner.ts`) are decoupled from HTTP handlers.

## 3. System Architecture Diagram

```mermaid
flowchart TB
    classDef client fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef server fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0
    classDef data fill:#E5E4E2,stroke:#C9A227,stroke-width:2px,color:#414A4C

    UI["Next.js 16 App Router (src/app/)"]:::client --> MW["Clerk Middleware (src/middleware.ts)"]:::server
    MW --> TRPC["tRPC Handler (/api/trpc/[trpc])"]:::server
    TRPC --> Routers["workspaces, tasks, ai"]:::server
    Routers --> Agents["AI Agents (src/server/agents/)"]:::server
    Routers --> Sandbox["Sandbox Runner (runner.ts)"]:::server
    Routers --> Services["Services (notifications, time-tracker)"]:::server
    Routers --> Prisma["Prisma Client (src/server/db.ts)"]:::data
    Prisma --> PG["PostgreSQL"]:::data
```

## 4. Frontend Architecture
- **Entry & Providers:** `src/app/layout.tsx` wraps pages in `TRPCProvider` (`src/app/_providers/trpc-provider.tsx`) using TanStack React Query.
- **Routes:** Public `/`, `/login`; authenticated `/workspaces` and `/workspaces/[workspaceId]/*` (`kanban`, `calendar`, `timeline`, `portfolio`, `approvals`, `audit`, `integrations`, `settings`, `skills`, `tasks/[taskId]`).
- **Components:** `SandboxTerminal` (`src/components/sandbox-terminal.tsx`).

## 5. Backend Architecture
- **API Endpoint:** `src/app/api/trpc/[trpc]/route.ts` exposes `appRouter`.
- **Routers:** `workspacesRouter`, `tasksRouter`, `aiRouter` (`src/server/routers/`).
- **Agents:** `TriageAgent`, `ReassignmentAgent`, `SecondBrainAgent` (`src/server/agents/`).
- **Sandbox & Services:** `SandboxRunner` (`src/server/sandbox/runner.ts`), `notifications.ts`, `time-tracker.ts` (`src/server/services/`).

## 6. Request-Response & Auth Lifecycle
1. `src/middleware.ts` intercepts `/workspaces(.*)` and `/api/trpc(.*)` and calls `auth.protect()`.
2. `createTRPCContext` attaches `userId`, `email`, and `db` (Prisma).
3. `isAuthed` / `createWorkspaceProcedure` validates session and `WorkspaceRole`.
4. Router executes logic and returns typed JSON to React Query.

## 7. Deployment Architecture
Designed for standard Next.js deployment (`npm run build` -> `npm run start`) with managed PostgreSQL and Clerk. No container or CI/CD manifests are currently included.

## 8. Known Architectural Limitations
- `SandboxRunner` simulates Docker execution in-process rather than spawning isolated containers.
- `aiRouter` currently returns mocked LLM responses.
