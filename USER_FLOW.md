# User and System Workflows — Cadenvorx

## 1. User Roles and Permissions
Permissions are governed by `WorkspaceRole` (`OWNER`, `ADMIN`, `MANAGER`, `MEMBER`, `CONTRIBUTOR`, `CLIENT`, `VIEWER`, `GUEST`) enforced in `src/server/trpc.ts`.

## 2. Primary User Journey

```mermaid
flowchart TD
    classDef step fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef gate fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0

    Login["/login (Clerk Auth / Demo Bypass)"]:::step --> MW["Clerk Middleware (src/middleware.ts)"]:::gate
    MW --> Workspaces["/workspaces (Select or Create Workspace)"]:::step
    Workspaces --> Dashboard["/workspaces/[workspaceId]"]:::step
    Dashboard --> Views["Kanban / Calendar / Timeline / Portfolio"]:::step
    Views --> Task["/tasks/[taskId] + SandboxTerminal"]:::step
    Task --> Audit["/approvals & /audit"]:::step
```

## 3. Registration and Login Journey
1. User navigates to `/login` (`src/app/login/page.tsx`).
2. User signs in via Clerk or clicks `#btn-bypass-auth` in local demo mode.
3. User is redirected to `/workspaces`.

## 4. Feature-Specific Journeys
- **Task Management:** Managers create tasks (`tasks.create`) and view them across `/kanban`, `/calendar`, `/timeline`, and `/portfolio`.
- **Code Validation:** Contributors open `/workspaces/[workspaceId]/tasks/[taskId]`, submit code to `SandboxRunner`, and inspect logs in `SandboxTerminal`.
- **AI Triage:** Managers trigger `ai.prioritizeTasks` or `TriageAgent` to classify unassigned `TODO` tasks.

## 5. Error & Session Handling
Unauthenticated access to `/workspaces/*` or `/api/trpc/*` is intercepted by `clerkMiddleware` (`auth.protect()`). Signing out via Clerk clears the session.

See [PRD.md](PRD.md) and [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) for requirements and verification.
