# EH27 – Overall Project Execution Plan

**Project:** Develop Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications

**Group:** EH27

This plan combines the responsibilities of all four team members into one sequence. The team completes one overall phase before moving to the next.

## Team Members

| Member | Role | Coding |
|---|---|---|
| TechMember | Lead Developer | Only person responsible for coding, development and fixing the application |
| DatabaseQAMember | Database, Documentation & QA Lead | None |
| UIUXMember | UI/UX & Product Designer | None |
| SecurityResearchMember | Cybersecurity Researcher | None |

## Plan at a Glance

| Overall phase | Starts first | Works next |
|---|---|---|
| 1. Understanding the Project and OWASP ZAP | All four members | – |
| 2. Security Research and Design Inspiration | SecurityResearchMember | UIUXMember, TechMember |
| 3. Testing Preparation and Recommendations | SecurityResearchMember | TechMember |
| 4. UI/UX Planning and Design | UIUXMember | – |
| 5. Database and Report Planning | DatabaseQAMember | UIUXMember |
| 6. Development Planning | TechMember | – |
| 7. Application Development and Documentation | TechMember | SecurityResearchMember, UIUXMember, DatabaseQAMember |
| 8. Connecting the Application | TechMember | DatabaseQAMember |
| 9. Testing and Review | DatabaseQAMember | SecurityResearchMember, UIUXMember |
| 10. Fixing and Quality Review | DatabaseQAMember | TechMember, then all three reviewers |
| 11. Final Application and Documentation | TechMember | UIUXMember, SecurityResearchMember, DatabaseQAMember |

## Rules for Every Phase

- Everyone works online, at any time that suits them. There are no fixed meetings.
- Progress, questions and feedback are shared in writing.
- Test only websites on the approved list, and only in the ways their rules allow.
- Use active scanning only when the target owner and the target's rules explicitly permit it.
- Stay within the agreed project scope and its five checks: Missing Security Headers, SQL Injection, Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF) and Directory Listing.
- Do not assume that OWASP ZAP will detect every check in every situation.
- Never show sample findings as real results, and never invent a result.
- Do not show passwords or private details.
- Mark work as complete only when it is actually finished.

---

## Overall Phase 1 – Understanding the Project and OWASP ZAP

**Goal:** Every member understands the project, its limits and the basic OWASP ZAP workflow.

**Work Sequence:**

No member depends on another here, so all four can start together.

**Common work for all four members**

- Read the college instructions and project documents.
- Understand the main features: log in, enter an approved website, start a scan, see the findings and download a report.
- Note what is included in the project and what is not.
- Install OWASP ZAP and explore its basic interface.
- Understand the basic workflow: entering an authorised target, starting a scan and viewing alerts.
- Learn the difference between passive and active scanning, and the permission needed for active scanning.
- Ask the team about anything that is unclear.

**Individual work**

1. **SecurityResearchMember – Cybersecurity Researcher**
   - Understand that the application reports *possible* weaknesses, which must be checked before they are treated as real.

2. **UIUXMember – UI/UX & Product Designer**
   - Think about the target users, such as website owners who may not know security terms.
   - Understand how to view alerts, risk levels and scan reports in ZAP. This supports the design of the findings screens later.

3. **DatabaseQAMember – Database, Documentation & QA Lead**
   - List everything the college expects the team to submit. This list is used again in Overall Phase 11.
   - Understand how to open ZAP, view alerts, understand risk levels and review scan reports.

4. **TechMember – Lead Developer**
   - Explore ZAP's alerts and reports in addition to its basic interface, because the application will use ZAP for security scanning.

**Phase Completion:** Every member can explain the project in simple words and understands the basic OWASP ZAP workflow. The submission list is complete, and TechMember has no important questions left.

---

## Overall Phase 2 – Security Research and Design Inspiration

**Goal:** Understand the five checks and their risks, and agree on a general design direction.

**Work Sequence:**

1. **SecurityResearchMember – Cybersecurity Researcher**
   - Learn what a vulnerability is and get a general understanding of common web application vulnerabilities.
   - Study the five checks closely and find out how each could affect a website and its users.
   - Explore how ZAP presents alerts and compare its available alerts with the five checks.
   - Write short notes with sources and share them with the team.
   - Research the signs of each weakness, who could be affected and what harm could happen.
   - Learn why a warning can be a false positive.
   - Review relevant ZAP alerts and understand their risk levels and evidence.
   - Suggest a risk level for each type of weakness (High, Medium, Low or Informational), with a clear reason, and share it for agreement.

