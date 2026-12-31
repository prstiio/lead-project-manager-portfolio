# 06. Solo Orchestra

[Versi Bahasa Indonesia](06-solo-orchestra.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

AI-assisted operations package for solo founders and small agencies.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

![Solo Orchestra landing page design](../04-images/06-solo-orchestra.png)

*Solo Orchestra landing page design. Screen text is in Indonesian.*

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | Not yet |
| Stage | Blueprint or mockup |
| Details | 8 functional and 4 non-functional requirements, 4 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Product blueprint and a landing page design.
- **Not done:** Component installation, testing, and customers.
- **Why:** Demand must be proven before building.
- **To do:**
  - [ ] Interview 10 potential customers
  - [ ] Choose one niche
  - [ ] Run one pilot with cost tracking

## Part A. PRD (business analyst)

### Problems

- Solo founders handle sales, administration, and service at the same time.
- Separate AI tools are hard to supervise.
- Automatic actions without approval can harm the business.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Less routine work | Time before and after is recorded |
| The owner stays in control | Every risky action waits for approval |
| Easy to start | One workflow runs in the first week |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Solo founder | Lighter routine work | Ready-to-use workflows |
| Small agency | Tidier client tasks | Task board and notes |
| Staff | Know what to check | Approval queue |

### Scope

- **First version:** one type of business, a task board, a knowledge base, AI drafts, and approvals.
- **Not included yet:** automatic payments, automatic signatures, and many business types at once.

### Business rules

1. AI only drafts outgoing messages, money matters, and contracts.
2. The owner can stop all automation at any time.
3. One customer's data is not used for another customer.
4. AI use stops when the budget limit is reached.

## Part B. SRS (system analyst)

### Architecture

A set of ready-made tools for tasks, knowledge, automation, and AI models. Components are chosen after their licenses and security are checked.

### Main flow

1. The owner fills in the business profile and working rules.
2. Incoming requests become tasks.
3. AI prepares a draft from the business knowledge.
4. The owner approves or corrects it.
5. Results and costs are recorded.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | The owner fills in the business profile, services, and rules | M |
| FR-02 | The system turns incoming messages into tasks | M |
| FR-03 | AI writes drafts from approved knowledge | M |
| FR-04 | Risky actions wait for approval | M |
| FR-05 | The owner stops all automation | M |
| FR-06 | The system records AI use and cost | M |
| FR-07 | The system sends a daily summary | S |
| FR-08 | The owner installs a workflow pack for their type of business | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | Each tool gets only the access it needs |
| NFR-02 | Privacy | Each customer's data is separate |
| NFR-03 | Portability | Data can be exported in open formats |
| NFR-04 | Ease of use | Usable without coding skills |

### Core data

| Data | Details |
| --- | --- |
| Business profile | services, tone of voice, rules |
| Task | source, status, owner |
| Draft and approval | content, version, decision |
| AI use | task, amount, cost |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | AI wants to message a customer | The message waits for approval |
| UAT-02 | A draft is changed after approval | The approval is void |
| UAT-03 | The stop button is pressed | No new automation runs |
| UAT-04 | The cost limit is reached | The next AI request is refused |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Work piles up | FR-02, FR-03 | UAT-01 |
| Automation without control | FR-04, FR-05 | UAT-01, UAT-02, UAT-03 |
| Costs are not visible | FR-06 | UAT-04 |

## Part C. Plan (project manager)

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| AI gives a wrong answer | Customers get wrong information | Human approval and answer sources |
| Too many tools | Hard to install | Start with one workflow |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
