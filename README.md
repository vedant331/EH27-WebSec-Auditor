# EH27 -- Intelligent Web Application Vulnerability Assessment and Security Auditing System

## 1. Project Overview

EH27 is a web-based security auditing application designed to assess the
security of authorised web applications.

The system allows users to submit an authorised website URL, perform
security scans using OWASP ZAP, review potential vulnerabilities,
understand their risks and recommendations, and generate a PDF security
audit report.

The project uses a React frontend, Python FastAPI backend, OWASP ZAP
scanning tool and PostgreSQL database. The team has four members with
separate responsibilities. TechMember is the only member responsible for
coding and developing the application. The other three members support
development through UI/UX design, security research, database planning,
documentation and testing.

## 2. Project Objectives

-   Develop a user-friendly web interface for submitting website URLs.
-   Connect OWASP ZAP with the FastAPI backend.
-   Perform security assessments only on authorised practice websites.
-   Identify and display potential web application vulnerabilities.
-   Store scan details and findings in PostgreSQL.
-   Provide explanations and recommended corrective actions.
-   Generate downloadable PDF security audit reports.

## 3. Technology Stack

  Component              Technology
  ---------------------- ---------------------
  Frontend               React
  UI Styling             Tailwind CSS
  Backend                Python, FastAPI
  Security Scanner       OWASP ZAP
  HTTP Client            Requests / HTTPX
  Database               PostgreSQL
  Database Integration   SQLAlchemy, Psycopg
  PDF Generation         ReportLab
  Version Control        Git and GitHub

## 4. System Architecture

The application follows this workflow:

1.  User logs into the application.
2.  User enters an authorised website URL.
3.  Frontend sends the scan request to the FastAPI backend.
4.  Backend coordinates the security scan through OWASP ZAP.
5.  Scan findings are processed and stored in PostgreSQL.
6.  Findings are displayed on the dashboard.
7.  User generates and downloads the PDF security audit report.

### Architecture Flow

Frontend (React + Tailwind CSS)\
↓\
Backend (Python + FastAPI)\
↓\
OWASP ZAP Integration and Result Processing\
↓\
PostgreSQL Database\
↓\
Findings Dashboard and PDF Report

TechMember implements and connects these parts. The other members
provide the agreed designs, research, database and report plans,
documentation and testing feedback needed for development.

## 5. Project Folder Structure

``` text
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

The project work is divided among four members. Only TechMember is
responsible for coding and application development. The other members do
not code; they prepare the work and feedback that TechMember uses to
build and improve the application.

  -----------------------------------------------------------------------
  Member                              Responsibility
  ----------------------------------- -----------------------------------
  TechMember -- Lead Developer        Sole coder. Develops the frontend
                                      and backend, connects the database,
                                      configures and integrates OWASP
                                      ZAP, processes scan results and
                                      implements PDF report generation.

  UIUXMember -- UI/UX & Product       Researches design examples, plans
  Designer                            the application pages and
                                      navigation, prepares wireframes and
                                      final screen designs, and reviews
                                      the design with TechMember.

  SecurityResearchMember --           Studies the selected vulnerability
  Cybersecurity Researcher            checks, researches how they may be
                                      recognised, considers their risks
                                      and possible false positives, and
                                      prepares explanations and
                                      recommended fixes.

  DatabaseQAMember -- Database,       Plans the information to be stored
  Documentation & QA Lead             and the database structure, plans
                                      the PDF report content, prepares
                                      project documentation and diagrams,
                                      tests the application, reports
                                      issues and retests fixes.
  -----------------------------------------------------------------------

### OWASP ZAP Familiarisation

-   All four team members should install OWASP ZAP and learn its basic
    interface and scanning workflow.
-   Everyone should understand how to open ZAP, enter an authorised
    target, view alerts, understand risk levels and review scan reports.
-   Team members should understand the difference between passive
    scanning and active scanning.
-   Active scanning must only be performed when the target owner or
    practice platform explicitly permits it.
-   TechMember will learn ZAP in greater detail because they are
    responsible for its configuration and integration with the FastAPI
    backend.
-   The other three members use their basic understanding of ZAP to
    support security research, design decisions, documentation and
    testing. They are not responsible for coding or integrating ZAP.

### Selected Vulnerability Checks

The project will focus on these five checks:

1.  Missing Security Headers
2.  SQL Injection
3.  Cross-Site Scripting (XSS)
4.  Cross-Site Request Forgery (CSRF)
5.  Directory Listing

The team must not assume that OWASP ZAP will detect every selected check
in every situation. Findings should be reviewed and treated as potential
vulnerabilities until they are checked.

## 7. Development Sprints

  Sprint     Description
  ---------- ---------------------------------------------
  Sprint 0   Project understanding and planning
  Sprint 1   Learning and preparing development tools
  Sprint 2   Frontend development
  Sprint 3   Backend and database development
  Sprint 4   Security scanning integration
  Sprint 5   System integration and PDF reporting
  Sprint 6   Testing, documentation and final submission

These sprints describe the development work. TechMember carries out the
coding, while the other members provide designs, research, plans,
documentation and testing feedback at the relevant stages.

## 8. Integration Guidelines

To ensure that all parts work together:

-   API endpoints and JSON request/response formats must be agreed upon
    before implementation.
-   Database table names and column names must remain consistent.
-   Frontend must communicate with the backend through APIs.
-   Security scanner results must follow an agreed data format.
-   UIUXMember shares the agreed designs with TechMember.
-   SecurityResearchMember shares research, vulnerability explanations
    and recommended fixes with the team.
-   DatabaseQAMember shares the database plan, report plan and testing
    feedback with TechMember.
-   Changes affecting another member's work must be communicated
    clearly.
-   TechMember handles implementation and coding changes. Other members
    provide feedback within their assigned responsibilities.

## 9. GitHub Collaboration Guidelines

-   Each member should use their assigned Git branch where applicable to
    their work.
-   Use meaningful commit messages for changes made to the repository.
-   Push completed work to GitHub regularly.
-   Use Pull Requests when changes need to be reviewed and merged.
-   Review code before merging.
-   Do not commit passwords, API keys, database credentials or `.env`
    files.
-   Keep the main branch stable and functional.
-   Members who are not coding should share their assigned designs,
    research, plans and documentation in the agreed project location.

## 10. Security and Testing Scope

All security testing must be performed only on websites and practice
environments explicitly provided or authorised by recognised hacking
platforms.

-   No unauthorised website scanning.
-   Active security checks must only be performed where explicitly
    permitted.
-   Findings must be based on actual scanner output and reviewed before
    being treated as confirmed vulnerabilities.
-   Sensitive credentials and tokens must not be included in reports or
    screenshots.
-   DatabaseQAMember checks the application and reports issues;
    TechMember is responsible for making code fixes.
-   SecurityResearchMember supports the review of vulnerability findings
    and their explanations.

## 11. Expected Outcome

The final application will provide a complete workflow for authorised
web application security assessment, from submitting a target URL to
reviewing potential vulnerabilities and generating a security audit
report.

TechMember will develop and connect the application. UIUXMember will
provide the interface designs, SecurityResearchMember will provide
security research and recommendations, and DatabaseQAMember will provide
database and report plans, documentation and testing feedback.

## 12. References

-   OWASP ZAP: https://www.zaproxy.org/
-   OWASP ZAP Getting Started: https://www.zaproxy.org/getting-started/
-   FastAPI: https://fastapi.tiangolo.com/
-   React: https://react.dev/
-   PostgreSQL: https://www.postgresql.org/
-   Tailwind CSS: https://tailwindcss.com/

