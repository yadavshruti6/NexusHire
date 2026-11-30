# NexusHire — Recruitment Operations Platform

A talent acquisition workspace for job management, candidate lifecycle control, assessments, analytics, and CSV-ready reporting.

**Live demo:** https://nexus-hire-tawny.vercel.app

![Screenshot](docs/screenshots/NexusHire-screenshot.png)

## What it does

NexusHire is a recruiter-facing workspace that brings open roles, candidate pipelines, assessments and hiring analytics into one responsive interface. It runs entirely on mocked data by default — no backend needed to try it.

## Features

- **Job Management** — search, filter, and manage open roles
- **Candidate Pipeline** — stage-based pipeline visibility and profile review
- **Assessments** — structured evaluation workflows tied to hiring roles
- **Recruitment Analytics** — hiring funnel and performance insights (Recharts)
- **CSV Export** — operational reporting and data portability
- **Local-first data** — Dexie/IndexedDB persistence, so demo data survives reloads
- **Responsive UI** — desktop and mobile-friendly

## Tech stack

- React 19, TypeScript, Vite
- Tailwind CSS, Radix UI, Lucide React
- React Router, React Hook Form + Zod
- Dexie (IndexedDB), MSW (mock API), Recharts
- clsx, tailwind-merge, date-fns, Sonner

## Run locally

```bash
git clone https://github.com/yadavshruti6/NexusHire.git
cd NexusHire
npm install
npm run dev
```

The app runs with mocked recruitment data by default, so no external backend is required.

```bash
npm run build    # type-check and build the production bundle
npm run preview  # preview the production build locally
npm run lint     # Run ESLint across the codebase
```

## Deployment

Deployed on Vercel (`npm run build`, output directory `dist`, SPA fallback routing via `vercel.json`). Verify `/`, `/jobs`, `/candidates`, `/assessments`, and `/analytics` after deploying.

## Future roadmap

- Authentication and role-based access control
- Replace mocked storage with a production backend and persistent database
- Source-of-hire and time-to-hire reporting, saved filters, bulk actions
- Export presets and scheduled reporting

## Author

Built by **Shruti Yadav** — B.Tech ECE, IIIT Kota (Class of 2027). [GitHub](https://github.com/yadavshruti6) · [LinkedIn](https://www.linkedin.com/in/shruti-yadav-57108a2a3/)
