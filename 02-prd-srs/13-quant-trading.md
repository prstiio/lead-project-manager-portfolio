# 13. Quant Trading

[Versi Bahasa Indonesia](13-quant-trading.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Study of rule-based trading, from data to backtesting.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | Learning |
| Stage | Study or concept |
| Details | 8 functional and 4 non-functional requirements, 4 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Study plan, learning notes, and backtesting practice.
- **Not done:** A strategy proven on new data, and verified live results.
- **Why:** It is a long-term study, not a source of income today.
- **To do:**
  - [ ] Test one strategy with costs included
  - [ ] Check it on unseen data
  - [ ] Paper trade for three months

## Part A. PRD (business analyst)

### Problems

- Trading ideas are often judged by feeling, not data.
- Past test results easily look good because they are fitted too closely to old data.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Tests can be repeated | The same data and rules give the same results |
| Honest results | Costs, the largest loss, and results on new data are always reported |
| Learn without risking money | Simulation runs before real money |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Me as a learner | Understand whether a rule works | Test report |
| Teammate | Recheck results | The same data and settings |

### Scope

- **First version:** price data, strategy rules, backtesting, risk reports, and simulation.
- **Not included yet:** managing other people's money, selling signals, and automatic real trades.

### Business rules

1. A strategy uses only data that was available at that time.
2. Transaction costs are always included.
3. Part of the data is kept only for the final test.
4. Simulation results are not described as real profit.

## Part B. SRS (system analyst)

### Architecture

A Python program reads price data, runs a strategy, applies risk limits, then writes a report. Every test stores its data and settings.

### Main flow

1. Data is collected and checked.
2. Strategy rules are written before testing.
3. The strategy is tested on past data.
4. Results are checked on unused data.
5. A strategy that passes moves to simulation.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | The system imports and checks price data | M |
| FR-02 | The user sets rules for entry, exit, and position size | M |
| FR-03 | The system calculates costs and price differences | M |
| FR-04 | The system runs a backtest | M |
| FR-05 | The system separates training data from test data | M |
| FR-06 | The report includes results, the largest loss, and the number of trades | M |
| FR-07 | The system stops the simulation when the loss limit is reached | S |
| FR-08 | The user compares several strategies | C |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Repeatability | The same test gives the same result |
| NFR-02 | Accuracy | Missing or duplicate data is reported |
| NFR-03 | Security | Account keys are not stored in the repository |
| NFR-04 | Clarity | The report separates tests, simulations, and real results |

### Core data

| Data | Details |
| --- | --- |
| Price | asset, time, open, high, low, close |
| Strategy | rules, version, settings |
| Simulated trade | time, direction, size, cost |
| Reports | results, risk, data period |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | The same test is run twice | Identical results |
| UAT-02 | The data has missing dates | A warning appears before the test |
| UAT-03 | Transaction costs are raised | Net results fall |
| UAT-04 | The loss limit is reached | The simulation stops |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Judging by feeling | FR-02, FR-04 | UAT-01 |
| Results look too good | FR-05, FR-06 | UAT-01 |
| Costs are ignored | FR-03 | UAT-03 |

## Part C. Plan (project manager)

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| A strategy fits only old data | Wrong conclusion | Test on new data |
| Using real money too soon | Losses | Simulate for at least three months |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
