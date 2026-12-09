# Technology Stack — Cadenvorx

All technologies and versions below are verified directly from [package.json](package.json) and repository configuration files.

## 1. Programming Languages
- **TypeScript (`^5`)**: Primary language for frontend, backend tRPC routers, AI agents, Prisma seed, and tests (`tsconfig.json`).

## 2. Frontend Frameworks and Libraries
- **Next.js (`16.2.10`)**: App Router framework (`src/app/`), SSR, and API route handling.
- **React (`19.2.4`) & React DOM (`19.2.4`)**: UI component rendering.
- **Tailwind CSS (`^4`) & `@tailwindcss/postcss` (`^4`)**: Utility-first styling (`postcss.config.mjs`, `src/app/globals.css`).
- **Lucide React (`^1.24.0`)**: Icon library.
- **TanStack React Query (`^5.101.2`)**: Client-side data fetching and caching.

## 3. Backend Frameworks and Runtime
- **Node.js (`@types/node: ^20`)**: Server runtime.
- **tRPC (`11.0.0-rc.374`)**: `@trpc/server`, `@trpc/client`, `@trpc/react-query`, `@trpc/next` for type-safe RPC APIs.
- **Zod (`^4.4.3`)**: Runtime schema validation for tRPC inputs.

## 4. Database Technologies
- **PostgreSQL**: Primary relational database (`DATABASE_URL`).
- **Prisma (`^5.14.0`) & `@prisma/client` (`^5.14.0`)**: ORM, schema management (`prisma/schema.prisma`), and seeding (`prisma/seed.ts`).

## 5. Authentication Technologies
- **Clerk (`@clerk/nextjs: ^7.5.16`)**: Session management and route protection via `src/middleware.ts`.

## 6. AI/ML Libraries
- **Vercel AI SDK (`ai: ^7.0.19`)**: Installed for AI orchestration alongside modular agent classes in `src/server/agents/`.

## 7. External APIs and Integrations
- **Clerk Auth API**: Configured via `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`.
- **GitHub Repository Sync (`RepositoryConnection` / `SecondBrainAgent`)**: Modeled in Prisma and `src/server/routers/ai.ts` (currently mocked).

## 8. Build Tools and Package Managers
- **npm**: Package manager (`package-lock.json`).
- **ESLint (`^9`) & `eslint-config-next` (`16.2.10`)**: Linting (`eslint.config.mjs`).
- **Vitest (`^4.1.10`)**: Unit/integration test runner (`tests/integration/assignment.test.ts`).
- **Playwright (`^1.61.1`)**: End-to-end browser testing (`tests/e2e/login.spec.ts`).

## 9. Infrastructure and Deployment Tools
- Standard Next.js build/start pipeline (`npm run build`, `npm run start`). No Dockerfile or CI/CD workflows are currently present.

## 10. Configured vs. Operationally Verified Integrations
| Integration | Status | Notes |
|---|---|---|
| PostgreSQL + Prisma | Configured | Requires local/remote `DATABASE_URL` |
| Clerk Auth | Configured | Requires Clerk keys in `.env`; demo bypass exists on `/login` |
| Vercel AI SDK / Agents | Prototype / Mocked | `aiRouter` returns mock Claude/Groq/Gemini responses |
| SandboxRunner | Simulated | Simulates Docker/Vitest execution in-process |

See [ARCHITECTURE.md](ARCHITECTURE.md) and [README.md](README.md) for how these technologies interact.
