# Member 3 – Security Scanner Developer: Responsibilities

**Project:** EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications  
**Repository folder:** `security-scanner/`  |  **Branch:** `security-scanner`  |  **Name and roll number:** ____________________

> **Status: planned work.** This is a work instruction, not a record of completed work. Written on 23 December 2026, during Sprint 0. Items marked **Proposed – Team Approval Required** are suggestions until all four members agree.

> **Authorised testing only.** Scan only targets on the approved target list. Never scan public websites, college websites, personal accounts or systems owned by others. The college requires test websites provided by hacking platforms. Whether a practice lab running on a member's own computer (for example `http://localhost:3000`) meets this rule is still **to be confirmed with the faculty in-charge**.

## Quick answers

| Question | Answer |
|---|---|
| What do I own? | OWASP ZAP installation, setup and configuration, and the other areas in Section 1 |
| When do I start? | SC-1, Sprint 0 |
| What must I follow? | The shared technical contract in Section 5 |
| When do I work with others again? | Sprint 5 for backend integration, Sprint 6 for finding verification |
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

- OWASP ZAP installation, setup and configuration
- Scanning operations and the security header check
- Processing and extracting scan results
- Returning structured findings to the backend

**You do not own:**

- API endpoints and target approval in the application (Member 2)
- Saving findings (Member 4)
- Displaying findings (Member 1)

You may help another member, but the owner decides and reviews changes in their area. Changes that affect communication between modules need approval from all four members.

## 2. Starting point and team sequence

Your **integration code** starts fourth in the sequence. Your preparation starts earlier: you research ZAP in Sprint 0 and **lead Sprint 1**, because the team needs a working ZAP and approved targets before any scan.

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
| SC-1 | ZAP research | 0 | 22–24 Dec | See phase |
| SC-2 | ZAP setup and authorised targets | 1 | 25–30 Dec | H-03 |
| SC-3 | Sample findings and output format | 2 | 31 Dec–6 Jan | H-05 |
| SC-4 | Trial ZAP script | 3 | 7–13 Jan | H-10 |
| SC-5 | Scanning module development | 4 | 14–20 Jan | H-11 |
| SC-6 | Backend integration | 5 | 21–25 Jan | H-14 |
| SC-7 | Finding verification | 6 | 26–31 Jan | H-15 |

Complete each phase in order. Independent preparation for the next phase is allowed when your current phase is finished.

## 4. My phases in detail

### SC-1 · Sprint 0 – Understanding and Planning (22–24 Dec)

- **Phase name:** ZAP research
- **Who starts:** Member 3, at the same time as the contract draft.
- **Work to be completed:**
  - Write a short summary of what ZAP does and what the team must build around it.
  - List what a ZAP alert contains and compare it with the finding fields.
- **Technical requirements:** ZAP is a tool that the team uses. The team is not building its own version of ZAP.
- **Dependencies:** Member 2: contract draft (H-01).
- **Expected output:**
  - ZAP summary for the team
  - Comments on the finding structure
- **Completion criteria:** All members can explain what ZAP does in the project.
- **Handover to:** All members, at checkpoint J1
- **Where to stop:** Stop when the summary is shared. Do not scan anything.

### SC-2 · Sprint 1 – Learn and Prepare Tools (25–30 Dec)

- **Phase name:** ZAP setup and authorised targets
- **Who starts:** Member 3 leads this sprint.
- **Work to be completed:**
  - Help every member install and open ZAP.
  - Read the rules of each practice platform and prepare the approved target list.
  - Ask the faculty in-charge about local practice labs (D-15).
  - Guide one manual ZAP scan of an approved target.
- **Technical requirements:**
  - ZAP needs Java 17 or later on Windows and Linux.
  - Record the exact URL, rules page, permission for automated scanning and date accessed.
  - If the rules do not mention scanners, treat scanning as not permitted.
- **Dependencies:** Faculty answer to D-15.
- **Expected output:**
  - Working ZAP installations
  - Approved target list with proof
  - One recorded manual scan
- **Completion criteria:**
  - Automated scanning is permitted on every listed target.
  - All members can explain the three checks.
- **Handover to:** Members 2 and 4 (H-03)
- **Where to stop:** Stop after one manual scan is recorded. Do not write integration code yet.

### SC-3 · Sprint 2 – Frontend Development (31 Dec–6 Jan)

- **Phase name:** Sample findings and output format
- **Who starts:** Member 1 leads the sprint. Member 3 supplies data.
- **Work to be completed:**
  - Convert results from the manual scan into sample findings.
  - Finalise the scanner output structure with Members 2 and 4.
  - Draft the list of security headers and their risk levels (D-08).
- **Technical requirements:**
  - Use the finding fields exactly as written in Section 5.
  - Remove anything private from the samples.
  - Mark them as sample data.
- **Dependencies:** Member 2: contract v1.0 (H-04).
- **Expected output:**
  - Sample findings by 2 January
  - Approved scanner output by 6 January
- **Completion criteria:**
  - Every sample is marked as sample data and has all four required fields.
  - All members approved the output structure at J3.
