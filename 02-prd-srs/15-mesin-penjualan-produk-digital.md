# 15. Digital product sales engine

[Versi Bahasa Indonesia](15-mesin-penjualan-produk-digital.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

This document turns marketing into a measurable flow, from prospective buyer to payment.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly, in progress |
| Stage | Requirements ready, product not built |
| Details | 43 functional and 9 non-functional requirements, 7 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS (43 functional requirements), sales scripts, and social content that is already published.
- **Not done:** Lead tracking, dashboard, and first sale.
- **Why:** The first product must be ready before sales tools are built.
- **To do:**
  - [ ] Sell the first product to a small network
  - [ ] Record leads in a spreadsheet
  - [ ] Automate only what repeats

## Part A. PRD (business analyst)

### Problems

- Content is made without knowing which pieces bring buyers.
- Prospective buyers get late replies.
- Ads can easily use up money before the offer is proven.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Fast response | 90% of prospective buyers get a reply within 5 minutes during working hours |
| Clear source | Every prospective buyer can be tracked to the final outcome |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Owner | Weekly decisions | Dashboard |
| Marketer | Content schedule and results | Calendar and tracking |
| Salesperson | Follow-up | List of prospective buyers |
| Affiliate | Commission | Unique link |

### Scope

- **First version:** one product, organic content, a sales page, a list of prospective buyers, payment links, and weekly targets.
- **Not included yet:** large ad spending, many products at once, and crypto promotion.

### Business rules

1. No ads before the offer, evidence, and sales flow are ready.
2. One product and one main channel at a time.
3. Every lost sale must have a reason.
4. Messages go only to people who agreed to receive them.

## Part B. SRS (system analyst)

### Architecture

The sales page sends prospective buyers to the CRM list. n8n notifies the person in charge, and payments update the status. The dashboard reads the same data.

### Main flow

1. Research and interview prospective buyers.
2. Prepare messages and content.
3. Visitors reach the sales page.
4. Prospective buyers are recorded and answered.
5. Payment is received and the buyer is guided.
6. Results are reviewed every week.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Brand

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-BR-01 | The system stores a brand brief per product: ideal customer profile, promised result, key message, tone, and evidence. | M |
| FR-BR-02 | Asset library (logos, colors, templates, testimonials, case studies) with versions and product labels. | S |
| FR-BR-03 | Social proof board: every testimonial or case study has a source and permission to publish. | S |

#### Content

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-CT-01 | Weekly content calendar per channel with pillar, status (idea, draft, review, scheduled, published), and person in charge. | M |
| FR-CT-02 | Standard UTM generator (source, medium, campaign, content) for consistent attribution. | M |
| FR-CT-03 | Review and approval before publishing; compliance checklist (claims, ad policies). | S |
| FR-CT-04 | Performance tracking per asset (reach, engagement rate, clicks, leads) linked to KPIs. | S |

#### Sales page

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-LP-01 | Landing page template per product with blocks for promised result, evidence, demo, price, FAQ, and call to action. | M |
| FR-LP-02 | Lead form and WhatsApp button that capture UTM, device, and consent. | M |
| FR-LP-03 | Pixel and conversion API setup with standard events (view, lead, checkout, purchase). | M |
| FR-LP-04 | A/B testing for titles and calls to action; conversion rate report per variant. | S |
| FR-LP-05 | Monitor page speed and mobile display. | S |

#### Ads

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AD-01 | Campaign register: goal, audience, creative, daily or monthly budget, and target cost per lead. | M |
| FR-AD-02 | Import daily costs and results from ad platforms (manual CSV in phase 1, API in phase 2). | M |
| FR-AD-03 | Automatic stop or scale rules, shown as recommendations and warnings | S |
| FR-AD-04 | Hard budget cap; warnings at 80% and 100% used. | M |

#### Prospective buyers

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-CRM-01 | Record leads from forms, WhatsApp, and imports; remove duplicates by phone number or email. | M |
| FR-CRM-02 | Lead score based on profile, source, and behavior; automatic MQL/SQL assignment. | S |
| FR-CRM-03 | Pipeline with stages, notes, history, and a timestamp for each move. | M |
| FR-CRM-04 | Notify the person in charge of a new lead, with an alarm if there is no response within 5 working-hour minutes. | M |
| FR-CRM-05 | Automatic follow-up sequence (WhatsApp/email) with opt-in and a stop option. | S |
| FR-CRM-06 | Segments and tags by product, source, and stage. | S |

#### Closing sales

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-CL-01 | Create quotes and invoices from templates per product. | M |
| FR-CL-02 | Payment links (QRIS/virtual account/e-wallet) and automatic payment status. | M |
| FR-CL-03 | Library of answers to objections (price, trust, time, competitors) available from the CRM. | S |
| FR-CL-04 | Closed Lost needs a reason; win/loss report per product. | M |
| FR-CL-05 | Demo scheduling and automatic reminders to raise attendance. | S |

#### New and existing customers

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-ON-01 | Onboarding sequence per product (days 0, 1, 3, 7) and activation tracking. | M |
| FR-ON-02 | Track usage, churn, and triggers for upgrade offers. | S |
| FR-ON-03 | Automatic NPS/CSAT surveys and testimonial requests after a success moment. | S |

#### Affiliates

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AF-01 | Partner registration and unique links or codes. | S |
| FR-AF-02 | Track clicks, leads, and sales per partner; commission only for valid sales. | S |
| FR-AF-03 | Partner dashboard, commission rules, and commission payment records. | C |

#### Targets and measures

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-OK-01 | Create Objectives and Key Results per quarter, product, and owner. | M |
| FR-OK-02 | Key Results can link to system metrics (leads, cost per lead, close rate, CAC, activation) so values fill in automatically. | M |
| FR-OK-03 | Weekly check-in: current value, confidence score 0–10, and notes on obstacles. | M |
| FR-OK-04 | Funnel dashboard from impression to closing, filtered by product, channel, and period. | M |
| FR-OK-05 | Automatic calculation of CAC, LTV, LTV/CAC, ROAS, and payback. | S |
| FR-OK-06 | Warnings when a KPI leaves its range (high cost per lead, slow response, falling close rate). | S |
| FR-OK-07 | End-of-quarter OKR scoring (0.0–1.0) and report export. | S |

#### Automation

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AU-01 | Orchestrate flows (new lead, notification, follow-up, reminder) with n8n or a similar tool. | M |
| FR-AU-02 | Daily and weekly KPI summaries sent automatically (WhatsApp/email). | S |
| FR-AU-03 | Log every automation and handle failures with retries. | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | Authentication, role-based access (owner, marketing, sales, partner), encryption in transit and at rest, and an audit log of data changes. |
| NFR-02 | Privacy | Compliance with Indonesia's Personal Data Protection Law: explicit consent, rights to delete and export data, data minimization, and message opt-out. |
| NFR-03 | Performance | Landing page LCP &lt; 2.5 seconds on 4G; the dashboard loads 12 months of data in &lt; 3 seconds. |
| NFR-04 | Availability | 99.5% target for the landing page and lead form; daily data backup. |
| NFR-05 | Data reliability | Consistent UTM attribution; lead deduplication; idempotent payment webhooks. |
| NFR-06 | Scalability | Handles 10x more leads without major architecture changes. |
| NFR-07 | Observability | Logs, metrics, and alerts for failed automations and integrations. |
| NFR-08 | Usability | Mobile responsive; Indonesian interface; daily work done within 15 minutes. |
| NFR-09 | Messaging compliance | WhatsApp and email go only to contacts who opted in and follow platform policies. |

### Core data

| Data | Details |
| --- | --- |
| Product, Segment | problem, promise, evidence |
| ContentAsset, Campaign | channel, schedule, results |
| Lead, Interaction, Deal | source, stage, reason |
| Payment, Customer | status, activation |
| AffiliatePartner, Commission | code, commission |
| Objective, KeyResult, CheckIn | target, value, obstacles |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Fill in the form from a coded link | The prospective buyer is recorded with the source |
| UAT-02 | The same number fills in the form twice | The data is merged |
| UAT-03 | No reply within 5 minutes during working hours | An alarm is sent |
| UAT-04 | Close a lost sale without a reason | Rejected |
| UAT-05 | A payment succeeds | The status changes and the starter guide is sent |
| UAT-06 | 100% of the ad budget is used | Warning and stop |
| UAT-07 | A person asks not to be contacted | They are left out of the next message |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Content is not measured | FR-CT-02, FR-CRM-01 | UAT-01 |
| Slow response | FR-CRM-04 | UAT-03 |
| Wasted ad spending | FR-AD-04 | UAT-06 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 2. Evidence and reviews | Honest reviews and better messages |
| 3. Social channels | Sell on accounts that are ready |
| 4. Small ads | Message testing |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Too many channels | None of them grow | One main channel |
| Wrong health claims | Readers are harmed | Every claim has a source |

### Decisions

| Decision | Reason |
| --- | --- |
| Ads are on hold | The offer is not proven yet |
| The main product is now a book | It is closest to a sale |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
