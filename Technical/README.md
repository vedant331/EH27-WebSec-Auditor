# TechMember – Lead Developer

**Project:** Develop Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications

**Group:** EH27

## Role

TechMember is the only person responsible for coding and developing the complete application.

The other three team members handle research, UI/UX design, documentation, database planning and testing support. TechMember uses their work to build the application.

## How TechMember Works

- Works online, at any time that suits them.
- Shares progress in writing, so others can read and reply when they are free.
- Does not need to attend fixed meetings or work at the same time as others.
- Writes down questions clearly and tells the team if something is blocking the work.
- Completes the current phase before moving to the next one.
- All four team members should install OWASP ZAP and learn its basic interface and scanning workflow. TechMember is responsible for learning it in greater detail because the application will use it for security scanning.
- Understand how to configure ZAP, run scans on authorised targets, review alerts and interpret scan results. Active scanning must only be used when the target owner has explicitly permitted it.

## Phase 1: Understanding the Project Requirements

**Goal:** Know exactly what must be built.

- Read the college instructions and project documents.
- Understand what the user should be able to do: log in, enter an approved website, start a scan, see the findings and download a report.
- Go through the research shared by the team.
- Note what is included in the project and what is not.
- Ask the team about anything that is unclear.
- Install OWASP ZAP and explore its interface, basic scanning workflow, alerts and reports.
- Understand the difference between passive scanning and active scanning, and the permissions required before active scanning.

**Move on when:** TechMember can explain the project in simple words, has no important questions left and understands the basic OWASP ZAP workflow.

## Phase 2: Planning the Development Work

**Goal:** Decide what to build and in which order.

- Review the page designs and database plan prepared by the team.
- Check that these plans cover everything the application needs.
- Divide the work into small tasks.
- Decide the order of the tasks.
- Share the plan with the team and consider their feedback.
- Plan how OWASP ZAP will be connected to the backend and how its scan results will be processed by the application.
- Check how the five selected vulnerability checks will be handled: Missing Security Headers, SQL Injection, Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF) and Directory Listing. Do not assume ZAP will detect every check in every situation.

**Move on when:** The plan is clear and the needed designs and database plan are ready.

## Phase 3: Developing the Application

**Goal:** Build each part of the application.

- Build the pages by following the agreed design.
- Build the part that receives and handles user requests.
- Build the part that saves and finds information.
- Build the part that performs the agreed security checks.
- Build the part that creates the audit report.
- Make sure that only approved websites can be scanned.
- Configure and integrate OWASP ZAP with the backend to run scans on approved targets.
- Process the alerts returned by ZAP and connect relevant findings to the application's risk levels, explanations and recommended fixes.
- Check each part before starting the next one.
- Share a short update after completing each part.

**Move on when:** Every part is built and works correctly by itself.

## Phase 4: Connecting the Different Parts

**Goal:** Make all the parts work together as one application.

- Connect the parts one at a time.
- Check that information moves correctly from one part to another.
- Make sure that the findings on the page match the saved findings and the report.
- Try the full process, from logging in to downloading the report.
- Check that the OWASP ZAP scan starts correctly and that its relevant alerts are received and displayed by the application.
- Tell the team when the application is ready for testing.

**Move on when:** A user can complete the full process without help.

## Phase 5: Reviewing and Fixing Issues

**Goal:** Make the application correct and reliable.

- Review the complete application carefully.
- Read the problems reported by the team during testing.
- Fix the most serious problems first.
- Check each fix, then ask the team to test it again.
- Keep a simple record of each problem and how it was fixed.
- Avoid adding new features in this phase.
- Check that ZAP scan results are handled correctly and that the application does not present unverified alerts as confirmed vulnerabilities.

**Move on when:** No known problem stops the user from scanning, viewing findings or downloading the report.

## Phase 6: Completing and Preparing the Final Application

**Goal:** Make the application ready for submission and demonstration.

- Check the complete application one last time.
- Confirm that it meets the agreed requirements.
- Remove unfinished or unnecessary items.
- Make sure that no passwords or private details are visible.
- Give the team the information they need for the documentation.
- Explain in simple words how the application works, so every member can present it.
- Share the final version with the team.

**This phase is complete when:** The final application works, the team has reviewed it and it is ready to submit.

## Rules to Follow

- Stay within the agreed project scope.
- Test only websites that the team has permission to test.
- Never show sample results as real results.
- Mark work as complete only when it is actually finished.

