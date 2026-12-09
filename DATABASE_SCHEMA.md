# Database Schema — Cadenvorx

## 1. Database Technology and Configuration
- **Engine:** PostgreSQL configured via `DATABASE_URL` in [.env.example](.env.example).
- **ORM:** Prisma `^5.14.0` (`prisma/schema.prisma`), instantiated as a singleton in `src/server/db.ts`.

## 2. Enums
- **`WorkspaceRole`:** `OWNER`, `ADMIN`, `MANAGER`, `MEMBER`, `CONTRIBUTOR`, `CLIENT`, `VIEWER`, `GUEST`
- **`TaskStatus`:** `TODO`, `IN_PROGRESS`, `IN_SANDBOX`, `TESTS_FAILED`, `TESTS_PASSED`, `IN_REVIEW`, `COMPLETED`, `BLOCKED`
- **`TaskCategory`:** `DATA_CLEANUP`, `QA_REVIEW`, `CONTENT_TAGGING`, `CLAIMS_PROCESSING`, `OCR_REVIEW`, `DEVELOPMENT`

## 3. Core Models and Relationships
| Model | Key Fields | Purpose & Relations |
|---|---|---|
| `User` | `id` (UUID), `email` (unique), `name?` | Platform user; links to `workspaceMembers`, `submissions`, `skillProfiles`, `comments`, `activityLogs` |
| `Workspace` | `id` (UUID), `name`, `slug` (unique) | Tenant boundary; owns `members`, `projects`, `tasks`, `repositoryLinks`, `activityLogs` |
| `WorkspaceMember` | `workspaceId`, `userId`, `role`, `xp`, `level`, `collaborationScore` | Tenant membership & leveling; unique on `[workspaceId, userId]` |
| `Project` | `id` (UUID), `workspaceId`, `name`, `description?` | Groups `tasks` within a `Workspace` |
| `Task` | `id` (UUID), `workspaceId`, `projectId`, `title`, `category`, `status`, `dueDate?` | Core work item; links to `submissions` and `fileWorkUnits` |
| `CodeSubmission` | `id` (UUID), `taskId`, `userId`, `codeSnippet` | Stores code submitted to `SandboxRunner` |
| `SkillProfile` | `id` (UUID), `userId`, `score` | Tracks member skill scores (1–100) for auto-assignment |
| `Comment` | `id` (UUID), `userId`, `taskId` | Task collaboration comments |
| `ActivityLog` | `id` (UUID), `workspaceId`, `userId` | Audit trail for workspace actions |
| `RepositoryConnection` | `id` (UUID), `workspaceId` | Links external repositories for `SecondBrainAgent` / `DocSyncSuggestion` |

## 4. Indexes and Constraints
- Tenant foreign keys (`workspaceId`, `userId`) are indexed (`@@index([workspaceId])`, `@@index([userId])`) for query performance.
- `WorkspaceMember` enforces `@@unique([workspaceId, userId])`.
- Cascading deletes (`onDelete: Cascade`) are configured on `Workspace` and `User` relations.

## 5. Migrations and Seed Data
- Schema sync: `npx prisma generate` and `npx prisma db push`.
- Seed script: `prisma/seed.ts` populates initial development records.

## 6. Data Integrity Considerations
All workspace queries in `src/server/routers/` filter by `workspaceId` to prevent cross-tenant data access.
