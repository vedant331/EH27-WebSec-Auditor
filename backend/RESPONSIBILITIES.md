# Member 2 – Backend Developer: Responsibilities

**Project:** EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications  
**Repository folder:** `backend/`  |  **Branch:** `backend`  |  **Name and roll number:** ____________________

> **Status: planned work.** This is a work instruction, not a record of completed work. Written on 23 December 2026, during Sprint 0. Items marked **Proposed – Team Approval Required** are suggestions until all four members agree.

> **Authorised testing only.** Scan only targets on the approved target list. Never scan public websites, college websites, personal accounts or systems owned by others. The college requires test websites provided by hacking platforms. Whether a practice lab running on a member's own computer (for example `http://localhost:3000`) meets this rule is still **to be confirmed with the faculty in-charge**.

## Quick answers

| Question | Answer |
|---|---|
| What do I own? | FastAPI project setup, and the other areas in Section 1 |
| When do I start? | BE-1, Sprint 0 |
| What must I follow? | The shared technical contract in Section 5 |
| When do I work with others again? | Sprint 3 for the frontend and database connection, Sprint 5 for the full scan, Sprint 6 for testing |
| Which Git commands do I use? | See `gitcmds.md` in this folder |
| How do I set up my module? | See `README.md` in this folder |

## Contents

1. Role and ownership
2. Starting point and team sequence
3. My phases at a glance
4. My phases in detail
5. Shared technical contract
6. My module details
7. Dependencies and joint work
8. Handovers
9. Integration rules and data flow
10. Seven-sprint alignment
11. Final testing
12. Practical Study Report
13. Rules and restrictions
14. Final checklist

---

## 1. Role and ownership

**You own:**

- FastAPI project setup
- API endpoints and request/response models
- Login handling and target URL checking
- Backend logic and request handling
- Coordination between frontend, scanner and database

**You do not own:**

- React pages (Member 1)
- ZAP configuration and scan logic (Member 3)
- Table design and PDF layout (Member 4)

You may help another member, but the owner decides and reviews changes in their area. Changes that affect communication between modules need approval from all four members.

## 2. Starting point and team sequence

You start **first**, in Sprint 0. The other modules need your contract draft before they can agree on names and formats.

### Overall development sequence

The team follows one order of work. "Starts first" does not mean that the others wait. Each member has independent work from Sprint 0.

| Order | Member | What starts | When | Can overlap with |
|---|---|---|---|---|
| 1 | Member 2 – Backend | API contract draft, naming rules, request and response formats | Sprint 0 (22–24 Dec) | UI/UX planning |
| 2 | Member 1 – Frontend | UI/UX planning and design approval. Page coding starts only after approval, in Sprint 2 | Sprint 0 (22–24 Dec) | Backend contract discussion |
| 3 | Member 4 – Database & Reporting | PostgreSQL installation, then schema design, SQLAlchemy models and storage | Sprint 1 for installation, Sprint 2 for design, Sprint 3 for development | Frontend and backend work |
| 4 | Member 3 – Security Scanner | Scanning integration code. ZAP installation and target approval happen earlier because Member 3 leads Sprint 1 | Sprint 1 for ZAP setup, Sprint 3 for the trial script, Sprint 4 for the scanning module | Backend and database work |
| 5 | Member 2 – Backend | Coordinates integration of frontend, database and scanner | Sprint 3 to Sprint 5 | All modules |
| 6 | All four members | Complete integration, debugging, testing and demonstration | Sprint 5 and Sprint 6 | – |

### Joint checkpoints

| Checkpoint | Date | All four members do this |
|---|---|---|
| J1 | 24 Dec 2026 | Agree scope, roles and the first contract draft |
| J2 | 30 Dec 2026 | Approve the API contract v1.0, UI design and approved target list |
| J3 | 6 Jan 2027 | Approve the database schema and scanner output. Click through the frontend |
| J4 | 13 Jan 2027 | Check login, URL refusal and sample findings from PostgreSQL to the page |
| J5 | 20 Jan 2027 | Review the scanning module and the draft PDF |
| J6 | 25 Jan 2027 | Run one real scan from login to PDF. After this, no new features |
| J7 | 30 Jan 2027 | Finish testing, report and rehearsal. 31 Jan is a reserve day |

Sprint dates come from the roadmap. Dates inside a sprint are **Proposed – Team Approval Required**.

## 3. My phases at a glance

| Phase | Name | Sprint | Dates | Handover |
|---|---|---|---|---|
| BE-1 | Project foundation and contract draft | 0 | 22–24 Dec | H-01 |
| BE-2 | FastAPI setup and contract approval | 1 | 25–30 Dec | H-04 |
| BE-3 | Page data agreement and endpoint preparation | 2 | 31 Dec–6 Jan | H-07 |
| BE-4 | API, login and target check | 3 | 7–13 Jan | H-09 |
| BE-5 | Frontend and database connection | 3 | 7–13 Jan | H-10 |
| BE-6 | Scanner interface review | 4 | 14–20 Jan | H-11 |
| BE-7 | Scanner and report integration | 5 | 21–25 Jan | H-13, H-14 |
| BE-8 | API testing and documentation | 6 | 26–31 Jan | H-15 |

Complete each phase in order. Independent preparation for the next phase is allowed when your current phase is finished.

