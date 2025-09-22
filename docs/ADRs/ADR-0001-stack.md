# ADR-0001 — Tech Stack & Key Choices

**Date:** 2025-09-21  
**Status:** Accepted

## Context
We need a modern, deployable stack that:
- Keeps auth simple and reliable
- Stores data in Postgres with room to grow
- Plays nicely with server components and edge

## Decision
- **Framework:** Next.js (App Router, TS)
- **Styling:** Tailwind CSS + Headless UI (simple, fast)
- **Auth:** **Clerk** (email/magic link; production-friendly; great DX)
- **Database:** Supabase Postgres
- **Data Access:** Supabase JS (start simple; Prisma optional later)
- **Hosting:** Vercel
- **Component Kit:** Minimal, build our own small set for exam UI

## Consequences
- We avoid fighting Supabase Auth configs (Clerk handles auth reliably).
- We still use Supabase for Postgres, RLS, SQL, dashboards.
- Server actions/route handlers call Supabase using the service role on the server.
- Local dev with .env files; production with Vercel Env Vars + Clerk Prod instance.

## Alternatives Considered
- Supabase Auth + JS client only — rejected due to repeated URL/env pitfalls.
- Firebase — rejected; SQL and relational features are important.
- Remix/Expo — Next.js best fits our needs + ecosystem.

## Follow-ups
- ADR-0002 if we add payments.
- ADR-0003 if we switch to Prisma.