2. **UIUXMember – UI/UX & Product Designer**
   - This work does not depend on the security research, so it can happen at the same time.
   - Look at similar applications and note what is easy to use and what is confusing.
   - Collect examples of page layouts, colours, text styles, buttons and reports, with a short reason for each.
   - Use the examples for ideas only, without copying another design.
   - Share the best ideas with the team and collect comments.

3. **TechMember – Lead Developer**
   - After SecurityResearchMember shares the notes, go through the research to understand what must be built.

**Phase Completion:** The research covers all five checks and the team understands it. Each check has clear signs, possible risks and an agreed way to choose its risk level. A general design direction is agreed.

---

## Overall Phase 3 – Testing Preparation and Recommendations

**Goal:** Prepare permitted test websites, test situations and clear text for each type of weakness.

**Work Sequence:**

1. **SecurityResearchMember – Cybersecurity Researcher**
   - Find practice websites provided by recognised hacking platforms and read their rules carefully.
   - Check that the rules allow the planned testing. Do not use a website if its rules are unclear or do not allow the test.
   - Ask the faculty in-charge whether a practice website running on a team member's own computer is acceptable.
   - Prepare an approved list with the website name, exact address, rules, proof of permission and date checked.
   - Write simple test situations for each of the five checks, including the expected result. Include situations where no weakness should be found.
   - Share the approved list and test situations with the team.
   - Write a short, simple explanation for each type of weakness, why it matters to a website owner and a clear way to fix it.
   - Check that each explanation and suggestion is supported by a trusted source.
   - Give the final text to TechMember for use in the application and report.

2. **TechMember – Lead Developer**
   - After the approved list is ready, learn ZAP in greater detail: how to configure it, run scans on authorised targets, review alerts and interpret scan results.

**Phase Completion:** The team has an approved list with proof of permission and a test situation for every check. Every type of weakness has an approved explanation and a recommended fix.

---

## Overall Phase 4 – UI/UX Planning and Design

**Goal:** Give TechMember approved designs to follow.

**Work Sequence:**

1. **UIUXMember – UI/UX & Product Designer**

   *First, plan the pages:*
   - List all the pages: login, dashboard, new scan, findings and report.
   - Decide what information and buttons each page needs and the order in which a user visits the pages.
   - Keep the steps short and choose simple words for page names, buttons and messages.
   - Plan what the user sees while a scan is running, when it fails and when nothing is found.
   - Use the understanding of ZAP alerts and risk levels to plan how findings are shown clearly.
   - Check with TechMember, in writing, that the plan is practical.

   *After the plan is agreed, prepare the designs:*
   - Create a simple wireframe for each page and turn the agreed wireframes into complete screen designs.
   - Choose the colours, text styles, spacing and button styles.
   - Make the four risk levels easy to tell apart, using words as well as colours.
   - Show how the pages should look on large and small screens.
   - Prepare a visual reference for the audit report. DatabaseQAMember needs this in Overall Phase 5.
   - Mark all sample findings clearly as examples.
   - Add short notes that explain how each page should look and behave.
   - Share the designs with the team, make agreed changes and hand over the final version to TechMember.

**Phase Completion:** The pages, navigation and user steps are agreed. The team has approved the designs, and TechMember has everything needed to follow them.

---

## Overall Phase 5 – Database and Report Planning

**Goal:** Decide what information the application stores and what the security audit report contains.

**Work Sequence:**

1. **DatabaseQAMember – Database, Documentation & QA Lead**

   *First, plan the database:*
   - List the information to be stored and arrange it into groups:

     | Group | Information to record |
     |---|---|
     | Users | Username and a protected form of the password |
     | Scans | Website checked, date and current progress |
     | Findings | Name of the weakness, risk level, explanation and recommended fix |

   - Show how the groups are connected: one scan can have many findings, or none.
   - Decide which information is always required, and store only what the application needs.
   - Explore the relevant ZAP alerts and compare them with the five checks.
   - Check the plan against UIUXMember's page designs and SecurityResearchMember's research.
   - Share the plan, make agreed changes and give the final version to TechMember.

   *Then, plan the audit report:*
   - Decide the content: website checked, scan date, summary, findings, risk levels and recommended fixes.
   - Arrange it in an order that is easy to follow, with the most serious findings first.
   - Plan what the report says when no weakness is found, without claiming that the website is completely safe.