## 4. My phases in detail

### BE-1 · Sprint 0 – Understanding and Planning (22–24 Dec)

- **Phase name:** Project foundation and contract draft
- **Who starts:** Member 2 starts first. Member 1 begins UI/UX planning at the same time.
- **Work to be completed:**
  - Confirm that all four members can open the existing repository `EH27-WebSec-Auditor`.
  - Create or check the five branches named in `gitcmds.md`.
  - Present the shared technical contract to the team, field by field.
  - List every open decision and give each one an owner.
- **Technical requirements:**
  - Use the names, types and JSON structures in Section 5.
  - Mark undecided items **Proposed – Team Approval Required**.
  - Write no application code in this phase.
- **Dependencies:** College topic document, roadmap and Basic Explanation read by all members.
- **Expected output:**
  - API contract draft v0.1
  - Working repository access for all members
- **Completion criteria:**
  - Every member has made one test commit on their own branch.
  - Every member has read the draft and listed questions.
- **Handover to:** All members (H-01)
- **Where to stop:** Stop when the draft is shared and questions are recorded. Do not create endpoints yet.

### BE-2 · Sprint 1 – Learn and Prepare Tools (25–30 Dec)

- **Phase name:** FastAPI setup and contract approval
- **Who starts:** Member 2, after H-01.
- **Work to be completed:**
  - Set up a basic FastAPI project and write the setup steps in `backend/README.md`.
  - Add the root `.gitignore` before any `.env` file exists (D-13).
  - Lead the contract review at checkpoint J2.
  - Update the contract to v1.0 in all four files after approval.
- **Technical requirements:**
  - Python virtual environment.
  - FastAPI opens at `http://localhost:8000`, with its automatic page at `/docs`.
  - Agree Python module names and the shared environment (D-11).
- **Dependencies:**
  - Member 1: list of data needed by each page (H-02).
  - Member 3: approved target list (H-03).
- **Expected output:**
  - Basic FastAPI project that starts
  - Approved API contract v1.0
- **Completion criteria:**
  - Decisions D-01 to D-04, D-07 and D-11 are closed.
  - All four members have approved the contract.
- **Handover to:** Members 1, 3 and 4 (H-04)
- **Where to stop:** Stop when the contract is approved and the empty project runs. Do not build scan logic yet.

### BE-3 · Sprint 2 – Frontend Development (31 Dec–6 Jan)

- **Phase name:** Page data agreement and endpoint preparation
- **Who starts:** Member 1 leads this sprint. Member 2 supports and prepares.
- **Work to be completed:**
  - Go through each page with Member 1 and confirm the data it sends and receives.
  - Prepare request and response models that match the contract.
  - Prepare endpoints that return sample data in the agreed format, so Sprint 3 starts quickly.
  - Review the database schema with Member 4.
- **Technical requirements:**
  - Model fields use the exact names in Section 5.
  - Sample data must be clearly marked as sample data.
  - FastAPI returns its own error format by default. Plan to convert those errors to the shared `error` structure.
- **Dependencies:**
  - Member 1: page designs.
  - Member 4: schema draft.
- **Expected output:**
  - Confirmed data for every page
  - Request and response models ready for Sprint 3
- **Completion criteria:**
  - Members 1 and 2 agree on every field shown on a page.
  - The schema can store every field that the API returns.
- **Handover to:** Member 1 (confirmed page data). Member 1 returns the clickable frontend (H-07).
- **Where to stop:** Stop when the models match the contract. Do not connect PostgreSQL before H-06.

### BE-4 · Sprint 3 – Backend and Database (7–13 Jan)

- **Phase name:** API, login and target check
- **Who starts:** Members 2 and 4 start together on 7 January.
- **Work to be completed:**
  - Build the login endpoint using accounts created by the team.
  - Build the endpoints for starting, viewing and listing scans, and for findings.
  - Build the approved-target check.
  - Connect the storage functions from Member 4.
- **Technical requirements:**
  - Store and compare password hashes, never readable passwords.
  - Compare protocol, host and port with `APPROVED_TARGETS`. Check this in the backend even if the frontend also checks.
  - A refused URL returns `403` and creates no scan record.
  - Allow browser requests from the frontend address `http://localhost:5173`. Without this setting (called CORS), the browser blocks them.
- **Dependencies:**
  - Member 4: approved schema (H-06) and working storage functions (H-08).
  - Until H-08 arrives, continue with sample data.
- **Expected output:** Running API for login, scans and findings
- **Completion criteria:**
  - Every endpoint returns the agreed JSON and errors.
  - An approved URL creates a scan record. Any other URL is refused.
- **Handover to:** Member 1 (H-09)
- **Where to stop:** Stop when the endpoints pass your own API tests. Real scanning is not connected yet.

### BE-5 · Sprint 3 – Backend and Database (7–13 Jan)

- **Phase name:** Frontend and database connection
- **Who starts:** Member 2 coordinates, after H-08 and H-09.
- **Work to be completed:**
  - Help Member 1 replace sample data with API calls.
  - Trace one sample scan from PostgreSQL to the findings page.
  - Fix differences in names, types and errors.
- **Technical requirements:**
  - Compare real responses with Section 5, field by field.
  - Keep sample findings until the scanner is ready.
