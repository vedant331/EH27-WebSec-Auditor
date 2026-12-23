# Database & Reporting Module

Part of **EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications**.
**Owner:** Member 4 – Database & Reporting Developer  |  **Branch:** `database-reporting`

> **Current status: planned.** This folder holds documentation only, as of 23 December 2026. The setup below is a plan, not proof that code exists.

> **Authorised testing only.** Scan only targets on the approved target list. Never scan public websites, college websites, personal accounts or systems owned by others. The college requires test websites provided by hacking platforms. Whether a practice lab running on a member's own computer (for example `http://localhost:3000`) meets this rule is still **to be confirmed with the faculty in-charge**.

## 1. Purpose

This module stores users, scans and findings, and creates the PDF security audit report from stored data.

## 2. What it does in the application

- Stores login accounts with hashed passwords
- Stores each scan and its status
- Stores the findings of each scan
- Provides scan history
- Creates the PDF report

## 3. Technology used

| Technology | Use |
|---|---|
| PostgreSQL | Database |
| SQLAlchemy | Lets Python work with tables |
| Psycopg | Connects Python to PostgreSQL |
| ReportLab | Creates the PDF |

## 4. Required dependencies

- PostgreSQL
- Python packages `sqlalchemy`, `psycopg[binary]` and `reportlab`

Write the installed version of each item here after installation:

| Software | Version | Date checked |
|---|---|---|
| | | |

## 5. Planned setup

1. Install PostgreSQL from its official site: <https://www.postgresql.org/download/>

2. Create a local database and a separate user. The names below are **Proposed – Team Approval Required**. Each command asks for a password, so nothing secret is typed into the command.

   ```bash
   createuser -U postgres --pwprompt eh27_user
   createdb -U postgres -O eh27_user eh27_auditor
   ```

   On Windows, run these from the `bin` folder of your PostgreSQL installation, or create both in pgAdmin.

3. Activate the shared virtual environment described in `backend/README.md`, then install the Python packages.

   ```bash
   pip install sqlalchemy "psycopg[binary]" reportlab
   ```

4. Add `DATABASE_URL` to your local `.env` file. Use the format in the shared contract. The address must begin with `postgresql+psycopg://`, so that SQLAlchemy uses Psycopg 3.

## 6. How to run

PostgreSQL normally runs in the background after installation. Check the connection:

```bash
psql -U eh27_user -h localhost -d eh27_auditor
```

Type `\q` to leave.

**The Python part does not exist yet.** After Sprint 3, the backend will use this module by calling its functions. It is not a separate server. The planned Python package name is `db`, inside this folder: **Proposed – Team Approval Required** (D-11).

## 7. Inputs and outputs

| Input | Comes from | Output |
|---|---|---|
| `target_url` | Backend | New scan with `pending` status |
| `scan_id` and `status` | Backend | Updated scan |
| `scan_id` and `findings` | Backend | Saved findings |
| `scan_id` | Backend | Scan, findings or PDF |

Exact field names, types and JSON structures are in Section 5 of `RESPONSIBILITIES.md`. That contract is **Proposed – Team Approval Required** until version 1.0 is agreed.

## 8. Connection with other modules

| Module | Connection |
|---|---|
| Backend | The only module that calls this one |
| Frontend | No direct connection |
| Security scanner | No direct connection. Findings arrive through the backend |
| OWASP ZAP | No connection |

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

Member 4 updates this table. Use `Planned`, `In progress`, `Ready for review` or `Completed`. Write `Completed` only after the completion criteria in `RESPONSIBILITIES.md` are met.

| Phase | Work | Sprint | Status | Date updated |
|---|---|---|---|---|
| DB-1 | Shared record and data review | 0 | Planned |  |
| DB-2 | PostgreSQL installation | 1 | Planned |  |
| DB-3 | Schema design and approval | 2 | Planned |  |
| DB-4 | Models and storage functions | 3 | Planned |  |
| DB-5 | Finding fit and PDF draft | 4 | Planned |  |
| DB-6 | Scan history and report generation | 5 | Planned |  |
| DB-7 | Testing coordination | 6 | Planned |  |

