---
name: best-libraries
description: "Select the best-in-class library for a given task. Use before adding a new dependency to verify it is actively maintained, widely adopted in 2024+, well-typed with TypeScript, and the current community consensus choice. Covers frontend, backend, testing, data fetching, state management, validation, and tooling."
---

# Best Libraries

## When to Use

Invoke this skill when:
- Deciding which library to use for a new task (e.g. "what should I use for form validation?")
- Evaluating whether a library already in `package.json` is still the right choice
- Comparing two or more candidate libraries
- Auditing a project for outdated or abandoned dependencies

---

## Evaluation Criteria

Before recommending any library, verify all of the following:

| Criterion | What to check |
|-----------|--------------|
| **Active maintenance** | Last commit within 6 months; open issues being triaged; no "archived" or "deprecated" banner on the repo |
| **Community adoption** | Weekly npm/PyPI/cargo downloads; GitHub stars trend (growing or stable, not declining) |
| **TypeScript support** | First-party types (`@types/*` is acceptable but first-party is preferred); no `any` leakage in the public API |
| **Bundle size** | Check bundlephobia.com for JS libs — flag anything over 50 kB gzipped for a client-side utility |
| **Licence** | MIT, Apache-2.0, or BSD preferred; flag AGPL or commercial licences that may restrict use |
| **Security posture** | Check for known CVEs via `npm audit` or OSV.dev; flag any with high/critical unpatched vulns |

---

## Recommended Picks by Category (2024–2026)

Use these as starting points — always verify current status before recommending.

### Frontend / React ecosystem
| Task | Recommended | Avoid |
|------|------------|-------|
| Animation | **Framer Motion** | react-spring (more complex API), Animate.css (CSS-only, limited) |
| Data fetching | **TanStack Query (React Query) v5** | SWR (less feature-rich), Axios alone (no caching) |
| Forms | **React Hook Form** + **Zod** | Formik (heavier, slower), redux-form (deprecated) |
| State management | **Zustand** (simple) / **Jotai** (atomic) | Redux (overkill for most apps), MobX |
| Routing | **React Router v6** / **TanStack Router** | Reach Router (deprecated) |
| UI components | **shadcn/ui** (copy-paste, Tailwind) / **Radix UI** (headless) | Material UI (heavy), Ant Design (opinionated) |
| Tables | **TanStack Table v8** | react-table v7 (old API) |
| Date handling | **date-fns** / **Temporal API** (native) | moment.js (unmaintained), dayjs (smaller but less featured) |
| Charts | **Recharts** (simple) / **Nivo** (complex) | Chart.js (imperative, harder to use in React) |
| Validation | **Zod** | Yup (less type-safe), Joi (Node-only) |

### Backend / Node.js
| Task | Recommended | Avoid |
|------|------------|-------|
| HTTP framework | **Hono** (edge/Node) / **Fastify** (performance) | Express (unmaintained types, slow), NestJS (heavy for small services) |
| ORM | **Drizzle ORM** (type-safe SQL) / **Prisma** (DX-first) | TypeORM (decorator-heavy, slower) |
| Validation | **Zod** | class-validator (decorator-based) |
| Auth | **Auth.js (NextAuth v5)** / **Lucia** | Passport.js (old API, no types by default) |
| Queue | **BullMQ** | Bull (predecessor, less maintained) |
| Logging | **Pino** | Winston (heavier), console.log |

### Testing
| Task | Recommended |
|------|------------|
| Unit / integration (JS/TS) | **Vitest** (fast, Vite-native) or **Jest** (mature ecosystem) |
| Component testing | **Testing Library** (`@testing-library/react`) |
| E2E | **Playwright** |
| API testing | **Supertest** / **Hurl** |
| Visual regression | **Chromatic** / **Percy** |
| Python | **pytest** |

### Tooling
| Task | Recommended |
|------|------------|
| Bundler | **Vite** (dev) / **Rollup** / **esbuild** (prod) |
| Linter | **ESLint** (flat config) + **typescript-eslint** |
| Formatter | **Prettier** |
| Monorepo | **Turborepo** / **pnpm workspaces** |
| CSS | **Tailwind CSS v4** / **CSS Modules** |
| Package manager | **pnpm** (disk efficiency, strict hoisting) |

---

## Procedure

### Step 1 — Identify the task
Determine the precise problem the library needs to solve. A narrow problem statement leads to a better recommendation.

### Step 2 — Check what already exists
Scan `package.json` / `go.mod` / `requirements.txt` for relevant existing dependencies. Prefer extending an existing library over introducing a new one.

### Step 3 — Apply evaluation criteria
For each candidate library, run through the evaluation table above. Do not recommend a library that fails any of:
- Not maintained in the last 12 months
- No TypeScript support (for TypeScript projects)
- Known unpatched high/critical CVEs

### Step 4 — State the recommendation clearly
Provide:
1. **Recommended library** — name, version, install command.
2. **Reason** — two or three specific reasons it wins (not generic praise).
3. **Trade-offs** — what it does not do well or where an alternative would be preferable.
4. **Alternatives considered** — briefly explain why runners-up were not chosen.

### Step 5 — Minimal integration example
Provide a minimal, working code example showing the library being used for the stated task. Keep it under 30 lines.

---

## Key Principles

1. **Recency matters**: A library that was best-in-class in 2020 may not be today. Always verify the last release date and issue activity.
2. **TypeScript-first**: In TypeScript projects, first-party types are not optional.
3. **Bundle awareness**: For client-side libraries, bundle size is a feature. Check bundlephobia before recommending.
4. **Prefer less**: One library that does two things well beats two libraries that each do one thing.
5. **Licence clarity**: Flag any licence that could restrict commercial use before recommending.