- **Dependencies:**
  - Member 1: connected pages.
  - Member 4: sample scan in PostgreSQL.
- **Expected output:** Connected frontend, backend and database with sample findings
- **Completion criteria:**
  - Login works from the browser.
  - Sample findings travel from PostgreSQL to the page.
- **Handover to:** Member 3 (H-10, jointly with Members 1 and 4)
- **Where to stop:** Stop at checkpoint J4. Do not add new endpoints.

### BE-6 · Sprint 4 – Scanning Engine (14–20 Jan)

- **Phase name:** Scanner interface review
- **Who starts:** Member 3 leads. Member 2 reviews.
- **Work to be completed:**
  - Review the scanning module and agree how the backend will call it.
  - Plan how a scan runs in the background while the API stays responsive.
  - Test the backend with a sample scanner result, both `completed` and `failed`.
- **Technical requirements:**
  - Call `run_scan` with `target_url` only.
  - Set `running` before the call. Save findings before setting `completed`.
  - A scan must not stay `running` after an error.
- **Dependencies:** Member 3: module draft in the agreed output format.
- **Expected output:**
  - Agreed calling method
  - Backend ready to receive scanner results
- **Completion criteria:**
  - The backend handles a sample success and a sample failure correctly.
  - H-11 is accepted.
- **Handover to:** Member 3 (review comments). Member 3 returns the tested module (H-11).
- **Where to stop:** Stop when the interface is agreed. Do not change scanner logic yourself.

### BE-7 · Sprint 5 – Integration and Reporting (21–25 Jan)

- **Phase name:** Scanner and report integration
- **Who starts:** Member 2 leads integration, with Member 3.
- **Work to be completed:**
  - Connect the scanning module to `POST /api/scans`.
  - Save real findings through the storage functions.
  - Connect `generate_report` to the report endpoint.
  - Run one full scan with all four members.
- **Technical requirements:**
  - Return the PDF as `application/pdf`.
  - Return `409` for findings or a report before the scan is completed.
  - Log errors without passwords, tokens or keys.
- **Dependencies:**
  - Member 3: tested module (H-11).
  - Member 4: report function (H-12).
- **Expected output:** One real scan working from URL entry to PDF
- **Completion criteria:**
  - All three checks start from the scan button.
  - Findings match on the page, in the database and in the PDF.
- **Handover to:** Member 1 (H-13), then Member 4 for testing (H-14)
- **Where to stop:** Stop at checkpoint J6 on 25 January. After this, fix bugs only.

### BE-8 · Sprint 6 – Testing and Final Submission (26–31 Jan)

- **Phase name:** API testing and documentation
- **Who starts:** Member 4 coordinates. Member 2 tests the backend.
- **Work to be completed:**
  - Test every endpoint with correct and incorrect input.
  - Fix backend bugs and retest.
  - Complete the backend and setup documentation.
  - Rehearse the demonstration.
- **Technical requirements:** Record expected and actual results for each test.
- **Dependencies:** Member 4: test record.
- **Expected output:**
  - Tested API
  - Completed backend section of the report
- **Completion criteria:**
  - No backend bug stops a scan or report.
  - All backend screenshots are labelled.
- **Handover to:** All members, then faculty submission (H-15)
- **Where to stop:** Stop on 30 January. Keep 31 January as a reserve day.

## 5. Shared technical contract

This section is **identical in all four `RESPONSIBILITIES.md` files**. Do not edit one copy alone.

**Contract status:** Draft v0.1, **Proposed – Team Approval Required**. It becomes v1.0 when all four members approve it at checkpoint J2. Names and types below must be used exactly as written.

### Contract ownership

| Contract | Owner | Who must approve changes |
|---|---|---|
| API endpoints, request and response formats, error format | Member 2 – Backend | All four members |
| Database tables, columns and storage structure | Member 4 – Database & Reporting | All four members |
| Scanner processing and structured output | Member 3 – Security Scanner | All four members |
| UI data requirements (consumes the API contract) | Member 1 – Frontend | All four members |

### Naming rules

**Proposed – Team Approval Required**

- Use `snake_case` for JSON fields, database columns and Python names.
- React component names use `PascalCase`. JSON field names stay in `snake_case` in the frontend too.
- Use lowercase plural nouns for tables: `users`, `scans`, `findings`.
- In the API, the scan's number is called `scan_id`. In the `scans` table, the same number is the column `id`.

### Shared fields

**Proposed – Team Approval Required**

| Field | JSON type | Database type | Rules |
|---|---|---|---|
| `scan_id` | integer | `INTEGER` (`scans.id`) | Created by PostgreSQL. Starts at 1. Never typed by the user |
| `target_url` | string | `VARCHAR(2048)` | Must include `http://` or `https://` and match the approved list. Example: `http://localhost:3000` |
| `status` | string | `VARCHAR(20)` | `pending`, `running`, `completed` or `failed`. Always lowercase |
| `created_at` | string | `TIMESTAMP WITH TIME ZONE` | ISO 8601 in UTC. Example: `2027-01-15T10:30:00Z` |
| `vulnerability_name` | string | `VARCHAR(255)` | Required. Example: `SQL Injection` |
| `risk_level` | string | `VARCHAR(20)` | `High`, `Medium`, `Low` or `Informational`. First letter is a capital |
| `description` | string | `TEXT` | Required. Plain-language explanation |
| `recommendation` | string | `TEXT` | Required. How to fix it |