- **Handover to:** Member 1 (H-05)
- **Where to stop:** Stop when samples and output are approved.

### SC-4 · Sprint 3 – Backend and Database (7–13 Jan)

- **Phase name:** Trial ZAP script
- **Who starts:** Members 2 and 4 lead the sprint. Member 3 works independently.
- **Work to be completed:**
  - Write a small Python script that starts a ZAP scan on an approved target and reads its results.
  - Learn how to follow progress and detect a failure.
- **Technical requirements:**
  - Call the ZAP API with Requests or HTTPX.
  - Read `ZAP_BASE_URL` and `ZAP_API_KEY` from settings, not from code.
- **Dependencies:** Approved target list from SC-2.
- **Expected output:**
  - Working trial script
  - Notes on ZAP progress and errors
- **Completion criteria:**
  - The script starts a scan, waits for it and reads the results.
  - It gives a clear error when ZAP is closed.
- **Handover to:** Kept by Member 3 for SC-5. Members 1, 2 and 4 hand over the connected application (H-10).
- **Where to stop:** Stop when the trial works. Do not connect it to the backend yet.

### SC-5 · Sprint 4 – Scanning Engine (14–20 Jan)

- **Phase name:** Scanning module development
- **Who starts:** Member 3 leads. Starts 14 January, after H-10.
- **Work to be completed:**
  - Build the security header check with HTTPX.
  - Configure ZAP for SQL injection and XSS only.
  - Collect all results in one format.
  - Add the risk level, description and recommendation.
  - Handle failures.
- **Technical requirements:**
  - Provide `run_scan` with input `target_url` and the agreed output.
  - Turn off all active scan rules, then turn on only the approved ones.
  - Keep the scan inside the exact target address.
  - Leave out alerts that are not part of the three checks.
- **Dependencies:**
  - Members 1, 2 and 4: connected application (H-10).
  - Member 4: confirms that findings fit the tables.
- **Expected output:** Tested scanning module
- **Completion criteria:**
  - All three checks run on at least one approved target.
  - Every finding has all four required fields.
  - A failed scan gives a clear error and does not crash.
- **Handover to:** Member 2 (H-11)
- **Where to stop:** Stop when the module passes its own tests. Do not write to PostgreSQL or create API endpoints.

### SC-6 · Sprint 5 – Integration and Reporting (21–25 Jan)

- **Phase name:** Backend integration
- **Who starts:** Member 2 leads integration. Member 3 joins from 21 January.
- **Work to be completed:**
  - Help Member 2 call `run_scan` from the backend.
  - Compare the application findings with the results in ZAP.
  - Fix missing or incorrect results.
- **Technical requirements:** The output structure must not change without team approval.
- **Dependencies:** Member 2: integration branch ready for testing.
- **Expected output:** Scanner working inside the application
- **Completion criteria:**
  - No relevant finding is lost between ZAP and the page.
  - A stopped ZAP produces a `failed` scan.
- **Handover to:** Member 4, for testing (H-14, jointly with Members 1 and 2)
- **Where to stop:** Stop at checkpoint J6 on 25 January. Do not add new checks.

### SC-7 · Sprint 6 – Testing and Final Submission (26–31 Jan)

- **Phase name:** Finding verification
- **Who starts:** Member 4 coordinates. Member 3 verifies.
- **Work to be completed:**
  - Verify findings in the authorised lab.
  - Mark each one as confirmed or false positive in the test record.
  - Test failed scans with Member 4.
  - Rehearse the demonstration.
- **Technical requirements:** A false positive is a warning about a problem that does not exist. Record the reason for each decision.
- **Dependencies:** Member 4: test record.
- **Expected output:**
  - Verified findings
  - Notes on false positives and failed scans
- **Completion criteria:** Every finding used in the demonstration has been verified.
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

### The three checks

| Check | Method | Type |
|---|---|---|
| Missing security headers | Own Python code with HTTPX | Reads one normal response |
| SQL injection | OWASP ZAP | Active test. Approved vulnerable lab only |
| Cross-site scripting (XSS) | OWASP ZAP | Active test. Approved vulnerable lab only |

### Header check steps

1. Visit the authorised testing website.
2. Read its HTTP response headers.
3. Check whether the important security headers are present.
4. Identify the missing headers.
5. Explain why they matter.
6. Recommend how to configure them.

### Changing a ZAP alert into our finding

| ZAP alert field | Our field | Rule |
|---|---|---|
| Alert name | `vulnerability_name` | Copy the name |
| Risk | `risk_level` | Same four words: `High`, `Medium`, `Low`, `Informational` |
| Description | `description` | Shorten or simplify where needed |
| Solution | `recommendation` | Shorten or simplify where needed |

ZAP does not provide the findings of our own header check. You write their `description` and `recommendation`, and the team approves each `risk_level` (D-08).

### ZAP rules to allow

ZAP also reports other alert types while it crawls. Keep only results from the approved rules. This list is **Proposed – Team Approval Required**.

