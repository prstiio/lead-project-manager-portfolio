# 03. NILO Monitor

[Versi Bahasa Indonesia](03-nilo-monitor.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Subscription that watches mapped plots for possible deforestation alerts.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

![NILO Monitor mockup with sample data](../04-images/03-monitor.png)

*NILO Monitor mockup with sample data. Screen text is in Indonesian.*

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | Not yet |
| Stage | Blueprint or mockup |
| Details | 8 functional and 4 non-functional requirements, 4 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Service model, and an alert-review mockup with sample data.
- **Not done:** Working alerts, satellite data connection, and subscribers.
- **Why:** It needs mapped plots from the two projects above.
- **To do:**
  - [ ] Collect the first real plots
  - [ ] Test alerts on a small area
  - [ ] Measure false alerts

## Part A. PRD (business analyst)

### Problems

- Changes in land cover are hard to monitor plot by plot.
- A satellite alert does not always mean land clearing.
- Review decisions often leave no record.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Alerts are checked quickly | Every alert has a status and an owner |
| Decisions are traceable | Every decision has a reason and evidence |
| Fewer false alerts | The number is recorded every month |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Compliance officer | Know which plots need checking | Alert list |
| Supply manager | Risk summary | Dashboard and reports |
| Field officer | Location to check | Task with a map |

### Scope

- **First version:** plot list, regular alerts, reviews, decisions, and monthly reports.
- **Not included yet:** in-house image processing and automatic legal decisions.

### Business rules

1. An alert is an early sign, not proof of a violation.
2. Only authorized officers may close an alert.
3. A closed alert must have a reason and evidence.
4. The data source and date are always shown.

## Part B. SRS (system analyst)

### Architecture

A scheduled job matches plots with alert sources. Results go into a review queue on the web.

### Main flow

1. Verified plots are added.
2. The system looks for new alerts regularly.
3. An officer compares images before and after.
4. The officer confirms, closes, or requests a field check.
5. A monthly report is created.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Users add plots that have been checked | M |
| FR-02 | The system regularly matches plots with new alerts | M |
| FR-03 | The system lists alerts with a priority level | M |
| FR-04 | Officers compare images before and after | M |
| FR-05 | Officers confirm or close an alert with a reason | M |
| FR-06 | Officers create a field-check task | S |
| FR-07 | The system sends notifications about new alerts | S |
| FR-08 | The system creates a monthly report | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Traceability | Every result stores the data source and date |
| NFR-02 | Reliability | Failed jobs are retried and reported |
| NFR-03 | Security | Clients see only their own plots |
| NFR-04 | Clarity | The display separates alerts from confirmed results |

### Core data

| Data | Details |
| --- | --- |
| Plot | boundary, commodity, data owner |
| Alert | source, date, area, priority |
| Decision | status, reason, evidence, officer |
| Reports | period, summary |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | A new alert falls inside a plot | It enters the queue with its source and date |
| UAT-02 | An alert falls outside all plots | It does not enter the client's queue |
| UAT-03 | An alert is closed without a reason | Rejected |
| UAT-04 | Client A opens client B's plot | Access denied |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Hard to monitor plot by plot | FR-02, FR-03 | UAT-01, UAT-02 |
| Decisions without records | FR-05 | UAT-03 |

## Part C. Plan (project manager)

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| False alerts | Officers waste time | Check images before a field visit |
| Clouds cover the data | Alerts arrive late | Show the data date and its confidence limits |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
