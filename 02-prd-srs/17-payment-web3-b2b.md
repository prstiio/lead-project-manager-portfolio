# 17. Web3 B2B payment

[Versi Bahasa Indonesia](17-payment-web3-b2b.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Idea for business payments using stablecoins.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | On hold |
| Stage | Study or concept |
| Details | 6 functional and 3 non-functional requirements, 3 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Early concept and a first PRD and SRS draft.
- **Not done:** Product.
- **Why:** Study only. Nothing is offered to the public.
- **To do:**
  - [ ] Finish internal review
  - [ ] Decide to continue or stop

## Part A. PRD (business analyst)

### Problems

- Payments between businesses across borders can be slow and hard to track.
- Invoices and payments often do not match.
- A wrong destination address is hard to undo.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Clear status | Every invoice shows its payment status |
| Easy matching | Payments link to invoices |
| Fewer mistakes | Amount, network, and address are confirmed |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Invoice issuer | Know that an invoice is paid | Invoice page |
| Payer | Correct payment details | Payment page |
| Finance team | Matching | Transaction report |

### Scope

- **First version:** invoices, test-network payments, status, and reports.
- **Not included yet:** real funds, holding user funds, and currency exchange.

### Business rules

1. The prototype runs only on a test network.
2. The system does not store users' private keys.
3. Payments with a wrong amount or network are flagged.
4. One transaction is used for one invoice only.

## Part B. SRS (system analyst)

### Architecture

The web app creates an invoice, the user pays from their wallet, then a block reader service matches the transaction with the invoice.

### Main flow

1. The issuer creates an invoice.
2. The payer checks the details.
3. The payer approves the transaction in their wallet.
4. The system waits for network confirmation.
5. The invoice status changes.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Users create an invoice with an amount and due date | M |
| FR-02 | Payers see the amount, network, and destination address | M |
| FR-03 | Payers approve the transaction in their own wallet | M |
| FR-04 | The system matches transactions with invoices | M |
| FR-05 | The system flags underpayment, overpayment, or the wrong network | M |
| FR-06 | Users download a transaction report | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | Private keys are never requested |
| NFR-02 | Reliability | The same transaction is not counted twice |
| NFR-03 | Clarity | Fees and network are shown before approval |

### Core data

| Data | Details |
| --- | --- |
| Invoice | parties, amount, due date, status |
| Transaction | code, network, amount, time |
| Matching | invoice, transaction, result |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | The payment matches the invoice | The status becomes paid |
| UAT-02 | The amount is too low | The status becomes underpaid |
| UAT-03 | The same transaction is sent twice | Counted once |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Status is hard to track | FR-04 | UAT-01 |
| Invoices do not match | FR-04, FR-05 | UAT-01, UAT-02 |

## Part C. Plan (project manager)

The work plan, risks, and decisions for this project are internal and are not included.

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