### Scan status rules

| Status | Meaning | Next status |
|---|---|---|
| `pending` | The scan is saved but has not started | `running` or `failed` |
| `running` | The checks are in progress | `completed` or `failed` |
| `completed` | All checks finished and **all findings are saved** | None |
| `failed` | The scan stopped because of an error | None |

The backend saves the findings first and changes the status to `completed` last. The frontend therefore never sees a completed scan with missing findings.

### API endpoints

**Proposed – Team Approval Required**

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| POST | `/api/scans` | Start a scan | `202 Accepted`, JSON |
| GET | `/api/scans/{scan_id}` | Retrieve scan status | `200 OK`, JSON |
| GET | `/api/scans/{scan_id}/findings` | Retrieve findings | `200 OK`, JSON |
| GET | `/api/scans/{scan_id}/report` | Download PDF report | `200 OK`, `application/pdf` |

The roadmap also requires login and scan history. The four endpoints above do not cover them, so these two are suggested additions: **Proposed – Team Approval Required** (decisions D-02 and D-03).

| Method | Endpoint | Purpose | Success |
|---|---|---|---|
| POST | `/api/login` | Check username and password | `200 OK`, JSON |
| GET | `/api/scans` | List past scans, newest first | `200 OK`, JSON |

### JSON structures

The values are examples of the format. They are not real scan results.

**Start a scan:** request body for `POST /api/scans`

```json
{
  "target_url": "http://localhost:3000"
}
```

**Scan object:** response of `POST /api/scans` and `GET /api/scans/{scan_id}`

```json
{
  "scan_id": 1,
  "target_url": "http://localhost:3000",
  "status": "pending",
  "created_at": "2027-01-15T10:30:00Z"
}
```

**Findings:** response of `GET /api/scans/{scan_id}/findings`

```json
{
  "scan_id": 1,
  "findings": [
    {
      "id": 1,
      "vulnerability_name": "SQL Injection",
      "risk_level": "High",
      "description": "Example text: user input may change a database query.",
      "recommendation": "Example text: use parameterised queries."
    }
  ]
}
```

If a completed scan has no findings, `findings` is an empty list: `[]`. This does not prove that the website is secure.

**Scan history:** response of `GET /api/scans` (suggested addition)

```json
{
  "scans": [
    {
      "scan_id": 1,
      "target_url": "http://localhost:3000",
      "status": "completed",
      "created_at": "2027-01-15T10:30:00Z"
    }
  ]
}
```

**Login:** request and response of `POST /api/login` (suggested addition). `<...>` marks a value that must never be written in this repository.

```json
{
  "username": "example_user",
  "password": "<password>"
}
```

```json
{
  "access_token": "<token>",
  "token_type": "bearer"
}
```

### Error response format

**Proposed – Team Approval Required**. Every error from every endpoint uses this shape:

```json
{
  "error": {
    "code": "TARGET_NOT_APPROVED",
    "message": "This website is not on the approved target list."
  }
}
```

| HTTP status | `code` | When it is used |
|---|---|---|
| 401 | `NOT_AUTHENTICATED` | Not logged in, or wrong username or password |
| 403 | `TARGET_NOT_APPROVED` | The URL is valid but not on the approved list. No scan record is created |
| 404 | `SCAN_NOT_FOUND` | No scan has this `scan_id` |
| 409 | `SCAN_NOT_COMPLETED` | Findings or report requested before the status is `completed` |
| 422 | `INVALID_INPUT` | A field is missing or the URL is badly formed |
| 500 | `INTERNAL_ERROR` | Unexpected server problem |

### Database structure

**Proposed – Team Approval Required**

**`scans`**

| Column | Type | Rules |
|---|---|---|
| `id` | `INTEGER` | Primary key, created automatically |
| `target_url` | `VARCHAR(2048)` | Not null |
| `status` | `VARCHAR(20)` | Not null, default `pending` |
| `created_at` | `TIMESTAMP WITH TIME ZONE` | Not null, set when the record is created |

**`findings`**

| Column | Type | Rules |
|---|---|---|
| `id` | `INTEGER` | Primary key, created automatically |
| `scan_id` | `INTEGER` | Foreign key to `scans.id`, not null |
| `vulnerability_name` | `VARCHAR(255)` | Not null |
| `risk_level` | `VARCHAR(20)` | Not null |
| `description` | `TEXT` | Not null |
| `recommendation` | `TEXT` | Not null |

**`users`** (the roadmap requires this table; the columns are proposed)

| Column | Type | Rules |
|---|---|---|
| `id` | `INTEGER` | Primary key, created automatically |
| `username` | `VARCHAR(50)` | Unique, not null |
| `password_hash` | `VARCHAR(255)` | Not null. A secure hash, never the password |

**Relationship:** one row in `scans` can have many rows in `findings`, or none. Each finding belongs to exactly one scan through `findings.scan_id`. This is a one-to-many relationship. In this draft, `users` is not linked to `scans`, so every logged-in member sees the same scan history (decision D-05).

### Scanner output

**Proposed – Team Approval Required**. The backend calls the scanning module with one input, `target_url` (string). The module returns this structure:

