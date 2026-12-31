# 14. Prop Firm

[Versi Bahasa Indonesia](14-prop-firm.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Study of a business that funds traders who pass an evaluation.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | On hold |
| Stage | Study or concept |
| Details | 6 functional and 3 non-functional requirements, 3 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Early study and a first PRD and SRS draft.
- **Not done:** Product.
- **Why:** Study only. Nothing is offered to the public.
- **To do:**
  - [ ] Finish internal review
  - [ ] Decide to continue or stop

## Part A. PRD (business analyst)

### Problems

- Prospective traders need clear evaluation rules.
- Risk limits must apply equally to every participant.
- Pass or fail decisions must be checkable.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Clear rules | Participants see every limit before they start |
| Fair assessment | Every decision has evidence |
| Risk is monitored | Limit breaches are recorded at once |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Participant | Know the rules and their position | Progress page |
| Risk manager | See breaches | Risk dashboard |
| Admin | Check decisions | Audit trail |

### Scope

- **First version:** evaluation simulation, risk rules, and a progress page for internal study.
- **Not included yet:** public participants, real funds, and payments.

### Business rules

1. The study uses only simulated accounts.
2. Rules do not change during an evaluation.
3. Every breach stores its time and figures.
4. A person checks the final decision.

## Part B. SRS (system analyst)

### Architecture

A rules engine reads simulated trades, calculates risk, and shows results on a dashboard.

### Main flow

1. Evaluation rules are set.
2. Simulated trades are read.
3. The system calculates risk limits.
4. Breaches are recorded.
5. An officer checks the final result.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | The admin sets versioned evaluation rules | M |
| FR-02 | The system reads simulated trades | M |
| FR-03 | The system calculates daily and total losses | M |
| FR-04 | The system records rule breaches | M |
| FR-05 | Participants see their progress and remaining limits | S |
| FR-06 | The admin checks and confirms results | M |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Accuracy | Calculations can be repeated from trade data |
| NFR-02 | Audit | Rule changes and decisions are recorded |
| NFR-03 | Security | Participants see only their own data |

### Core data

| Data | Details |
| --- | --- |
| Evaluation rules | version and limits |
| Simulated account | participant, status |
| Transaction | time, size, result |
| Decision | status, evidence, checker |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | The daily loss limit is exceeded | The breach is recorded at the correct time |
| UAT-02 | Rules are changed during an evaluation | The current evaluation keeps the old version |
| UAT-03 | A participant opens another participant's data | Access denied |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Unclear rules | FR-01, FR-05 | UAT-02 |
| Decisions must be checkable | FR-04, FR-06 | UAT-01 |

## Part C. Plan (project manager)

The work plan, risks, and decisions for this project are internal and are not included.

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
