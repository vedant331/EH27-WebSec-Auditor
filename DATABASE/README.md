# DatabaseQAMember – Database, Documentation & QA Lead

**Project:** Develop Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications

**Group:** EH27

## Role

DatabaseQAMember plans what information the application should store, prepares the project documents and checks that the completed application works correctly. QA means quality assurance: checking that something works as it should.

This member supports TechMember with clear plans and feedback. DatabaseQAMember does not do any coding or application development.

## How DatabaseQAMember Works

- Works online, at any time that suits them.
- Shares plans, documents and progress in writing, so others can read and reply when they are free.
- Does not need to attend fixed meetings or work at the same time as others.
- Keeps project documents in one shared place, with clear names.
- Completes the current phase before moving to the next one.
- All four team members should install OWASP ZAP and learn its basic interface and scanning workflow, so everyone understands how scan results and alerts are produced. TechMember will learn the technical configuration and application integration in greater detail.
- DatabaseQAMember should understand how to open ZAP, view alerts, understand risk levels and review scan reports. Use only authorised practice websites and follow their testing permissions.

## Phase 1: Understanding the Project

**Goal:** Know what the application does and what the team must deliver.

- Read the college instructions and project documents.
- Understand the main features: log in, enter an approved website, start a scan, see the findings and download a report.
- List everything the college expects the team to submit.
- Note what is included in the project and what is not.
- Ask the team about anything that is unclear.
- Install OWASP ZAP and explore its basic interface.
- Understand the basic workflow of entering an authorised target, starting a scan and viewing the alerts.
- Learn the difference between passive scanning and active scanning. Active scanning must only be used when the target owner has explicitly permitted it.

**Move on when:** DatabaseQAMember can explain the project, has a complete list of what must be submitted and understands the basic OWASP ZAP scanning workflow.

## Phase 2: Database Planning

**Goal:** Decide what information the application needs to remember.

- List the information that must be stored and arrange it into clear groups:

| Group | Information to record |
|---|---|
| Users | Username and a protected form of the password |
| Scans | Website checked, date and current progress |
| Findings | Name of the weakness, risk level, explanation and recommended fix |

- Show how the groups are connected: one scan can have many findings, or none.
- Decide which information is always required.
- Check the plan against the page designs from UIUXMember and the research from SecurityResearchMember.
- Plan to store only the information that the application needs.
- Share the plan, make agreed changes and give the final version to TechMember.
- Explore the relevant OWASP ZAP alerts and compare them with the five vulnerability checks selected for the project: Missing Security Headers, SQL Injection, Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF) and Directory Listing. Do not assume that ZAP will detect every check in every situation.

**Move on when:** The team has approved the plan and TechMember has no open questions about it.

## Phase 3: Report Planning

**Goal:** Plan a clear security audit report that the application will create.

- Decide what the report should contain: website checked, scan date, summary, findings, risk levels and recommended fixes.
- Arrange the information in an order that is easy to follow.
- Place the most serious findings first.
- Plan what the report should say when no weakness is found, without claiming that the website is completely safe.
- Plan the appearance with UIUXMember, so the report matches the application.
- Prepare a sample layout and mark it clearly as an example.
- Share it with the team and give the approved version to TechMember.

**Move on when:** The team has approved the content, order and appearance of the report.

## Phase 4: Documentation

**Goal:** Explain the project clearly in writing.

- Collect information from all team members.
- Write simple explanations of the project's purpose, features and working.
- Prepare diagrams that show the user's steps and how information moves through the application.
- Prepare the structure of the practical study report required by the college.
- Keep a record of the steps followed, with pictures of each action.
- Describe planned work as planned and finished work as finished.
- Leave a clear space for results that are not available yet.
- Ask each member to check the part that describes their work.

**Move on when:** The main documents and diagrams are ready, except for information that depends on the completed application.

## Phase 5: Application Testing

**Goal:** Find out whether the application works correctly.

*This phase begins when TechMember shares a working version. Until then, DatabaseQAMember prepares a list of things to test.*

- Write the expected result before trying each feature.
- Try the full process, from logging in to downloading the report.
- Try mistakes too, such as wrong login details or an empty website address.
- Check that the application refuses a website that is not on the approved list, without scanning it.
- Check what happens when a scan fails or finds nothing.
- Check that the same findings appear on the page, in the saved records and in the report.
- Test scans only on the approved websites listed by SecurityResearchMember.
- Record the actual result of every test.
- Where permitted, compare the application's scan findings with the relevant OWASP ZAP alerts and available test evidence. Record differences clearly instead of assuming that either result is automatically correct.

**Move on when:** Every planned test has been tried and its actual result is recorded.

## Phase 6: Quality Review

**Goal:** Make sure that reported problems are fixed.

- Write one clear record for each problem:

| What to record | Meaning |
|---|---|
| Problem | What went wrong |
| Steps | How to make it happen again |
| Expected result | What should have happened |
| Actual result | What happened instead |
| Importance | High, Medium or Low |
| Status | Open, fixed or checked |

- Add a picture where it helps, with private details hidden.
- Share the problems with TechMember, with the most important ones first.
- Test each problem again after TechMember fixes it.
- Check that the fix has not caused a new problem.
- Mark a problem as checked only after testing it again.

**Move on when:** No important problem is open, and the team has agreed what to do about any small ones that remain.

## Phase 7: Final Documentation and Verification

**Goal:** Make sure that everything is ready for submission.

- Add the final results and pictures to the documents.
- Check that the documents match the finished application.
- Check spelling, page numbers, picture names and sources.
- Confirm that the signed declaration is the first page of the report.
- Make sure that no passwords or private details are visible.
- Compare all finished work with the submission list from Phase 1.
- Ask every team member to review the final documents.
- Tell the team clearly if anything is missing.

**This phase is complete when:** The application and documents have been checked, and the team has approved them for submission.

## Rules to Follow

- Stay within the agreed project scope.
- Leave all coding, development and fixing of the application to TechMember.
- Record only what actually happened. Never invent a test result, finding or picture.
- Never test a website that is not on the approved list.
- Do not show passwords or private details in documents or pictures.

