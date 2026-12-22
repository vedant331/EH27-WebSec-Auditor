# EH27 – Intelligent Web Application Vulnerability Assessment and Security Auditing System

## 1. Project Overview

EH27 is a web-based security auditing application designed to assess the security of authorised web applications.

The system allows users to submit an authorised website URL, perform security scans using OWASP ZAP, review potential vulnerabilities, understand their risks and recommendations, and generate a PDF security audit report.

The project integrates a React frontend, Python FastAPI backend, OWASP ZAP scanning engine and PostgreSQL database.

## 2. Project Objectives

- Develop a user-friendly web interface for submitting website URLs.
- Integrate OWASP ZAP with the FastAPI backend.
- Perform security assessments on authorised practice websites.
- Identify and display potential web application vulnerabilities.
- Store scan details and findings in PostgreSQL.
- Provide explanations and recommended corrective actions.
- Generate downloadable PDF security audit reports.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| UI Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Security Scanner | OWASP ZAP |
| HTTP Client | Requests / HTTPX |
| Database | PostgreSQL |
| Database Integration | SQLAlchemy, Psycopg |
| PDF Generation | ReportLab |
| Version Control | Git and GitHub |

## 4. System Architecture

The application follows this workflow:

1. User logs into the application.
2. User enters an authorised website URL.
3. Frontend sends the scan request to the FastAPI backend.
4. Backend coordinates the security scan through OWASP ZAP.
5. Scan findings are processed and stored in PostgreSQL.
6. Findings are displayed on the dashboard.
7. User generates and downloads the PDF security audit report.

### Architecture Flow

Frontend (React + Tailwind CSS)  
↓  
Backend (Python + FastAPI)  
↓  
OWASP ZAP Integration and Result Processing  
↓  
PostgreSQL Database  
↓  
Findings Dashboard and PDF Report

## 5. Project Folder Structure

```text
EH27-WebSec-Auditor/
│
├── frontend/
│   └── README.md
│
├── backend/
│   └── README.md
│
├── security-scanner/
│   └── README.md
│
├── database/
│   └── README.md
│
├── docs/
│   ├── API_CONTRACT.md
│   ├── DATABASE_SCHEMA.md
│   └── INTEGRATION_GUIDE.md
│
├── README.md
└── .gitignore
```

## 6. Team Responsibilities

The project is divided into four major development areas.

| Module | Responsibility |
|---|---|
| Frontend | React interface, dashboard, scan form and findings display |
| Backend | FastAPI development, APIs and integration of modules |
| Security Scanning | OWASP ZAP configuration, scanning and result collection |
| Database and Reporting | PostgreSQL, scan records, findings storage and PDF generation |

All members will participate in understanding the complete system, integration, testing and final demonstration.

## 7. Development Sprints

| Sprint | Description |
|---|---|
| Sprint 0 | Project understanding and planning |
| Sprint 1 | Learning and preparing development tools |
| Sprint 2 | Frontend development |
| Sprint 3 | Backend and database development |
| Sprint 4 | Security scanning integration |
| Sprint 5 | System integration and PDF reporting |
| Sprint 6 | Testing, documentation and final submission |

## 8. Integration Guidelines

To ensure that all modules work together:

- API endpoints and JSON request/response formats must be agreed upon before implementation.
- Database table names and column names must remain consistent.
- Frontend must communicate with the backend through APIs.
- Security scanner results must follow an agreed data format.
- Changes affecting other modules must be communicated to the team.
- Integration should be performed regularly instead of waiting until the end.

## 9. GitHub Collaboration Guidelines

- Each member should work on their assigned Git branch.
- Use meaningful commit messages.
- Push completed changes to GitHub regularly.
- Use Pull Requests to merge changes into the main branch.
- Review code before merging.
- Do not commit passwords, API keys, database credentials or `.env` files.
- Keep the main branch stable and functional.

## 10. Security and Testing Scope

All security testing must be performed only on websites and practice environments explicitly provided or authorised by recognised hacking platforms.

- No unauthorised website scanning.
- Active security checks must only be performed where explicitly permitted.
- Findings must be based on actual scanner output.
- Sensitive credentials and tokens must not be included in reports or screenshots.

## 11. Expected Outcome

The final application will provide a complete workflow for authorised web application security assessment, from submitting a target URL to reviewing potential vulnerabilities and generating a security audit report.

## 12. References

- OWASP ZAP: https://www.zaproxy.org/
- OWASP ZAP Getting Started: https://www.zaproxy.org/getting-started/
- FastAPI: https://fastapi.tiangolo.com/
- React: https://react.dev/
- PostgreSQL: https://www.postgresql.org/
- Tailwind CSS: https://tailwindcss.com/