2. **UIUXMember – UI/UX & Product Designer**
   - Work with DatabaseQAMember on the appearance of the report, using the visual reference from Overall Phase 4, so that the report matches the application.

3. **DatabaseQAMember – Database, Documentation & QA Lead**
   - Prepare a sample layout and mark it clearly as an example.
   - Share it with the team and give the approved version to TechMember.

**Phase Completion:** The team has approved the database plan and the report's content, order and appearance. TechMember has no open questions about the database plan.

---

## Overall Phase 6 – Development Planning

**Goal:** Decide what to build and in which order.

**Work Sequence:**

1. **TechMember – Lead Developer**
   - Review the page designs from UIUXMember and the database plan from DatabaseQAMember.
   - Check that these plans cover everything the application needs.
   - Plan how ZAP will be connected to the backend and how its scan results will be processed.
   - Check how each of the five vulnerability checks will be handled.
   - Divide the work into small tasks and decide their order.
   - Share the plan with the team and consider their feedback.

**Phase Completion:** The development plan is clear, and the needed designs and database plan are ready.

---

## Overall Phase 7 – Application Development and Documentation

**Goal:** Build each part of the application and prepare the main project documents.

**Work Sequence:**

1. **TechMember – Lead Developer**
   - Build the pages by following the agreed design.
   - Build the part that receives and handles user requests.
   - Build the part that saves and finds information.
   - Build the part that performs the agreed security checks.
   - Build the part that creates the audit report.
   - Make sure that only approved websites can be scanned.
   - Configure and integrate ZAP with the backend to run scans on approved targets.
   - Process the alerts returned by ZAP and connect relevant findings to the risk levels, explanations and recommended fixes.
   - Check each part before starting the next one, and share a short update after completing each part.

2. **SecurityResearchMember – Cybersecurity Researcher** *(while TechMember is building)*
   - Explain security requirements to TechMember in simple words and answer security questions.

3. **UIUXMember – UI/UX & Product Designer** *(while TechMember is building)*
   - Answer design questions.

4. **DatabaseQAMember – Database, Documentation & QA Lead** *(while TechMember is building)*
   - Collect information from all team members.
   - Write simple explanations of the project's purpose, features and working.
   - Prepare diagrams that show the user's steps and how information moves through the application.
   - Prepare the structure of the practical study report required by the college.
   - Keep a record of the steps followed, with pictures of each action.
   - Describe planned work as planned and finished work as finished, and leave a clear space for results that are not available yet.
   - Ask each member to check the part that describes their work.

**Phase Completion:** Every part of the application is built and works correctly by itself. The main documents and diagrams are ready, except for information that depends on the completed application.

---

## Overall Phase 8 – Connecting the Application

**Goal:** Make all the parts work together as one application.

**Work Sequence:**

1. **TechMember – Lead Developer**
   - Connect the parts one at a time and check that information moves correctly between them.
   - Check that the ZAP scan starts correctly and that its relevant alerts are received and displayed.
   - Make sure that the findings on the page match the saved findings and the report.
   - Try the full process, from logging in to downloading the report.

2. **DatabaseQAMember – Database, Documentation & QA Lead** *(while TechMember is connecting the parts)*
   - Prepare a list of things to test, so testing can begin when the working version is shared.

3. **TechMember – Lead Developer**
   - Share the working version and tell the team that the application is ready for testing.

**Phase Completion:** A user can complete the full process without help, and the team has the working version.

---

## Overall Phase 9 – Testing and Review

**Goal:** Find out whether the application works correctly, gives meaningful findings and matches the approved designs.

**Work Sequence:**

This phase begins only after TechMember shares a working version.

1. **DatabaseQAMember – Database, Documentation & QA Lead**
   - Write the expected result before trying each feature.
   - Try the full process, from logging in to downloading the report.
   - Try mistakes, such as wrong login details or an empty website address.
   - Check that a website outside the approved list is refused without being scanned.
   - Check what happens when a scan fails or finds nothing.
   - Check that the same findings appear on the page, in the saved records and in the report.
   - Test scans only on the approved websites listed by SecurityResearchMember.
   - Where permitted, compare the scan findings with the relevant ZAP alerts and test evidence. Record differences without assuming that either result is automatically correct.
   - Record the actual result of every test.

