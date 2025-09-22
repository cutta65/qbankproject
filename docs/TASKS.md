# Tasks (Working Plan)

## Conventions
- We never code a feature until the spec & routes are written.
- Every code PR references a doc line or ADR id.
- Keep PRs small (one feature or one page at a time).

## Sprint 0 — Foundations
- [ ] Create docs folder & files (this commit)
- [ ] Next.js app scaffolded
- [ ] Tailwind configured
- [ ] Clerk dev instance connected
- [ ] Supabase project created, connection tested
- [ ] Env vars set locally and on Vercel
- [ ] Health page returns 200 (db + auth check)

## Sprint 1 — Auth + Dashboard
- [ ] `/login` + `/signup` pages (Clerk components)
- [ ] Authed layout & redirect rules
- [ ] `/dashboard` with 2 buttons (Practice, Custom)
- [ ] Hide nav on public pages

## Sprint 2 — Exam Generation
- [ ] `/api/exams/create` accepts kind=practice/custom
- [ ] Practice default config (see SCHEMA)
- [ ] Custom builder `/custom` form + POST -> exam id
- [ ] Seed DB with demo subjects & questions

## Sprint 3 — Exam Runner
- [ ] `/exam/[id]` page (question view, prev/next, flag)
- [ ] Persist answers as you go
- [ ] Submit -> score + redirect to `/results/[id]`

## Sprint 4 — Results & Review
- [ ] Score summary, per-question correctness
- [ ] Show explanations & links
- [ ] “Retry flagged” link -> `/custom?flagged=true`

## Sprint 5 — Admin
- [ ] Role guard (simple list of admin user ids)
- [ ] `/admin/subjects` CRUD
- [ ] `/admin/questions` CRUD
- [ ] (v2) CSV import

## Nice-to-haves
- [ ] Timed exams
- [ ] Mobile polish + PWA shell
- [ ] Analytics (mixpanel/umami)
