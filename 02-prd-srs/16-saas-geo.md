# 16. GEO SaaS

[Versi Bahasa Indonesia](16-saas-geo.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

This platform helps the team monitor whether AI assistants mention a brand in their answers, then prepare content and reports.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Requirements ready, product not built |
| Details | 14 functional and 5 non-functional requirements, 5 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS (14 functional requirements) and a technical guide.
- **Not done:** Application and client.
- **Why:** A manual audit should prove demand first.
- **To do:**
  - [ ] Do one manual audit
  - [ ] Get one paying client
  - [ ] Build the data entry part first

## Part A. PRD (business analyst)

### Problems

- Manual checks are scattered across spreadsheets and screenshots.
- Monthly reports take time.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Data in one place | Every check has a date, engine, and evidence |
| Fast reports | The monthly summary is created from data |
| Low cost | Use free or low-cost plans |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Project manager | Status of each client | Dashboard and tasks |
| Analyst | Question list | Visibility records |
| Writer | Content tasks | Content workflow |
| Client | Monthly results | Read-only report |

### Scope

- **First version:** clients, questions, result records, content, tasks, and reports.
- **Not included yet:** automatic collection of AI answers, billing, a phone app, and an in-house content generator.

### Business rules

1. Automatic collection that breaks terms of service is not done.
2. Every result has evidence and a date.
3. Clients see only their own data.
4. Reports do not promise rankings.

## Part B. SRS (system analyst)

### Architecture

A Next.js app with Prisma and PostgreSQL, role-based login, and file storage for evidence and reports.

### Main flow

1. The team prepares a question list.
2. The team checks answers in several AI engines and saves evidence.
3. Content is created and published.
4. The monthly report is shared.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version. A dash (–) means the priority is not set yet.

#### Access

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AUTH-01 | Users can log in with email and password or Google OAuth | – |
| FR-AUTH-02 | Role-based access control (Admin, Team, Client) | – |
| FR-AUTH-03 | Session timeout and secure logout | – |

#### Client

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-CLI-01 | Create, read, update, and delete client data (name, website, industry, contact person) | – |
| FR-CLI-02 | Every client has a list of target prompts and a package status (Audit / Starter / Retainer) | – |
| FR-CLI-03 | Upload documents (briefs, brand guidelines) | – |

#### Questions and visibility

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-PRM-01 | Enter and manage the prompt list for each client | – |
| FR-PRM-02 | Record manual check results: whether the brand appears, position, screenshot, date, and engine | – |
| FR-PRM-03 | Dashboard with the citation rate per client and period | – |

#### Content

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-CNT-01 | Create content items (title, target prompt, status, assignee, deadline) | – |
| FR-CNT-02 | Status flow: Idea → Draft → Review → Published → Tracked | – |
| FR-CNT-03 | Link to the URL of published content | – |

#### Reports

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-RPT-01 | Generate a monthly summary (number of prompts tracked, citation rate, content published) | – |
| FR-RPT-02 | Simple export to PDF or a shareable link | – |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | Dashboard pages load in &lt; 3 seconds on a standard Indonesian connection. |
| NFR-02 | Security | HTTPS, password hashing (bcrypt/argon2), input validation, CSRF protection. |
| NFR-03 | Cost | Use free or low-cost service plans in the first phase |
| NFR-04 | Maintainability | Modular code with README documentation that 1–2 developers can maintain. |
| NFR-05 | Capacity | Enough for 20–30 active clients without a major redesign. |

### Core data

| Data | Details |
| --- | --- |
| User | role |
| Client | brand, website, package |
| Prompt | question, priority, status |
| VisibilityCheck | engine, date, mentioned, position, evidence |
| ContentItem, Task | status, person in charge, due date |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | A client opens another client's data | Rejected |
| UAT-02 | Add a client, questions, and results | The summary changes to match the data |
| UAT-03 | Move content to another status | The board and history change |
| UAT-04 | Create a monthly report | The number of questions and mention rate match the data |
| UAT-05 | Install on a new developer's computer | It runs within one day by following the guide |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Scattered checks | FR-PRM-01, FR-PRM-02 | UAT-02 |
| Slow reports | FR-RPT-01, FR-RPT-02 | UAT-04 |
| Separate client data | FR-AUTH-02 | UAT-01 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 0. Manual audit | One audit with a spreadsheet |
| 1. Core | Clients, questions, results |
| 2. Content and reports | Workflow and export |
| 3. Next steps | More automatic monitoring |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| AI answers keep changing | Unstable data | Repeat checks and record dates |
| The tool is built before there is a client | Wasted time | Start with a manual audit |
| Promising too much | Disputes | Written scope of service |

### Decisions

| Decision | Reason |
| --- | --- |
| Internal tool first | There is no proof yet that people would buy the software |
| Manual checks | They respect terms of service |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