```json
{
  "target_url": "http://localhost:3000",
  "status": "completed",
  "findings": [
    {
      "vulnerability_name": "SQL Injection",
      "risk_level": "High",
      "description": "Example text: user input may change a database query.",
      "recommendation": "Example text: use parameterised queries."
    }
  ],
  "error": null
}
```

If the scan fails, the module returns `"status": "failed"`, an empty `findings` list and an error in the shared format:

```json
{
  "target_url": "http://localhost:3000",
  "status": "failed",
  "findings": [],
  "error": {
    "code": "SCANNER_FAILED",
    "message": "OWASP ZAP is not running."
  }
}
```

- The scanner returns only `completed` or `failed`. The backend sets `pending` and `running`.
- The scanner does not add `id` or `scan_id`. The database creates the first, and the backend supplies the second.
- The scanner never writes to PostgreSQL.
- `SCANNER_FAILED` passes between the scanner and the backend only. The backend records the scan as `failed` and logs the message.

### Function names between Python modules

**Proposed – Team Approval Required**. These names let Members 2, 3 and 4 work at the same time. No code exists yet.

| Function | Owner | Input | Returns |
|---|---|---|---|
| `run_scan` | Member 3 | `target_url` | Scanner output structure above |
| `create_scan` | Member 4 | `target_url` | New scan with status `pending` |
| `update_scan_status` | Member 4 | `scan_id`, `status` | Updated scan |
| `save_findings` | Member 4 | `scan_id`, `findings` | Number of saved findings |
| `get_scan` | Member 4 | `scan_id` | Scan, or nothing if it does not exist |
| `list_scans` | Member 4 | None | All scans, newest first |
| `get_findings` | Member 4 | `scan_id` | List of findings |
| `get_user_by_username` | Member 4 | `username` | User, or nothing if it does not exist |
| `generate_report` | Member 4 | `scan_id` | PDF file content |

### Settings and local addresses

**Proposed – Team Approval Required**. Real values stay in a local `.env` file, which is never committed.

| Setting | Used by | Example without a real secret |
|---|---|---|
| `DATABASE_URL` | Backend, database | `postgresql+psycopg://<user>:<password>@localhost:5432/<database>` |
| `ZAP_BASE_URL` | Backend, scanner | `http://localhost:8080` |
| `ZAP_API_KEY` | Backend, scanner | `<your-local-key>` |
| `APPROVED_TARGETS` | Backend | `http://localhost:3000` |

| Local service | Proposed address |
|---|---|
| Practice website | `http://localhost:3000` |
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:8000` |
| OWASP ZAP | `http://localhost:8080` |
| PostgreSQL | `localhost:5432` |

The frontend must not use port 3000 while the practice website is using it.

### Open decisions

Tick a decision only when all four members agree. Write the date beside it.

| ID | Decision needed | Suggestion | Lead | Needed by |
|---|---|---|---|---|
| D-01 | Approve API contract v1.0 | Use the shared contract as written | Member 2 | J2, 30 Dec |
| D-02 | Login path and how a user stays logged in | `POST /api/login`. A random token kept by the backend and sent in the `Authorization: Bearer` header | Member 2 | J2, 30 Dec |
| D-03 | Path for scan history | `GET /api/scans` | Member 2 | J2, 30 Dec |
| D-04 | **Add `affected_url` to findings?** | Recommended. Without it, the user cannot see which page has the problem, and the same issue on two pages looks identical | Members 2, 3, 4 | J2, 30 Dec |
| D-05 | Link each scan to a user? | Not in the draft. If needed, add `user_id` to `scans` | Member 4 | J3, 6 Jan |
| D-06 | Store evidence, an error message or a finish time? | Not in the draft. Add only if the team needs them in the page or PDF | Member 4 | J3, 6 Jan |
| D-07 | Where the approved target list is stored | `APPROVED_TARGETS` in the backend settings | Member 2 | J2, 30 Dec |
| D-08 | Final list of security headers and the `risk_level` for each | Member 3 drafts a table with a reason for each | Member 3 | J3, 6 Jan |
| D-09 | ZAP crawling method | Test ZAP's spiders on an approved target, then choose | Member 3 | J5, 20 Jan |
| D-10 | React project setup tool | Vite. React needs a build tool, and the references do not name one | Member 1 | J2, 30 Dec |
| D-11 | Python module names, shared environment and `requirements.txt` | One virtual environment. Python cannot import a folder named `security-scanner` because of the hyphen, so use a package named `scanner` inside it and one named `db` inside `database` | Member 2 | J2, 30 Dec |
| D-12 | Password hashing method | `hashlib.scrypt`, which is included with Python | Member 2 | J3, 6 Jan |
| D-13 | Who adds the root `.gitignore`, and when | Member 2, before any `.env` file or package folder exists | Member 2 | Before Sprint 1 setup |
| D-14 | Roll number for each member role | Group decides in Sprint 0 | All | J1, 24 Dec |
| D-15 | Is a local practice lab acceptable? | Ask the faculty in-charge and keep the answer | Member 3 | Before any scan |

### Changing the contract

**How to change the contract**

1. Tell the other three members what you want to change and why.
2. The contract owner checks the effect on the frontend, backend, scanner and database.
3. All four members approve the change in one Pull Request.
4. The same Pull Request updates this section in all four `RESPONSIBILITIES.md` files and raises the version number.
5. Each member tests their module again.

