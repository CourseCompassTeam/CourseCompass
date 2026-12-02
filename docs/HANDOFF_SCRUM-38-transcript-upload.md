# Handoff: SCRUM-38 transcript upload

Pass this file to the next agent. Work is on **`origin/dev`** (`1e6700c`). Branch `SCRUM-38-transcript-backend` was merged into `dev` and pushed. Do **not** commit `.env` or `backend/.coverage`.

---

## Goal

Let a signed-in student upload an unofficial **PDF transcript**. The backend parses it **without an LLM**, matches course codes to the catalog, and **overwrites** that student’s `transcript_entries`. Unknown catalog codes are skipped, not invented.

---

## What shipped

- `POST /api/v1/transcript/upload` — multipart PDF, parse in RAM (`BytesIO` + pdfplumber), regex allow-list (no PII lines kept).
- Header crop (~top 18%) and footer crop (~bottom 7%) before extract.
- Persist via `TranscriptStore.replace_for_clerk_user`: `DELETE` that student’s rows, then `INSERT` catalog matches.
- Grades are **not** stored. Map: A–D / P / CR → `completed`; `IP` → `in_progress`; F / W / I / NP / NC → skip.
- Term column is `varchar(20)`; dates like `01/15/24-03/10/24` are stored compact as `011524-031024`.
- Admin JSON ingest (`POST /api/v1/admin/ingest/transcripts`) still only **validates** JSON; it does not write the DB.

Verified live against Cloud SQL for **just.started**: 8 completed rows saved (603, 610, 613, 615, 635, 640, 642, 692). Seed rows (601 completed, 603 in progress) were replaced.

---

## Files

| Path | Role |
| --- | --- |
| `backend/app/api/v1/transcript.py` | HTTP endpoint |
| `backend/app/ingestion/transcript_parser.py` | PDF + regex parse |
| `backend/app/ingestion/transcript_store.py` | Grade map + overwrite |
| `backend/app/main.py` | Registers router; `app.state.transcript_store` when `DATABASE_URL` is set |
| `backend/app/api/v1/admin_ingest.py` | JSON transcript spike (no DB write) |
| `backend/app/schemas/ingest.py` | JSON transcript models |
| `backend/requirements.txt` | `pdfplumber==0.11.7` |
| `backend/tests/test_transcript_parser.py` | Regex / PII drop |
| `backend/tests/test_transcript_ingest.py` | HTTP upload + JSON ingest |
| `backend/tests/test_transcript_store.py` | Mapping + overwrite fake |

---

## API for frontend

**`POST {VITE_API_BASE_URL}/api/v1/transcript/upload`**

- Body: `multipart/form-data`, field **`file`** = PDF. Filename must end in `.pdf`.
- Do **not** JSON.stringify. Do **not** set `Content-Type` (browser sets the boundary).
- Existing `RestAPIClient.post()` is JSON-only. Frontend needs a **separate** FormData helper.

**Auth (production):** `Authorization: Bearer <Clerk getToken()>`. Backend uses JWT `sub` → `students.clerk_user_id`. Do not send student id / email / name in the body.

**Auth (local only):** `X-Dev-Student-Id` when `APP_ENV` is `local` / `staging` / `test`. Production ignores it.

| Test student | Header value | Email |
| --- | --- | --- |
| Just started | `user_3K1pFAxQfqDz2PPIyQtCuhCoMWO` | just.started@example.edu |
| Nearly done | `user_3K1pC0YksFOD8HW1dIiz4ITDt90` | nearly.done@example.edu |

`student_id` is a random UUID in Postgres (not in git). `clerk_user_id` is plaintext, not encrypted. Clerk owns login; we do not store passwords.

**200 body (abbrev.):** `status`, `course_count`, `courses` (parsed), `saved`, `skipped`, `student_id`, `clerk_user_id`, `email`.

**Errors** (same envelope as `/query`: `{ error: { code, message, details } }`):

| Status | code | When |
| --- | --- | --- |
| 400 | BAD_REQUEST | Not PDF / empty / parse fail / no course lines (does **not** wipe DB) |
| 401 | UNAUTHORIZED | No identity |
| 404 | NOT_FOUND | Token/header valid but no `students` row |
| 501 | NOT_IMPLEMENTED | No `DATABASE_URL` |
| 500 | INTERNAL_ERROR | e.g. Cloud SQL timeout (`OperationalError`) |

