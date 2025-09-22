# Database Schema (Postgres / Supabase)

> Auth: **Clerk** (external). We store app-specific info in our own tables.
> DB: Supabase Postgres with RLS. Use `user_id` = Clerk user id (string).

## Tables

### profiles
- id            TEXT  PK  (Clerk user id)
- email         TEXT  UNIQUE NOT NULL
- name          TEXT
- created_at    TIMESTAMPTZ DEFAULT now()

Indexes:
- pk(id), unique(email)

RLS:
- SELECT/UPDATE: user_id = auth.uid()  (map Clerk id via JWT claim or pass in server)
- Admin bypass via service role only.

### subjects
- id            UUID PK DEFAULT gen_random_uuid()
- name          TEXT UNIQUE NOT NULL
- description   TEXT
- order_index   INT  DEFAULT 0

### questions
- id            UUID PK DEFAULT gen_random_uuid()
- subject_id    UUID REFERENCES subjects(id) ON DELETE CASCADE
- stem          TEXT NOT NULL                    -- question text
- options       JSONB NOT NULL                   -- array of {key:'A'.., text}
- correct_key   TEXT NOT NULL                    -- 'A' | 'B' | 'C' | 'D'
- explanation   TEXT
- casa_ref      TEXT                             -- reference code/link
- is_active     BOOLEAN DEFAULT TRUE
- created_by    TEXT                             -- admin user id
- created_at    TIMESTAMPTZ DEFAULT now()
- updated_at    TIMESTAMPTZ DEFAULT now()

Indexes:
- idx_questions_subject (subject_id)
- GIN on options for search (optional v2)

### exams
- id              UUID PK DEFAULT gen_random_uuid()
- user_id         TEXT NOT NULL                   -- Clerk id
- kind            TEXT NOT NULL                   -- 'practice' | 'custom'
- subject_scope   TEXT[]                          -- [] = all subjects
- num_questions   INT NOT NULL
- flagged_only    BOOLEAN DEFAULT FALSE
- started_at      TIMESTAMPTZ DEFAULT now()
- submitted_at    TIMESTAMPTZ
- score_correct   INT DEFAULT 0                   -- filled on submit
- score_total     INT DEFAULT 0                   -- num_questions snapshot

Indexes:
- idx_exams_user (user_id, started_at DESC)

RLS:
- Row owner: user_id = auth.uid()

### exam_questions
- id              UUID PK DEFAULT gen_random_uuid()
- exam_id         UUID REFERENCES exams(id) ON DELETE CASCADE
- question_id     UUID REFERENCES questions(id)
- order_index     INT
- selected_key    TEXT                            -- 'A'|'B'|'C'|'D' (nullable)
- is_correct      BOOLEAN                         -- computed on submit
- flagged         BOOLEAN DEFAULT FALSE

Indexes:
- idx_eq_exam (exam_id, order_index)

### feedback (optional v1)
- id           UUID PK DEFAULT gen_random_uuid()
- user_id      TEXT
- question_id  UUID
- note         TEXT
- created_at   TIMESTAMPTZ DEFAULT now()

## CASA "Practice Exam" Defaults (v1)
- num_questions: 45 (adjust later to exact CASA variant you want)
- subject_scope: ALL
- duration: not enforced in v1 (timer v2)

## Scoring
- On submit:
  - join exam_questions ↔ questions
  - set `is_correct = (selected_key = correct_key)`
  - update `exams.score_correct` & `exams.score_total`

## Flagging
- `exam_questions.flagged = TRUE` to mark during the run
- For custom flagged-only generator, pull from latest attempts where flagged=true (or maintain a per-user `flags` table v2 if you prefer global).

## Policies (Supabase RLS—conceptual)
- profiles: users can read/update only their row
- exams/exam_questions: user can CRUD only rows with their user_id via exam relation
- admin endpoints use service role (no RLS restrictions) and are server-only

