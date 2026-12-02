# Open Questions

The design docs don't settle these yet. The scaffold leaves each one open on
purpose, so the team can decide together.

1. **Local database setup.** Docker, a native Postgres + pgvector install, or
   a shared dev database?
2. **Backend container build for Cloud Run.** ~~A Dockerfile, or
   `gcloud run deploy --source`?~~ **Decided (SCRUM-11):** Dockerfile in
   `backend/` + Cloud Build (`scripts/deploy-backend.sh`).
3. **CI provider and workflow.** The Detailed Design says migrations run in CI
   before the test suite, but it doesn't name a CI provider.
4. **Database driver or ORM** for the repository implementations.
5. **Rate limiting.** Which library or approach enforces the documented
   10 requests per minute?
6. **Clerk token verification on the backend.** Clerk's Python SDK, or manual
   JWT verification?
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
10. ~~Seed data content.~~ CLEARED
11. **PR template and GitHub branch protection settings.**
12. **Dependency versions.** `backend/requirements.txt` and `frontend/`
    are pinned. `migrations/package.json` still uses `latest` for
    `node-pg-migrate`; pin it.
13. **LLM provider.** ~~Gemini, OpenAI, or Claude?~~ **Decided (SCRUM-11):**
    Vertex AI Gemini via `VertexGeminiProvider` (`LLM_PROVIDER=vertex`),
    using Application Default Credentials. Model id is configurable
    (`LLM_MODEL`, default `gemini-2.5-flash`).
14. **`POST /api/v1/query` response content.** The API spec only documents
    the `audit` content (`creditsRemaining`, `requirementsMet`,
    `missingCourses`). The frontend currently expects these tentative shapes,
    which the backend should confirm or change:
    - Every type: an optional `message` string with the natural-language reply.
    - `recommendation`: `courses: [{ code, title, description }]`
    - `redirect`: `resourceName` and `url` (advising or career services link)
    - The frontend treats any unknown `type` as a redirect.
