# Open Questions

The design docs don't settle these yet. The scaffold leaves each one open on
purpose, so the team can decide together.

1. ~~**Local database setup.**~~ **Decided:** no Docker setup. Developers
   connect to Cloud SQL through the Cloud SQL Auth Proxy on port 5434, using a
   database URL from the dev team (see the README and Deployment Guide).
2. **Backend container build for Cloud Run.** ~~A Dockerfile, or
   `gcloud run deploy --source`?~~ **Decided (SCRUM-11):** Dockerfile in
   `backend/` + Cloud Build (`scripts/deploy-backend.sh`).
3. ~~**CI provider and workflow.**~~ **Decided:** GitHub Actions
   (`.github/workflows/ci.yml`). It runs migrations and seeds before the DB
   tests, then the backend tests, a Docker build, and the frontend tests and
   build.
4. ~~**Database driver or ORM** for the repository implementations.~~
   **Decided:** `psycopg[binary]` 3 with raw SQL in the repositories. No ORM.
5. **Rate limiting.** Which library or approach enforces the documented
   10 requests per minute? **Still open:** no limiter exists in the code. The
   admin ingest endpoints it applies to are stubs, so this is not urgent, but
   the docs claim it. Remove the claim or implement it before those endpoints
   ship.
6. ~~**Clerk token verification on the backend.**~~ **Decided:** manual JWT
   verification with PyJWT and `PyJWKClient` (`backend/app/auth/clerk_auth.py`).
7. ~~**MCP transport.**~~ **Decided:** internal components use direct
   in-process function calls (ADR-004). The Level 2 container diagram is
   updated to match. The JSON-RPC arrow is removed.
8. ~~Schema gaps and typos in the Detailed Design~~ CLEARED. All items were fixed in the table migrations::
   - `courses` has no description column, but US-02 returns course descriptions.
   - ~~There's no link from a Clerk user to a `students` row.~~ **Decided (SCRUM-42):** a Clerk `user.created` webhook creates the row.
   - `StudentMilestoneService` needs milestone data, but there's no milestones table.
   - `GET /admin/ingest/status/{job_id}` needs a table for ingestion jobs.
   - `advisor_contacts` doesn't cover career services contacts or booking URLs
     (US-05 and US-06).
   - Typos: `courses.courses_id`, `schedule_items.student_term_id` (it should
     probably be `schedule_term_id`), and `TIMESTAMPZ` (should be `TIMESTAMPTZ`).
9. **Python linter and formatter** to enforce the Google style guide.
   **Still open:** no ruff, pylint, or flake8 config exists, and CI has no lint
   step.
10. ~~Seed data content.~~ CLEARED
11. **PR template and GitHub branch protection settings.** **Still open:**
    there is no PR template, and neither `dev` nor `main` has branch
    protection, so the two-reviewer rule in the Deployment Guide is not
    enforced.
12. **Dependency versions.** `backend/requirements.txt` and `frontend/`
    are pinned. **Still open:** `migrations/package.json` uses `latest` for
    `node-pg-migrate`; pin it.
13. **LLM provider.** ~~Gemini, OpenAI, or Claude?~~ **Decided (SCRUM-11):**
    Vertex AI Gemini via `VertexGeminiProvider` (`LLM_PROVIDER=vertex`),
    using Application Default Credentials. Model id is configurable
    (`LLM_MODEL`, default `gemini-2.5-flash`).
14. **`POST /api/v1/query` response content.** **Still open:** the backend
    `QueryResponse` has no `message` field, and the `audit` content mapping is
    still marked "to be decided" in `backend/app/schemas/query.py`. The API spec
    only documents
    the `audit` content (`creditsRemaining`, `requirementsMet`,
    `missingCourses`). The frontend currently expects these tentative shapes,
    which the backend should confirm or change:
    - Every type: an optional `message` string with the natural-language reply.
    - `recommendation`: `courses: [{ code, title, description }]`
    - `redirect`: `resourceName` and `url` (advising or career services link)
    - The frontend treats any unknown `type` as a redirect.
15. **Anonymous access to the LLM endpoints.** **Still open (accepted for now):**
    `POST /api/v1/query` accepts requests with no login in production, and
    `POST /api/v1/orchestration/route` has no identity check and runs in every
    environment. Both call Gemini, so anyone with the Cloud Run URL can use the
    model quota. Options: require a valid identity for `/query` in production,
    and restrict `/orchestration/route` to local, staging, and test. Revisit
    before the Week 8 submission.
