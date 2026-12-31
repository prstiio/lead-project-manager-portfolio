# 02. NILO Field Services

[Versi Bahasa Indonesia](02-nilo-field-services.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Land mapping service with field surveyors and data quality checks.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

![NILO Field Services mockup with sample data](../04-images/02-field-services.png)

*NILO Field Services mockup with sample data. Screen text is in Indonesian.*

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | Not yet |
| Stage | Blueprint or mockup |
| Details | 8 functional and 4 non-functional requirements, 4 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Service model, and a work-order mockup with sample data.
- **Not done:** Surveyor team, field work, and a paying client.
- **Why:** Demand must be proven before forming a field team.
- **To do:**
  - [ ] Find one paid pilot
  - [ ] Test the survey form in the field
  - [ ] Measure real plots per day

## Part A. PRD (business analyst)

### Problems

- Plot data is often incomplete and hard to recheck.
- Surveyors' work across many villages is hard to monitor from the office.
- Wrong data is found only after the surveyor has left.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Field data is usable | Every plot passes a check before handover |
| Progress is visible | Status for each village is updated every working day |
| Work can be proven | Every plot has an officer, a time, and photos |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Client | Well-organized plot data | Progress report and handover |
| Coordinator | Assign and monitor tasks | Work-order board |
| Surveyor | Clear tasks that can be done without internet | Task list and form |
| Data checker | Find errors earlier | Review queue |

### Scope

- **First version:** work orders, surveyor assignment, data collection, quality checks, and progress reports.
- **Not included yet:** satellite analysis, automatic payments, and an app for farmers.

### Business rules

1. One surveyor works on a plot at a time.
2. Personal data is collected after the landowner agrees.
3. Checkers may not check their own work.
4. A rejected plot needs a reason and goes back to the surveyor.

## Part B. SRS (system analyst)

### Architecture

A web app for coordinators and checkers, plus a field form that keeps data on the device until internet is available. Plot data uses the same structure as NILOTrace.

### Main flow

1. The coordinator creates a work order for each village.
2. The surveyor receives tasks and collects data.
3. Data is sent when internet is available.
4. The checker accepts or returns the data.
5. The client receives the report and final data.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | The coordinator creates a work order with an area, target plots, and a due date | M |
| FR-02 | The coordinator assigns surveyors to villages | M |
| FR-03 | The surveyor records the owner, plot boundary, photos, and consent | M |
| FR-04 | The form stores data offline, then sends it | M |
| FR-05 | The system checks that each plot is complete and correctly shaped | M |
| FR-06 | The checker accepts or returns data with a reason | M |
| FR-07 | The dashboard shows progress by village and surveyor | S |
| FR-08 | The system creates a handover report | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Resilience | Data is not lost when internet drops or the app closes |
| NFR-02 | Privacy | Only assigned officers can see personal data |
| NFR-03 | Ease of use | The form works well on small phone screens |
| NFR-04 | Work trail | Every change records who made it and when |

### Core data

| Data | Details |
| --- | --- |
| Work order | area, target, due date, status |
| Assignment | surveyor, village, number of plots |
| Plot | boundary, area, photos, check status |
| Check | result, reason, checker |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | A surveyor enters data without internet | Data is saved and sent once connected |
| UAT-02 | A plot is sent without the owner's consent | Rejected with a clear message |
| UAT-03 | A checker returns a plot | The surveyor sees the reason for correction |
| UAT-04 | All plots in one village are accepted | Village progress becomes 100% |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Incomplete data | FR-03, FR-05 | UAT-02 |
| Field work is hard to monitor | FR-07 | UAT-04 |
| Errors are found too late | FR-06 | UAT-03 |

## Part C. Plan (project manager)

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Poor internet and difficult terrain | The schedule slips | Offline work and realistic daily targets |
| Quality differs between surveyors | Data must be collected again | Short training and checks from day one |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
