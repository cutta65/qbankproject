Insight UAV — Mother Plan (Single Source of Truth)
0) Stack (locked — do not change mid-project)

Framework: Next.js (App Router, TypeScript, Tailwind)

Auth: Clerk (dev now, production later with custom domain)

Database: Supabase Postgres (not Supabase Auth)

ORM / Access: Supabase JS (simple to start; Prisma optional later)

Hosting: Vercel

Dev environment: GitHub Codespaces (browser IDE)

Any proposed stack change must go through a tiny ADR (Architecture Decision Record) before code changes.

1) Workflow & Rules of Engagement

One small milestone at a time

I will always give full file paths, say CREATE or REPLACE, and include a Manual Test.

You apply those exact files, run the test, and tell me pass/fail with error text if any.

Docs-first

All scope lives in /docs:

MOTHER_PLAN.md (this file)

MASTER_SPEC.md (what the app does)

ROUTES.md (pages + API)

SCHEMA.md (tables/columns)

TASKS.md (“Next up / In progress / Done”)

CHANGELOG.md (what changed, when)

ADRs/ (decisions)

If scope changes, we update docs first, then code.

Environment variables

Never paste secrets into chat.

You’ll store them in:

.env.local (Codespaces dev)

Vercel → Project → Settings → Environment Variables, then Redeploy

How to report issues

Paste the error text (first 10–20 lines)

Paste the full contents of any file you edited

Describe what you expected vs what happened (1–2 lines)

2) Milestones Overview (10 clear phases)
M0 — Foundations (Repo, Codespace, Scaffold, Docs)

Goal: A clean Next.js app running in Codespaces with docs committed.

Create GitHub repo (e.g. insight-uav).

Open Codespace on main.

Scaffold Next.js app (App Router, TS, Tailwind).

Run npm run dev → open preview → see the Next.js starter.

Create /docs folder and add: MOTHER_PLAN.md (this), MASTER_SPEC.md, ROUTES.md, SCHEMA.md, TASKS.md, CHANGELOG.md, ADR-0001 (stack).

Commit: docs: add master plan & baseline docs.

Manual Test: “Hello Next.js” opens in Codespaces preview.

M1 — Auth & Public Landing

Goal: Login/Signup works in development using Clerk (with your Codespaces URL).

Create a Clerk Development instance; copy Publishable + Secret keys.

In Codespaces, create .env.local with both keys.

Allow your Codespaces domain in Clerk (Domains/Allowed Origins).

Wrap app in <ClerkProvider>.

Create routes:

/ (landing with Login / Register buttons)

/sign-in and /sign-up (Clerk components)

Add middleware to allow public pages and protect everything else by default later.

Manual Test: Open / → click Register → complete sign-up → redirected back signed in.

Pitfalls

Forgetting to add the Codespace domain to Clerk.

Not restarting the dev server after adding env vars.

M2 — Dashboard Shell (Protected)

Goal: After login, user lands on /dashboard with two big buttons.

Protected route: /dashboard (requires auth).

Buttons:

Practice Exam (links to /practice)

Custom Exam (links to /custom)

Show user menu (Clerk <UserButton />) on this page, hide nav on public pages.

Manual Test: Logged-out → /dashboard redirects to sign-in; Logged-in → shows two buttons.

M3 — Database Setup (Supabase) & Seed Data

Goal: Supabase Postgres connected; minimal schema created; demo questions seeded.

Create a Supabase project (DB only; we use Clerk for auth).

Add env vars in .env.local and Vercel:

NEXT_PUBLIC_SUPABASE_URL

SUPABASE_SERVICE_ROLE (server-only usage)

Create tables per /docs/SCHEMA.md:

subjects, questions, exams, exam_questions, responses (or exam_questions.selected_key), optional profiles

Seed: 2–3 subjects, 20+ questions (mixed difficulties) with explanations.

Manual Test: In Codespaces, call an API route (or server action) to fetch subjects & 5 questions; render them on a temp page /dev/db-check.

Pitfalls

Using anon key server-side (use service role on server only).

RLS policies not set (start permissive in dev, then tighten).

M4 — Practice Exam Generation

Goal: Click “Practice Exam” → an exam is created with CASA-like defaults and you’re redirected to /exam/[id].

API route /api/exams/create?kind=practice selects N random questions (all subjects).

Insert exams row + exam_questions rows (ordered).

Redirect to /exam/[id].

Manual Test: Click “Practice Exam” → exam page loads with the 1st question.

Pitfalls

Random selection duplicates (ensure distinct question ids).

Not recording num_questions and subject scope snapshot on exams.

M5 — Exam Runner (Answering + Flagging)

Goal: Navigate questions, select answer, flag, and save as you go.

/exam/[id] shows one question at a time with Previous/Next.

Persist selected_key (or responses row) on each change.

Toggle flagged on the current exam_questions row.