| ZAP rule ID | Rule |
|---|---|
| 40018 | SQL Injection |
| 40012 | Cross Site Scripting (Reflected) |
| 40014 | Cross Site Scripting (Persistent) |
| 40016 and 40017 | Helper rules (Prime and Spider) needed by the persistent XSS rule |

### Duplicate findings

ZAP can report the same issue on several pages. The draft contract has no page address, so repeated findings would look identical. Until decision D-04 is made, return one finding for each `vulnerability_name`.

### Approved target record

| Item | Entry |
|---|---|
| Platform and owner | |
| Exact URL, including port | |
| Rules page and date accessed | |
| Automated scanning permitted? | |
| Active testing permitted? | |
| Faculty confirmation, if it is a local lab | |
| Checked by a second member | |

## 7. Dependencies and joint work

### My work by type

| Type | My work |
|---|---|
| Independent | ZAP research, installation, trial script, header list |
| Depends on another member | Output format needs H-04. Integration needs H-10 and the backend |
| Team approval | Approved target list, scanner output, header risk levels, ZAP rules |
| Joint integration | J5, J6 and all of Sprint 6 |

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
| H-03 | Member 3 | Members 2 and 4 | Approved target list with proof of permission | 30 Dec | Exact URL, rules page and permission for scanning are recorded |
| H-05 | Member 3 | Member 1 | Sample findings in the contract format | 2 Jan | Every sample has the agreed finding fields |
| H-11 | Member 3 | Member 2 | Tested scanning module | 20 Jan | All three checks run on an approved target, and failures are handled |
| H-14 | Members 1, 2 and 3 | Member 4 | Complete application, frozen for testing | 25 Jan | Findings match on the page, in the database and in the PDF |
| H-15 | All members | Faculty submission | Tested application, report and demonstration | 30 Jan | Declaration is signed and all checks in Sprint 6 are complete |

### Handovers I receive

| ID | From | To | What is handed over | By | Receiver accepts when |
|---|---|---|---|---|---|
| H-01 | Member 2 | All members | API contract draft v0.1 | 24 Dec | Every member has read it and listed questions |
| H-04 | Member 2 | Members 1, 3 and 4 | Approved API contract v1.0 | 30 Dec | Decisions D-01 to D-04 are closed |
| H-06 | Member 4 | Members 2 and 3 | Approved database schema | 6 Jan | Columns match the API contract and scanner output |
| H-10 | Members 1, 2 and 4 | Member 3 | Connected application using sample findings | 13 Jan | Sample findings travel from PostgreSQL to the page |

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
| Sprint 0 – Understanding and Planning | 22–24 Dec | All members | SC-1 | ZAP summary | An approved plan and a shared repository |
| Sprint 1 – Learn and Prepare Tools | 25–30 Dec | Member 3 | SC-2 | Working ZAP, approved target list and one manual scan | Working tools, an approved contract and an approved target list |
| Sprint 2 – Frontend Development | 31 Dec–6 Jan | Member 1 | SC-3 | Sample findings and approved output structure | A clickable interface that is ready to connect |
| Sprint 3 – Backend and Database | 7–13 Jan | Members 2 and 4 | SC-4 | Trial ZAP script | Login, stored data and pages that use real API responses |
| Sprint 4 – Scanning Engine | 14–20 Jan | Member 3 | SC-5 | Tested scanning module | Three working checks that return structured findings |
| Sprint 5 – Integration and Reporting | 21–25 Jan | Members 2 and 4 | SC-6 | Results compared with ZAP | One real scan from login to PDF |
| Sprint 6 – Testing and Final Submission | 26–31 Jan | Member 4 coordinates | SC-7 | Verified findings and false-positive notes | A tested, documented and demonstrated application |

Only the submission deadline of 31 January 2027 is set by the college. The sprint dates are the team's plan from the roadmap.

## 11. Final testing

Test these items in Sprint 6. Write the actual result only after you perform the test.

| Test | Actual result | Pass or fail |
|---|---|---|
| Header results match a manual check in the browser |  |  |
| Each check runs alone and together |  |  |
| Output matches the shared structure exactly |  |  |
| ZAP closed before the scan returns `failed` |  |  |
| Target not running returns `failed` |  |  |
| No request goes to an address outside the target |  |  |
| Findings match the ZAP window |  |  |
| Each demonstrated finding is confirmed or marked as a false positive |  |  |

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
| I lead or coordinate | 2, 3, 4, 5, 6 and 9 (with Member 2) |
| I take part (joint, all four members) | 1, 2, 3, 4, 5, 6, 9 and 12 |
| I review and help test | 7, 8, 10 and 11 |

### What I must document

**Screenshots:**

- ZAP installed, with its version
- Rules page and approved target
- Crawl settings and discovered pages
- Alerts list and one selected alert
- Only the permitted active rules turned on
- Scan progress and actual results

**Methodology and execution steps:**

- ZAP version, installation and settings
- How the target was approved
- Scope, crawl and scan settings
- How alerts became structured findings

**Observations and results:**

- Pages and alerts actually shown by ZAP
- Risk level and evidence for each alert
- Confirmed findings, false positives and failed scans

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
