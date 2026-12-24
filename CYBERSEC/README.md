# SecurityResearchMember – Cybersecurity Researcher

**Project:** Develop Intelligent Web Application Vulnerability Assessment and Security Auditing System for Web Applications

**Group:** EH27

## Role

SecurityResearchMember studies web application security and helps the team decide what the application should check during a security audit.

This member explains security topics in simple words to TechMember and the rest of the team. SecurityResearchMember does not do any coding or application development.

> **Important:** Security testing must be done only on authorised websites provided by recognised hacking platforms. Never test public websites, college websites, personal accounts or systems that belong to others.

## How SecurityResearchMember Works

- Works online, at any time that suits them.
- Shares research and progress in writing, so others can read and reply when they are free.
- Does not need to attend fixed meetings or work at the same time as others.
- Uses trusted sources and records where each piece of information came from.
- Completes the current phase before moving to the next one.
- All four team members should install OWASP ZAP and learn its basic interface and scanning workflow. This helps everyone understand how the scanning tool works, even though only TechMember handles its technical integration.

## Phase 1: Understanding the Project

**Goal:** Know what the application does and why it is needed.

- Read the college instructions and project documents.
- Understand the main steps: log in, enter an approved website, start a scan, see the findings and download a report.
- Understand that the application reports *possible* weaknesses, which must be checked before they are treated as real.
- Note what is included in the project and what is not.
- Install OWASP ZAP and explore its basic interface.
- Understand the basic scanning workflow: entering an authorised target, starting a scan and viewing alerts.
- Learn the difference between passive scanning and active scanning. Active scanning must only be used when the target's rules explicitly permit it.
- Ask the team about anything that is unclear.

**Move on when:** SecurityResearchMember can explain the project and its limits in simple words and understands the basic OWASP ZAP workflow.

## Phase 2: Security Research

**Goal:** Learn about common weaknesses in web applications.

- Learn what a vulnerability is: a weakness in a website that someone could misuse.
- Get a general understanding of common web application vulnerabilities.
- Study the five checks included in this project more closely:

| Check | Simple meaning |
|---|---|
| Missing security headers | The website does not send some instructions that help browsers protect users. |
| SQL injection | Someone may be able to misuse an input box to read or change the website's stored data. |
| Cross-site scripting (XSS) | Someone may be able to make unwanted content run in another user's browser. |
| Cross-site request forgery (CSRF) | Tricks a logged-in user's browser into making an unwanted request to a website. |
| Directory listing | The website exposes a list of files and folders that should not be publicly browsable. |

- Find out how each one could affect a website and its users.
- Explore how OWASP ZAP presents alerts and what information an alert provides.
- Compare ZAP's available alerts with the five checks included in this project. Do not assume ZAP automatically detects every check in every situation.
- Write short notes with sources and share them with the team.

**Move on when:** The research notes cover all five checks and the team can understand them.

## Phase 3: Vulnerability Analysis

**Goal:** Understand how each weakness is recognised and how serious it is.

- Research the signs that show each weakness may be present.
- Learn why a warning can sometimes be wrong. This is called a false positive.
- Describe who could be affected and what harm could happen.
- Suggest a risk level for each type of weakness: High, Medium, Low or Informational.
- Give a clear reason for each suggested level.
- Review relevant OWASP ZAP alerts and understand their risk levels and evidence.
- Share the suggestions with the team for agreement.

**Move on when:** Each check has clear signs, possible risks and an agreed way to choose its risk level.

## Phase 4: Testing Preparation

**Goal:** Prepare safe and permitted testing.

- Find practice websites provided by recognised hacking platforms.
- Read the rules of each platform carefully.
- Check that the rules allow the type of testing the team plans to do.
- Do not use a website if its rules are unclear or do not allow the test.
- Ask the faculty in-charge whether a practice website running on a team member's own computer is acceptable.
- Prepare an approved list with the website name, exact address, rules, proof of permission and date checked.
- Write simple test situations for each of the five checks, including what the team expects to happen.
- Include situations where no weakness should be found.
- Share the approved list and test situations with the team.
- Use OWASP ZAP only against approved targets and only with scanning options permitted by the platform.

**Move on when:** The team has an approved list with proof of permission and a test situation for every check.

## Phase 5: Findings and Recommendations

**Goal:** Help users understand each finding and what to do about it.

- Write a short, simple explanation for each type of weakness.
- Explain why it matters to a website owner.
- Suggest a clear way to fix it.
- Avoid difficult words, or explain them when they are needed.
- Check that each explanation and suggestion is supported by a trusted source.
- Give the final text to TechMember for use in the application and report.

**Move on when:** Every type of weakness has an approved explanation and a recommended fix.

## Phase 6: Research Support

**Goal:** Make sure that the application's findings are correct and useful.

*The review begins when TechMember shares a working version. Until then, SecurityResearchMember answers security questions.*

- Explain security requirements to TechMember in simple words.
- Review the findings from tests on approved websites.
- Compare the application's findings with the relevant OWASP ZAP alerts and test evidence where appropriate.
- Mark each finding as confirmed, possible or false positive, and write the reason.
- Check that the risk level, explanation and recommended fix match the finding.
- Report missing, unclear or incorrect findings to TechMember.
- Review them again after changes are made.
- Give the team the research notes, sources and results needed for the documentation.
- Be ready to explain the security part of the project in simple words.

**This phase is complete when:** The reviewed findings are meaningful, clearly explained and accepted by the team.

## Rules to Follow

- Test only websites on the approved list, and only in the ways their rules allow.
- Stay within the agreed project scope and its five checks.
- Leave all coding and application development to TechMember.
- Never invent a finding or show a sample as a real result.
- Do not claim that a website is completely safe because nothing was found.
- Do not share passwords, private details or other sensitive information.

