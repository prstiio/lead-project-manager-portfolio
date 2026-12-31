# 07. LoopSampah

[Versi Bahasa Indonesia](07-loopsampah.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

LoopSampah records deposits, member balances, and sales to collectors for many waste banks in one web app. The first version replaces the notebook, then opens a marketplace.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Requirements ready, product not built |
| Details | 16 functional and 8 non-functional requirements, 8 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** PRD, SRS (16 functional requirements), and Business Model Canvas.
- **Not done:** Application and a waste bank partner.
- **Why:** The pilot location and partner are not settled.
- **To do:**
  - [ ] Choose one pilot location
  - [ ] Observe a waste bank's daily work
  - [ ] Build only deposit and balance records first

## Part A. PRD (business analyst)

### Problems

- Deposits are written in a notebook, which leads to miscalculations and difficult reporting.
- Collectors struggle to find supply, and prices between areas are not transparent.
- Members do not know the value of their waste or the pickup schedule.
- Internet in the field often drops.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Waste banks move away from notebooks | 3 active waste banks in a 90-day trial |
| Fast recording | One deposit in under 30 seconds |
| Recorded volume | 5 tons a month |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Waste bank admin | Record and report | Automatic records and reports |
| Member | Know the balance and schedule | Balance page and pickup request |
| Collector | Steady supply | Stock list and offers |
| Courier | Clear tasks | Pickup list with photo proof |
| Producer | Proof of waste management | Batch tracking |

### Scope

- **First version:** members, deposits, prices, balances, reports, and offline recording.
- **Not included yet:** digital payments, full tracking, and an app store version.

### Business rules

1. Each waste bank is one tenant, and other tenants cannot see its data.
2. A price change does not affect the value of past deposits.
3. Balance withdrawals are recorded manually in the first version.
4. Each deposit is stored exactly once after syncing.

## Part B. SRS (system analyst)

### Architecture

A React progressive web app uses Supabase for login, data, and photos. Data changes trigger n8n for notifications and daily exports. Every table has a tenant marker and is protected by row-level security.

### Main flow

1. The admin selects a member, type, and weight.
2. The system takes the current price and calculates the value.
3. Without internet, data stays on the device with a waiting status.
4. Once connected, data is sent and the balance is updated.
5. A monthly report is created from deposits and withdrawals.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Access and tenants

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Users log in with access rights for their role: admin, member, collector, courier, super admin | M |
| FR-02 | The super admin creates and disables waste bank tenants | M |

#### Members and deposits

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-03 | The admin adds, changes, and disables members | M |
| FR-04 | The admin sets waste types and prices per kg, with a change history | M |
| FR-05 | The admin records a deposit; the value is calculated automatically and the balance increases | M |
| FR-06 | The admin records balance withdrawals | M |
| FR-07 | The system creates monthly reports and exports them to PDF and Excel | M |
| FR-08 | Members see their balance and history, and request a pickup | M |
| FR-09 | Deposits can still be recorded without internet and synced later | M |

#### Marketplace and pickup

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-10 | The admin uploads stock: type, estimated weight, location | S |
| FR-11 | A collector sends an offer, the admin approves, and the system calculates the commission | S |
| FR-12 | The admin assigns a courier; the courier uploads a photo and location as proof | S |
| FR-13 | The system sends deposit and pickup notifications | S |

#### Tracking and education

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-14 | The system creates a batch code that links deposits and sales | C |
| FR-15 | Producers see where a batch came from and where it went | C |
| FR-16 | A chatbot answers questions about sorting waste | C |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | Main page in under 3 seconds on 4G; one deposit in under 30 seconds |
| NFR-02 | Security | HTTPS, role-based access, tenant isolation, change log |
| NFR-03 | Privacy | Only name, contact, and address; follows Indonesia's Personal Data Protection Law |
| NFR-04 | Availability | 99% during the trial |
| NFR-05 | Capacity | 10 tenants and 5,000 members without architecture changes |
| NFR-06 | Compatibility | The last two Chrome versions, screens from 360 px |
| NFR-07 | Backup | Daily data export |
| NFR-08 | Ease of use | Simple Indonesian for everyday users |

### Core data

| Data | Details |
| --- | --- |
| tenant | name, city, status |
| users and members | role, contact, address, balance |
| waste_type and price | category, price per kg, valid from |
| deposit and deposit_item | time, recorder, weight, value, sync status |
| withdrawal | amount, time |
| stock_listing, offer, transaction | weight, price, commission, status |
| pickup | courier, schedule, photo, location |
| batch and audit_log | code, change trail |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Price of Rp2,000 per kg, deposit of 3.5 kg | Value is Rp7,000 and the balance increases by Rp7,000 |
| UAT-02 | Weight is empty, zero, or negative | Rejected, and the wrong field is shown |
| UAT-03 | The price rises after a deposit is saved | The value of the old deposit stays the same |
| UAT-04 | A deposit is made while internet is down | Saved with a waiting-to-sync status |
| UAT-05 | Internet returns | Each deposit is recorded exactly once |
| UAT-06 | A tenant A admin opens tenant B data | Access denied |
| UAT-07 | Withdraw more than the balance | Rejected, and the balance does not change |
| UAT-08 | Export a monthly report | The total equals all deposits and withdrawals |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Miscalculations | FR-04, FR-05 | UAT-01, UAT-02, UAT-03 |
| Internet drops | FR-09 | UAT-04, UAT-05 |
| Difficult reporting | FR-07 | UAT-08 |
| Data must not be mixed | FR-01, FR-02 | UAT-06 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 1. Trial at one waste bank | Recording, balances, reports |
| 2. Marketplace and pickup | Stock, offers, couriers |
| 3. Tracking | Batches and producer reports |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Waste banks are unwilling to leave notebooks | The trial does not run | Early guidance and a screen as simple as a notebook |
| Data fails to save | Wrong balance | Store on the device and sync exactly once |
| Transactions happen outside the platform | Lost commission | Offer a subscription as an option |
| Waste rules change | Reports no longer comply | Keep the report module flexible |

### Decisions

| Decision | Reason |
| --- | --- |
| Offline recording is a top priority | Deposits happen in the field |
| Price history is kept | Old values must stay correct |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
