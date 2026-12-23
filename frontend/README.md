# Frontend Module

Part of **EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications**.
**Owner:** Member 1 – Frontend Developer  |  **Branch:** `frontend`

> **Current status: planned.** This folder holds documentation only, as of 23 December 2026. The setup below is a plan, not proof that code exists.

> **Authorised testing only.** Scan only targets on the approved target list. Never scan public websites, college websites, personal accounts or systems owned by others. The college requires test websites provided by hacking platforms. Whether a practice lab running on a member's own computer (for example `http://localhost:3000`) meets this rule is still **to be confirmed with the faculty in-charge**.

## 1. Purpose

The frontend is the part of the application that the user sees and uses in a web browser.

## 2. What it does in the application

- Lets the user log in
- Accepts the authorised target URL
- Starts a scan and shows its status
- Displays findings, risk levels and recommendations
- Downloads the PDF report

## 3. Technology used

| Technology | Use |
|---|---|
| React | Pages and components |
| Tailwind CSS | Styling |
| A React setup tool | Needed to create and run a React project. Vite is suggested: **Proposed – Team Approval Required** (D-10) |

## 4. Required dependencies

- Node.js, which includes npm
- React
- Tailwind CSS
- A running backend from Sprint 3 onwards

Write the installed version of each item here after installation:

| Software | Version | Date checked |
|---|---|---|
| | | |

## 5. Planned setup

**Do not run these steps until decision D-10 is approved.** They assume Vite.

1. Commit and push the Markdown files in `frontend/` first, so they are safe in Git.

2. Open the frontend folder and create the project.

   ```bash
   cd frontend
   npm create vite@latest . -- --template react
   ```

3. The tool will say that the folder is not empty. Choose **Ignore files and continue**.

   > **Do not choose "Remove existing files and continue".** That option deletes the documents in this folder.

4. The template has its own `README.md` and may replace ours. Check, then restore our version:

   ```bash
   git status
   git restore README.md
   ```

5. Install the packages and Tailwind CSS.

   ```bash
   npm install
   npm install tailwindcss @tailwindcss/vite
   ```

6. Follow the official Tailwind CSS guide for Vite to add the plugin and the CSS import: <https://tailwindcss.com/docs/installation/using-vite>

## 6. How to run

This will work only after the setup above is complete.

```bash
cd frontend
npm run dev
```

Open the address shown in the terminal. It is normally `http://localhost:5173`. From Sprint 3, the backend must also be running at `http://localhost:8000`.

## 7. Inputs and outputs

| Input | Comes from | Output |
|---|---|---|
| Username and password | User | Login request |
| `target_url` | User | `POST /api/scans` request |
| Scan object | Backend | Status shown on the page |
| `findings` | Backend | Findings list |
| PDF file | Backend | Downloaded report |

Exact field names, types and JSON structures are in Section 5 of `RESPONSIBILITIES.md`. That contract is **Proposed – Team Approval Required** until version 1.0 is agreed.

## 8. Connection with other modules

| Module | Connection |
|---|---|
| Backend | All communication, through the API |
| Database | No direct connection |
| OWASP ZAP | No direct connection |
| Database & Reporting | The PDF is received through the backend |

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

Member 1 updates this table. Use `Planned`, `In progress`, `Ready for review` or `Completed`. Write `Completed` only after the completion criteria in `RESPONSIBILITIES.md` are met.

| Phase | Work | Sprint | Status | Date updated |
|---|---|---|---|---|
| FE-1 | UI/UX planning and team discussion | 0 | Planned |  |
| FE-2 | Visual design preparation and approval | 1 | Planned |  |
| FE-3 | Page development with sample data | 2 | Planned |  |
| FE-4 | API connection | 3 | Planned |  |
| FE-5 | Findings presentation | 4 | Planned |  |
| FE-6 | Real results and report download | 5 | Planned |  |
| FE-7 | Page testing and documentation | 6 | Planned |  |

