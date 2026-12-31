# 09. Olagon AI Gateway

[Versi Bahasa Indonesia](09-olagon-ai-gateway.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Olagon gives developers one API key for several AI models with prepaid credit.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | On hold |
| Stage | Requirements ready, product not built |
| Details | 20 functional and 5 non-functional requirements, 7 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Business design and requirements (20 functional requirements).
- **Not done:** Verified public service and customers.
- **Why:** Other products come first.
- **To do:**
  - [ ] Finish internal review
  - [ ] Test billing accuracy
  - [ ] Decide to continue or stop

## Part A. PRD (business analyst)

### Problems

- Developers struggle to pay for foreign APIs without an international credit card.
- Token bills can rise without warning.
- Keys are scattered and costs per project are unclear.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Quick to start | First request within 10 minutes of signing up |
| Active users | 20% of sign-ups successfully call the API |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Independent developer | Pay in rupiah and start quickly | Prepaid credit |
| Software house | Cost per client | Key per project |
| Company team | Control and invoices | Roles and logs |
| Admin | Prevent abuse | Limits and deactivation |

### Scope

- **First version:** accounts, keys, two model providers, prepaid credit, spending limits, and a dashboard.

### Business rules

1. Request content is not stored unless the user agrees.

## Part B. SRS (system analyst)

### Architecture

The API gateway forwards requests to providers, counts tokens, and deducts credit. Data is stored in PostgreSQL, rate limits in Redis, and the dashboard is built with React.

### Main flow

1. The user signs up and creates a key.
2. The user adds credit.
3. An app sends a request.
4. The gateway checks the key, limits, and credit.
5. The answer is passed on, then tokens and cost are recorded.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Accounts and keys

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Users sign up and verify their email | M |
| FR-02 | Users create, name, and revoke keys per project | M |
| FR-03 | A key is shown only once and stored as a hash | M |
| FR-04 | Users limit spending and IP addresses per key | M |

#### Request gateway

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-05 | One API address accepts the format developers commonly use | M |
| FR-06 | The system forwards requests to the chosen model, including streamed answers | M |
| FR-07 | The system limits the rate per key and plan | M |
| FR-08 | Masked: internal company details | S |
| FR-09 | The same answer can be served from cache when enabled | C |

#### Credit and billing

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-10 | Users add credit through QRIS, virtual account, or e-wallet | M |
| FR-11 | Credit is deducted by the tokens actually used | M |
| FR-12 | Requests are refused when credit or the spending limit runs out | M |
| FR-13 | The price of each model is shown before use | M |
| FR-14 | Duplicate payment notifications do not add credit twice | M |
| FR-15 | Users download payment receipts | S |

#### Monitoring and admin

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-16 | The dashboard shows tokens and cost per key, project, and day | M |
| FR-17 | The admin manages models, prices, and limits | M |
| FR-18 | The admin disables abusive accounts | M |
| FR-19 | A status page shows outages | S |
| FR-20 | Company users have team roles and an audit log | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | The gateway adds under 100 ms for 95% of requests |
| NFR-02 | Availability | 99.5% |
| NFR-03 | Accuracy | Token counts differ from the provider's by at most 1% |
| NFR-04 | Security | Hashed keys, TLS, rate limits, admin log |
| NFR-05 | Privacy | Only usage data is stored by default |

### Core data

| Data | Details |
| --- | --- |
| User, Team | role, status |
| ApiKey | hash, limits, project |
| Model, Price | provider, price, valid from |
| UsageEvent | tokens, cost, time, status |
| CreditLedger, Payment | in, out, balance, proof |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Call the API with a valid key | An answer is received and usage is recorded |
| UAT-02 | Use a revoked key | Rejected |
| UAT-03 | Credit runs out | Refused, and the balance does not go negative |
| UAT-04 | A payment notification is sent twice | Credit increases once |
| UAT-05 | The provider does not answer | A clear error, and no credit is deducted |
| UAT-06 | A project's spending limit is reached | Only that project stops |
| UAT-07 | Compare 1,000 uses with the provider's data | The difference meets NFR-03 |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Difficult payment | FR-10 | UAT-04 |
| Surprise bills | FR-04, FR-12 | UAT-03, UAT-06 |
| Cost per project | FR-02, FR-16 | UAT-01, UAT-06 |

## Part C. Plan (project manager)

The work plan, risks, and decisions for this project are internal and are not included.

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included. 1 requirement is masked.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