## 6. My module details

### Backend data you must handle

| Item | Type | Source | Used for |
|---|---|---|---|
| `target_url` | string | Frontend | Target check, `create_scan`, `run_scan` |
| `scan_id` | integer | Database | All scan endpoints |
| `status` | string | Backend sets it | Status endpoint |
| `findings` | list | Scanner, then database | Findings endpoint |
| `error` | object | Backend | Every error response |

### Request and response models to prepare

| Model purpose | Fields |
|---|---|
| Start scan request | `target_url` |
| Scan response | `scan_id`, `target_url`, `status`, `created_at` |
| Finding | `id`, `vulnerability_name`, `risk_level`, `description`, `recommendation` |
| Findings response | `scan_id`, `findings` |
| Error response | `error` with `code` and `message` |

### Order of actions for one scan

1. Validate the input.
2. Check login.
3. Check the approved list.
4. Save the scan as `pending` and reply to the frontend.
5. Set `running` and call `run_scan`.
6. On success, save the findings, then set `completed`.
7. On failure, set `failed` and log the reason.

## 7. Dependencies and joint work

### My work by type

| Type | My work |
|---|---|
| Independent | FastAPI setup, contract draft, request and response models, endpoints with sample data |
| Depends on another member | Storage needs H-06 and H-08. Real scans need H-11. The report endpoint needs H-12 |
| Team approval | API contract, error format, approved target list |
| Joint integration | J4, J6 and all of Sprint 6 |

### The same types across the team

| Type of work | Examples |
|---|---|
| **Independent** | UI sketches, FastAPI project setup, PostgreSQL installation, ZAP installation, PDF layout with sample data |
| **Depends on another member** | API calls need running endpoints. Storage functions need the approved schema. The scan button needs the scanning module |
| **Needs approval by all four members** | API contract, database schema, scanner output, UI design, approved target list, any contract change |
| **Joint integration** | Sprint 3 connection, Sprint 5 full scan, Sprint 6 testing and demonstration |

**If you are waiting:** continue with sample data that follows the contract, and tell the other member what you need. Do not invent a different format.

## 8. Handovers

### Handovers I give

| ID | From | To | What is handed over | By | Receiver accepts when |
|---|---|---|---|---|---|
| H-01 | Member 2 | All members | API contract draft v0.1 | 24 Dec | Every member has read it and listed questions |
| H-04 | Member 2 | Members 1, 3 and 4 | Approved API contract v1.0 | 30 Dec | Decisions D-01 to D-04 are closed |
| H-09 | Member 2 | Member 1 | Running API for login, scans and findings | 11 Jan | Each endpoint returns the agreed JSON |
| H-10 | Members 1, 2 and 4 | Member 3 | Connected application using sample findings | 13 Jan | Sample findings travel from PostgreSQL to the page |
| H-13 | Member 2 | Member 1 | Live scan results and report endpoint | 24 Jan | One real scan completes through the API |
| H-14 | Members 1, 2 and 3 | Member 4 | Complete application, frozen for testing | 25 Jan | Findings match on the page, in the database and in the PDF |
| H-15 | All members | Faculty submission | Tested application, report and demonstration | 30 Jan | Declaration is signed and all checks in Sprint 6 are complete |

### Handovers I receive

| ID | From | To | What is handed over | By | Receiver accepts when |
|---|---|---|---|---|---|
| H-02 | Member 1 | Member 2 | Approved UI design and list of data needed by each page | 30 Dec | All four members approved the design |
| H-03 | Member 3 | Members 2 and 4 | Approved target list with proof of permission | 30 Dec | Exact URL, rules page and permission for scanning are recorded |
| H-06 | Member 4 | Members 2 and 3 | Approved database schema | 6 Jan | Columns match the API contract and scanner output |
| H-07 | Member 1 | Member 2 | Clickable frontend with sample data and confirmed page data | 6 Jan | A user can move from login to report without a broken link |
| H-08 | Member 4 | Member 2 | Working database and storage functions | 10 Jan | A sample scan and its findings can be saved and read back |
| H-11 | Member 3 | Member 2 | Tested scanning module | 20 Jan | All three checks run on an approved target, and failures are handled |
| H-12 | Member 4 | Member 2 | Report function, tested with stored data | 23 Jan | The PDF opens and matches the stored scan |

### Full team handover list

This list is identical in all four files.

