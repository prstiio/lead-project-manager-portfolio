# 04. AI Life Assistant Orchestra

[Versi Bahasa Indonesia](04-ai-life-assistant-orchestra.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

This app brings together schedules, habits, and reviews across six sides of health. Scores follow fixed rules, while AI only explains and suggests.

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Prototype or application |
| Details | 86 functional and 10 non-functional requirements, 21 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** SRS (86 functional requirements, 21 test scenarios), a web prototype, and automated tests recorded as passing in December 2026.
- **Not done:** Public release and real users.
- **Why:** Public work waits until a simpler digital product proves demand.
- **To do:**
  - [ ] Finish acceptance tests
  - [ ] Try it with a small group
  - [ ] Decide after the first product's sales result

## Part A. PRD (business analyst)

### Problems

- Schedules, exercise, worship, and goals are spread across many apps.
- Habit apps record ticks but do not show the effect.
- Goals are often set without looking at available time and energy.

### Goals and measures

| Goal | Measure |
| --- | --- |
| People keep using it | At least 8 of 20 beta participants are active in week four |
| Light to use | The daily check takes at most 30 seconds |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Busy professional | Focus without exhaustion | Schedule and work mode |
| Religious amateur athlete | Training, worship, and work in balance | A schedule that follows prayer times |
| Student preparing for a test | Study and exam path | Skill packs |
| Person looking for meaning | Reflective habits | Life plan and reflection |

### Scope

- **First version:** accounts, life plan, habits, schedule, in-app reminders, reviews, and an ideal profile on the web.
- **Not included yet:** phone app, desktop app, skill pack marketplace, and Strava data for AI.

### Business rules

1. Every habit must have an expected effect that can be measured.
2. Missing a habit twice in a row triggers the minimum version, not a restart.
3. In survival mode, new challenges are frozen.
4. Effects are not shown until there are 14 days of data.
5. The app does not give medical diagnoses or religious rulings.
6. Program changes wait for the user's approval, except for a lighter load in survival mode.

## Part B. SRS (system analyst)

### Architecture

The SRS proposes a React web app, NestJS and FastAPI services, and PostgreSQL. The working prototype uses FastAPI and React. The scoring, mode, effect, and decision engines are separate from the language model so that results can be checked.

### Main flow

1. First assessment of the six pillars.
2. The user writes a vision and goals.
3. Habits and schedules are created with a minimum version.
4. The user records progress every day.
5. The system reviews weekly and suggests continuing, reducing, or retesting.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version. A dash (–) means the priority is not set yet.

#### Method and assessment

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-MTH-01 | The system runs the RESET-6 cycle as a step-by-step workflow, with the status of each step (R, E, S, E, T) shown on the "My Journey" screen. | M |
| FR-MTH-02 | Holistic Check at onboarding: 6 core items (0–10 per pillar) plus optional follow-up items per pillar; done in ≤ 5 minutes. | M |
| FR-MTH-03 | 14-day baseline: the system collects device data and check-ins before setting outcome targets, while the habit Trial stage runs. | M |
| FR-MTH-04 | Masked: internal company details | M |
| FR-MTH-05 | The system identifies the lever pillar (the lowest score, or the one that most affects other pillars in the data) and suggests it as a priority. | S |
| FR-MTH-06 | Regular instruments: WHO-5 (every 2 weeks), PSS-10 (monthly, license check needed), UCLA-3 (monthly), SRBAI (per block per habit), and a flourishing index (quarterly). | S |
| FR-MTH-07 | "Old automatic patterns" questionnaire (adapted from Dispenza): users mark old thoughts, emotions, and behaviors they want to leave behind; used in the evening reflection. | C |

#### Life plan

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-BLP-01 | Users freely write and edit their vision, mission, values, and life goals, per pillar and overall. | M |
| FR-BLP-02 | Life goals can be programmed: each goal can be broken down into an Objective, KRs, KPIs, habits, and schedule items through a wizard or natural language. | M |
| FR-BLP-03 | Objective advice: AI compares the Blueprint with data (available time, pillar condition, adherence history) and reports conflicts, for example "a goal of 15 study hours a week conflicts with your average of 9 free hours". Every suggestion shows its supporting data and confidence. | M |
| FR-BLP-04 | Future-self statement per pillar: how the person thinks, feels, and acts; used in the morning practice. | S |
| FR-BLP-05 | Blueprint version history and comparison between versions. | S |
| FR-BLP-06 | Weekly alignment check: percentage of time and schedule items that support the user's values and OKRs versus those that do not. | S |

#### Objectives and key results

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-OKR-01 | Users create Objectives per quarter and per pillar (or across pillars) with 2–4 KRs. | M |
| FR-OKR-02 | Every KR must link to a KPI Target (baseline, target, due date, weight, MMC). | M |
| FR-OKR-03 | AI validates OKRs: measurable, time-bound, realistic for the user's capacity, safe (guardrail), and at most 3 active priority Objectives. | M |
| FR-OKR-04 | KR and Objective scores are calculated automatically (0.0–1.0) and shown with a status (on track / at risk / off track). | M |
| FR-OKR-05 | Quarterly review: final scores, lessons, suggested next OKRs, and options to continue, stop, or change. | M |
| FR-OKR-06 | OKR templates per pillar and per Skill Pack. | S |

#### Habits

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-HAB-01 | A habit has a name, weighted pillars, an "if–then" trigger (time/routine/location), a minimum version, an ideal version, a suggested time (morning by default), an enjoyment rating, and a required Impact Hypothesis. | M |
| FR-HAB-02 | Habits can be created from natural language, for example "I want a morning walk so I can focus at work" → habit + hypothesis "morning walk → better afternoon focus". | S |
| FR-HAB-03 | Limit on new active habits: at most 3 in STABLE/EXPLORE mode, 0 in SURVIVAL mode. | M |
| FR-HAB-04 | Every habit runs in the Challenge Ladder; the stage status, day number, and conditions for moving up are visible. | M |
| FR-HAB-05 | "Never miss twice" rule: after 2 misses in a row, the system offers a 3-day minimum version and asks about obstacles; there is no automatic reset. | M |
| FR-HAB-06 | Automatic 4-item SRBAI survey on days 21, 42, and 66, and per block. | M |
| FR-HAB-07 | Suggestions for habit stacking and environment design (for example "put your shoes out the night before"). | S |

#### Step-by-step challenges

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-CHL-01 | Ready-made challenges: 7, 21, 30, 66, and 90 days, a 7–30 day "digital reset", and an optional hard challenge with a risk warning. | S |
| FR-CHL-02 | Custom challenges: duration, rules, linked habits, and rules for missed days. | S |

#### Habit effects

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-IMP-01 | Masked: internal company details | M |
| FR-IMP-02 | Estimates appear after ≥ 14 days of data and ≥ 4 days in each condition, with an uncertainty range and a "personal association" label. | M |
| FR-IMP-03 | Masked: internal company details | S |
| FR-IMP-04 | Personal ABAB Experiment (7+7+7+7 days): users choose a habit and an indicator; the system schedules the phases, sends reminders, and reports Bayesian results (probability of a positive effect). | S |
| FR-IMP-05 | Effect card on each habit: "Days with a morning walk: afternoon focus +0.6 on average (range +0.2 to +1.0)". | M |
| FR-IMP-06 | If a habit shows no effect after the Automation stage, the system suggests changing it, replacing it, or keeping it for a non-KPI reason (such as the value of worship). | S |
| FR-IMP-07 | Synergy and conflict matrix between pillars: habits that raise one pillar but lower another are flagged. | C |

#### Review decisions

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-EVL-16 | mode_downshift decision: when the mode changes to SURVIVAL, the program moves to the minimum version automatically (auto-apply is allowed), with a notification and an undo option. | M |
| FR-EVL-17 | ladder_up / ladder_extend decision per habit, based on the Challenge Ladder conditions. | M |
| FR-EVL-18 | swap_habit decision when the Impact Score is not meaningful after the Automation stage despite high adherence. | S |
| FR-EVL-19 | The quarterly report combines OKR scores, the Holistic Score, flourishing, and lessons. | M |

#### Daily practice

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-DLY-01 | Morning flow: worship or silence (per the Religion Profile), a 5-minute audio-guided mental rehearsal from the future-self statement, today's intention, and a mood and energy check-in. | M |
| FR-DLY-02 | Evening flow: 3 reflection questions (what went well, an old pattern and its trigger, one change for tomorrow), by text or voice. | M |
| FR-DLY-03 | Meditation library: breathing, gratitude, body scan, and future-self visualization; 3–20 minutes each; effects measured through IMP. | S |
| FR-DLY-04 | One-tap "minimum viable day" for SURVIVAL mode. | M |

#### AI coach

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AIC-08 | Required format for advice: recommendation, reason, supporting data (figures and period), related goal, confidence (high/medium/low), and alternatives. | M |
| FR-AIC-09 | The coach adapts its style to the mode: SURVIVAL = supportive and minimal; STABLE = consistent; EXPLORE = challenging. | M |
| FR-AIC-10 | The coach refuses to give diagnoses, fatwas, or unsafe body targets, and refers users to a professional when needed. | M |

#### Ideal profile and gaps

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-IDL-01 | The system provides a library of basic ideals per pillar: indicators, ideal values, direction, data source, safe limits, onboarding input, and Fundamental and Advanced skills. | M |
| FR-IDL-02 | Users fill in an Ideal Profile per pillar: aspiration (free text), optional personal targets per indicator, and a priority of 1–3. Indicators without a personal target use the basic ideal. | M |
| FR-IDL-03 | Target guardrail: personal targets outside safe limits are rejected with a reason (for example sleep &lt; 6 hours). Personal targets below the basic ideal are accepted with a warning. | M |
| FR-IDL-04 | The system calculates each indicator's current condition from check-ins, measurements, and reflections over the last 7 days. Indicators without data are marked "no data yet", not treated as zero. | M |
| FR-IDL-05 | Masked: internal company details | M |
| FR-IDL-06 | Priority recommendation: the pillar with the largest gap (among pillars with data) is suggested as the focus; the user's own priority breaks ties. | M |
| FR-IDL-07 | Pillar skill level 1–5 based on evidence. The level is shown with its reason and the next condition for moving up. | M |
| FR-IDL-08 | The coach receives gaps and levels only from data with ai_allowed = true; values from restricted sources (such as Strava) are not used in the AI context. | M |
| FR-IDL-09 | A gap can be turned into an Objective/KR with one tap: baseline = current condition, target = ideal. | S |

#### Schedule

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-AGD-01 | Users create, change, and archive schedule items (title, HH:MM time, duration, optional pillar). At most 60 active items per user; archiving does not delete status history. | – |
| FR-AGD-02 | Three item types: fixed (set time), anchor (follows another activity, for example "after Fajr prayer"; anchor text required, time is only an estimate), and conditional (runs only in selected modes). | – |
| FR-AGD-03 | Repetition: once, daily, or weekly; interval 1–52, choice of days (0 = Monday … 6 = Sunday), optional end date. Invalid rules are rejected with a clear message. | – |
| FR-AGD-04 | Daily view: items for that date, sorted by time, with their status and a "postponed by mode" marker. | – |
| FR-AGD-05 | Status per occurrence: Done, Skip, or Replace, with a short note. "Add" means creating a new item. Status cannot be set for future dates or dates outside the schedule. | – |
| FR-AGD-06 | Schedule items can link to the user's own habits and Key Results. Marking a linked item Done also logs the habit (and updates the Challenge Ladder). | – |
| FR-AGD-07 | Evaluation Day: one weekly "weekly review" item (Sunday 09:00, essential) is created once per user (idempotent). | – |

#### Reminders

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-NTF-01 | Three reminder levels: 0 early reminder (10 minutes before by default), 1 time to act, 2 escalation (15 minutes after by default; 0 turns it off). | – |
| FR-NTF-02 | Follows the mode: in survival mode, non-essential items and conditional items outside their mode are postponed; remaining reminders suggest the minimum version. | – |
| FR-NTF-03 | Reminders stop once Done, Skip, or Replace is recorded, and expire 180 minutes after the item's time. | – |
| FR-NTF-04 | The client sends the user's time (?at=HH:MM); if it is empty, server time (UTC) is used. Push notifications and local alarms are not part of this MVP. | – |

#### Personal review

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-REV-01 | Three review periods: week (7 days), block (28 days), and quarter (91 days), each with the next review date. | – |
| FR-REV-02 | Adherence per habit in that period (today's unrecorded habits do not count as missed). | – |
| FR-REV-03 | Mood and energy in this period are compared with the previous period of equal length. The report calls this a comparison of two periods, not proof of cause and effect. | – |
| FR-REV-04 | Holistic score, score of each OKR this quarter, focus pillar (largest gap to the ideal), and a summary of schedule adherence (done, skipped, replaced, not recorded). | – |
| FR-REV-05 | Decisions per habit follow the evaluation rules, with reasons and a "personal association" effect label. | – |
| FR-REV-06 | Data quality warning: if check-ins cover less than half the period (at least 3 days), the report says the results are still weak. | – |

#### Skill packs

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-SKP-01 | Built-in Skill Pack catalog: English (general, TKBI, TOEFL ITP, IELTS), Productivity & Deep Work, Public Speaking, Programming/Web Dev, AI Automation (n8n), Personal Finance, Swimming/Running/Cycling Technique, Tajwid (without fatwas), and Leadership. | M |
| FR-SKP-02 | Custom Skill Packs from natural language; AI drafts a manifest (subskills, rubric, KPIs, sources) for approval. | M |
| FR-SKP-03 | Skill Pack manifests are data-based (JSON), so new packs can be added without redeploying. | M |
| FR-SKP-04 | Every pack must have three layers of KPIs: input (hours, adherence), process (quiz scores, card retention), and outcome (exam or simulation scores, core mastery, real output). | M |
| FR-SKP-05 | Packs link to weighted pillars (Mental 1.0 by default; can be changed, for example Public Speaking: Mental 0.6 + Social 0.4). | M |
| FR-SKP-06 | Capacity limit: the system warns when total hours for all packs exceed weekly capacity or put pressure on another pillar (for example sleep &lt; 7 hours). | M |
| FR-SKP-07 | Uninstalling or pausing a pack keeps its history and evidence. | S |
| FR-SKP-08 | Marketplace for packs made by mentors or the community, with moderation. | C |

#### Third-party data integration

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-INT-07 | Data from Strava is marked source=strava and ai_allowed=false on each row. | M |
| FR-INT-08 | The AI Context Builder refuses rows with ai_allowed=false; the coach uses equivalent data from Health Connect/HealthKit/Garmin/FIT when available. | M |
| FR-INT-09 | Strava data is shown only to the account owner; sharing with mentors or family excludes Strava data. | M |
| FR-INT-10 | Masked: internal company details | M |
| FR-INT-11 | Masked: internal company details | M |
| FR-INT-12 | Masked: internal company details | S |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-24 | Explainable effects | 100% of Impact Scores show the number of days per condition, uncertainty range, method (association/experiment), and covariates. |
| NFR-25 | Statistical reliability | The Impact Score is not shown with &lt; 14 days of data or &lt; 4 days per condition; the label says "not enough data yet". |
| NFR-26 | Reproducibility | Mode, Pillar Score, Holistic Score, OKR Score, and Impact Score can be recalculated from stored data with identical results (the statistical model version is recorded). |
| NFR-27 | User effort | Daily check-in ≤ 30 seconds; evening reflection ≤ 3 minutes; Holistic Check ≤ 5 minutes; at most 6 optional notifications a day (2 in SURVIVAL mode). |
| NFR-28 | Third-party data compliance | 0 rows with ai_allowed=false enter an LLM prompt (tested automatically in CI and monitored in production). |
| NFR-29 | User wellbeing | No punishing mechanics (deleted streaks, blaming messages); gamification focuses on consistency and recovery. |
| NFR-30 | Content safety | The coach gives no diagnoses, fatwas, or unsafe body targets; high screening scores trigger a supportive message and information about professional help. |
| NFR-31 | Privacy | Compliance with Indonesia's Personal Data Protection Law: detailed consent per category (health, emotion, spiritual, location); rights to access, correct, delete, and move data; AES-256 encryption at rest and TLS 1.3 in transit. |
| NFR-32 | Accessibility | WCAG 2.1 AA; status shown with color, icon, and text. |
| NFR-33 | Performance | The daily Pillar Score is ready ≤ 1 minute after the evening reflection; the weekly Impact Engine batch takes ≤ 5 minutes per 10,000 users. |

### Core data

| Data | Details |
| --- | --- |
| blueprint | vision, mission, values, version |
| okr_objective and key_result | quarter, target, score |
| habit and habit_log | trigger, minimum version, notes |
| impact_estimate | effect, range, number of days |
| mode_state and pillar_score | mode and daily score |
| agenda_item and agenda_log | time, repetition, status |
| data_policy_flag | source and permission for AI use |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| AT-55 | A user sets a 5-hour sleep target | Rejected with error 422, giving the safe limit of 6–10 hours |
| AT-56 | A user has not entered any data | All indicators show "no data yet", all pillars are level 1, and there is no focus pillar |
| AT-57 | Average sleep of 6 hours, target 7 | Progress 0.86; the physical pillar gap is calculated only from indicators with data |
| AT-58 | A physical habit in the Momentum stage | Physical level is at least 2, with a written reason |
| AT-59 | Active minutes come only from Strava | They appear on the owner's gap page but not in the coach's context |
| AT-39 | A new user finishes onboarding | Holistic Check ≤ 5 minutes, a 6-pillar radar appears, and a lever pillar is suggested |
| AT-40 | A user writes "I want to pass TKBI for my master's in 3 months" | A draft Objective + 3 KRs + KPIs + English Skill Pack is proposed and waits for approval |
| AT-41 | An OKR asks for 15 study hours a week, but data shows a 9-hour capacity | The objective advice shows the conflict, the supporting figures, and 3 alternatives |
| AT-42 | A habit is created without an Impact Hypothesis | Saving is refused with a request to choose an indicator |
| AT-43 | A habit is missed 2 days in a row in the Momentum stage | A 3-day minimum version is offered with a question about obstacles; days are not reset |
| AT-44 | Day 66, SRBAI 4.2 | The habit moves up to the Integration stage; a congratulations message appears without a reset |
| AT-45 | Mood ≤ 2 and sleep &lt; 6 hours for 3 days | The mode changes to SURVIVAL; habits move to the minimum version; new challenges are frozen; streaks are kept |
| AT-46 | 20 days of morning walk data (11 with, 9 without) | The effect card shows the effect, range, n per condition, and association label |
| AT-47 | Only 10 days of data | No Impact Score is shown; the label says "not enough data yet" |
| AT-48 | A 28-day personal ABAB Experiment ends | Report with the probability of a positive effect and a recommendation |
| AT-49 | A Strava activity syncs, then the user asks the coach | The schedule item is marked Done automatically; the LLM prompt has no Strava data; the coach uses Health Connect data if available |
| AT-50 | A user shares the Scorecard with a mentor | The mentor cannot see Strava data |
| AT-51 | A user installs the Productivity Skill Pack | Habits, three-layer KPIs, OKR templates, and schedule items are created; pillars Mental 0.8 + Environment 0.2 |
| AT-52 | Total Skill Pack hours push average sleep to &lt; 7 hours | Capacity warning and suggested adjustments |
| AT-53 | End of the quarter | OKR scores 0.0–1.0, Holistic Score, flourishing, lessons, and new OKR suggestions are available |
| AT-54 | Morning | The worship or silence → 5-minute mental rehearsal → intention → check-in flow is done in ≤ 15 minutes |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Apps only record | FR-HAB-01, FR-IMP-01, FR-IMP-02 | AT-42, AT-46, AT-47 |
| Unrealistic goals | FR-BLP-03, FR-OKR-03 | AT-41 |
| User exhaustion | FR-EVL-16, FR-HAB-05 | AT-43, AT-45 |
| Permission for third-party data | FR-INT-07, FR-INT-08 | AT-49, AT-50 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 1. Own use | Web prototype, at most 4 working hours a week |
| 2. Web beta | 20 participants for 4 weeks |
| 3. Phone | Android, then iOS |
| 4. Desktop | Windows, then macOS |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| Advice is taken as medical advice | Danger to users | Answer limits, professional referral, and no diagnosis |
| Low retention | The product is not used | Small beta and a decision gate |
| Sensitive personal data | Legal risk | Consent per category, encryption, and the right to deletion |
| Scope is too large | It never gets released | Only features already in the code go into the first version |

### Decisions

| Decision | Reason |
| --- | --- |
| Scores are calculated without a language model | They must be repeatable and checkable |
| Web first | No need to wait for app store approval |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included. 7 requirements are masked.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