2. **SecurityResearchMember – Cybersecurity Researcher**
   - Review the findings from the tests on approved websites.
   - Compare them with the relevant ZAP alerts and test evidence where appropriate.
   - Mark each finding as confirmed, possible or false positive, and write the reason.
   - Check that the risk level, explanation and recommended fix match the finding.
   - Report missing, unclear or incorrect findings to TechMember.

3. **UIUXMember – UI/UX & Product Designer**
   - This review needs only the working version, so it can happen at the same time as the testing.
   - Open each page and compare it with the approved design.
   - Go through the full process as a new user would.
   - Note anything that looks wrong, is hard to read or is confusing.
   - Write each suggestion clearly, add a picture where it helps and put the most important first.
   - Keep suggestions within the agreed project scope.

**Phase Completion:** Every planned test has been tried and its actual result is recorded. The findings and pages have been reviewed, and TechMember has received the feedback.

---

## Overall Phase 10 – Fixing and Quality Review

**Goal:** Fix the reported problems and confirm that each fix works.

**Work Sequence:**

1. **DatabaseQAMember – Database, Documentation & QA Lead**
   - Write one clear record for each problem: the problem, steps, expected result, actual result, importance and status.
   - Add a picture where it helps, with private details hidden.
   - Share the problems with TechMember, with the most important ones first.

2. **TechMember – Lead Developer**
   - Review the complete application carefully and read the problems reported by the team.
   - Fix the most serious problems first and check each fix.
   - Check that ZAP scan results are handled correctly and that unverified alerts are not presented as confirmed vulnerabilities.
   - Keep a simple record of each problem and how it was fixed.
   - Avoid adding new features.
   - Ask the team to test again.

3. **DatabaseQAMember – Database, Documentation & QA Lead**
   - Test each problem again and check that the fix has not caused a new one.
   - Mark a problem as checked only after testing it again.

4. **SecurityResearchMember – Cybersecurity Researcher**
   - Review the findings again after changes are made.

5. **UIUXMember – UI/UX & Product Designer**
   - Check the pages again after TechMember makes changes.

If a problem remains, it goes back to TechMember and is checked again after the fix.

**Phase Completion:** No known problem stops the user from scanning, viewing findings or downloading the report. No important problem is open, and the team has agreed what to do about small ones. Important design problems are solved or the team has agreed to leave them. The reviewed findings are meaningful, clearly explained and accepted by the team.

---

## Overall Phase 11 – Final Application and Documentation

**Goal:** Make the application and documents ready for submission and demonstration.

**Work Sequence:**

1. **TechMember – Lead Developer**
   - Check the complete application one last time and confirm that it meets the agreed requirements.
   - Remove unfinished or unnecessary items.
   - Make sure that no passwords or private details are visible.
   - Share the final version with the team.
   - Give the team the information they need for the documentation.
   - Explain in simple words how the application works, so every member can present it.

2. **UIUXMember – UI/UX & Product Designer**
   - Using the final version, check that colours, text styles, buttons and spacing match on every page.
   - Check that all words and messages are clear and free of mistakes, and that the audit report is neat and easy to read.
   - Give the team the final designs and a short explanation for the documentation.
   - Help make the demonstration clear and well presented, and be ready to explain the design choices.

3. **SecurityResearchMember – Cybersecurity Researcher**
   - Give the team the research notes, sources and results needed for the documentation.
   - Be ready to explain the security part of the project in simple words.

4. **DatabaseQAMember – Database, Documentation & QA Lead**
   - After receiving the information from the other three members, add the final results and pictures to the documents.
   - Check that the documents match the finished application.
   - Check spelling, page numbers, picture names and sources.
   - Confirm that the signed declaration is the first page of the report.
   - Make sure that no passwords or private details are visible.
   - Compare all finished work with the submission list from Overall Phase 1.
   - Ask every team member to review the final documents, and tell the team clearly if anything is missing.

**Phase Completion:** The final application works and has a consistent appearance approved by the team. The application and documents have been checked, and the team has approved them for submission.