Manual Test: Select answers across a few questions, refresh → state persists; flag/unflag works.

Pitfalls

Client component state not syncing with server — save on change and also load server state on mount.

M6 — Submit & Results View

Goal: Submitting scores the exam and shows results.

“Submit” → server computes correctness by joining exam_questions ↔ questions.

Update exams.score_correct, exams.score_total, submitted_at.

Redirect to /results/[id]:

Score summary (% and fraction)

List of all questions: your answer vs correct, explanation

Filter: Incorrect only

Actions: “Retry flagged” (link to /custom?flagged=true)

Manual Test: Complete an exam, submit, see breakdown and explanations; toggle “Incorrect only”.

Pitfalls

Results page forgetting to sort by order_index.

Not handling unanswered questions (count as wrong).

M7 — Custom Exam Builder

Goal: Choose question count, subjects, and flagged-only; generate and start exam.

/custom: form with:

Number of questions (min/max)

Subjects multi-select (or “All”)

Check: “Flagged questions only”

POST → /api/exams/create?kind=custom with the chosen filters; redirect to /exam/[id].

Manual Test: Build a 10-question exam from Subject A only; verify only those questions appear.

Pitfalls

Not validating counts vs available pool (handle “not enough questions” gracefully).

M8 — Admin (Subjects & Questions CRUD)

Goal: Admin-only pages to manage content.

/admin (role-guarded — list allowed Clerk user IDs in env).

/admin/subjects CRUD

/admin/questions CRUD (stem, options A–D, correct key, explanation, subject)

Manual Test: Add a subject + a question, then generate a custom exam from it.

Pitfalls

Forgetting server-side role check (don’t rely on client).

M9 — Styling & Polish

Goal: Clean, crisp UI; mobile friendly.

Apply global font, color tokens, consistent spacing.

Use Tailwind utility classes and a small set of components (Button, Card, Select).

Landing page: Insight UAV title + Login/Register centered.

Dashboard: two primary CTA cards; simple user dropdown.

Exam runner: card layout, large radio options, sticky footer with Next/Submit.

Manual Test: Open every page on phone; check tap targets and text contrast.

M10 — Production Domain & Launch

Goal: Live site with custom domain and production auth.

Buy a domain (e.g. insightuav.com / .com.au).

Add domain to Vercel; update DNS; verify.

Create Clerk Production instance; add domain under Allowed Origins.

Add Production env vars to Vercel; redeploy; test full auth + exam flow.

Manual Test: Full user journey on the custom domain, from Signup to Results.

Pitfalls

Mixing dev keys with production deployment.

Not adding domain to Clerk Production instance.

3) Environment Variables (names — keep values private)

Clerk (Dev first, Production later)

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY

CLERK_SECRET_KEY

Supabase (DB only)

NEXT_PUBLIC_SUPABASE_URL (safe on client)

SUPABASE_SERVICE_ROLE (server-only — NEVER expose on client)

Admin

ADMIN_USER_IDS (comma-separated Clerk user IDs for admin pages)

Vercel: set all of the above for Development, Preview, Production, then Redeploy.

4) Prompts to Use with ChatGPT (copy/paste)

Feature request template

You are my senior Next.js engineer.
Context: (paste the relevant part of MOTHER_PLAN.md)
Deliverables: For each file, give:

Path (e.g., app/dashboard/page.tsx)

CREATE or REPLACE

Full file contents (no snippets)

Manual Test steps

Env var names required (names only)
Target: Next.js App Router + TS + Tailwind.
Do not change the stack or routes. If you think we should, draft an ADR first.

Bug report template

What I did: (1 line)
What I expected: (1 line)
What happened: (1–2 lines)
Error text: (paste first 10–20 lines)
Files I changed: (paste full contents)
URL tested: (e.g., /dashboard)

5) Definitions of Done (DoD)

A milestone is Done when:

It compiles and runs in Codespaces (npm run dev) and the Manual Test passes.

The relevant docs are updated (SCHEMA.md, ROUTES.md, etc.).

CHANGELOG.md has an entry.

Code is committed to main (or merged via PR).

6) Common Pitfalls & Fixes

Auth errors (Clerk): Add your Codespaces domain (and later Vercel domain) to Clerk Domains/Allowed Origins. Use the right keys (dev vs prod).

Env var changes not showing: In Vercel, after editing env vars, Redeploy and then hard refresh the browser.

“Where do I paste this?”: I will always state CREATE or REPLACE and the exact path. Replace the entire file unless I say otherwise.

Not enough questions for custom exam: show a friendly message and reduce requested count or adjust filters.

7) Today’s Starting Point

We’ll begin with M0 → M1 inside a fresh Codespace:

Create repo, open Codespace, scaffold Next.js.

Add this Mother Plan and baseline docs.

Connect Clerk (Dev) and verify sign-in/sign-up work.

Build /dashboard with the two buttons.