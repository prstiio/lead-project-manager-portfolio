# 10. e-Meterai distributor

[Versi Bahasa Indonesia](10-distributor-e-meterai.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

This portal helps users buy electronic stamps and apply them to digital documents.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | On hold |
| Stage | Requirements ready, product not built |
| Details | 34 functional and 8 non-functional requirements, 7 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS (34 functional requirements).
- **Not done:** Application.
- **Why:** Other products come first.
- **To do:**
  - [ ] Finish internal review
  - [ ] Interview potential buyers
  - [ ] Decide to continue or stop

## Part A. PRD (business analyst)

### Problems

- Stamping by hand is slow for large numbers of documents.
- Companies need to connect stamps to their document systems.
- Resellers need clear reports and prices.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Fast purchase | Under 5 seconds, excluding the distributor API's time |
| Every transaction can be audited | 100% leave a trail |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Individual | Buy single stamps | Purchase and stamping |
| Company | Large volume | Bulk upload and API |
| Reseller | Resell | Prices and commission |
| Admin | Compliance | Approval and audit |

### Scope

- **First version:** verified accounts, single purchases, PDF stamping, verification, reports, and audit.

### Business rules

1. Serial numbers come only from an official distributor.
2. A failed stamping must not use up a serial number without recovery.
3. User documents are kept only for the agreed period.

## Part B. SRS (system analyst)

### Architecture

The web app uses a stamp provider's service. Documents are stored encrypted, and failed requests are retried without buying twice.

### Main flow

1. The user is verified.
2. The user buys a stamp.
3. The system requests a serial number from the distributor.
4. The user uploads a document and chooses the position.
5. The final document is archived and can be verified.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Accounts

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-1.1 | Register as an individual, company, or reseller | M |
| FR-1.2 | Verify identity and business documents | M |
| FR-1.3 | Two-step login for companies and resellers | M |
| FR-1.4 | Roles and access rights | M |

#### Balance and payment

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-2.1 | Top up through virtual account, e-wallet, or card | S |
| FR-2.2 | Transaction and balance history | M |
| FR-2.3 | Automatic invoices and tax documents | S |
| FR-2.4 | Automatic matching with the payment gateway | M |

#### Purchase

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-3.1 | Single purchase | M |
| FR-3.2 | Bulk purchase through CSV | S |
| FR-3.3 | Request serial numbers from the official distributor's API | M |
| FR-3.4 | Store serial numbers and their status | M |

#### Stamping

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-4.1 | Upload a PDF | M |
| FR-4.2 | Set the position manually or from a template | M |
| FR-4.3 | Certified digital signature when needed | C |
| FR-4.4 | QR code for verification | M |
| FR-4.5 | Download and archive the final document | M |

#### Reseller

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-5.1 | Tiered prices | S |
| FR-5.2 | Commission and sales dashboard | S |
| FR-5.3 | Own logo and domain | C |
| FR-5.4 | Quota and credit limits | S |

#### Company API

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-6.1 | API for purchase and stamping | S |
| FR-6.2 | Documentation and key management | S |
| FR-6.3 | Status webhook | S |
| FR-6.4 | Rate limit and log per key | S |

#### Verification, reports, and support

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-7.1 | Authenticity check page without login | M |
| FR-8.1 | Sales, quota, and stock reports | M |
| FR-8.2 | Export to Excel, CSV, and PDF | S |
| FR-8.3 | Panel for account approval, prices, and monitoring | M |
| FR-8.4 | Audit trail for all transactions | M |
| FR-9.1 | Notifications for purchases, stamping, and low balance | S |
| FR-9.2 | Expiry notifications where they apply | C |
| FR-10.1 | Support tickets or chat | S |
| FR-10.2 | Guides and questions and answers | M |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | TLS 1.2+, data encryption, OWASP Top 10 protection |
| NFR-02 | Performance | Purchase in under 5 seconds, excluding the distributor API |
| NFR-03 | Capacity | Handles seasonal peaks with a queue |
| NFR-04 | Availability | 99.5% |
| NFR-05 | Audit | Transaction logs cannot be changed |
| NFR-06 | Compliance | Stamp duty and data protection rules |
| NFR-07 | Ease of use | Comfortable on phone and desktop |
| NFR-08 | Connectivity | REST API and JSON |

### Core data

| Data | Details |
| --- | --- |
| User, Organization | role, verification status |
| Order, Payment | amount, status, proof |
| StampSerial | number, status, document |
| Document | file, position, result, retention period |
| Reseller, Commission | tier, quota, commission |
| AuditLog | actor, document, time |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Buy one stamp | The serial number is saved with an unused status |
| UAT-02 | The distributor API fails after payment | The order is held and retried, and is not bought twice |
| UAT-03 | Stamp a PDF | The final document downloads and the QR code can be read |
| UAT-04 | Use a serial number that is already used | Rejected |
| UAT-05 | Check an unknown serial number | A "not found" message appears |
| UAT-06 | An unverified account tries a bulk purchase | Rejected |
| UAT-07 | Change a transaction log | There is no way to do it |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Many documents | FR-3.2, FR-6.1 | UAT-02 |
| Authenticity | FR-4.4, FR-7.1 | UAT-03, UAT-05 |
| Compliance | FR-1.2, FR-8.4 | UAT-06, UAT-07 |

## Part C. Plan (project manager)

The work plan, risks, and decisions for this project are internal and are not included.

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
