# Security Policy — Cadenvorx

## Security Mechanisms
- **Authentication:** Clerk (`@clerk/nextjs`) via `src/middleware.ts`.
- **Input Validation:** Zod 4 schemas on tRPC procedures.
- **Database Isolation:** Prisma queries scoped by `workspaceId` and `WorkspaceRole`.

## Reporting a Vulnerability
Please report security issues responsibly via GitHub Issues on `https://github.com/TheOrionGD/Cadenvorx`.
