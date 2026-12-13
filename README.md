[README (1).md](https://github.com/user-attachments/files/36292785/README.1.md)
# CyberGuard – Cybersecurity Management Platform

Centralized web platform for security incident management, vulnerability management (NVD with OSV fallback),
user and role management, audit logs, notifications and security analytics.

**Live demo:** https://cyber-guard2026.vercel.app

## Team
- Rufida Mohamed (Team Leader)
- Ali Mohamed

## Features
- Role-based access (Admin, Security Analyst, Employee) with Supabase Auth and Row-Level Security
- Incident reporting, triage, assignment, comments, status lifecycle and SLA tracking
- Vulnerability register with asset links and patch pipeline; CVE lookup (NVD, OSV fallback)
- Role-scoped notifications and alert dispatch
- Dashboards, analytics (MTTR, SLA, exposure, governance) and CSV export
- Audit log of all important operations

## Tech stack
React · TypeScript · Vite · Tailwind CSS · Node.js · Express · Zod · Supabase (Auth + PostgreSQL) · Vercel

## Architecture
Three-tier layered client-server with MVC (React views, Express controllers, services, repositories).

## Branching and workflow
- `main` – stable, deployed to Vercel
- `develop` – integration
- `feature/CG-<issue>-<name>` – one branch per Jira story, merged by pull request
- Commit format: `CG-12: validate incident status transitions`

## Quality gate
`npm ci` → `npx tsc --noEmit` → `npm test` → `npm run build`

## Documentation
See `docs/CyberGuard_Phase2_Documentation.docx` (SRS, UML diagrams, database, tests, Jira).
