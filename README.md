<div align="center">

# Production OS

**Production is chaos. This runs it in order.**

Crew, equipment, schedules, budgets and deliverables — one secure workspace,
from the first call sheet to final delivery.

[**Live demo →**](https://production-os-two.vercel.app/)

</div>

---

## What this is

Production OS is a production-planning system built for small video crews
(2–10 people), solo freelancers, and production companies — the tool that
replaces the spreadsheet + group chat + shared drive combo every shoot ends
up running on by lunch.

This repository is a **showcase**, not the working codebase. The real
repository is private (real client and crew data lives in it); this one
exists to describe what was built and how, with screenshots from the
product's own public marketing site. **Source available on request** —
happy to walk through the code directly.

## What it does

One production moves through four connected stages, all in the same
workspace:

- **Pre-production** — projects & a production calendar, crew and equipment
  assignment, a live readiness score ("what's actually ready, not just
  planned"), dynamic checklists per production type.
- **Production** — a live shoot-day timeline, crew directory with contact
  info, a mobile-first on-set checklist, notes captured where the work
  happens.
- **Post-production** — deliverables that track their own status through
  review, not a side spreadsheet someone forgets to update.
- **Delivery** — handoff, documentation, close-out.

Everything is connected because a production actually is: the crew you
booked shows up on the calendar, the equipment you reserved shows up in the
readiness score, a deliverable's status shows up on the dashboard the
moment a version lands. Nothing is a separate app wearing the same login.

<p align="center">
  <img src="assets/hero-dashboard.png" alt="Production OS dashboard — workspace overview with readiness score, crew confirmation, and equipment reserved" width="820">
</p>

<p align="center">
  <img src="assets/preproduction-timeline.png" alt="Pre-production readiness checklist alongside a shoot-day timeline (crew call, camera up, lunch, golden-hour scene)" width="820">
</p>

<p align="center">
  <img src="assets/connected-workspace.png" alt="Diagram: Project at the center, connected to Crew, Gear, Calendar, Checklist, Deliverables, and Readiness" width="820">
</p>

## Feature surface

- Projects, production calendar, and per-project readiness scoring
- Crew directory, availability, and per-project assignment
- Equipment inventory — company-owned, personally-owned, and rental,
  with per-day availability/reservation tracking across projects
- Rental provider directory, rental orders, and shareable rental request
  documents (multi-language)
- Production-day timeline builder, with reusable templates and an
  AI-assisted first draft
- Deliverables tracking through a review/approval workflow
- Post-production workflow board (kanban-style)
- Knowledge base for crew-facing reference docs
- Workspace-level roles, project-scoped access, and a public, session-less
  **Crew View** share link for people who don't need a full account
- Economics: client pricing, expense tracking, margin visibility

## Tech stack

- **Framework**: Next.js 16 (App Router, Server Actions), React 19, TypeScript
- **Database**: PostgreSQL via Supabase, accessed directly through Drizzle ORM
  (not the Supabase SDK — the app talks to Postgres like any other
  provider-agnostic backend would)
- **Auth / Realtime / Storage**: Supabase
- **Styling**: Tailwind CSS
- **AI**: pluggable provider (Anthropic / Gemini) behind a port, used for
  first-draft timeline generation — never a silent, un-reviewable write
- **Hosting**: Vercel

## Architecture notes

The backend follows a Ports & Adapters (hexagonal) shape: a domain layer
(`Project`, `Equipment`, `Person`, …) that never touches Postgres directly,
a repository layer of interfaces implemented by Drizzle-backed adapters,
and domain services that own business logic like readiness scoring and
equipment availability — computed on read, never persisted, so there's no
second copy of the truth that can drift from the first. The frontend is
edited through named business actions (`Complete Checklist Item`, `Move
Timeline Event`, …), not a generic CRUD endpoint, which keeps write
conflicts small and permissions precise.

Multi-tenancy is workspace-scoped with both application-level
authorization and Postgres Row-Level Security underneath it as a second,
independent enforcement layer.

## Status

Actively developed, in production use. Full version history, architecture
decisions, and the reasoning behind them live in the private repository's
`CHANGELOG.md` and `ARCHITECTURE.md`.

---

<div align="center">

Screenshots above are from Production OS's own public marketing page — no
client, project, or crew data is shown anywhere in this repository.

</div>
