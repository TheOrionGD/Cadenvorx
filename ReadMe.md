<table align="center" width="100%">
  <tr>
    <td align="center" style="border: 2px solid #C9A227; padding: 28px; background-color: #414A4C;">
      <h1 align="center"><strong>Cadenvorx</strong></h1>
      <p align="center">
        <em>Multi-tenant, AI-assisted engineering workspace platform with tRPC, Prisma, Clerk, and sandboxed code validation</em>
      </p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="logo.png" alt="Cadenvorx — Project Logo" width="240" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-C9A227?style=flat-square" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Status-Active%20Prototype%20(v0.1.0)-C0C0C0?style=flat-square" alt="Status: Active Prototype (v0.1.0)" />
  <img src="https://img.shields.io/badge/Built%20With-Next.js%2016%20%2B%20tRPC%2011-D4AF77?style=flat-square" alt="Built With Next.js 16 + tRPC 11" />
</p>

<p align="center">
  <strong>A multi-tenant engineering workspace platform combining role-based access control, skill-driven task assignment, AI agents, and simulated sandboxed code validation.</strong>
</p>

---

## 1. Project Title and Tagline

### Cadenvorx

Cadenvorx (`v0.1.0`) is a multi-tenant, AI-assisted engineering workspace platform built with Next.js 16, React 19, tRPC 11, Prisma 5 (PostgreSQL), Clerk authentication, and the Vercel AI SDK. It is designed to coordinate engineering and data-processing tasks across isolated workspaces, combining 8-role RBAC, skill-based auto-assignment, AI triage/reassignment/documentation agents, and a sandboxed code validation runner.

**Tagline:** Multi-tenant, AI-assisted engineering workspace platform for structured task execution, skill-based allocation, and governance.

