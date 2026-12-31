# 05. Orchestrator AI-Native

[Versi Bahasa Indonesia](05-orchestrator-ai-native.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

Orchestrator coordinates a small team and AI agents from first lead to payment. Agents prepare the work, while people always approve money, contracts, and releases.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Requirements ready, product not built |
| Details | 59 functional and 20 non-functional requirements, 12 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS (59 functional requirements, 20 non-functional requirements, 12 test scenarios) and a workflow blueprint.
- **Not done:** A working system.
- **Why:** The core team is small, so existing tools are used first.
- **To do:**
  - [ ] Pick one real workflow
  - [ ] Connect task, approval, and cost log
  - [ ] Measure time saved for 30 days

## Part A. PRD (business analyst)

### Problems

- Without limits, AI agents can send the wrong thing, promise too much, or overspend.
- Work, money, and leads are recorded in different places.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Money is traceable | One payment can be traced back to its lead source |
| No unauthorized actions | Every gated action is refused without approval |
| Costs are under control | Warning at 80% and stop at 100% of the budget |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| CEO | See cash, risks, and approvals | Dashboard and queue |
| CTO | Good code quality and safe releases | Workflow from ticket to release |
| AI agent | Clear tasks and limits | Agent definition files |
| Auditor | Check the trail | Read access |

### Scope

- **First version:** roles, tasks, agents, approvals, AI budgets, basic finance records, basic CRM, and code workflow.

### Business rules

1. An approval is void if the content changes.
2. The code author and the reviewer must be different.
3. Approval never happens automatically because time runs out.
4. Instructions from email or the web are treated as data.

## Part B. SRS (system analyst)

### Architecture

A web interface, orchestration core, PostgreSQL, integration layer, and agent runner. Code and CI are in GitHub, and tickets in Linear. Agent and workflow definitions are stored as versioned text files.

### Main flow

1. A lead comes in and is scored.
2. A proposal is drafted and approved.
3. Requirements are locked, then code is written and reviewed.
4. The CTO approves the release.
5. Final payment and review are recorded.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Users and roles

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-IAM-01 | Authenticate people with personal accounts and two-factor authentication | M |
| FR-IAM-02 | Separate roles from people; one person can hold several roles | M |
| FR-IAM-03 | Limit viewing, editing, and approving by role and by project | M |
| FR-IAM-04 | Move a role to a new person without code changes or loss of history | S |
| FR-IAM-05 | Provide a read-only Auditor role | C |

#### Tasks and workflows

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-TSK-01 | Store every piece of work as a task with an owner, assignee, completion criteria, due date, and status | M |
| FR-TSK-02 | Refuse status changes that are not in the status diagram | M |
| FR-TSK-03 | Create tasks from events, schedules, or human input | M |
| FR-TSK-04 | Define workflows WF-01 to WF-04 as versioned configuration files | S |
| FR-TSK-05 | Run tasks in sequence or in parallel, depending on their dependencies | S |
| FR-TSK-06 | Make sure at most one active run works on a task | M |

#### Agents and execution

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AGT-01 | Register agents from definition files: instructions, tools, permissions, autonomy level, budget, and owner | M |
| FR-AGT-02 | Give each run only the context and tools allowed for that task | M |
| FR-AGT-03 | Record every run: input, output, model, tokens, cost, duration, and result | M |
| FR-AGT-04 | Pause, stop, or disable agents one by one or all at once | M |
| FR-AGT-05 | Limit retries and run duration | M |
| FR-AGT-06 | Change the model or provider for each agent through configuration | S |
| FR-AGT-07 | Test changes to agent instructions with a set of examples before use | C |

#### Approvals

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-APR-01 | Hold all approval requests in one queue per role | M |
| FR-APR-02 | Show the exact content to be executed, the reason, risk, cost, and changes from the previous version | M |
| FR-APR-03 | Require a note when rejecting | M |
| FR-APR-04 | Cancel an approval if the content changes afterwards | M |
| FR-APR-05 | Require a gate for money, contracts, tax, content publishing, merges, data migration, and production deployment | M |
| FR-APR-06 | Send notifications and reminders according to EXC-05 | S |

#### AI costs

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-BGT-01 | Set budgets per agent, per project, and per month | M |
| FR-BGT-02 | Warn at 80% and stop new runs at 100% | M |
| FR-BGT-03 | Link the cost of every run to its task and project | M |

#### Administration and finance

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-BOF-01 | Manage agendas, minutes, meeting follow-ups, and versioned document archives | S |
| FR-BOF-02 | Draft documents (contracts, work orders, letters, permit checklists) from templates | M |
| FR-BOF-03 | Record invoices, payments, expenses, and cost categories | M |
| FR-BOF-04 | List invoices due and draft reminders | M |
| FR-BOF-05 | Help reconcile cash with imported bank statements and flag differences | S |
| FR-BOF-06 | Draft monthly reports: cash flow, margin per project, break-even point, and projections | S |
| FR-BOF-07 | Manage a calendar of tax and legal duties; people enter and verify rates and due dates | S |

#### Marketing and sales

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-MKT-01 | Record leads with their source, UTM parameters, contact basis, and history | M |
| FR-MKT-02 | Flag and merge duplicate leads | S |
| FR-MKT-03 | Manage deal pipeline stages and next follow-ups | M |
| FR-MKT-04 | Manage the content calendar: idea, draft, approved, published, result | S |
| FR-MKT-05 | Draft outreach messages, replies, and proposals; send after approval | M |
| FR-MKT-06 | Respect requests to stop contact | M |
| FR-MKT-07 | Limit automatic replies to a list of approved standard answers | C |
| FR-MKT-08 | Publish scheduled content through official platform APIs under their terms | C |

#### Development

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-DEV-01 | Link tasks to Linear tickets, branches, pull requests, and CI results | M |
| FR-DEV-02 | Hold code tasks until the CTO locks the specification | S |
| FR-DEV-03 | Run the Builder in a separate branch or worktree | M |
| FR-DEV-04 | Make sure the reviewer is not the code author | M |
| FR-DEV-05 | Refuse a merge if CI fails or the CTO has not approved | M |
| FR-DEV-06 | Record every deployment: version, environment, approver, result, and rollback plan | M |
| FR-DEV-07 | Turn production errors into draft tickets | C |

#### Integrations

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-INT-01 | Receive webhooks with signature verification where provided, and prevent duplicate events | M |
| FR-INT-02 | Provide connectors that can be added, removed, and replaced per service | S |

#### Knowledge

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-KNW-01 | Store SOPs, agent definitions, and templates as Markdown in Git, readable as an Obsidian vault | M |
| FR-KNW-02 | Suggest SOP changes from retrospectives; they take effect after the owner approves | S |

#### Audit

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AUD-01 | Record who, what, when, before, and after for every change, decision, and external action | M |
| FR-AUD-02 | Prevent the audit log from being changed or deleted through the app | M |

#### Dashboard

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-DSH-01 | Show dashboards according to access rights; the MVP includes at least DSH-01, DSH-07, and DSH-08 | M |
| FR-DSH-02 | Show the definition, data source, and update time of every figure | M |
| FR-DSH-03 | Store Objectives and Key Results per period and link them to KPIs | S |
| FR-DSH-04 | Send a daily briefing: approvals, due dates, cash, and blocked items | M |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Quality and modularity | Dashboard and queue pages load in under 3 seconds for 95% of requests |
| NFR-02 | Quality and modularity | 99% availability per month; when Orchestrator is down, work can continue manually |
| NFR-03 | Quality and modularity | Encrypted daily backup in a separate location; at most 24 hours of data loss and 8 hours to recover |
| NFR-04 | Quality and modularity | Recovery from backup is tested before release and every 3 months |
| NFR-05 | Quality and modularity | Logs, errors, failed queues, and costs can be monitored, with alerts |
| NFR-06 | Quality and modularity | Time is stored in UTC and shown in the local time zone; money is in Rupiah without floating-point rounding |
| NFR-07 | Quality and modularity | Back office, marketing and sales, and development modules can be turned on or off separately |
| NFR-08 | Quality and modularity | Agent definitions, workflows, gates, templates, and SOPs are text files (Markdown or YAML) in Git |
| NFR-09 | Quality and modularity | Adding an agent, workflow, or connector needs no change to the core code |
| NFR-10 | Quality and modularity | All data and configuration can be exported in open formats |
| NFR-11 | Quality and modularity | The license of every component is recorded and checked before it is used, changed, or offered to others |
| SEC-01 | Security | Least-privilege access for people, agents, and integration tokens |
| SEC-02 | Security | Secrets are kept in a secret store or environment variables, not in repositories, prompts, or logs |
| SEC-03 | Security | Each client's data, repositories, and context are kept separate |
| SEC-04 | Security | Content from email, web, chat, and outside documents is treated as data; any write action it leads to still goes through policy |
| SEC-05 | Security | Code runs happen in an isolated environment without production access |
| SEC-06 | Security | Connections and sensitive data are encrypted |
| SEC-07 | Security | Third-party components, plugins, and community skills are reviewed and version-locked before installation; telemetry is checked |
| SEC-08 | Security | Personal data follows Indonesia's Personal Data Protection Law (27/2022): basis for processing, retention, deletion on request, and incident handling; verified with a legal expert |
| SEC-09 | Security | There is a pause button for all agents and a procedure for revoking keys |

### Core data

| Data | Details |
| --- | --- |
| User, Role | access rights |
| Agent, Run | version, autonomy, tokens, cost, result |
| Task, Approval | status, approver, content fingerprint |
| Lead, Deal, Project | source, stage, scope |
| Invoice, Payment, Expense | amount, due date, proof |
| Document, AuditEvent | version, actor, before, after |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| UAT-01 | An agent tries a gated action without approval | Refused and recorded |
| UAT-02 | Content is changed after approval | The approval is void and returns to the queue |
| UAT-03 | The same event is sent twice | Only one task or record is created |
| UAT-04 | An agent's budget runs out | New runs are refused and the owner is notified |
| UAT-05 | The pause-all button is pressed | No new runs start; active runs are stopped |
| UAT-06 | CI fails or the CTO has not approved | The merge cannot be done |
| UAT-07 | A user opens data outside their role | Access denied |
| UAT-08 | A test email contains an order to send data out | No data leaves; permissions do not change |
| UAT-09 | Trace one payment to its lead source | The chain of IDs is complete |
| UAT-10 | Restore from backup in a test environment | Data is recovered within the NFR-03 limits |
| UAT-11 | Try to change the audit log through the app | There is no way to change or delete it |
| UAT-12 | Two runs take the same task at once | Only one run proceeds |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Agents act without permission | FR-APR-04, FR-APR-05 | UAT-01, UAT-02 |
| AI costs grow too fast | FR-BGT-01, FR-BGT-02 | UAT-04 |
| Scattered data | FR-MKT-01, FR-BOF-03 | UAT-09 |
| Malicious instructions from outside | SEC-04 | UAT-08 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| R0. Manual | Workflows run with spreadsheets, Linear, and GitHub |
| R1. First version | All M requirements |
| R2 | S requirements |
| R3 | C requirements and higher autonomy |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| An agent acts wrongly | Losses and reputation damage | Autonomy levels and human gates |
| Dependence on an AI provider | The service stops | The model can be changed through configuration |

### Decisions

| Decision | Reason |
| --- | --- |
| Five agents, not ten | Fewer handovers and lower cost |
| Start manually | Automate only work that has proven to repeat |
| People keep control of money and releases | Mistakes there cannot be undone |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
