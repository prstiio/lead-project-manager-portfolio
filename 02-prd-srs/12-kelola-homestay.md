# 12. Kelola Homestay

[Versi Bahasa Indonesia](12-kelola-homestay.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Kelola Homestay brings reservations, guests, rooms, and income together in one page. The app already runs with sample data, but there is no record of use by a homestay manager.

![Kelola Homestay app with sample data](../04-images/12-kelola-homestay.png)

*Kelola Homestay app with sample data. Screen text is in Indonesian.*

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Prototype or application |
| Details | 20 functional and 4 non-functional requirements, 7 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Running web application with sample data, and a PRD and SRS (20 requirements).
- **Not done:** Acceptance test run and a homestay that uses it.
- **Why:** It needs user accounts and guest-data rules before real use.
- **To do:**
  - [ ] Run the seven test scenarios
  - [ ] Add owner and staff roles
  - [ ] Try it at one homestay for 30 days

## Part A. PRD (business analyst)

### Problems

- Notes in books or chats cause double bookings.
- Unpaid bills are easily missed.
- Owners do not know the profit per room.

### Goals and measures

| Goal | Measure |
| --- | --- |
| No double bookings | 0 conflicts |
| Bills are visible | Every unpaid balance appears on the dashboard |
| Easy reports | A report for the current month without manual calculation |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Owner | Know profit and occupancy | Reports |
| Caretaker | Manage daily guests | Reservations and calendar |
| Guest | A room that is truly available | Conflict prevention |

### Scope

- **First version:** one homestay, daily reservations, rooms, guests, money, reports, and custom modules.
- **Not included yet:** multiple branches, automatic payments, and links to booking platforms.

### Business rules

1. The check-out date must be after the check-in date.
2. Reservations last at most 14 nights.
3. A canceled reservation does not hold a room.
4. Payments stay on record even if the reservation is deleted.
5. The total equals the number of nights times the rate, plus other fees.

## Part B. SRS (system analyst)

### Architecture

A single-page app that stores data in a managed database and updates the display directly. If the database is unavailable, data lasts only in that view and the user is told.

### Main flow

1. The manager opens the calendar and picks a free date.
2. Guest details are entered.
3. The system checks for conflicts and calculates the total.
4. The guest checks in, pays, and checks out.
5. The monthly report is created.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Reservations

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | The manager creates a reservation with a guest, room, dates, rate, and extra fees | M |
| FR-02 | The system refuses a room with conflicting dates and names the guest and dates involved | M |
| FR-03 | The system refuses stays longer than 14 nights | M |
| FR-04 | Status moves between booked, staying, finished, and canceled | M |
| FR-05 | Deposits and final payments are recorded for each reservation | M |
| FR-06 | The manager searches and filters reservations | M |

#### Guests and rooms

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-07 | The manager stores guest details and stay history | M |
| FR-08 | A guest with a reservation cannot be deleted | M |
| FR-09 | The manager sets room type, capacity, rate, and status | M |
| FR-10 | A 21-day calendar shows free, occupied, and maintenance rooms | M |
| FR-11 | A room under maintenance cannot be booked | M |

#### Money and reports

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-12 | Income and expenses are recorded by category and payment method | M |
| FR-13 | The dashboard shows occupancy, arrivals, and unpaid bills | M |
| FR-14 | The monthly report shows profit, occupancy, and results per room | M |
| FR-15 | Transaction data can be downloaded as CSV | M |

#### Customization

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-16 | The manager hides menus without deleting data | M |
| FR-17 | The manager creates custom modules with chosen fields | M |

#### Proposed before public use

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-18 | Accounts and roles for owners and staff | S |
| FR-19 | Consent and a retention period for guest identity data | S |
| FR-20 | Link to booking platform calendars | C |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Ease of use | Comfortable on phone screens, with dark mode |
| NFR-02 | Security | User input is secured before it is displayed |
| NFR-03 | Honest status | Users are told when data has not been saved |
| NFR-04 | Privacy | Guest identity data needs access limits and a retention period before real use |

### Core data

| Data | Details |
| --- | --- |
| rooms | name, type, capacity, rate, status |
| guests | name, contact, identity, origin |
| reservations | guest, room, check-in, check-out, total, status |
| transactions | type, category, amount, reservation |
| features, entries | custom modules and entries |
| settings | homestay name |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Book a room on dates that are taken | Refused, showing the guest name and dates |
| UAT-02 | Book 15 nights | Rejected |
| UAT-03 | 3 nights x Rp250,000 + Rp50,000 | Total of Rp800,000 |
| UAT-04 | Pay part of the bill | The remaining balance appears on the dashboard |
| UAT-05 | Delete a guest who has a reservation | Rejected |
| UAT-06 | Cancel a reservation | The room is free again |
| UAT-07 | Download the monthly report | The amount matches the screen |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Double bookings | FR-02, FR-10 | UAT-01, UAT-06 |
| Missed bills | FR-05, FR-13 | UAT-04 |
| Unknown profit | FR-14, FR-15 | UAT-07 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 1. Acceptance tests | Seven scenarios are run |
| 2. One homestay | Used for 30 days |
| 3. Service package | Setup and maintenance |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Guest identity data | Privacy breach | Collect less data and limit access |
| Bookings from other platforms | Conflicts can still happen | Enter them manually first, then connect |
| One account is shared | It is unclear who made a change | Roles and logs |

### Decisions

| Decision | Reason |
| --- | --- |
| 14-night limit | The app is meant for daily rentals |
| Custom modules | Every homestay has different needs |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