| Project information | Details |
|---|---|
| Project name | Cadenvorx |
| Project category | Full-Stack Web Application |
| Primary domain | Engineering Workspace & Task Governance |
| Development status | Active Prototype (`v0.1.0`) |
| Primary language | TypeScript (`^5`) |
| Main framework | Next.js `16.2.10` (App Router) & tRPC `11.0.0-rc.374` |
| Repository | [https://github.com/TheOrionGD/Cadenvorx](https://github.com/TheOrionGD/Cadenvorx) |
| License | MIT License |

### Project identity

Cadenvorx distinguishes itself from generic project-management boards by integrating multi-tenant workspace isolation directly with skill-based XP progression, automated AI agent hooks (`perceive`, `reason`, `act`), and a code-submission sandbox validation pipeline.

The repository represents a full-stack Next.js web application intended for engineering teams, QA reviewers, and workspace administrators who need structured task lifecycles, auditability, and automated workload balancing.

### Project objectives

1. Enforce multi-tenant workspace isolation and 8-role RBAC across API procedures and Next.js routes.
2. Manage tasks through an 8-stage lifecycle (`TODO` to `COMPLETED` / `BLOCKED`) across 6 specialized categories.
3. Automate task triage, workload reassignment, and repository documentation synchronization via dedicated AI agent modules.
4. Provide sandboxed code submission validation, approval workflows, activity auditing, and time-tracking services.

---

## 2. Visual Showcase

### Primary application preview

<p align="center">
  <img src="logo.png" alt="Cadenvorx brand logo" width="220" />
</p>

*Figure 1: Verified repository brand asset (`logo.png`). Dedicated UI screenshots are not yet stored in the repository.*

### Additional visual references

| Preview | Description |
|---|---|
| `src/app/login/page.tsx` | Clerk authentication entry page with demo auth-bypass trigger (`#btn-bypass-auth`) |
| `src/app/workspaces/[workspaceId]/kanban/page.tsx` | Workspace Kanban board view for task status management |
| `src/components/sandbox-terminal.tsx` | Interactive `SandboxTerminal` UI component for viewing code validation logs |

### Architecture preview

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
    Routers --> Prisma["Prisma Client (src/server/db.ts)"]:::data
    Prisma --> PG["PostgreSQL"]:::data
```

*Figure 2: Verified system architecture from `ARCHITECTURE.md` showing Next.js App Router, Clerk middleware, tRPC routers, AI agents, SandboxRunner, and PostgreSQL via Prisma.*

### Visual asset information

- Main interface: Next.js 16 App Router pages under `src/app/workspaces/[workspaceId]/` styled with Tailwind CSS v4 and Lucide icons.
- Navigation: Multi-view workspace routing (`/kanban`, `/calendar`, `/timeline`, `/portfolio`, `/skills`, `/approvals`, `/audit`, `/integrations`, `/settings`, `/tasks/[taskId]`).
- Primary workflow: Login (`/login`) -> Workspace selection (`/workspaces`) -> Workspace dashboard -> Task execution & `SandboxTerminal` -> Approvals & Audit.
- Responsive behavior: Verified in `tests/e2e/login.spec.ts` requirements for viewport resizing on `/login`; full responsive coverage across all sub-views is not yet verified.
- Design characteristics: Clean utility-first styling via `@tailwindcss/postcss` v4 (`src/app/globals.css`).

---

## 3. About the Project

### Project overview

Cadenvorx is a multi-tenant engineering workspace platform designed to unify task management, developer skill tracking, AI-assisted triage, and code validation. The backend exposes a type-safe tRPC API (`workspaces`, `tasks`, `ai`) backed by PostgreSQL and Prisma ORM, while the frontend uses Next.js 16 App Router and TanStack React Query.

### Problem statement

Engineering and data-processing teams often rely on disconnected tools for task tracking, code validation, skill-based assignment, and audit logging. Without unified tenant isolation and automated triage, managers manually balance workloads and lack a single audit trail connecting task status, code submissions, and approvals.

### Proposed solution

Cadenvorx models workspaces, members, projects, tasks, code submissions, skill profiles, comments, and activity logs in a single relational schema (`prisma/schema.prisma`). Clerk middleware gates protected routes (`/workspaces(.*)` and `/api/trpc(.*)`), while tRPC procedures enforce workspace-level RBAC and delegate specialized operations to AI agents and `SandboxRunner`.

### Target audience

| Audience | Requirement | Relevant functionality |
|---|---|---|
| Workspace Owners & Admins | Tenant isolation, member & role governance | 8-role `WorkspaceRole` RBAC, `/settings`, `/audit` |
| Engineering Managers & QA | Task lifecycle tracking, approvals, workload balance | Kanban/Timeline/Portfolio views, `/approvals`, `TriageAgent` |
| Contributors & Developers | Clear task assignments, code validation, skill growth | `/tasks/[taskId]`, `SandboxTerminal`, `SkillProfile` XP/levels |

### Project scope

**Included in the current implementation**

- Multi-tenant Prisma schema (`User`, `Workspace`, `WorkspaceMember`, `Project`, `Task`, `CodeSubmission`, `SkillProfile`, `Comment`, `ActivityLog`, `RepositoryConnection`).
- Clerk authentication middleware (`src/middleware.ts`) and tRPC RBAC procedure factories (`src/server/trpc.ts`).
- tRPC routers for `workspaces`, `tasks`, and `ai` (`src/server/routers/`).
- AI agent classes (`TriageAgent`, `ReassignmentAgent`, `SecondBrainAgent`) and `SandboxRunner`.
- Workspace App Router pages (Kanban, Calendar, Timeline, Portfolio, Approvals, Audit, Integrations, Settings, Skills, Task detail).

**Partially implemented**

- `SandboxRunner` (`src/server/sandbox/runner.ts`) currently simulates Docker container execution and Vitest output rather than spawning real containers.
- `tests/e2e/login.spec.ts` targets a demo auth-bypass button (`#btn-bypass-auth`) and requires a running local server.

**Outside the current implementation**

- Production container orchestration for untrusted code execution.
- Automated CI/CD pipeline configuration (no `.github/workflows` present in the repository).

### Current implementation status

The repository is an active `v0.1.0` prototype. Core data models, routing structure, tRPC API surface, and agent/sandbox abstractions are implemented in code, while sandbox execution and certain test mocks are simulated for local development.

---

## 4. Why This Project Matters

### Practical problem

Managing multi-role engineering and operations workflows requires coordinating task states, verifying submissions safely, and maintaining accountability across team members.

### Existing challenges

1. **Manual Task Allocation:** Assigning tasks without considering member skills and current workload leads to bottlenecks.
2. **Fragmented Governance:** Separating task boards from code validation logs and approval trails weakens auditability.
3. **Tenant Isolation:** Ensuring strict workspace-level boundaries across API endpoints requires consistent middleware enforcement.

### Project approach

Cadenvorx centralizes these concerns in a single TypeScript codebase using tRPC for end-to-end type safety, Prisma for relational integrity and tenant-indexed queries, and modular server agents (`src/server/agents/`) for triage and reassignment.

### Expected benefits

| Area | Expected benefit | Implementation evidence |
|---|---|---|
| Access Control | Granular 8-role workspace permissions | `WorkspaceRole` enum & `createWorkspaceProcedure` in `src/server/trpc.ts` |
| Task Governance | Structured 8-stage task lifecycle | `TaskStatus` enum & `tasksRouter` in `src/server/routers/tasks.ts` |
| Developer Progression | Skill & XP tracking per workspace | `WorkspaceMember` (`xp`, `level`, `collaborationScore`) & `SkillProfile` |

### Limitations and practical considerations

- `SandboxRunner` simulates container execution and security checks in-process; it should not be used to execute untrusted arbitrary code in production without real container isolation.
- Database migrations and seeding require a running PostgreSQL instance configured via `DATABASE_URL`.

---

## 5. Key Features

### Feature 01 — Multi-Tenant Workspaces & 8-Role RBAC

**Purpose:** Isolate workspace data and enforce role-based permissions across all protected API calls.

**Description:** Every workspace maintains its own members, projects, tasks, repository links, and activity logs. Access is gated by Clerk middleware and verified in tRPC procedures.

**How it works:**

1. `src/middleware.ts` protects `/workspaces(.*)` and `/api/trpc(.*)` using `clerkMiddleware`.
2. `createTRPCContext` resolves `userId` and `email` for incoming requests.
3. `createWorkspaceProcedure` validates `workspaceId` membership against the 8 `WorkspaceRole` values (`OWNER`, `ADMIN`, `MANAGER`, `MEMBER`, `CONTRIBUTOR`, `CLIENT`, `VIEWER`, `GUEST`).

**Technical implementation:** `src/middleware.ts`, `src/server/trpc.ts`, `src/server/routers/workspaces.ts`, `prisma/schema.prisma`.

**User benefit:** Prevents cross-tenant data leakage and restricts sensitive operations to authorized roles.

**Implementation status:** `IMPLEMENTED_AND_VERIFIED` (in source code).

### Feature 02 — 8-Stage Task Lifecycle & Multi-View Workspace

**Purpose:** Track work items from creation through sandbox validation, review, and completion.

**Description:** Tasks support 6 categories (`DATA_CLEANUP`, `QA_REVIEW`, `CONTENT_TAGGING`, `CLAIMS_PROCESSING`, `OCR_REVIEW`, `DEVELOPMENT`) and 8 statuses (`TODO`, `IN_PROGRESS`, `IN_SANDBOX`, `TESTS_FAILED`, `TESTS_PASSED`, `IN_REVIEW`, `COMPLETED`, `BLOCKED`).

**How it works:**

1. Users create and manage tasks via `tasksRouter` (`src/server/routers/tasks.ts`).
2. Workspace views render tasks across `/kanban`, `/calendar`, `/timeline`, and `/portfolio`.
3. Individual task pages (`/tasks/[taskId]`) display details and `SandboxTerminal`.

**Technical implementation:** `src/server/routers/tasks.ts`, `src/app/workspaces/[workspaceId]/`, `prisma/schema.prisma`.

**User benefit:** Teams can switch between Kanban, Calendar, Timeline, and Portfolio views using the same underlying task data.

**Implementation status:** `IMPLEMENTED_NOT_FULLY_VERIFIED`.

### Feature 03 — AI Agents (Triage, Reassignment, Second-Brain)

**Purpose:** Automate task prioritization, workload balancing, and documentation synchronization.

**Description:** Three specialized agent modules implement `perceive`, `reason`, and `act` patterns.

**How it works:**

1. `TriageAgent` (`src/server/agents/triage-agent.ts`) scans unassigned `TODO` tasks, scores priority based on task points (`>= 40` -> `HIGH`, else `MEDIUM`), and updates database records.
2. `ReassignmentAgent` (`src/server/agents/reassignment-agent.ts`) evaluates member workloads and reassigns tasks.
3. `SecondBrainAgent` (`src/server/agents/second-brain-agent.ts`) links repository commits and documentation updates.

**Technical implementation:** `src/server/agents/`, `src/server/routers/ai.ts`, Vercel AI SDK (`ai`).

**User benefit:** Reduces manual triage overhead and keeps documentation aligned with repository activity.

**Implementation status:** `IMPLEMENTED_NOT_FULLY_VERIFIED`.

### Feature 04 — Sandboxed Code Validation (`SandboxRunner`)

**Purpose:** Validate code submissions against size limits and basic security patterns before review.

**Description:** `SandboxRunner` (`src/server/sandbox/runner.ts`) checks submission length (max 5000 chars), blocks dangerous patterns (`require('net')`, `socket.connect`, `process.kill`), and records simulated Vitest execution logs.

**How it works:**

1. A user submits code through the task interface.
2. `SandboxRunner.runSandbox` validates size and scans for blocked network/process patterns.
3. Execution logs and pass/fail status are returned to `SandboxTerminal` (`src/components/sandbox-terminal.tsx`).

**Technical implementation:** `src/server/sandbox/runner.ts`, `src/components/sandbox-terminal.tsx`.

**User benefit:** Provides immediate feedback on submission format and security rules.

**Implementation status:** `PARTIALLY_IMPLEMENTED` (simulated container execution).

### Feature inventory

| Feature | Module | Status | Verification evidence |
|---|---|---|---|
| Multi-Tenant RBAC | `src/server/trpc.ts`, `src/middleware.ts` | Implemented | Verified in source |
| Task Lifecycle & Views | `src/server/routers/tasks.ts`, `src/app/workspaces/` | Implemented | Verified in source |
| AI Agents | `src/server/agents/`, `src/server/routers/ai.ts` | Implemented | Verified in source |
| Sandbox Runner | `src/server/sandbox/runner.ts` | Partially Implemented | Simulated Docker/Vitest logs |
| Notifications & Time Tracker | `src/server/services/` | Implemented | `notifications.ts`, `time-tracker.ts` |

### Supporting capabilities

- Notification service (`src/server/services/notifications.ts`)
- Time-tracking service (`src/server/services/time-tracker.ts`)
- Database seeding script (`prisma/seed.ts`)
- Workspace approvals (`/approvals`), audit logs (`/audit`), skills (`/skills`), and integrations (`/integrations`) pages

---

## 6. How It Works

### System execution overview

When a user accesses the application, Next.js App Router serves the UI while `src/middleware.ts` intercepts requests to `/workspaces(.*)` and `/api/trpc(.*)` using Clerk. Authenticated requests reach `/api/trpc/[trpc]`, where `appRouter` dispatches to `workspaces`, `tasks`, or `ai` routers, which interact with PostgreSQL via Prisma (`src/server/db.ts`), AI agents, or `SandboxRunner`.

### Primary execution lifecycle

```mermaid
flowchart TD
    A["User Request (Next.js App Router)"] --> B["Clerk Middleware (src/middleware.ts)"]
    B -->|Public: /, /login| C["Render Public Page"]
    B -->|Protected: /workspaces/*, /api/trpc/*| D["auth.protect()"]
    D --> E["tRPC Handler (/api/trpc/[trpc])"]
    E --> F["createTRPCContext + RBAC Middleware"]
    F --> G["Router: workspaces / tasks / ai"]
    G --> H["AI Agents / SandboxRunner / Services"]
    H --> I["Prisma Client (PostgreSQL)"]
    I --> J["Typed JSON Response to React Query"]
```

### Request processing

1. **Input:** Client components invoke tRPC hooks via TanStack React Query (`src/utils/trpc.ts`).
2. **Validation:** Zod (`^4.4.3`) validates procedure inputs; `createWorkspaceProcedure` checks `workspaceId` and `WorkspaceRole`.
3. **Processing:** Routers execute business logic or delegate to `TriageAgent`, `ReassignmentAgent`, `SecondBrainAgent`, or `SandboxRunner`.
4. **Persistence:** Prisma Client (`@prisma/client`) reads and writes to PostgreSQL.
5. **Response:** SuperJSON/tRPC serializes typed responses back to the client.
6. **Error handling:** Missing credentials throw `TRPCError({ code: "UNAUTHORIZED" })`; sandbox violations return security alert logs.

### Component interaction

The frontend (`src/app/`) wraps pages in `src/app/_providers/trpc-provider.tsx`. API calls route through `src/app/api/trpc/[trpc]/route.ts` to `appRouter` (`src/server/routers/_app.ts`), which coordinates `db.ts`, `agents/`, `sandbox/`, and `services/`.

### Data lifecycle

Data enters via UI forms or seed scripts (`prisma/seed.ts`), is validated by Zod schemas, persisted in PostgreSQL tables (`User`, `Workspace`, `WorkspaceMember`, `Project`, `Task`, `CodeSubmission`, `SkillProfile`, `Comment`, `ActivityLog`), and queried with tenant-scoped `workspaceId` indices.

### Failure handling

Unauthenticated requests to protected routes are blocked by Clerk middleware or `isAuthed` in `src/server/trpc.ts`. `SandboxRunner` rejects snippets exceeding 5000 characters with an `Error` and flags dangerous patterns with a security alert log.

---

## 7. Technology Stack

### Technology overview

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| Language | TypeScript | `^5` | Type-safe full-stack development |
| Frontend | Next.js / React | `16.2.10` / `19.2.4` | App Router UI, SSR, client components |
| Styling | Tailwind CSS | `^4` | Utility-first UI styling (`@tailwindcss/postcss`) |
| Backend / API | tRPC | `11.0.0-rc.374` | End-to-end type-safe RPC API |
| State / Data | TanStack React Query | `^5.101.2` | Client-side caching and mutations |
| Validation | Zod | `^4.4.3` | Runtime input schema validation |
| Database | PostgreSQL + Prisma | `^5.14.0` | Relational data modeling and ORM |
| Authentication | Clerk (`@clerk/nextjs`) | `^7.5.16` | Route protection and user sessions |
| AI | Vercel AI SDK (`ai`) | `^7.0.19` | AI agent integration |
| Icons | Lucide React | `^1.24.0` | UI iconography |
| Testing | Vitest / Playwright | `^4.1.10` / `^1.61.1` | Integration and E2E testing |
| Linting | ESLint | `^9` | Code quality (`eslint-config-next` `16.2.10`) |

### Programming languages

TypeScript (`^5`) is used across the entire codebase, including Next.js pages, tRPC routers, Prisma seed scripts, AI agents, and test suites.

### Frontend technologies

Next.js `16.2.10` App Router (`src/app/`) with React `19.2.4`, Tailwind CSS v4 (`postcss.config.mjs`, `src/app/globals.css`), Lucide React icons, and `@tanstack/react-query` via `src/app/_providers/trpc-provider.tsx`.

### Backend technologies

tRPC `11.0.0-rc.374` served via `src/app/api/trpc/[trpc]/route.ts`, with custom authentication and RBAC middleware in `src/server/trpc.ts`, modular agents in `src/server/agents/`, and services in `src/server/services/`.

### Database and storage

PostgreSQL accessed through Prisma ORM (`^5.14.0`) defined in `prisma/schema.prisma` and instantiated in `src/server/db.ts`.

### External integrations

| Integration | Purpose | Connection method | Status |
|---|---|---|---|
| Clerk | Authentication & route protection | `@clerk/nextjs` middleware & env keys | Configured |
| Vercel AI SDK | AI agent capabilities | `ai` package (`^7.0.19`) | Installed |
| PostgreSQL | Primary relational database | `DATABASE_URL` via Prisma | Configured |

### Development and build tools

`npm` (with `package-lock.json`), ESLint `^9` (`eslint.config.mjs`), TypeScript `^5` (`tsconfig.json`), Vitest `^4.1.10`, and Playwright `^1.61.1`.

---

## 8. Application Preview

### Interface overview

The application is organized around `/login`, `/workspaces`, and `/workspaces/[workspaceId]` with dedicated sub-routes for `kanban`, `calendar`, `timeline`, `portfolio`, `approvals`, `audit`, `integrations`, `settings`, `skills`, and `tasks/[taskId]`.

### Workspace Views (`src/app/workspaces/[workspaceId]/`)

**Purpose:** Provide role-appropriate views of workspace tasks, schedules, skills, and governance logs.

**Main elements:**
- Kanban board (`/kanban`), Calendar (`/calendar`), Timeline (`/timeline`), and Portfolio (`/portfolio`)
- Governance pages: Approvals (`/approvals`), Audit (`/audit`), Settings (`/settings`), Integrations (`/integrations`)
- Skills & XP leaderboard (`/skills`)

**User interaction:** Users navigate between views within a workspace to inspect, filter, and update tasks.

### Task Detail & Sandbox Terminal (`src/app/workspaces/[workspaceId]/tasks/[taskId]/page.tsx`)

**Purpose:** Display individual task details and allow code submission validation.

**Main elements:**
- Task metadata (status, category, points, assignee)
- `SandboxTerminal` (`src/components/sandbox-terminal.tsx`)

**User interaction:** Contributors submit code snippets and inspect simulated Vitest pass/fail logs in the terminal component.

### Responsive behavior

`tests/e2e/login.spec.ts` includes E2E expectations for `/login` rendering and auth-bypass navigation. Full responsive behavior across all workspace sub-pages is not yet verified by automated tests.

---

## 9. Getting Started

### Prerequisites

Ensure the following are installed:

| Requirement | Minimum version | Purpose |
|---|---|---|
| Node.js | `20+` (`@types/node: ^20`) | JavaScript/TypeScript runtime |
| npm | Included with Node.js | Package management (`package-lock.json`) |
| PostgreSQL | `14+` (recommended) | Primary database for Prisma |

### Clone the repository

```bash
git clone https://github.com/TheOrionGD/Cadenvorx.git
cd Cadenvorx
```

### Install dependencies

```bash
npm install
```

### Environment configuration

Create a local environment file using the example configuration:

```bash
cp .env.example .env
```

Configure the required variables:

```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/cadenvorx
NEXT_PUBLIC_APP_URL=http://localhost:3000
PORT=3000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key
CLERK_SECRET_KEY=sk_test_your_secret_key
```

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string for Prisma |
| `NEXT_PUBLIC_APP_URL` | Yes | Base URL for the Next.js application |
| `PORT` | No | Local server port (defaults to `3000`) |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Yes | Clerk frontend publishable key |
| `CLERK_SECRET_KEY` | Yes | Clerk backend secret key |

Never commit real credentials or secrets.

### Database setup

Push the Prisma schema to your PostgreSQL database and generate the Prisma client:

```bash
npx prisma generate
npx prisma db push
```

Optionally seed the database using `prisma/seed.ts`:

```bash
npx tsx prisma/seed.ts
```

### Start the development environment

```bash
npm run dev
```

### Build the application

```bash
npm run build
```

### Run tests

```bash
npx vitest run
npx playwright test
```

### Verify installation

Open `http://localhost:3000/login` in a browser after running `npm run dev` to confirm the login page renders.

### Troubleshooting

| Problem | Possible cause | Resolution |
|---|---|---|
| Prisma connection error | PostgreSQL not running or invalid `DATABASE_URL` | Start PostgreSQL and verify `.env` `DATABASE_URL` |
| Clerk auth redirect loop | Missing or invalid Clerk keys in `.env` | Populate `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` |
| Playwright E2E test fails | Dev server not running on port 3000 | Run `npm run dev` before executing `npx playwright test` |

---

## 10. How to Use

### Initial access

Navigate to `http://localhost:3000/login` to sign in via Clerk (or use the demo auth-bypass button `#btn-bypass-auth` when testing locally).

### Authentication workflow

`src/middleware.ts` enforces Clerk authentication on `/workspaces(.*)` and `/api/trpc(.*)`. Unauthenticated requests are redirected to sign-in.

### Main application workflow

1. Sign in at `/login`.
2. Select or create a workspace at `/workspaces`.
3. Open a workspace dashboard (`/workspaces/[workspaceId]`).
4. Manage tasks via `/kanban`, `/calendar`, `/timeline`, or `/portfolio`.
5. Open a task (`/tasks/[taskId]`) to run code validation in `SandboxTerminal` and track approvals in `/approvals` and `/audit`.

### Task Triage & Assignment

**Purpose:** Automatically prioritize unassigned `TODO` tasks.

**Instructions:**

1. Ensure tasks exist in `TODO` status with `assignedTo: null`.
2. Invoke the AI triage endpoint via `aiRouter`.
3. `TriageAgent` scans tasks (`perceive`), assigns `HIGH` or `MEDIUM` priority (`reason`), and updates the database (`act`).
4. View updated task priorities on the workspace board.

**Expected output:** Unassigned tasks receive priority classifications.

**Error handling:** Unauthorized callers receive `TRPCError` (`UNAUTHORIZED`).

### Code Submission & Sandbox Validation

**Purpose:** Validate code snippets before moving tasks to review.

**Instructions:**

1. Open a task at `/workspaces/[workspaceId]/tasks/[taskId]`.
2. Submit a code snippet (under 5000 characters).
3. `SandboxRunner` checks for blocked patterns and simulates Vitest execution.
4. Inspect logs in `SandboxTerminal`.

**Expected output:** Simulated Vitest pass/fail output and execution duration.

**Error handling:** Snippets over 5000 characters throw an error; blocked network/process patterns return a security alert log.

### Role-based operations

| Role | Available actions | Restrictions |
|---|---|---|
| `OWNER` / `ADMIN` | Full workspace, member, and settings management | Scoped to assigned `workspaceId` |
| `MANAGER` | Task triage, approvals, and team coordination | Restricted from owner-level billing/deletion |
| `MEMBER` / `CONTRIBUTOR` | Task execution, code submissions, comments | Cannot perform admin-only RBAC actions |
| `CLIENT` / `VIEWER` / `GUEST` | Read-only visibility (role-dependent) | Restricted from mutating workspace state |

### Common usage scenarios

**Scenario 1 — Auto-Assigning a Task**

A manager triggers task auto-assignment; `tests/integration/assignment.test.ts` demonstrates candidate selection based on `collaborationScore` and `skillProfiles` scores.

**Scenario 2 — Validating a Submission**

A contributor submits a snippet to `SandboxRunner`; clean code returns simulated passing Vitest assertions, while `require('net')` triggers a security block.

### Ending a session

Sign out through Clerk session controls in the UI, which clears the active session token and gates `/workspaces/*` routes.

---

## 11. Project Highlights

### Engineering highlights

- **End-to-End Type Safety:** tRPC 11 + Zod 4 + TypeScript 5 + Prisma 5 provide full type inference from database models to React components.
- **Multi-Tenant Indexing:** `prisma/schema.prisma` indexes `workspaceId` and `userId` across tenant-scoped models.
- **Modular Agent Architecture:** AI logic is cleanly separated into `TriageAgent`, `ReassignmentAgent`, and `SecondBrainAgent` under `src/server/agents/`.

### Important implementation decisions

| Decision | Reason | Technical impact |
|---|---|---|
| tRPC 11 with App Router | Eliminate REST boilerplate and share types | Centralized `appRouter` in `src/server/routers/_app.ts` |
| Clerk Middleware | Offload session management and route gating | Protects `/workspaces(.*)` and `/api/trpc(.*)` |
| Simulated `SandboxRunner` | Enable local testing without Docker daemon | Fast feedback, but requires real containerization for production |

### Distinctive capabilities

Combines gamified developer progression (`xp`, `level`, `collaborationScore` on `WorkspaceMember`) with automated task triage and sandboxed submission checks.

### Engineering challenges

Balancing multi-tenant RBAC enforcement across both Next.js middleware and tRPC procedures while keeping local testing lightweight via mocked Prisma contexts in Vitest.

### Implementation status summary

| Area | Status | Notes |
|---|---|---|
| Core Schema & RBAC | Implemented | `prisma/schema.prisma`, `src/server/trpc.ts` |
| App Router Pages | Implemented | 12+ workspace routes under `src/app/` |
| AI Agents & Sandbox | Prototype | Simulated execution in `SandboxRunner` |

---

## 12. Technical Overview

### Project structure

```text
Cadenvorx/
├── prisma/
│   ├── schema.prisma          # Multi-tenant PostgreSQL schema
│   └── seed.ts                # Database seed script
├── public/                    # Static SVG assets
├── src/
│   ├── middleware.ts          # Clerk route protection
│   ├── app/                   # Next.js 16 App Router pages & tRPC API route
│   │   ├── _providers/        # React Query + tRPC provider
│   │   ├── api/trpc/[trpc]/   # tRPC HTTP handler
│   │   ├── login/             # Login page
│   │   └── workspaces/        # Multi-tenant workspace views
│   ├── components/
│   │   └── sandbox-terminal.tsx
│   ├── server/
│   │   ├── db.ts              # Prisma client singleton
│   │   ├── trpc.ts            # tRPC context & RBAC middleware
│   │   ├── agents/            # Triage, Reassignment, Second-Brain agents
│   │   ├── routers/           # workspaces, tasks, ai, _app
│   │   ├── sandbox/           # SandboxRunner
│   │   └── services/          # notifications, time-tracker
│   └── utils/
│       └── trpc.ts            # tRPC client hooks
├── tests/
│   ├── e2e/login.spec.ts      # Playwright E2E test
│   └── integration/assignment.test.ts  # Vitest integration test
├── .env.example
├── logo.png
├── next.config.ts
├── package.json
└── tsconfig.json
```

### Module responsibilities

| Module | Responsibility | Main implementation |
|---|---|---|
| Auth Middleware | Protect workspace and tRPC routes | `src/middleware.ts` |
| tRPC Core | Context creation, `protectedProcedure`, RBAC | `src/server/trpc.ts` |
| API Routers | Workspace, task, and AI endpoints | `src/server/routers/` |
| AI Agents | Triage, reassignment, docs sync | `src/server/agents/` |
| Sandbox | Code size/security checks & test simulation | `src/server/sandbox/runner.ts` |
| Database | Prisma schema & client | `prisma/schema.prisma`, `src/server/db.ts` |

### Internal architecture

`src/server/routers/_app.ts` merges `workspacesRouter`, `tasksRouter`, and `aiRouter`. Protected procedures pass through `isAuthed` or `createWorkspaceProcedure` before accessing Prisma or server services.

### Data flow

UI -> `trpc-provider.tsx` -> `/api/trpc/[trpc]` -> `appRouter` -> `workspaces`/`tasks`/`ai` -> `db.ts` (PostgreSQL).

### API interaction

All client-server communication uses tRPC over HTTP (`/api/trpc/[trpc]`) with TanStack React Query.

### Database interaction

`src/server/db.ts` exports the Prisma Client connected via `DATABASE_URL`. Models use UUID primary keys and cascading deletes on `Workspace` and `User` relations.

### State and processing

Client state is managed by TanStack React Query (`@tanstack/react-query`). Server processing is stateless per request, with persistent state stored in PostgreSQL.

### Configuration management

Environment variables are documented in `.env.example` and loaded by Next.js and Prisma.

### Important implementation constraints

- `SandboxRunner` is a simulated runner and does not provide OS-level container isolation.
- `package.json` does not define dedicated `test` or `test:e2e` scripts; Vitest and Playwright are invoked directly via `npx`.

---

## 13. Security and Reliability

### Authentication

Handled by `@clerk/nextjs` (`src/middleware.ts`) protecting `/workspaces(.*)` and `/api/trpc(.*)`.

### Authorization

`createWorkspaceProcedure` in `src/server/trpc.ts` enforces `WorkspaceRole` checks against `workspaceId`.

### Input validation

tRPC procedures validate inputs with Zod (`^4.4.3`). `SandboxRunner` enforces a 5000-character limit on code snippets.

### Secret management

Secrets (`DATABASE_URL`, `CLERK_SECRET_KEY`) are excluded from version control via `.gitignore` and templated in `.env.example`.

### Data protection

Workspace data is logically isolated by `workspaceId` foreign keys and indices in `prisma/schema.prisma`.

### Error handling

`src/server/trpc.ts` formats errors via tRPC's `errorFormatter` and throws `TRPCError` (`UNAUTHORIZED`) for missing sessions.

### Dependency security

Dependencies are pinned via `package-lock.json`.

### Reliability considerations

`SandboxRunner` blocks dangerous patterns (`require('net')`, `socket.connect`, `process.kill`) before simulated execution.

### Known limitations

- No rate limiting or external WAF configured in the repository.
- `SandboxRunner` is simulated and not hardened for untrusted production workloads.

---

## 14. Testing and Deployment

### Testing strategy

The repository includes unit/integration tests using Vitest (with mocked Prisma contexts) and E2E browser tests using Playwright.

### Test inventory

| Test area | Framework or method | Coverage | Verification status |
|---|---|---|---|
| Task Auto-Assignment | Vitest (`tests/integration/assignment.test.ts`) | Mocked candidate selection & workload balance | Present in repo |
| Login & Auth Bypass | Playwright (`tests/e2e/login.spec.ts`) | `/login` rendering & `#btn-bypass-auth` redirect | Present in repo (requires running server) |

### Execute tests

```bash
npx vitest run
npx playwright test
```

### Build verification

```bash
npm run build
npm run lint
```

### CI/CD

No `.github/workflows` or automated CI/CD pipelines are currently configured in the repository.

### Deployment architecture

Designed as a standard Next.js 16 full-stack application (`npm run build` followed by `npm run start`) backed by a managed PostgreSQL database and Clerk authentication.

### Deployment procedure

1. Provision a PostgreSQL database and Clerk application.
2. Set production environment variables (`DATABASE_URL`, `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`).
3. Run `npx prisma generate && npx prisma db push`.
4. Build and start with `npm run build && npm run start`.

### Operational verification

Verify that `/login` loads without errors and protected `/workspaces` routes redirect unauthenticated users.

### Deployment limitations

No Dockerfile, Kubernetes manifests, or IaC templates are included in the repository.

---

## 15. Future Improvements

### Planned technical improvements

1. **Real Container Sandboxing:** Replace simulated `SandboxRunner` execution with isolated ephemeral Docker/Firecracker containers.
2. **CI/CD Automation:** Add GitHub Actions workflows for `eslint`, `vitest`, `next build`, and Playwright E2E checks.
3. **Expanded Test Coverage:** Add integration tests for `workspacesRouter`, `aiRouter`, and all `WorkspaceRole` RBAC boundaries.

### Architecture improvements

Decouple long-running AI agent tasks into background job queues rather than synchronous tRPC requests.

### Feature improvements

Complete live GitHub webhook synchronization for `SecondBrainAgent` and `RepositoryConnection`.

### Testing improvements

Add automated test scripts (`test`, `test:e2e`) to `package.json` and cover all workspace sub-views.

### Security improvements

Add rate limiting on `/api/trpc` endpoints and strict CSP headers in `next.config.ts`.

---

## 16. Skills Demonstrated

### Technical skills

| Skill | Application in this project | Evidence |
|---|---|---|
| Full-Stack TypeScript | Next.js 16 App Router + tRPC 11 + Prisma 5 | `src/app/`, `src/server/` |
| Multi-Tenant Database Design | Tenant-indexed PostgreSQL schema with RBAC enums | `prisma/schema.prisma` |
| Authentication & Security | Clerk route gating & tRPC RBAC middleware | `src/middleware.ts`, `src/server/trpc.ts` |
| AI Agent Engineering | `perceive`/`reason`/`act` agent modules | `src/server/agents/` |

### Engineering skills

- End-to-end type-safe API design with tRPC and Zod
- Modular separation of routers, agents, sandbox, and services
- Automated testing setup with Vitest and Playwright
- Clean repository documentation (`PRD.md`, `ARCHITECTURE.md`, `DATABASE_SCHEMA.md`)

### Problem-solving

Designed a unified workspace model that connects task lifecycles, developer skill XP, AI triage, and code validation logs in one relational schema.

### Practical development experience

Demonstrates building a multi-tenant SaaS architecture from schema design through frontend routing, authentication, and test scaffolding.

---

## 17. Author Profile

### Project author

**Godfrey T R (TheOrionGD)**

Lead developer and repository maintainer responsible for the Cadenvorx architecture, tRPC/Zod APIs, AI agent modules, and full-stack Next.js implementation.

### Profiles

- GitHub: [https://github.com/TheOrionGD](https://github.com/TheOrionGD)
- LinkedIn: [https://www.linkedin.com/in/theoriongd/](https://www.linkedin.com/in/theoriongd/)

### Project contribution

Authored the repository initialization, project renaming to Cadenvorx, tRPC routers, Prisma integration, and documentation.

### Repository contributors

| Contributor | Role / Access | GitHub Profile | Codebase Attribution |
|---|---|---|---|
| **Godfrey T R (TheOrionGD)** | Admin (Accepted) | [https://github.com/TheOrionGD](https://github.com/TheOrionGD) | Lead Full-Stack Architect (`Godfrey`) |
| **Yuvaraj** | Write (Accepted) | [https://github.com/Yuvaraj-pro](https://github.com/Yuvaraj-pro) | Collaborator |
| **Vijesh** | Team Collaborator | — | Backend & Database Engineer (`Vijesh`) |
| **Santosh GV** | Team Collaborator | — | DevSecOps & QA Lead (`Santosh`) |

---

## 18. License and Acknowledgements

### License

This project is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for complete licensing terms.

### Third-party acknowledgements

| Resource | Purpose | Attribution or license |
|---|---|---|
| Next.js & React | Full-stack web framework & UI library | MIT License |
| tRPC & TanStack React Query | Type-safe RPC API & data fetching | MIT License |
| Prisma | PostgreSQL ORM & schema management | Apache-2.0 License |
| Clerk (`@clerk/nextjs`) | Authentication & middleware | Commercial / Clerk Terms |
| Vercel AI SDK (`ai`) | AI agent tooling | Apache-2.0 License |
| Tailwind CSS & Lucide React | Styling & UI icons | MIT / ISC License |

### Assets and references

- `logo.png` — Project brand asset in repository root.
- `public/*.svg` — Default Next.js / Vercel SVG assets.

### Final note

Cadenvorx (`v0.1.0`) is an active prototype demonstrating a multi-tenant, AI-assisted engineering workspace platform. Core schemas, RBAC, routers, and UI routes are implemented in code, while sandboxed code execution is currently simulated for local development.

---

<p align="center">
  <sub>Powered by Next.js 16, tRPC 11, Prisma 5, Clerk, and Vercel AI SDK · Developed and maintained by <a href="https://github.com/TheOrionGD">TheOrionGD</a></sub>
</p>

<p align="center">
  <sub>Part of TheOrionGD Product Line · Cadenvorx</sub>
</p>