**UI:** PDF only; show saved vs skipped; warn that upload **replaces** all stored courses for that student.

---

## Catalog vs a real MSSE PDF

Seed catalog is 12 courses (36 credits). A real unofficial PDF can include extras.

**Skipped (not in `courses`):** MSSE **600**, **663**, **670**. Current product decision: **keep skipping**. Do not auto-create catalog rows from truncated PDF titles.

**Saved from the test PDF:** 603, 610, 613, 615, 635, 640, 642, 692.

**In catalog, not on that PDF:** 601, MSES 602, MSCC 697, MSSE 696. After overwrite, audit treats those as still remaining.

---

## Local run (laptop)

The public Cloud SQL address **times out** from networks that aren't authorized. Ask the dev team for the database URL, then use the Auth Proxy:

```bash
cloud-sql-proxy --port 5434 coursecompass-509519:us-central1:coursecompass-db-small
```

`DATABASE_URL` must use `127.0.0.1:5434` (not the unix socket Cloud Run uses). Keep secrets in a **gitignored** `.env`. `load_settings()` does **not** auto-load dotenv; export before uvicorn (or `set -a; source .env; set +a`).

```bash
cd backend
source .venv/bin/activate
pip install -r requirements.txt
export APP_ENV=local
# DATABASE_URL already exported
uvicorn app.main:app --host 127.0.0.1 --port 8080
```

`GET /api/info` → `database_status` must be `configured` or upload returns 501.

```bash
curl -X POST http://127.0.0.1:8080/api/v1/transcript/upload \
  -H "X-Dev-Student-Id: user_3K1pFAxQfqDz2PPIyQtCuhCoMWO" \
  -F "file=@/path/to/transcript.pdf"
```

One-line curl; a line-break `\` with a trailing space drops the file and FastAPI returns “field required”.

```bash
cd backend && source .venv/bin/activate
python -m pytest tests/test_transcript_parser.py tests/test_transcript_ingest.py tests/test_transcript_store.py -q
```

---

## Identity and storage (existing, not new)

- `students.student_id` UUID PK; `students.clerk_user_id` unique Clerk `sub`.
- `transcript_entries`: `student_id`, `course_id`, `term`, `status` only — **no grade**.
- Audits read completed / in_progress via `PostgresAuditRepository`.
- Before this ticket, transcripts existed only from `seeds/seed.py`.
- LLM never receives student ids; tools get server-injected identity.

A **new** Clerk Google login is a **new** `sub` and will 404 until a `students` row exists for that `sub`.

---

## Follow-ups (not done)

**Frontend**

- File picker + `FormData` upload with Clerk token.
- Do not reuse JSON `apiClient.post`.
- Display `saved` / `skipped`; overwrite warning.

**Backend / ops**

- Cloud Run image must install `pdfplumber` (rebuild after `requirements.txt` change).
- Deployed `DATABASE_URL` is the Cloud SQL unix socket; local laptop must keep using the proxy.
- Optional: create `students` row on first Clerk login so 404 goes away.
- Optional later: add 600/663/670 to catalog or an equivalency table (explicitly out of scope).
- Optional: Clerk on this endpoint in production is already required if a Bearer JWT is sent; anonymous upload is 401.
- `docs/API_DOCUMENTATION.md` does not list `/api/v1/transcript/upload` yet.

**Earlier chat (unrelated to this ticket, not all committed)**

- Reports live in `reports/` (Week 5/6 markdown + images) — already on `dev`.
- Ranking/rate-limit debt was drafted into `docs/KNOWN_ISSUES.md` on a **stash** (`WIP known-issues notes`) when branching from `main`; confirm stash still exists before assuming those notes are on `dev`.
- Recommend path: Vertex embeddings at request time; `syllabus_chunks.embedding` unused; no ranking fallback; no app-level rate limit; `/query` and `/orchestration/route` callable without login.

---

## Do not

- Commit `.env` or database passwords.
- Use Cloud Run’s `/cloudsql/...` socket URL on a laptop.
- Send student identity in the PDF or form body.
- Treat skipped courses as degree credit.
- Expect `/query` to work locally without Vertex (`LLM_PROVIDER` / `GCP_PROJECT_ID`); transcript upload does not need Gemini.
