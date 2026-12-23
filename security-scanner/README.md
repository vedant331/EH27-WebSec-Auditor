# Security Scanner Module

Part of **EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications**.
**Owner:** Member 3 – Security Scanner Developer  |  **Branch:** `security-scanner`

> **Current status: planned.** This folder holds documentation only, as of 23 December 2026. The setup below is a plan, not proof that code exists.

> **Authorised testing only.** Scan only targets on the approved target list. Never scan public websites, college websites, personal accounts or systems owned by others. The college requires test websites provided by hacking platforms. Whether a practice lab running on a member's own computer (for example `http://localhost:3000`) meets this rule is still **to be confirmed with the faculty in-charge**.

## 1. Purpose

The security scanner checks an authorised practice website and returns possible weaknesses in a clear, structured form.

## 2. What it does in the application

- Checks for missing security headers
- Uses ZAP to test for SQL injection and XSS
- Keeps only the results that belong to the three checks
- Adds a risk level, description and recommendation
- Reports failures clearly

## 3. Technology used

| Technology | Use |
|---|---|
| Python | Scanning module |
| OWASP ZAP | SQL injection and XSS checks |
| Requests / HTTPX | ZAP API calls and the header check |

## 4. Required dependencies

- OWASP ZAP
- Java 17 or later on Windows and Linux. The macOS installer includes Java
- Python packages `httpx` and `requests`
- An approved practice website

Write the installed version of each item here after installation:

| Software | Version | Date checked |
|---|---|---|
| | | |

## 5. Planned setup

1. Download ZAP from its official page and install it: <https://www.zaproxy.org/download/>

2. Open ZAP once. Find the version in **Help > About ZAP** and record it.

3. In ZAP, open the API options. Keep the API key turned on and copy the key into your local `.env` file as `ZAP_API_KEY`. Never commit this file.

4. Activate the shared virtual environment described in `backend/README.md`, then install the Python packages.

   ```bash
   pip install httpx requests
   ```

5. Start the practice website only after it is on the approved target list.

## 6. How to run

**ZAP can be used now.** Open it normally, or start it without its window.

| System | Command, run inside the ZAP installation folder |
|---|---|
| Windows PowerShell | `.\zap.bat -daemon -port 8080` |
| macOS or Linux | `./zap.sh -daemon -port 8080` |

**The scanning module does not exist yet.** After Sprint 4, the backend will start it by calling `run_scan`. The user does not start it directly. The planned Python package name is `scanner`, inside this folder: **Proposed – Team Approval Required** (D-11).

> Do not use ZAP's **Automated Scan** button for this project's setup. It crawls the site and then runs an active scan.

## 7. Inputs and outputs

| Input | Comes from | Output |
|---|---|---|
| `target_url` | Backend | Scanner output with `status`, `findings` and `error` |
| HTTP response headers | Practice website | Missing-header findings |
| ZAP alerts | OWASP ZAP | SQL injection and XSS findings |

Exact field names, types and JSON structures are in Section 5 of `RESPONSIBILITIES.md`. That contract is **Proposed – Team Approval Required** until version 1.0 is agreed.

## 8. Connection with other modules

| Module | Connection |
|---|---|
| Backend | Receives `target_url` and returns structured results |
| OWASP ZAP | Controlled through its API on the local computer |
| Practice website | Only approved targets |
| Database | No direct connection. The backend saves the findings |
| Frontend | No direct connection |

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

Member 3 updates this table. Use `Planned`, `In progress`, `Ready for review` or `Completed`. Write `Completed` only after the completion criteria in `RESPONSIBILITIES.md` are met.

| Phase | Work | Sprint | Status | Date updated |
|---|---|---|---|---|
| SC-1 | ZAP research | 0 | Planned |  |
| SC-2 | ZAP setup and authorised targets | 1 | Planned |  |
| SC-3 | Sample findings and output format | 2 | Planned |  |
| SC-4 | Trial ZAP script | 3 | Planned |  |
| SC-5 | Scanning module development | 4 | Planned |  |
| SC-6 | Backend integration | 5 | Planned |  |
| SC-7 | Finding verification | 6 | Planned |  |

