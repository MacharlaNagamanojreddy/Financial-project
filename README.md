<div align="center">

# Northstar Finance

**A personal finance app for young professionals: log expenses, track savings goals and see one clear financial wellness score.**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20Postgres-3ecf8e?style=flat-square&logo=supabase&logoColor=white)
![Typecheck](https://img.shields.io/badge/typecheck-passing-2ea44f?style=flat-square)
![Lint](https://img.shields.io/badge/eslint-passing-2ea44f?style=flat-square)

[What it does](#what-it-does) · [Screenshots](#screenshots) · [Wellness score](#how-the-wellness-score-works) · [Architecture](#architecture) · [Quick start](#quick-start) · [Database](#database-and-security) · [Status](#status)

</div>

Northstar Finance turns a month of spending into something readable: where the money went, whether savings goals are on pace, and a single 0 to 100 wellness score with plain-language advice. It runs against Supabase, or entirely on your machine with no account when Supabase is not configured.

![Northstar Finance dashboard](docs/assets/dashboard-overview.png)

**Stack:** Next.js 16 (App Router, Server Actions) · React 19 · TypeScript · Tailwind CSS 4 · Supabase (Auth + Postgres with row-level security) · Recharts · Zod

## What it does

| Page | Purpose |
|---|---|
| **Dashboard** (`/`) | Current balance, monthly spend, monthly savings room, goals funded and the wellness score |
| **Add expense** (`/add-expense`) | Log an expense with a category and a note |
| **Transactions** (`/transactions`) | Full history with category filters |
| **Goals** (`/goals`) | Create savings goals and add contributions, with progress against pace |
| **Insights** (`/insights`) | Charts and plain-language observations about spending and savings |
| **Profile** (`/profile`) | Saved profile and starting balance |
| **Sign in / Sign up** | Email and password authentication |

Adding an expense also steps the saved balance down, and the dashboard says so.

## Screenshots

| Dashboard | Sign in |
|---|---|
| ![Dashboard](docs/assets/dashboard-overview.png) | ![Sign in](docs/assets/sign-in.png) |

## How the wellness score works

The score is a weighted average of three sub-scores, each 0 to 100 (see [`src/lib/finance.ts`](src/lib/finance.ts)):

| Component | Weight | What it measures |
|---|:---:|---|
| **Spending consistency** | 34% | How stable week-to-week spending is |
| **Savings ratio** | 36% | How much of the monthly income is left for saving. Full marks at a 30% savings rate |
| **Goal progress** | 30% | Completion of each goal (up to 70 points) plus whether it is on pace (up to 30 points) |

## Architecture

```mermaid
flowchart TD
    U[User Browser] --> N[Next.js 16 App Router]

    N --> L[Layouts and Pages]
    N --> SA[Server Actions]
    N --> PX[Proxy Layer]
    N --> UI[Client UI Components]

    L --> AU[Auth Layer]
    SA --> AU
    SA --> DATA[Finance Data Layer]
    PX --> AU

    AU --> MODE{Backend Mode}
    DATA --> MODE

    MODE -->|Supabase configured| SUPA[Supabase Auth + Postgres]
    MODE -->|Local mode| LOCAL[Local JSON Store]

    SUPA --> TABLES[profiles / expenses / goals]
    LOCAL --> FILE[.local-data/finance.json]
```

Form input is validated with Zod before it reaches either backend.

## Quick start

You need Node 20 or 22. Node 23 may print engine warnings from the dependencies but the app still installs.

### Option A: local mode (no account)

```bash
git clone https://github.com/MacharlaNagamanojreddy/Financial-project.git
cd Financial-project
npm install
npm run dev
```

Open http://localhost:3000. With no Supabase variables set, sign-up and sign-in still work and your data is stored in `.local-data/finance.json` (git-ignored).

### Option B: with Supabase

1. Create a Supabase project and run [`supabase/schema.sql`](supabase/schema.sql) in its SQL editor.
2. Create `.env.local` with:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://<your-project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your anon key>
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

3. Run `npm run dev`.

## Database and security

[`supabase/schema.sql`](supabase/schema.sql) creates:

- tables `profiles`, `expenses` and `goals`
- a trigger that creates a profile for each new user
- **row-level security on all three tables**, with per-operation policies so each user can only reach their own rows
- `add_expense_with_balance`, a function that records an expense and updates the balance in one atomic step
- `increment_goal_progress`, a function that adds a goal contribution atomically

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |

## Status

- `npm run typecheck` and `npm run lint` both pass on the current code.
- There is **no automated test suite** yet.
- The dashboard screenshot is from a demo account with sample values, and personal details were removed from it.

## Author

**Macharla Naga Manoj Reddy** · [GitHub](https://github.com/MacharlaNagamanojreddy) · [LinkedIn](https://www.linkedin.com/in/nagamanoj-reddy-8a9888258/)

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Macharla Naga Manoj Reddy.
