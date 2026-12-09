# API Documentation — Cadenvorx

## 1. API Overview and Base URLs
Cadenvorx exposes a type-safe **tRPC 11** API mounted at `/api/trpc/[trpc]` (`src/app/api/trpc/[trpc]/route.ts`).
- **Local Base URL:** `http://localhost:3000/api/trpc`
- **Root Router:** `appRouter` (`src/server/routers/_app.ts`)

## 2. Authentication and Authorization
- **Middleware:** `src/middleware.ts` enforces Clerk authentication on `/api/trpc(.*)`.
- **Procedures (`src/server/trpc.ts`):**
  - `publicProcedure`: Unauthenticated access.
  - `protectedProcedure`: Requires valid `ctx.userId`; throws `TRPCError({ code: "UNAUTHORIZED" })` otherwise.
  - `createWorkspaceProcedure(roles)`: Requires `input.workspaceId` and verifies `WorkspaceMember.role` against allowed `WorkspaceRole` values.

## 3. Router Endpoints

### `workspaces` (`src/server/routers/workspaces.ts`)
| Procedure | Type | Auth | Input Schema (Zod) | Description |
|---|---|---|---|---|
| `workspaces.create` | Mutation | `protectedProcedure` | `{ name: string (min 2), slug: string (min 2) }` | Creates workspace and assigns creator as `OWNER` |
| `workspaces.list` | Query | `protectedProcedure` | None | Lists workspaces where `ctx.userId` is a member |
| `workspaces.addMember` | Mutation | `OWNER`, `ADMIN` | `{ workspaceId, targetUserEmail, role: WorkspaceRole }` | Adds a user to the workspace |

### `tasks` (`src/server/routers/tasks.ts`)
| Procedure | Type | Auth | Input Schema (Zod) | Description |
|---|---|---|---|---|
| `tasks.create` | Mutation | `OWNER`, `ADMIN`, `MANAGER` | `{ workspaceId, projectId, title, description?, category: TaskCategory, dueDate? }` | Creates a new task |
| `tasks.list` | Query | `protectedProcedure` | `{ workspaceId }` | Lists tasks with `submissions` and `fileWorkUnits` |
| `tasks.ingestFileAndAssign` | Mutation | `OWNER`, `MANAGER` | Workspace/task ingestion payload | Triggers file ingestion and skill-based auto-assignment |

### `ai` (`src/server/routers/ai.ts`)
| Procedure | Type | Auth | Input Schema (Zod) | Description |
|---|---|---|---|---|
| `ai.prioritizeTasks` | Mutation | `OWNER`, `ADMIN`, `MANAGER` | `{ workspaceId }` | Returns mocked Claude priority recommendations (`HIGH`/`MEDIUM`/`LOW`) |
| `ai.chatWorkspaceQuery` | Mutation | `protectedProcedure` | `{ workspaceId, message }` | Returns mocked Groq assistant reply |
| `ai.auditCodeDocDrift` | Mutation | `OWNER`, `ADMIN` | `{ workspaceId, repoConnId }` | Creates a mocked `DocSyncSuggestion` record |

## 4. Error Handling
tRPC returns standard JSON-RPC error envelopes formatted by `errorFormatter` in `src/server/trpc.ts`. Missing sessions return `UNAUTHORIZED` (HTTP 401).

## 5. Rate Limits & Webhooks
No rate limiting or external webhook endpoints are currently implemented.