| ID | From | To | What is handed over | By | Receiver accepts when |
|---|---|---|---|---|---|
| H-01 | Member 2 | All members | API contract draft v0.1 | 24 Dec | Every member has read it and listed questions |
| H-02 | Member 1 | Member 2 | Approved UI design and list of data needed by each page | 30 Dec | All four members approved the design |
| H-03 | Member 3 | Members 2 and 4 | Approved target list with proof of permission | 30 Dec | Exact URL, rules page and permission for scanning are recorded |
| H-04 | Member 2 | Members 1, 3 and 4 | Approved API contract v1.0 | 30 Dec | Decisions D-01 to D-04 are closed |
| H-05 | Member 3 | Member 1 | Sample findings in the contract format | 2 Jan | Every sample has the agreed finding fields |
| H-06 | Member 4 | Members 2 and 3 | Approved database schema | 6 Jan | Columns match the API contract and scanner output |
| H-07 | Member 1 | Member 2 | Clickable frontend with sample data and confirmed page data | 6 Jan | A user can move from login to report without a broken link |
| H-08 | Member 4 | Member 2 | Working database and storage functions | 10 Jan | A sample scan and its findings can be saved and read back |
| H-09 | Member 2 | Member 1 | Running API for login, scans and findings | 11 Jan | Each endpoint returns the agreed JSON |
| H-10 | Members 1, 2 and 4 | Member 3 | Connected application using sample findings | 13 Jan | Sample findings travel from PostgreSQL to the page |
| H-11 | Member 3 | Member 2 | Tested scanning module | 20 Jan | All three checks run on an approved target, and failures are handled |
| H-12 | Member 4 | Member 2 | Report function, tested with stored data | 23 Jan | The PDF opens and matches the stored scan |
| H-13 | Member 2 | Member 1 | Live scan results and report endpoint | 24 Jan | One real scan completes through the API |
| H-14 | Members 1, 2 and 3 | Member 4 | Complete application, frozen for testing | 25 Jan | Findings match on the page, in the database and in the PDF |
| H-15 | All members | Faculty submission | Tested application, report and demonstration | 30 Jan | Declaration is signed and all checks in Sprint 6 are complete |

Sprint dates come from the roadmap. Dates inside a sprint are **Proposed – Team Approval Required**.

**How to hand over**

1. Test your work against the contract.
2. Update the status in your `README.md`.
3. Open a Pull Request and name the handover ID, for example `H-08`.
4. Show the receiver how it works.
5. The receiver checks the "accepts when" column and confirms. The next phase starts only after this confirmation.

## 9. Integration rules and data flow

### Integration rules

1. The frontend communicates with FastAPI through APIs.
2. The frontend never connects directly to PostgreSQL or OWASP ZAP.
3. The backend coordinates communication with OWASP ZAP by calling the scanning module.
4. The scanner returns structured results to the backend.
5. The backend and database modules work together to store and read data.
6. The report uses stored scan information and stored findings.
7. All modules use the same approved names and data structures.
8. GitHub shares and merges code. It does not make modules compatible automatically.
9. Every member tests their module against the agreed contract before handover.

### Data flow from target URL to PDF

```mermaid
sequenceDiagram
    actor U as User
    participant F as Frontend
    participant B as Backend
    participant D as Database and reporting
    participant S as Security scanner
    U->>F: Enter target_url and press Start Scan
    F->>B: POST /api/scans
    B->>B: Check target_url against the approved list
    B->>D: create_scan
    B-->>F: scan_id and status pending
    B->>D: update_scan_status to running
    B->>S: run_scan with target_url
    loop Until completed or failed
        F->>B: GET /api/scans/{scan_id}
        B-->>F: Current status
    end
    S-->>B: Status and findings
    B->>D: save_findings
    B->>D: update_scan_status to completed
    F->>B: GET /api/scans/{scan_id}/findings
    B-->>F: Findings
    F->>B: GET /api/scans/{scan_id}/report
    B->>D: generate_report from stored data
    B-->>F: PDF file
```

**The same flow in words**

1. The user logs in, enters a `target_url` and presses **Start Scan**.
2. The frontend checks that the field is not empty, then sends `POST /api/scans`.
3. The backend checks the approved list. If the URL is not approved, it returns `403` and nothing is scanned or saved.
4. The backend saves the scan as `pending` and returns the `scan_id`.
5. The backend changes the status to `running` and calls the scanner.
6. The scanner runs the header check with HTTPX, and the SQL injection and XSS checks through ZAP.
7. Meanwhile, the frontend asks for the status at intervals.
8. The scanner returns structured findings. The backend saves them, then sets `completed`. If anything fails, it sets `failed`.
9. The frontend requests the stored findings and shows them.
10. When the user asks for the report, ReportLab builds the PDF from the stored scan and findings.

## 10. Seven-sprint alignment

| Sprint | Dates | Lead | My phases | My deliverable | What the sprint adds to the application |
|---|---|---|---|---|---|
| Sprint 0 – Understanding and Planning | 22–24 Dec | All members | BE-1 | Contract draft | An approved plan and a shared repository |
| Sprint 1 – Learn and Prepare Tools | 25–30 Dec | Member 3 | BE-2 | Running basic FastAPI project and contract v1.0 | Working tools, an approved contract and an approved target list |
| Sprint 2 – Frontend Development | 31 Dec–6 Jan | Member 1 | BE-3 | Models and confirmed page data | A clickable interface that is ready to connect |
| Sprint 3 – Backend and Database | 7–13 Jan | Members 2 and 4 | BE-4, BE-5 | API with login, target check and stored sample data | Login, stored data and pages that use real API responses |
| Sprint 4 – Scanning Engine | 14–20 Jan | Member 3 | BE-6 | Agreed scanner interface | Three working checks that return structured findings |
| Sprint 5 – Integration and Reporting | 21–25 Jan | Members 2 and 4 | BE-7 | One real scan through the API and report endpoint | One real scan from login to PDF |
| Sprint 6 – Testing and Final Submission | 26–31 Jan | Member 4 coordinates | BE-8 | API test results and backend documentation | A tested, documented and demonstrated application |

