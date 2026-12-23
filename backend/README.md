# Backend Module

Part of **EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications**.
**Owner:** Member 2 – Backend Developer  |  **Branch:** `backend`

> **Current status: planned.** This folder holds documentation only, as of 23 December 2026. The setup below is a plan, not proof that code exists.

> **Authorised testing only.** Scan only targets on the approved target list. Never scan public websites, college websites, personal accounts or systems owned by others. The college requires test websites provided by hacking platforms. Whether a practice lab running on a member's own computer (for example `http://localhost:3000`) meets this rule is still **to be confirmed with the faculty in-charge**.

## 1. Purpose

The backend is the coordinator of the application. It receives every request from the frontend, checks it and calls the other modules.

## 2. What it does in the application

- Checks the login
- Refuses any target that is not approved
- Creates the scan record and tracks its status
- Calls the scanning module
- Saves and returns findings
- Returns the PDF report

## 3. Technology used

| Technology | Use |
|---|---|
| Python | Programming language |
| FastAPI | API endpoints and input checking |
| Requests / HTTPX | HTTP calls from Python, where needed |
| SQLAlchemy + Psycopg | Used through the database module |

## 4. Required dependencies

- Python 3
- `fastapi[standard]`, which includes the development server
- The packages needed by the database and security-scanner modules, because the backend imports both

Write the installed version of each item here after installation:

| Software | Version | Date checked |
|---|---|---|
| | | |

## 5. Planned setup

1. Clone the repository and open its folder.

   ```bash
   cd EH27-WebSec-Auditor
   ```

2. Create one virtual environment at the repository root (decision D-11).

   ```bash
   python -m venv .venv
   ```

3. Activate it.

   | System | Command |
   |---|---|
   | Windows PowerShell | `.venv\Scripts\Activate.ps1` |
   | Windows Command Prompt | `.venv\Scripts\activate.bat` |
   | macOS or Linux | `source .venv/bin/activate` |

4. Install FastAPI.

   ```bash
   pip install "fastapi[standard]"
   ```

5. Create a local `.env` file for the settings in the shared contract. Check that Git ignores it before you add any value:

   ```bash
   git check-ignore -v .env
   ```

   If this prints nothing, `.env` is **not** ignored. Fix `.gitignore` first.

## 6. How to run

These commands will work only after Member 2 adds the application file. The path `backend/app/main.py` is **Proposed – Team Approval Required**.

```bash
fastapi dev backend/app/main.py
```

| Address | Expected page |
|---|---|
| `http://localhost:8000` | API |
| `http://localhost:8000/docs` | Automatic API test page |

## 7. Inputs and outputs

| Input | Comes from | Output |
|---|---|---|
| Login details | Frontend | Token or `NOT_AUTHENTICATED` error |
| `target_url` | Frontend | Scan object with `scan_id` |
| Scanner output | Security scanner | Saved findings and final status |
| `scan_id` | Frontend | Status, findings or PDF |

Exact field names, types and JSON structures are in Section 5 of `RESPONSIBILITIES.md`. That contract is **Proposed – Team Approval Required** until version 1.0 is agreed.

## 8. Connection with other modules

| Module | Connection |
|---|---|
| Frontend | Receives HTTP requests and returns JSON or a PDF |
| Security scanner | Calls `run_scan` and receives structured results |
| Database & Reporting | Calls the storage functions and `generate_report` |
| OWASP ZAP | Only through the scanning module |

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

### Data flow

Target URL → backend check → scan record → scanner → structured findings → PostgreSQL → findings page → PDF from stored data

## 9. Development status

Member 2 updates this table. Use `Planned`, `In progress`, `Ready for review` or `Completed`. Write `Completed` only after the completion criteria in `RESPONSIBILITIES.md` are met.

| Phase | Work | Sprint | Status | Date updated |
|---|---|---|---|---|
| BE-1 | Project foundation and contract draft | 0 | Planned |  |
| BE-2 | FastAPI setup and contract approval | 1 | Planned |  |
| BE-3 | Page data agreement and endpoint preparation | 2 | Planned |  |
| BE-4 | API, login and target check | 3 | Planned |  |
| BE-5 | Frontend and database connection | 3 | Planned |  |
| BE-6 | Scanner interface review | 4 | Planned |  |
| BE-7 | Scanner and report integration | 5 | Planned |  |
| BE-8 | API testing and documentation | 6 | Planned |  |

