# 18. NILO Agri Suite (FarmCloud, FarmRetail, Trade, Pay)

[Versi Bahasa Indonesia](18-nilo-agri-suite.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Idea for a set of farm business tools in four parts.

**Note:** this is an early draft written on 31 December 2026. It has not been checked with prospective users.

## Summary

| Item | Details |
| --- | --- |
| Document type | Early PRD and SRS draft |
| Result so far | Not yet |
| Stage | Study or concept |
| Details | 8 functional and 4 non-functional requirements, 4 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** Concept and a first PRD and SRS draft.
- **Not done:** User validation and prototype.
- **Why:** Other products come first.
- **To do:**
  - [ ] Describe the problem of one farmer group
  - [ ] Choose one of the four parts
  - [ ] Review the draft with users

## Part A. PRD (business analyst)

### Problems

- Records of planting, harvest, and sales are often separate.
- Farmers find it hard to know the cost and result of each field.
- Harvest stock and buyer orders do not always match.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Records in one place | Harvests, stock, and sales can be traced |
| Costs are visible | Every field has a record of costs and results |
| Start small | One farmer group uses one part first |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Farmer | Record easily | FarmCloud |
| Farm shop | Stock and sales | FarmRetail |
| Buyer | Find harvests | Trade |
| Group administrator | Payment records | Pay |

### Scope

- **First version:** FarmCloud for field, activity, cost, and harvest records.
- **Not included yet:** FarmRetail, Trade, and Pay until FarmCloud is proven in use.

### Business rules

1. Every harvest links to one field.
2. Stock sold cannot exceed available stock.
3. Farmer data is shared only after the farmer agrees.
4. Pay only records payments in the early stage.

## Part B. SRS (system analyst)

### Architecture

The four parts use the same user, field, and product data. Each part can be turned on separately.

### Main flow

1. The farmer records a field.
2. Activities and costs are recorded during the growing season.
3. The harvest becomes stock.
4. Stock is sold through a shop or to a buyer.
5. Payment is recorded.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Main requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | FarmCloud: farmers record fields and crops | M |
| FR-02 | FarmCloud: farmers record activities and costs | M |
| FR-03 | FarmCloud: farmers record the harvest of each field | M |
| FR-04 | FarmCloud: the system summarizes costs and results | M |
| FR-05 | FarmRetail: shops record stock and sales | S |
| FR-06 | Trade: farmers offer harvests and receive orders | C |
| FR-07 | Trade: buyers see where a harvest came from | C |
| FR-08 | Pay: administrators record payments and remaining bills | C |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Ease of use | Simple language and large buttons on phones |
| NFR-02 | Resilience | Records can be made without internet |
| NFR-03 | Privacy | Farmers decide which data to share |
| NFR-04 | Modularity | Each part can be used separately |

### Core data

| Data | Details |
| --- | --- |
| Field | general location, area, crop |
| Activity | type, date, cost |
| Harvest and stock | field, amount, quality |
| Sales and payments | buyer, amount, status |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | A harvest is recorded without choosing a field | Rejected |
| UAT-02 | A sale exceeds the stock | Rejected |
| UAT-03 | A record is made without internet | Saved and sent later |
| UAT-04 | A farmer has not agreed to share data | Buyers do not see the farmer's personal data |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Separate records | FR-01, FR-03 | UAT-01 |
| Unknown costs | FR-02, FR-04 | UAT-03 |
| Stock and orders do not match | FR-05, FR-06 | UAT-02 |

## Part C. Plan (project manager)

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Farmers have no time to record | Empty data | Keep records as short as possible and offer guidance |
| All four parts are built at once | None of them gets finished | Start with FarmCloud |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

This draft was prepared with AI help and still needs my review.
