# NexusHire
**Live demo:** https://nexus-hire-tawny.vercel.app

<p align="center">
   <img src="https://capsule-render.vercel.app/api?type=waving&height=260&text=NexusHire&fontAlign=50&fontAlignY=34&desc=Recruitment%20Operations%20Platform&descAlign=50&descAlignY=58&color=0:0f172a,100:334155&fontColor=ffffff" alt="NexusHire banner" />
</p>

<p align="center">
   <strong>A talent acquisition workspace for job management, candidate lifecycle control, assessments, analytics, and CSV-ready reporting.</strong>
</p>

<p align="center">
   <a href="#installation">Installation</a> ·
   <a href="#application-showcase">Application Showcase</a> ·
   <a href="#engineering-highlights">Engineering Highlights</a> ·
   <a href="#deployment">Deployment</a>
</p>

<p align="center">
   <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React 19" />
   <img src="https://img.shields.io/badge/TypeScript-First-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
   <img src="https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
   <img src="https://img.shields.io/badge/Dexie-IndexedDB-4B5563?style=for-the-badge" alt="Dexie" />
   <img src="https://img.shields.io/badge/MSW-Mock%20API-ff6a33?style=for-the-badge" alt="MSW" />
</p>

## Project Tagline

**NexusHire is a recruiter-grade recruitment operations platform built to help teams manage open roles, evaluate candidates, and inspect hiring performance in one responsive interface.**

## Recruiter Highlights

- **React 19 architecture** delivers a modern, component-driven frontend experience for recruiting teams.
- **TypeScript-first development** keeps hiring workflows predictable, typed, and easier to maintain.
- **IndexedDB persistence with Dexie** enables local-first data handling for demos and offline-friendly product behavior.
- **MSW-powered API simulation** gives the app realistic request/response flows without requiring a backend.
- **Recharts analytics** surfaces hiring funnel and performance insights in a recruiter-friendly visual layer.
- **Responsive design** supports desktop review sessions and mobile-friendly recruiting workflows.
- **CSV export capabilities** support operational reporting, handoffs, and stakeholder updates.
- **Modular component architecture** keeps jobs, candidates, assessments, layout, and UI primitives cleanly separated.

## Engineering Highlights

- **Component-driven architecture** with reusable UI and feature-specific composition.
- **Scalable routing** using React Router across jobs, candidates, assessments, and analytics views.
- **Type safety** across app code, data models, and service boundaries.
- **Local-first persistence** with Dexie and IndexedDB for fast, reliable data interaction.
- **Mock API infrastructure** via MSW to simulate a production-shaped product during development.
- **Data visualization** with Recharts for insight-rich hiring analytics.
- **Responsive UX** tuned for modern browser layouts and recruiter workflows.

## Feature Showcase

- **Job Management** for search, filtering, and lifecycle control across open roles.
- **Candidate Tracking** for stage-based pipeline visibility and profile review.
- **Assessments** for structured evaluation workflows tied to hiring roles.
- **Recruitment Analytics** for funnel visibility and performance monitoring.
- **CSV Export** for operational reporting and data portability.
- **Responsive UI** for a polished experience across screen sizes.

## 📸 Application Showcase

<p align="center">
   A visual tour of NexusHire as a recruiter-facing SaaS product, from dashboard overview to assessment management.
</p>

### Dashboard

![Dashboard](assets/dashboard.png)

The dashboard presents a concise operating view of active recruiting work so talent teams can prioritize the right actions quickly.

### Feature Highlights

![Feature Highlights](assets/features.png)

This overview frames the platform as a connected recruitment workspace, making the core product capabilities easy to understand at a glance.

### Job Management

![Job Management](assets/jobs.png)

Recruiters can manage open roles with a clear, structured workflow that supports fast review, filtering, and role-level visibility.

### Candidate Pipeline

![Candidate Pipeline](assets/candidates.png)

The candidate pipeline keeps hiring stages visible and actionable, helping teams move applicants through the lifecycle with confidence.

### Assessment Management

![Assessment Management](assets/assessments.png)

Assessment management gives hiring teams a structured way to define, review, and maintain role-specific evaluation flows.

## Architecture

```mermaid
flowchart LR
   Browser[Browser / Static Host] --> Router[React Router]
   Router --> Pages[Page-Level Views]
   Pages --> Components[Modular Recruitment Components]
   Components --> UI[Shared UI Primitives]
   Pages --> Analytics[Recharts Dashboards]
   Pages --> Service[DatabaseService]
   Service --> Dexie[Dexie + IndexedDB]
   Service --> Seed[Seed Data]
   MSW[MSW] --> API[/api/* simulation/]
   API --> Service
   Service --> Export[CSV Export]
```

NexusHire uses a client-side React architecture with page-level routing, feature-focused components, and a local data layer backed by Dexie. MSW supplies realistic API behavior so the product feels production-shaped without depending on an external service.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite
- **Routing:** React Router
- **State and Data:** Dexie, IndexedDB, local seed data
- **Mocking:** MSW
- **Charts:** Recharts
- **Forms and Validation:** React Hook Form, Zod, @hookform/resolvers
- **UI System:** Tailwind CSS, Radix UI, Lucide React, shadcn-inspired patterns
- **Utilities:** clsx, tailwind-merge, date-fns, Sonner

## Installation

```bash
npm install
npm run dev
```

The app runs with mocked recruitment data by default, so no external backend is required for the standard local workflow.

### Available Scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Type-check and build the production bundle
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint across the codebase
```

## Deployment

NexusHire is production-ready for static deployment on Vercel and other modern hosts.

### Vercel

1. Connect the repository to Vercel.
2. Use `npm run build` as the build command.
3. Set the output directory to `dist`.
4. Keep the included `vercel.json` rewrite so client-side routes resolve correctly.
5. Deploy and verify `/`, `/jobs`, `/candidates`, `/assessments`, and `/analytics`.

### Deployment Notes

- The Vite build is already configured through `npm run build`.
- The repository includes SPA fallback routing for production hosting.
- The screenshot paths in this README use relative links that work on GitHub after push.

## Project Structure

```text
.
├── assets/
│   ├── assessments.png
│   ├── candidates.png
│   ├── dashboard.png
│   ├── features.png
│   └── jobs.png
├── public/
│   ├── logo.svg
│   └── mockServiceWorker.js
├── src/
│   ├── components/
│   │   ├── assessments/
│   │   ├── candidates/
│   │   ├── jobs/
│   │   ├── layout/
│   │   └── ui/
│   ├── hooks/
│   ├── lib/
│   │   ├── db.ts
│   │   ├── msw.ts
│   │   └── seed-data.ts
│   ├── pages/
│   │   ├── AnalyticsPage.tsx
│   │   ├── HomePage.tsx
│   │   ├── asssessments/
│   │   ├── candidates/
│   │   └── jobs/
│   ├── styles/
│   │   └── global.css
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── package.json
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── vite.config.ts
└── vercel.json
```

## Future Roadmap

- Add authentication and role-based access control.
- Replace mocked storage with a production backend and persistent database.
- Expand analytics with source-of-hire and time-to-hire reporting.
- Add saved filters, bulk actions, and recruiter-specific views.
- Extend export options with presets and scheduled reporting.

## 👨‍💻 Author

**Shruti Yadav**

B.Tech, Electronics and Communication Engineering  
Indian Institute of Information Technology Kota (IIIT Kota)

- GitHub: https://github.com/yadavshruti6
- Email: shrutiyadav7861@gmail.com
