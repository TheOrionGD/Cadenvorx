# Acceptance Criteria — Cadenvorx

## 1. Authentication & Route Gating (`src/middleware.ts`, `/login`)
- **Preconditions:** Next.js server running at `http://localhost:3000`.
- **Positive Scenario:** Navigating to `/login` renders `h2` containing `"Welcome to Cadenvorx"` and `#btn-bypass-auth`; clicking `#btn-bypass-auth` redirects to `/workspaces`.
- **Negative Scenario:** Unauthenticated requests to `/workspaces/*` or `/api/trpc/*` are blocked by `auth.protect()`.
- **Verification Status:** `tests/e2e/login.spec.ts` (Playwright) — requires running local server.

## 2. Skill-Based Auto-Assignment (`tasks.ingestFileAndAssign`)
- **Preconditions:** Multiple `WorkspaceMember` records with `collaborationScore` and `SkillProfile` scores.
- **Expected Behavior:** Candidates are evaluated by skill and collaboration metrics without overloading members.
- **Verification Status:** `tests/integration/assignment.test.ts` (Vitest) — verified with mocked Prisma context.

## 3. Multi-Tenant RBAC (`src/server/trpc.ts`)
- **Positive Scenario:** `OWNER` or `ADMIN` can invoke `workspaces.addMember`.
- **Negative Scenario:** Missing `userId` throws `TRPCError({ code: "UNAUTHORIZED" })`.
- **Verification Status:** Implemented in source; no dedicated automated RBAC test suite yet.

## 4. Sandbox Validation (`src/server/sandbox/runner.ts`)
- **Positive Scenario:** Clean code snippet (<= 5000 chars) returns simulated Vitest pass logs.
- **Negative Scenario:** Snippet > 5000 chars throws an `Error`; snippets containing `require('net')`, `socket.connect`, or `process.kill` return a security alert log.
- **Verification Status:** Implemented as simulated runner; no dedicated unit test file yet.
