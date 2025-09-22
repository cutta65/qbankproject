# Insight UAV — Master Spec (Single Source of Truth)

## 1) Vision
A clean, fast web app for pilots to practice CASA/FAA exam questions. Students can:
- Log in securely
- Take a one-click **Practice Exam** that mirrors CASA settings
- Build a **Custom Exam** (question count, subject filters, flagged-only)
- Review results, explanations, and track progress

Admins can import/manage the question bank.

## 2) Users & Roles
- **Student (default)**: can take exams, flag questions, view explanations/history.
- **Admin**: manage subjects & questions, approve updates, review feedback.

## 3) Core Features (v1)
1. **Auth & Onboarding**
   - Email/Magic-link via **Clerk** (Prod-Ready; easy setup)
   - Minimal profile (`profiles` table) synced to auth user id
2. **Dashboard**
   - Two big buttons: **Practice Exam** / **Custom Exam**
   - Quick stats (last score, average, recent exam link)
3. **Practice Exam**
   - CASA-style defaults (see ROUTES + SCHEMA)
   - Auto-generates an exam and starts it
4. **Custom Exam**
   - Choose: number of questions, subjects (all or subset), flagged-only
   - Generates an exam and starts it
5. **Exam Runner**
   - One question per screen; Previous/Next; Flag; Submit
   - Persist answers live
6. **Results & Review**
   - Score summary, list of questions, correct answer, your answer, explanation
   - “Retry flagged” shortcut
7. **Question Bank (Admin)**
   - CRUD for subjects & questions
   - Import CSV (later milestone)
8. **Performance/Quality**
   - Server-side protection for authed routes
   -  Lighthouse perf > 90 on desktop; solid mobile

## 4) Non-Goals (v1)
- Payments/subscriptions
- Offline mode
- Complex analytics dashboards
- Question image uploads (placeholder ok; real media v2)

## 5) UX Golden Paths
1. **New user → Sign up → Dashboard → Practice Exam → Results**
2. **Returning user → Custom Exam (flagged-only) → Results → Review wrong answers**
3. **Admin → Login → Add Subject → Add Questions → Validate via Custom Exam**

## 6) Success Criteria (v1)
- Student can complete Practice Exam end-to-end
- Student can build Custom Exam (count + subject filter + flagged-only)
- Results view shows correctness + explanations
- Admin can add & edit questions/subjects

## 7) Milestones
- **M0** — Scaffolding: Next.js + Clerk + Supabase connected, spec committed
- **M1** — Auth + Dashboard
- **M2** — Exam generation (Practice & Custom) + Exam runner
- **M3** — Results & Review
- **M4** — Admin question management
- **M5** — Styling polish + mobile checks

> Any change to functionality must be reflected here first, then implemented.
