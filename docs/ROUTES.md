# Routes Map

## Public
/                      → Landing (Login / Sign up buttons)
/login                 → Clerk <SignIn />
/signup                → Clerk <SignUp />
/logout                → Ends session then redirect to /
/privacy               → Static
/terms                 → Static

## Authenticated (Student)
/dashboard             → Two primary CTAs: Practice Exam / Custom Exam
/practice              → POST creates practice exam then redirect to /exam/[id]
/custom                → Custom exam builder form
/exam/[id]             → Exam runner (one question per page or single page with pagination)
/results/[id]          → Score, breakdown, per-question review
/history               → List of prior exams (basic v1)

/flags                 → (Optional v1) Quick access to flagged questions

## Admin
/admin                 → Admin home (guarded by role)
/admin/subjects        → List / create / edit
/admin/questions       → List / create / edit (search/filter)
/admin/import          → CSV import (v2)

## API (route handlers)
/api/exams/create      → POST (practice/custom) returns exam id
/api/exams/[id]        → GET exam w/ questions
/api/exams/[id]/answer → POST upsert answer for a question
/api/exams/[id]/submit → POST finalize and score exam
/api/flags             → POST/DELETE toggle flag
/api/admin/*           → CRUD endpoints (role-guarded)
