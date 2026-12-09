# Contributing to Cadenvorx

## Prerequisites
- Node.js v20+ and `npm`
- PostgreSQL database (`DATABASE_URL`)
- Clerk API keys

## Local Setup & Commands
1. Clone `https://github.com/TheOrionGD/Cadenvorx.git`.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and set `DATABASE_URL` and Clerk keys.
4. Run `npx prisma generate` and `npx prisma db push`.
5. Start dev server: `npm run dev`.
6. Lint & build: `npm run lint` and `npm run build`.
