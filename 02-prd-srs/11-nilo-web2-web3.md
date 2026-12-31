# 11. NILO Web2/Web3 platform (including HERO)

[Versi Bahasa Indonesia](11-nilo-web2-web3.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

The NILO website introduces the company to prospective clients and provides a separate Web3 layer. The public part comes first.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly, in progress |
| Stage | Prototype or application |
| Details | 37 functional and 8 non-functional requirements, 8 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS, an interactive prototype, and a website that went live in November 2026. Web testing and Web3 development are still in progress.
- **Not done:** Verified on-chain features and a security audit.
- **Why:** The website serves visitors first; Web3 features follow after testing.
- **To do:**
  - [ ] Finish website fixes
  - [ ] Run and record tests on the real website
  - [ ] Keep Web3 on a test network until audited

## Part A. PRD (business analyst)

### Problems

- Prospective clients have nowhere to check the company profile and services.
- Everyday visitors are confused by Web3 terms.

### Goals and measures

| Goal | Measure |
| --- | --- |
| A website people trust | Products that do not exist yet are labeled "Coming soon" |
| A fast website | Pages load in under 2 seconds |
| Safe Web3 | No features that handle funds before an audit and legal review |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Visitor | Understand the services | Home, services, contact |
| Prospective client | Get in touch | Contact form |
| Crypto wallet user | Log in without a password | Wallet connection |
| Admin | Update content | CMS |

### Scope

- **First version:** home, about, services, blog, contact, and a preview of wallet connection.

### Business rules

1. The website does not store users' private keys.
2. Users confirm every transaction in their wallet.
3. Smart contracts are audited before mainnet.
4. The visual identity is our own; other websites are only references for how features work.

## Part B. SRS (system analyst)

### Architecture

A React and TypeScript web app, Node.js API, PostgreSQL, and CMS. The Web3 layer is separate and uses a test network.

### Main flow

1. A visitor opens the home and services pages.
2. The visitor sends the contact form.
3. A Web3 user connects a wallet and signs a login message.
4. If the network is wrong, the system offers to switch.
5. If the wallet disconnects, public pages still work.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version. A dash (–) means the priority is not set yet.

#### NILO website v1.0

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-001 | Connect Wallet button: shown at the top right of the navbar; clicking it opens a RainbowKit window with wallet choices; supported wallets are MetaMask, Coinbase Wallet, and WalletConnect | – |
| FR-002 | SIWE (Sign-In With Ethereum): after connecting, users sign a message in their wallet to show that they own it; the server generates a nonce (a one-time random code that expires in 10 minutes) | – |
| FR-003 | Network switching: if the user is on the wrong network (such as Ethereum mainnet or Polygon), a banner says "You need to switch to Base L2 for this feature"; the "Switch Network" button switches automatically through Wagmi | – |
| FR-004 | Masked: internal company details | – |
| FR-005 | Masked: internal company details | – |
| FR-006 | Masked: internal company details | – |
| FR-007 | Masked: internal company details | – |
| FR-008 | Masked: internal company details | – |
| FR-009 | Masked: internal company details | – |
| FR-010 | Masked: internal company details | – |
| FR-011 | Masked: internal company details | – |
| FR-012 | Masked: internal company details | – |
| FR-013 | Masked: internal company details | – |
| FR-014 | Masked: internal company details | – |
| FR-015 | Masked: internal company details | – |
| FR-016 | Masked: internal company details | – |
| FR-017 | Masked: internal company details | – |
| FR-018 | Homepage: hero section with an animated headline, tagline, and call-to-action button; real-time counters for total projects, clients, and pool TVL (on-chain data); preview of 3–4 key services | – |
| FR-019 | About page: company profile, values, and founding story; team profile with photo, name, role, and social links; timeline of company milestones (managed in the CMS) | – |
| FR-020 | Masked: internal company details | – |
| FR-021 | Blog & Insights: articles managed in Sanity.io CMS (beginner-friendly interface); categories: Tech, Web3, AI, Workflow, Case Study; search, category filter, estimated reading time, and author | – |
| FR-022 | Contact page: standard Web2 form with name, email, message, and budget; a "Submit On-Chain" button for wallet users (redirects to NILO Request); social links to GitHub, LinkedIn, Twitter/X, Discord, and Telegram | – |

#### Advanced Web3 development

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-W3-01 | Masked: internal company details | M |
| FR-W3-02 | Masked: internal company details | M |
| FR-W3-03 | Masked: internal company details | M |
| FR-W3-04 | Masked: internal company details | M |
| FR-W3-05 | Masked: internal company details | S |
| FR-W3-06 | Masked: internal company details | M |
| FR-W3-07 | Masked: internal company details | M |
| FR-W3-08 | Masked: internal company details | S |
| FR-W3-09 | Masked: internal company details | S |
| FR-W3-10 | Masked: internal company details | S |
| FR-W3-11 | Masked: internal company details | M |
| FR-W3-12 | Masked: internal company details | S |

#### Company and help pages

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-W2-01 | Company pages (About, Careers, Blog, Brand Assets) are managed in a headless CMS so that non-engineers can update content | S |
| FR-W2-02 | The Help Center supports full-text search and article categories | S |
| FR-W2-03 | The Bug Bounty page links to an encrypted, spam-protected submission form | C |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | Pages in under 2 seconds; API in under 200 ms for 95% of requests |
| NFR-02 | Availability | 99.9% for public pages |
| NFR-03 | Capacity | 1,000 users at the same time |
| NFR-04 | Security | One-time login code valid for 10 minutes, request limits, input validation |
| NFR-05 | Smart contracts | Audit, emergency pause, and multi-party approval |
| NFR-06 | Network reliability | At least two RPC providers with automatic failover |
| NFR-07 | Transparency | All fees are shown before confirmation |
| NFR-08 | Maintainability | Test coverage of at least 80% for contracts and 70% for components |

### Core data

| Data | Details |
| --- | --- |
| Page, Article, Team | content and publishing status |
| ContactMessage | name, email, need |
| WalletSession | address, network, validity period |
| ServiceRequest, Badge | status and proof of work |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | Open all public pages without a wallet | They display fully on phone and desktop |
| UAT-02 | Send an empty contact form | Rejected with a clear message |
| UAT-03 | Connect a wallet on the wrong network | An offer to switch networks appears |
| UAT-04 | Reuse a login code that has been used | Rejected |
| UAT-05 | Disconnect the wallet | The public view returns without errors |
| UAT-06 | Check the product list | Products that do not exist yet are labeled "Coming soon" |
| UAT-07 | Masked: internal company details | Masked: internal company details |
| UAT-08 | One RPC provider goes down | Data can still be read through the second provider |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Clients need a profile | FR-018 to FR-022 | UAT-01, UAT-02 |
| Everyday visitors find Web3 confusing | FR-001, FR-003 | UAT-03, UAT-05 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 1. Public website | All Web2 pages |
| 2. Wallet | Connection and login on a test network |
| 3. Features that handle funds | Only if needed |
| 4. Mainnet | Limited release |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Smart contract vulnerability | Lost funds | Audit and emergency pause |
| A beginner team needs more time | The schedule slips | Small modules and tested libraries |

### Decisions

| Decision | Reason |
| --- | --- |
| Web2 comes first | It is closer to what prospective clients need |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included. 27 requirements are masked.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
