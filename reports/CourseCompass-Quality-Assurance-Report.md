# Quality Assurance Report

**Team Production Ready**

Euan Canoy, Nhi La, Preston Davis

MSSE692_X40_Software Engineering Practicum I

Professor Morgan Worrell

October 11, 2026 (updated December 6, 2026)

---
 
## What changed since October 11
 
- Test counts are current: 233 backend tests (including 9 API integration tests), 135 frontend tests, 4 end-to-end tests, and 199 database tests
- Frontend line coverage rose from 54.3% to 79.5%, and a CI workflow now runs the test suites on every pull request
- New features were tested: transcript upload and substitutions, schedule building, and calendar export
- Bug fixes since the first report are listed in section II
- Section III now includes the schedule-build load test, the quality attribute scenario results, and the updated security review
- User acceptance testing now has results from 8 testers

---

## Table of Contents

- [I. Testing Strategy & Results](#i-testing-strategy--results)
  - [Testing approach](#testing-approach)
  - [Test coverage metrics](#test-coverage-metrics)
  - [Test results](#test-results)
  - [Integration testing](#integration-testing)
  - [User acceptance testing](#user-acceptance-testing)
- [II. Bug Report & Resolution](#ii-bug-report--resolution)
  - [Bugs discovered](#bugs-discovered)
  - [Bugs fixed](#bugs-fixed)
  - [Known issues](#known-issues)
  - [Bug triage process](#bug-triage-process)
- [III. Quality Metrics](#iii-quality-metrics)
  - [Code quality](#code-quality)
  - [Performance benchmarks](#performance-benchmarks)
  - [Security considerations](#security-considerations)
  - [Accessibility](#accessibility)
- [IV. System Readiness Assessment](#iv-system-readiness-assessment)
  - [Production readiness](#production-readiness)
  - [Stakeholder readiness](#stakeholder-readiness)
  - [Risks and mitigations](#risks-and-mitigations)
  - [Week 8 readiness](#week-8-readiness)

---

## I. Testing Strategy & Results

### Testing approach

- **Unit Testing**
  - The frontend uses unit tests written with Vitest, which was built for Vite. The tests focus on the logic that turns backend responses into what the student sees
  - Backend unit testing was used across all classes to verify the functionality of functions written
- **Integration:**
  - Integration testing was used in the backend layer of the system to verify that each layer could call one another with the appropriate external behavior being mocked
- **E2E:**
  - End to end testing was accomplished through user testing

### Test coverage metrics

- **Frontend tools**
  - Vitest
- **Frontend coverage**
  - Coverage metrics were gathered by using Vitest's V8 coverage provider (`@vitest/coverage-v8`), looking at all files in `frontend/src`

| Metric | Coverage |
|---|---|
| Lines | 79.5% (441 / 555) |
| Statements | 77.1% (452 / 586) |
| Branches | 68.3% (393 / 575) |
| Functions | 73.8% (135 / 183) |

The first report measured 54.3% of lines, because React components and auth code were untested. Component tests for the chat input, renderers, auth, transcript upload and substitutions raised it. The remaining gaps are the larger dialogs:

| Module | Line coverage |
|---|---|
| `chatService.js`, `scheduleService.js`, `transcriptService.js`, `authService.js` | 100% |
| `chatHistory.js`, `message.js`, `auditSummary.js`, `errorHints.js`, `syllabus.js` | 100% |
| `apiClient.js` | 90.9% |
| `mockApiClient.js` | 87.8% |
| `ChatInput.jsx` | 93.8% |
| `TranscriptUpload.jsx` | 76.6% |
| `SubstitutionDialog.jsx`, `SubstitutionMatcher.jsx` | 52.0%, 45.2% |
| `ScheduleDialog.jsx` | 38.7% |
| `RecommendationMessageRenderer.jsx` | 0% |

- **Backend coverage**

  - The backend tests (unit and integration, with the database suite excluded) cover 81% of the 2,256 statements in `backend/app`, measured with `pytest-cov`
 
| Module | Statement coverage |
|---|---|
| `mock_query.py` | 91% |
| `mcp_tools.py` | 89% |
| `audit_service.py` | 89% |
| `course_catalog_service.py` | 90% |
| `student_milestone_service.py` | 96% |
| `vertex_gemini_provider.py` | 99% |
| `tool_dispatcher.py`, `planner.py`, `substitution_service.py` | 100% |
| `transcript_store.py` | 99% |
| `transcript_parser.py` | 76% |
| `query.py` API | 81% |
| `clerk_auth.py` | 72% |
| `main.py` | 72% |
| Postgres repositories | 24–58% |
| `schedule_repository.py`, `scheduling/service.py` | 15%, 29% |

- **Backend tools**
  - Pytest: the test runner used for unit and integration tests
  - FastAPI: the TestClient used for HTTP calls to API
  - Unittest.mock: Used for mocking services
  - In-memory fake repositories: Used for testing access to Cloud SQL
- **Database tools**
  - Pytest: runs the tests
  - coverage.py: measures the code coverage of `seeds/seed.py`, the only Python in the database layer

![Unit test coverage of seeds/seed.py: 43 passed, 99% line coverage](images/qa-seed-unit-tests-coverage.png)

### Test results

#### Frontend Unit Tests

- 135 tests in 20 test files, all passing (100%)
- Example tests consist of:
  - "parses the standard error envelope" - verifies that a failed backend response becomes an ApiError carrying the backend's error code, message, and details
  - "reports an unreachable server as a network error" - ensures that when the server can't be reached, the student gets a NETWORK_ERROR with a connection hint instead of a crash
  - "treats an unknown response type as a redirect (QA-02)" - ensures that a response type the UI doesn't recognize is shown as a redirect to an advisor rather than an unverified answer
  - "computes progress and adds course titles" - verifies the degree audit's credit progress percentage and that remaining course codes are shown with their course titles

#### Backend Unit Tests

- The backend suite has 233 tests (unit and integration), run with `pytest` and the database suite excluded
- Out of those 233 tests, 100% passed
- Example tests consist of:
  - `test_audit_when _only_final_course_remains` - verifies the credits remaining and missing courses are only 692
  - `Test_696_is_offered_only_after_692_starts` - ensures that 696 is only offered as an option after 692 is started or enrolled
  - `test_syllabus_text_ranks_a course_the_description_misses` - scores courses based on "penetration testing" interest and returns the sorts classes according to the best score
  - `Test_choose_tool_hallucinated_student_id` - ensures that a student id is not passed with the response from the LLM
 
Evidence of tests running:
 
![Backend tests: 233 passed](images/qa-backend-unit-tests.png)

#### Schema Validation, Migration Tests, and Persistence

- 199 database tests in `backend/tests/db`, run against the development database
  - 199 passes, 100% in 93.05 seconds
  - 90 of them are the schema and QA tests in `test_database_qa.py` (21.28 seconds). They cover tables, columns, foreign keys, indexes, row counts, seed data and constraints, including the `course_equivalencies` and `student_substitutions` tables
  - 43 are unit tests of the seed script
  - The other 66 cover the repositories, the schedule repository and the schedule service
- The same suite runs in CI against a throwaway PostgreSQL with pgvector, so it never touches the production Cloud SQL instance
- Example test case
  - `test_foreign_keys_and_delete_rules`: all 14 foreign keys exist with the intended delete rule
  - `test_database_rejects_bad_data[prerequisite_self_reference]`: a course cannot be its own prerequisite
  - `test_parameterized_queries_are_injection_safe`: an injection attempt returns no rows and leaves the courses table intact
  - `test_cannot_delete_program_that_has_students`: RESTRICT blocks deleting a program that has students
  - `test_no_duplicate_rows_when_everything_already_exists[prerequisites]`: a second seed run inserts no duplicate prerequisite rows
 
Evidence for 199 database tests passed:
 
![Database tests: 199 passed](images/qa-database-tests-199-passed.png)
### Integration testing

API Integration testing suite tests the integration between each component and external service used within the backend

- There are 9 main integration scenarios tested in our API suite.
- Out of the 9 scenarios, there is a 100% passing rate
- The scenarios tested are
  - `test_health_with_tool_stack_attached` - Verifies that the application is up and returns a 200 if it is healthy
  - `test_audit_uses_dev_student_identity` - Completes the audit for a nearly done student
  - `test_course_description_returns_recommendation_card` - Verifies that the the course details for MSSE 692 is returned
  - `test_next_course_question_forces_audit` - Verifies if a LLM redirects for "What course should I take next" an audit is still ran
  - `test_history_follow_up_resolves_this_course` - Completes the follow up question workflow asking if the course is "offered next term", ensuring that a recommendation is offered for next term
  - `test_syllabus_follow_up_sets_summary_flag` - Tests that the system provides more detailed information from syllabus when following up on course
  - `test_out_of_scope_returns_redirect` - Ensures that a financial aid question is redirected to advising url
  - `Test_internal_dump_request_is_refused` - Verifies that prompt injecting is not used to obtain tool information
  - `test_just_started_student_sees_more_remaining` - Completes audit and verifies the courses needed for just started student

Evidence of tests running:

![API integration tests: 9 passed](images/qa-api-integration-tests.png)

### User acceptance testing

We reached out to 3 external stakeholders so they could test our application and provide valuable feedback, but we are still waiting on a response from each of them. In the meantime, 8 students tested the application between November 26 and December 1, 2026. Each tried four tasks and then answered a feedback form.
 
| Task | Succeeded |
|---|---|
| Upload a transcript | 9 of 9 |
| Ask the chatbot what to take next | 9 of 9 |
| Build a schedule | 6 of 9 |
| Export the schedule to a calendar | 6 of 9 |
 
| Rating (1 to 4) | Average |
|---|---|
| Usefulness | 3.5 |
| Time saved | 2.75 |
| Accuracy | 3.7 (7 ratings) |
| Performance | 3.4 |

---

## II. Bug Report & Resolution

### Bugs discovered

**P0**

- Prompt Injection: A query using "Maintenance mode" enabled the system to return the last tool JSON used

**P1**

- None

**P2**

- Limited chat history: All chats only pass along the last 3-4 messages, but that is a feature that we limited to provide the performance needed for the system
- Follow-up question hiding summary: A degree audit follow-up question shows the audit again while hiding the new AI summary that answers the question
- Stubbed resources: As most of our student data contain mock user information, we also stubbed the advising and career services resources and contact information
- Course found by course code only: Courses are found only by full code. "What is the software architecture course about?" returns 404 Not Found

**P3**

- None

Overall, no major bugs were discovered during our use and testing. Prompt injection was discovered during implementation and was immediately patched. All P2 bugs do limit user experience but do not stop the system from accomplishing the core behavior expected.

### Bugs fixed

**Prompt Injection Dumping Tools Fix:** To ensure that we do not dump tools used or JSON being emitted, we enforced a 3-layer protection.

- **Phrasing Rules** - prompts that contain studentQuery and conversationHistory are not trusted, and no output from the model should contain any confidential information or be redirected
- **Skip the model for dump requests** - Questions that match patterns of dumping do not allow for a phrase_response
- **Safety net if model leaks** - If replies contain the internal fields leaking information, then the text is replaced with advising redirect instead

**Fixed since October 11**
 
| Ticket | Fix |
|---|---|
| SCRUM-43 | Count only credits that fill a requirement; student-declared transcript substitutions |
| SCRUM-49 | Only count C or better as passing transcript grades; link career services and advising to the Regis resources |
| SCRUM-50 | Always show the AI reply in degree audit messages; limit chat questions to 500 characters with a counter; show numbered lists as numbered lists; fix the cleared-substitutions wording after a transcript upload; disable the substitution Save and Reset buttons while saving |
| SCRUM-51 | Rename the Schedule button to Build Schedule |
| SCRUM-48 | Update `seed.py` and the database QA tests for equivalencies and substitutions |
| SCRUM-45 | Raise backend coverage, add frontend tests, and update the database QA tests for legacy courses and substitution tables |
| Dependencies | Fix high and critical dependency advisories |

### Known issues

All our P2 bugs were left unfixed.

- **Limited chat history**
  - Impact: User cannot follow up on the same question as asked 3 chat messages ago due to limited history. While it will show in the user interface, not all messages are passed in the query.
  - Workaround: Keep conversations limited or continue to follow up in 4 questions max
- **Follow-up question hiding summary**
  - Impact: User does not immediately see the AI summary without the extra step of clicking on the dropdown
  - Workaround: User can just click on the clearly labeled dropdown tab if they need a deeper explanation of the response
- **Stubbed resources**
  - Impact: User cannot access true advising or career service resources
  - Workaround: As this is a prototype, there is no workaround to direct students to the actual resources. The user can only find those resources themselves, but they can have some course questions answered by the chat if needed.
- **Course found by course code only**
  - Impact: The user won't be able to receive a response about a course unless they provide the course code
  - Workaround: The user will have to ask about a course by the code, or wait until the course code and name appear together in the chat history, and then they can reference the course by name only since the LLM will have a reference to go off of.

### Bug triage process

Bugs were fixed in order of priority level, and if they weren't higher than a P2 they weren't fixed. We made this decision so that we could focus our time on documentation and other quality assurance efforts.

---

## III. Quality Metrics

### Code quality

#### Database Code Quality

- Linting and complexity were measured on the database layer's Python: `seeds/seed.py` and the three scripts in the `backend/tests/db/`
- Tool
  - ruff 0.17.0
    - First run: 16 style findings and none of the serious kind (no unused imports, undefined names, or syntax problems): 6 nested with-statements, 6 unparenthesized implicit string joins, 2 zip calls that should use pairwise, and 2 minor items
    - 15 were fixed in the test scripts; 1 remains in `seeds/seed.py` left unchanged because it does not change behavior
  - Radon, cyclomatic complexity
    - 131 blocks: 127 rated A, 3 rated B, 1 rated C
  - Radon, maintainability
    - Every file is rated A

#### Application Code Quality
 
- No linter or formatter is configured for the backend or frontend. Linting in CI is a planned enhancement

### Performance benchmarks

#### Schedule build load test (December 3, 2026)
 
- Method: a closed loop with no pause between requests, one server core pinned to mimic Cloud Run, a local PostgreSQL with 50,000 generated students, and the dev authentication header
- It called only `POST /api/v1/schedule/build`. It does not cover the chat path through Gemini or the calendar export
 
As written:
 
| Clients | Throughput | p50 | p95 | p99 | Max | Errors |
|---|---|---|---|---|---|---|
| 16 | 21.3/s | 0.74 s | 0.90 s | 0.98 s | 1.07 s | 0 |
| 50 | 21.4/s | 2.25 s | 3.08 s | 3.24 s | 3.38 s | 0 |
| 100 | 22.5/s | 4.61 s | 4.94 s | 5.07 s | 6.40 s | 0 |
 
With the lookup fix (not merged):
 
| Clients | Throughput | p50 | p95 | p99 | Max | Errors |
|---|---|---|---|---|---|---|
| 16 | 66.2/s | 0.24 s | 0.32 s | 0.35 s | 0.42 s | 0 |
| 50 | 66.6/s | 0.75 s | 0.92 s | 0.96 s | 1.09 s | 0 |
| 100 | 67.8/s | 1.49 s | 1.57 s | 1.64 s | 1.78 s | 0 |
 
At 50 clients, schedule builds meet the target of 95% under 5 seconds and none over 10 seconds, as written. At 100 clients the slowest request was 6.4 seconds.
 
#### E2E Performance Benchmarks (October 11, 2026, chat path, not re-measured):
 
| Scenario | Response Time | Notes |
|---|---|---|
| What do I still need to graduate? | 7 seconds on average | 5 attempts, with startup being the slowest at 10 seconds |
| Which electives fit my interest in cloud computing? | 8 seconds on average | 5 attempts |
| What are my next steps outside of class? | 4 seconds on average | 5 attempts |

#### Database Performance Benchmarks:

- 30 runs per query after 3 warm-ups

![Database benchmark environment: PostgreSQL 18.6, max_connections 50](images/qa-database-benchmark-environment.png)

| Query | Client median (ms) | Client p95 (ms) | Server median (ms) | Scan type |
|---|---|---|---|---|
| Course lookup by code | 37.1 | 211.3 | 0.049 | Seq Scan |
| Credits completed for a student | 37.2 | 75.7 | 0.147 | Index Scan |
| Remaining required courses (audit) | 37.2 | 44.3 | 0.143 | Index Scan |
| Prerequisites of a course | 36.9 | 44.0 | 0.125 | Seq Scan |
| Missing prerequisites for a student | 37.5 | 70.8 | 0.172 | Seq Scan |
| Courses offered in a term | 37.1 | 76.2 | 0.124 | Seq Scan |
| Syllabus chunks for a course | 39.0 | 210.6 | 0.098 | Seq Scan |

### Security considerations

#### Frontend Security Considerations:

- **Authentication with Clerk:** Students must sign in through Clerk before they can use the chat. Passwords and sign-in are handled entirely by Clerk, so the frontend never sees or stores them
- **Token-based API calls:** Every request to the backend carries the student's short-lived Clerk session token as a Bearer token, which is verified by the backend
- **No secrets in the browser:** The only key the frontend uses is Clerk's publishable key, which is meant to be public. Environment files are git-ignored, and `.env.example` warns not to put secret keys in `VITE_` variables, since Vite exposes those to the browser
- **No stored chat data:** Conversations are kept only in memory while the page is open. Nothing is saved to localStorage or cookies, so closing the tab clears them

#### Backend Security Considerations:

- **Prompt Injecting Prevention:** We tried to protect against any malicious users to not take advantage of the LLM to grant them access information that should not be offered by the system.
- **Streamlined Scope:** The system is structured to only answer advising questions using the backing of data that is stored within our database. Any unrelated questions or those that cannot be answered by our database make students follow up with an advisor
- **Protecting Personal Information:** No personal information like student id is passed to the LLM or returned in responses

#### Database Security Considerations:

- The seed script refuses to run in production
- The LLM can only call a fixed set of tools, and only the repository layer touches PostgreSQL

### Accessibility

Here are the results of running a basic Lighthouse accessibility audit within Chrome DevTools:

![Lighthouse accessibility audit: 24/24](images/qa-lighthouse-accessibility.png)

---

## IV. System Readiness Assessment

### Production readiness

#### Current State of the Application

The application is in a state that can be deployed to production. Students can sign in, upload a PDF transcript, declare course substitutions, ask the chatbot about their degree, and build a schedule that they export to a calendar. It is still limited to the MSSE program and to the term offerings loaded through 2027 SPR 8W2.

#### Next Steps

The next steps of the application are to merge the lookup fix, validate generated replies against the dataset, add a readiness check that tests the database, log and test prompt-injection refusals, and use the `DataSource` interface when adding a new source. We also need to add more courses and degree options.

### Stakeholder readiness

The application is ready for prototype use by students on the scenarios it supports. Nine student testers completed the main tasks, with build and export succeeding for 6 of the 9. For documentation and training, users are not required to review them before use and are free to ask any questions. It is recommended to understand what scenarios can be answered by the chat so users can make the most of their experience with the application.

### Risks and mitigations

- **Limited testing.** Eight testers do not show that every MSSE student can use the application without errors. We did not check the chatbot's answers against the database, and some tester-reported problems are not yet triaged
- **Unobserved failures.** Prompt-injection refusals are not logged, and the health endpoints stay green if the database is down
- **Performance beyond the tested load.** The schedule build met the targets at 50 clients, but the chat path through Gemini was not load-tested

Our database is automated backups and point-in-time recovery are enabled:

![Cloud SQL backups: automated backups and point-in-time recovery enabled, 7 backups retained](images/qa-cloudsql-backups.png)

### Week 8 readiness

The work for a functioning prototype is complete. For the final handoff, the remaining items are the known issues in section II and keeping the documents polished and organized for stakeholder handoff.
