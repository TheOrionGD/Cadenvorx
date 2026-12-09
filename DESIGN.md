# UI/UX Design Documentation — Cadenvorx

## 1. Design Philosophy and Principles
Cadenvorx follows a **clarity-first engineering workspace** design philosophy: high-contrast typography, structured multi-view navigation, and immediate visual feedback for task states and sandbox validation logs.

## 2. Colour Palette and Typography
The project's visual identity uses a **Silver & Gold** palette paired with charcoal and off-white surfaces (applied across documentation diagrams and branding):

| Token | Hex | Usage |
|---|---|---|
| Gold Accent | `#C9A227` | Primary borders, highlights, badges |
| Warm Gold | `#D4AF77` | Secondary accents, server/agent nodes |
| Charcoal | `#414A4C` | Primary headers, dark surfaces, text |
| Silver | `#C0C0C0` | Secondary borders, status indicators |
| Platinum | `#E5E4E2` | Data layer surfaces, subtle dividers |
| Ivory / Off-White | `#F8F6F0` | Light client surfaces, card backgrounds |

Styling is implemented with **Tailwind CSS v4** (`@tailwindcss/postcss`) in `src/app/globals.css`, paired with **Lucide React** (`^1.24.0`) for iconography.

## 3. Spacing, Sizing, and Layout System
- **App Router Layout:** `src/app/layout.tsx` wraps the application in `TRPCProvider` (`src/app/_providers/trpc-provider.tsx`) and global styles.
- **Workspace Shell:** Sub-routes under `src/app/workspaces/[workspaceId]/` share a consistent workspace context.

## 4. Component Design and Reusable Patterns
- **`SandboxTerminal` (`src/components/sandbox-terminal.tsx`):** Terminal-style UI component displaying simulated Vitest execution logs, pass/fail assertions, and security alerts.
- **tRPC + React Query Hooks (`src/utils/trpc.ts`):** Reusable typed hooks for data fetching and mutations across views.

## 5. Navigation and Page Layouts
- **Public:** `/` (`src/app/page.tsx`), `/login` (`src/app/login/page.tsx`).
- **Workspace Hub:** `/workspaces` (`src/app/workspaces/page.tsx`).
- **Workspace Views (`/workspaces/[workspaceId]/`):**
  - Execution: `/kanban`, `/calendar`, `/timeline`, `/portfolio`, `/tasks/[taskId]`
  - Governance: `/approvals`, `/audit`, `/skills`, `/integrations`, `/settings`

## 6. Responsive Design Behaviour
`tests/e2e/login.spec.ts` specifies viewport resizing checks on `/login`. Full responsive testing across all workspace sub-views is not yet automated.

## 7. Interaction Patterns and Animations
- Client-side mutations and optimistic/cached updates via `@tanstack/react-query`.
- Interactive auth-bypass button (`#btn-bypass-auth`) on `/login` for local demo testing.

## 8. Accessibility Considerations
Semantic HTML headings (`h2` verified in `tests/e2e/login.spec.ts`) and Lucide icons are used; formal WCAG audit has not been conducted.

## 9. Existing Screenshots and Design References
- Brand asset: [logo.png](logo.png)
- Static SVGs: `public/file.svg`, `public/globe.svg`, `public/next.svg`, `public/vercel.svg`, `public/window.svg`
- No UI screenshots are currently stored in the repository.

## 10. Known UI/UX Limitations
- Dedicated UI screenshots and component Storybook documentation are not yet present.
- Responsive behavior across complex views (`/kanban`, `/timeline`) is unverified by automated tests.