Only the submission deadline of 31 January 2027 is set by the college. The sprint dates are the team's plan from the roadmap.

## 11. Final testing

Test these items in Sprint 6. Write the actual result only after you perform the test.

| Test | Actual result | Pass or fail |
|---|---|---|
| Login with correct and incorrect details |  |  |
| Approved URL creates one scan record |  |  |
| Unapproved URL returns `403`, creates no record and sends no traffic to that site |  |  |
| Empty or badly formed URL returns `422` |  |  |
| Unknown `scan_id` returns `404` |  |  |
| Findings and report return `409` before completion |  |  |
| ZAP stopped during a scan gives `failed` and the API keeps running |  |  |
| Every response matches the contract field by field |  |  |

All four members then run the complete flow together: login, approved URL, scan, findings and PDF.

## 12. Practical Study Report

The college requires a practical study report with stepwise descriptions and a screenshot of each action. Update it in every sprint.

### Practical mapping

The template says that Practicals 1–6, 9 and 12 are joint work by all four members. Practicals 7, 8, 10 and 11 are led by the member responsible for that area, and the other three review the work and join the testing. The template does not name a coordinator for joint practicals or a sprint for any practical, so those two columns are **Proposed – Team Approval Required**.

| No. | Practical | Type | Leads or coordinates | Others | Sprint |
|---|---|---|---|---|---|
| 1 | Understanding HTTP Requests and Responses | Joint | Member 2 | All | 1 |
| 2 | OWASP ZAP Installation and Configuration | Joint | Member 3 | All | 1 |
| 3 | Selecting and Documenting Authorised Test Targets | Joint | Member 3 | All | 1 |
| 4 | Exploring Website Crawling / Spidering | Joint | Member 3 | All | 1 |
| 5 | Running a Passive Scan and Reviewing Alerts | Joint | Member 3 | All | 1 |
| 6 | Configuring and Running Permitted Active Checks | Joint | Member 3 | All | 1 or 4 |
| 7 | FastAPI Backend Setup and API Testing | Role-led | Member 2 | Members 1, 3, 4 review | 3 |
| 8 | PostgreSQL Database Setup and Connection | Role-led | Member 4 | Members 1, 2, 3 review | 3 |
| 9 | Integrating OWASP ZAP with FastAPI | Joint | Member 2 with Member 3 | All | 5 |
| 10 | Displaying and Storing Scan Findings | Role-led | Member 4 (storage) with Member 1 (display) | Members 2, 3 review | 3 and 5 |
| 11 | Generating the PDF Security Audit Report | Role-led | Member 4 | Members 1, 2, 3 review | 5 |
| 12 | End-to-End Testing and Validation | Joint | Member 4 | All | 6 |

### My practicals

| My part | Practicals |
|---|---|
| I lead or coordinate | 1, 7 and 9 (with Member 3) |
| I take part (joint, all four members) | 1, 2, 3, 4, 5, 6, 9 and 12 |
| I review and help test | 8, 10 and 11 |

### What I must document

**Screenshots:**

- FastAPI running in the terminal
- The `/docs` page showing the endpoints
- A successful scan request and response
- An unapproved URL being refused
- Status changing from `running` to `completed`

**Methodology and execution steps:**

- Commands used to create the environment and start the server
- Each endpoint, method, request and response
- How the target check works
- How the backend calls ZAP through the scanning module

**Observations and results:**

- HTTP status and JSON returned by each test
- Successful and unsuccessful cases
- Start status, final status and a short summary of returned results

### How to record it

**Record this while you work, not at the end:**

- **Methodology:** the numbered steps you actually followed, with tool versions and settings.
- **Execution details:** date, who performed it, the environment and the approved lab used.
- **Observations and results:** what actually appeared. Leave a result blank until you have one.
- **Screenshots:** one for each action, with a figure number and a short caption.
- **Conclusion:** what was completed and learned.

**Error and fix log:** use one row for each problem.

| Date | What I was doing | Exact error (no secrets) | Cause | Fix | Retest result |
|---|---|---|---|---|---|
| | | | | | |

Hide passwords, tokens, cookies and API keys before you take or share a screenshot. Never write that planned work is complete.

## 13. Rules and restrictions

- Keep the confirmed stack: React, Tailwind CSS, Python + FastAPI, OWASP ZAP, PostgreSQL, SQLAlchemy + Psycopg, Requests / HTTPX, ReportLab, Git + GitHub.
- Keep to the three checks in the roadmap: missing security headers, SQL injection and XSS.
- Do not add AI, a chatbot, a mobile app, payments, cloud infrastructure or real-time monitoring.
- Do not promise a fixed number of vulnerabilities. Show only what a scan really returns.
- Work only on your own devices and on approved targets.
- Call results "potential vulnerabilities" until they are verified.

## 14. Final checklist

**Before each handover**

- [ ] My work matches the shared contract.
- [ ] I tested success and failure cases.
- [ ] No password, key or token is in Git or a screenshot.
- [ ] My `README.md` status is correct.
- [ ] My report notes and screenshots are up to date.
- [ ] The receiver confirmed the handover.

**Before submission**

- [ ] My tests are complete and actual results are recorded.
- [ ] I took part in the full application test.
- [ ] I can explain the whole system, not only my module.
- [ ] My report sections are finished.
- [ ] I signed the declaration.
