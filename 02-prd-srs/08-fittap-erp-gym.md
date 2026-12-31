# 08. FitTap (gym ERP)

[Versi Bahasa Indonesia](08-fittap-erp-gym.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

FitTap uses a card members already own as their gym entry card. The system does not read national ID numbers or personal details.

![FitTap demo with sample data](../04-images/08-fittap.png)

*FitTap demo with sample data. Screen text is in Indonesian.*

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Prototype or application |
| Details | 18 functional and 6 non-functional requirements, 9 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS (18 functional requirements) and a web demo.
- **Not done:** Test with real cards and readers, and a gym partner.
- **Why:** The hardware result decides whether the idea works.
- **To do:**
  - [ ] Buy one reader and test 20 cards
  - [ ] Get consent wording reviewed
  - [ ] Pilot at one gym

## Part A. PRD (business analyst)

### Problems

- Small gyms need low-cost check-in without printing new cards.
- The door must work even when internet is down.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Fast entry | The door opens in under 1.5 seconds |
| Works through outages | About 5,000 records are stored while internet is down |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Gym owner | Know who is active and has paid | Dashboard and plans |
| Staff | Register and renew quickly | Admin app |
| Member | Enter without a new card | e-KTP (national ID card) or QR |

### Scope

- **First version:** one door, members, plans, manual payment records, check-in, and offline mode.
- **Not included yet:** national ID checks with the civil registry, automatic payments, and multiple branches.

### Business rules

1. A card is not registered without the member's consent.
2. The same member cannot enter again within 2 minutes.
3. Entry records are kept for 12 months, then anonymized.

## Part B. SRS (system analyst)

### Architecture

The door device, phone app, and web admin use one central service. Each gym's data is separate, and security details are masked.

### Main flow

1. The member taps a card.
2. The system checks the card and subscription.
3. The door opens or the reason for refusal is shown.
4. The entry record appears on the dashboard.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Tenants and members

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | A gym owner registers and gets a separate data space | M |
| FR-02 | The owner creates branches, plans, and staff accounts with owner, admin, and staff roles | M |
| FR-03 | Staff register members; data consent must be saved before a card is registered | M |
| FR-04 | Staff take a member photo for visual checks | M |

#### Cards and devices

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-05 | Masked: internal company details | M |
| FR-06 | The system accepts backup cards and a QR code that changes every 30 seconds | S |
| FR-07 | Masked: internal company details | M |
| FR-08 | The admin revokes lost cards and stolen devices | M |

#### Check-in

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-09 | The system checks the card, subscription, quota, access hours, and re-entry delay, in that order | M |
| FR-10 | The door opens for 3 seconds when approved; the reason is shown when refused | M |
| FR-11 | The door still decides from a local list when internet is down | M |
| FR-12 | Delayed entry records are sent once connected | M |
| FR-13 | The exit button opens the door without internet | M |

#### Subscriptions and reports

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-14 | Staff register and renew subscriptions and record cash or QRIS payments | M |
| FR-15 | The dashboard shows today's summary and entry history | M |
| FR-16 | Members request a data export or deletion | M |
| FR-17 | Automatic payments through a payment gateway | C |
| FR-18 | Renewal reminders through WhatsApp | C |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | Local decision in under 200 ms; total under 1.5 seconds |
| NFR-02 | Security | Masked: internal company details |
| NFR-03 | Privacy | Follows Indonesia's Personal Data Protection Law; national ID numbers and biometrics are not read |
| NFR-04 | Resilience | The door works without internet and has backup power |
| NFR-05 | Isolation | Data is separated between gyms and tested automatically |
| NFR-06 | Safety | Masked: internal company details |

### Core data

| Data | Details |
| --- | --- |
| tenants, branches, profiles | gym, branch, staff |
| members | code, name, photo, consent time |
| Card | type, status |
| plans, subscriptions, payments | duration, quota, access hours, payment |
| devices | type, version, last active |
| access_logs | decision, source, time |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Registered card with an active subscription | The door opens and the record is saved |
| UAT-02 | The subscription has expired | Refused, with the expiry given as the reason |
| UAT-03 | Internet is down and the card is on the local list | The door opens; the record is sent once connected |
| UAT-04 | Register a card without consent | Rejected |
| UAT-05 | The admin revokes a card | Refused after the next sync |
| UAT-06 | Tap again within 2 minutes | Refused because of the re-entry delay |
| UAT-07 | Gym A staff open gym B data | Access denied |
| UAT-08 | Masked: internal company details | Masked: internal company details |
| UAT-09 | Real e-KTP cards of types A and B | Both can be read; this is the deciding test before any sale |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| No new cards | FR-05, FR-06 | UAT-01, UAT-09 |
| Internet down | FR-11, FR-12 | UAT-03 |
| Population data | FR-03, FR-05, FR-16 | UAT-04 |
| Safety | FR-13 | UAT-08 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 1. Bench test | Real cards and device can be read |
| 2. App and server | Flow from registration to entry |
| 3. Trial at one gym | Used every day |
| 4. Subscriptions | Automatic payment, multiple branches |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Some e-KTP cards cannot be read | The product cannot be sold | Test both card types before promising clients |
| Data leak | Breach of law | Only a hashed value is stored |

### Decisions

| Decision | Reason |
| --- | --- |
| National ID numbers are not read | It needs official cooperation and carries high risk |
| One branch first | Limits cost and complexity |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included. 2 requirements are masked.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
