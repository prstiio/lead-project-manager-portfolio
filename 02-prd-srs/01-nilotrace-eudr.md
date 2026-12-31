# 01. NILOTrace EUDR

[Versi Bahasa Indonesia](01-nilotrace-eudr.id.md) · [All documents](README.md) · [Status of 18 projects](../01-project-status/README.md) · [Home](../README.md)

NILOTrace helps exporters prepare proof of land origin under the EU deforestation regulation (EUDR).

![NILOTrace mockup with sample data](../04-images/01-nilotrace.png)

*NILOTrace mockup with sample data. Screen text is in Indonesian.*

## Summary

| Item | Details |
| --- | --- |
| Document type | Complete PRD and SRS, public version |
| Result so far | Partly |
| Stage | Prototype or application |
| Details | 126 functional and 15 non-functional requirements, 23 test scenarios |
| My role | Define the problem, scope, priorities, and conditions to continue, then review the results |

- **Done:** PRD and SRS (126 functional requirements, 23 test scenarios), screen mockup, and a survey form that can be tried.
- **Not done:** The platform itself, a pilot, and a client.
- **Why:** Data preparation comes first, so the platform follows proven demand.
- **To do:**
  - [ ] Check one exporter's sample data
  - [ ] Recheck current EUDR dates
  - [ ] Build only after repeated demand

## Part A. PRD (business analyst)

### Problems

- The regulation is written for lawyers, while developers need rules they can test.
- Farmer and plot data is scattered, comes in many formats, and is often imprecise.
- Compliant and non-compliant goods are easily mixed in the warehouse.

### Goals and measures

| Goal | Measure |
| --- | --- |
| Plot data is ready for buyers to use | At least 95% of plots pass validation at handover |

### Users

| User | Need | What is provided |
| --- | --- | --- |
| Exporter or aggregator | Proof of origin that buyers accept | A data package for each lot |
| Field officer | Record plots without internet | Field form and field app |
| Compliance officer | Assess risk and legality | Due diligence workspace |
| EU buyer | Check the origin of goods | GeoJSON and a read-only portal |

### Scope

- **First version:** plot data validation, correction list, linking plots to lots, a data package for each lot, and a survey form.
- **Not included yet:** direct submission of statements to the EU system, in-house satellite analytics, and client accounts.

### Business rules

1. Plots above 4 hectares, except for cattle, must be polygons.
2. Coordinates need at least 6 decimal places and use the WGS84 reference.
3. Compliant lots must not be merged with non-compliant lots.
4. Purchases above the plot's estimated harvest trigger a warning or are held.
5. The system only flags risk. An authorized person signs the final decision.
6. The farmer's consent is recorded before personal data and location are collected.

## Part B. SRS (system analyst)

### Architecture

The web app and the offline-capable field app call one API. Data is stored in PostgreSQL with PostGIS, and row-level security separates each client. Map analysis runs in a separate Python worker through a queue.

### Main flow

1. Qualify the prospective client and audit sample data.
2. Import data, validate geometry, then create a correction list.
3. The client corrects the data and the system validates it again.
4. Plots that pass are linked to lots.
5. An officer assesses risk and legality, then a second reviewer approves.
6. The system creates the evidence package and stores its version.

### Functional requirements

Priority: M must have, S should have, C could follow later, W will not be done in this version.

#### Tenants and identity

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-TEN-01 | The system supports multiple tenants with data isolated per tenant (row-level security). | M |
| FR-TEN-02 | Tenant registration, email verification, and subscription plan selection. | M |
| FR-TEN-03 | Role-based access control (RBAC); tenant_admin can create custom roles. | M |
| FR-TEN-04 | Email and password login, multi-factor authentication (TOTP), and SSO (SAML/OIDC) for Enterprise. | M (SSO: S) |
| FR-TEN-05 | Area-based access limits (field_agent sees only assigned villages or areas). | M |
| FR-TEN-06 | Tamper-proof audit log for every create, update, delete, approve, and export action. | M |
| FR-TEN-07 | Masked: internal company details | S |

#### Suppliers

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-SUP-01 | Create, read, update, and delete suppliers: individual farmers, farmer groups, cooperatives, collectors, plantations, and corporate suppliers. | M |
| FR-SUP-02 | Farmer attributes: name, national ID number (encrypted), sex, address, village/district/regency/province (Ministry of Home Affairs codes), phone, photo, and cooperative membership. | M |
| FR-SUP-03 | Supplier hierarchy (farmer → group → cooperative → exporter) with many-to-many relations. | M |
| FR-SUP-04 | Record consent for the use and sharing of personal data, including sharing with EU buyers. | M |
| FR-SUP-05 | Detect duplicate farmers (national ID number, or name + village + date of birth). | M |
| FR-SUP-06 | Bulk import from Excel/CSV with a template and an error report for each row. | M |
| FR-SUP-07 | Supplier status: active, suspended, or blocked (with a reason). | M |

#### Plots and maps

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-PLT-01 | Each plot has a unique ID, owner or manager, commodity, geometry (Point/Polygon/MultiPolygon), area (ha, calculated automatically with a geodesic method), planting year, ownership status, data source, and GPS accuracy. | M |
| FR-PLT-02 | Geometry input through (a) a mobile GPS walk, (b) drawing on the web map, or (c) importing GeoJSON/KML/KMZ/Shapefile/CSV lat-long files. | M |
| FR-PLT-03 | Automatic geometry validation: at least 6 decimal places, WGS84 CRS, closed polygon, no self-intersection, at least 3 unique points, ring orientation per RFC 7946, not in the sea or a water body, and inside the declared country's borders. | M |
| FR-PLT-04 | EUDR rule: non-cattle plots larger than 4 ha must be polygons; the system blocks "EUDR-eligible" status for points above 4 ha. Points without an area trigger a warning (the EUDR Information System assumes 4 ha by default). | M |
| FR-PLT-05 | Masked: internal company details | M |
| FR-PLT-06 | Masked: internal company details | M |
| FR-PLT-07 | Geometry version history; every change needs a reason and is recorded in the audit log. | M |
| FR-PLT-08 | Interactive map: satellite basemap, plot layer colored by status, filters, clusters, and search. | M |
| FR-PLT-09 | Plot status: DRAFT → VALIDATED → ANALYZED → APPROVED / NEEDS_REVIEW / REJECTED. | M |
| FR-PLT-10 | Semi-automatic geometry repair (snap, simplify within a tolerance, remove spikes). | S |

#### Field app

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-MOB-01 | Full offline operation: registration of farmers, plots, documents, surveys, and purchases. | M |
| FR-MOB-02 | GPS walk with a real-time accuracy indicator, pause/resume, a minimum point interval, and rejection of points with poor accuracy (above the threshold). | M |
| FR-MOB-03 | Offline map storage (basemap tiles for each work area). | M |
| FR-MOB-04 | Geotagged and timestamped photos of plots, documents, and farmers. | M |
| FR-MOB-05 | Dynamic questionnaires (legality, FPIC, labor, farming practices) configured from the web. | M |
| FR-MOB-06 | Two-way sync with conflict resolution (last-writer-wins, plus a review queue for geometry conflicts). | M |
| FR-MOB-07 | Farmer's digital signature or thumbprint for consent. | S |
| FR-MOB-08 | Print and scan farmer QR cards for quick identification at purchase. | S |

#### Deforestation analysis

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-DEF-01 | Automatic analysis of every VALIDATED plot (asynchronous, through a queue). | M |
| FR-DEF-02 | Overlay on the forest baseline of 31 December 2020 (JRC GFC 2020 by default; national maps can be added). Calculate the percentage of the plot that was forest in 2020. | M |
| FR-DEF-03 | Overlay on tree cover loss after 31 December 2020 (annual Hansen GFC) and near-real-time alerts (RADD/GLAD). Calculate the area and percentage lost. | M |
| FR-DEF-04 | Overlay on state forest areas, conservation areas/WDPA, peatland, and customary land (where datasets exist) as a legality risk signal. | M |
| FR-DEF-05 | Masked: internal company details | M |
| FR-DEF-06 | Masked: internal company details | M |
| FR-DEF-07 | Before-and-after imagery viewer (Sentinel-2 composite of 2020 versus the latest) with a swipe slider. | M |
| FR-DEF-08 | Manual review: a compliance officer can override the result with a justification and attached evidence (for example, agroforestry rather than deforestation). | M |
| FR-DEF-09 | Masked: internal company details | S |
| FR-DEF-10 | Regular monitoring (weekly or monthly) of all active plots, with a notification when a new alert appears. | S |
| FR-DEF-11 | Masked: internal company details | C |

#### Legality

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-LEG-01 | Legality checklist per plot or supplier based on the 8 categories of producer-country law (Article 2(40) EUDR): (1) land use rights, (2) environmental protection, (3) forest rules including timber harvesting, (4) third-party rights, (5) labor rights, (6) human rights, (7) FPIC of indigenous peoples, (8) tax, anti-corruption, trade, and customs. | M |
| FR-LEG-02 | Configurable library of Indonesian document types: land titles and letters (SHM, SKT, Girik, HGU), STDB, SPPL/environmental permit, IUP, SVLK/V-Legal, ISPO/RSPO certificates, NPWP, NIB, and others. | M |
| FR-LEG-03 | Upload documents (PDF/JPG) with metadata: number, issuer, issue date, expiry date, and related plot or supplier. | M |
| FR-LEG-04 | Notifications before a document expires (60/30/7 days). | M |
| FR-LEG-05 | Legality completeness score per plot and per shipment. | M |
| FR-LEG-06 | OCR and automatic field extraction from documents. | C |

#### Purchases and lots

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-PRC-01 | Record purchases: date, supplier, plot of origin (required, one or more), commodity, product form (cherry, unhulled rice, dried beans, fresh fruit bunches, latex, logs), quantity, price, quality, and purchase point. | M |
| FR-PRC-02 | Masked: internal company details | M |
| FR-PRC-03 | Only purchases from APPROVED plots receive the EUDR_ELIGIBLE lot flag; other purchases are recorded as NON_EUDR. | M |
| FR-PRC-04 | Generate a unique lot ID and a QR/barcode label. | M |
| FR-PRC-05 | Digital receipt for farmers (print/SMS/WhatsApp). | S |
| FR-PRC-06 | Purchases from collectors or intermediary suppliers with a list of contributing plots. | M |

#### Warehouse

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-INV-01 | Master data for warehouses, locations, and bins. | M |
| FR-INV-02 | Lot receipt (goods receipt), transfers between warehouses, and stock adjustments with a reason. | M |
| FR-INV-03 | Segregation: the system prevents merging EUDR_ELIGIBLE lots with NON_EUDR lots or lots without origin. The mass balance model is not accepted for EUDR status. | M |
| FR-INV-04 | Merge and split lots, passing on the plot list proportionally. | M |
| FR-INV-05 | Real-time stock balance by lot, warehouse, and EUDR status. | M |
| FR-INV-06 | Track shrinkage and tolerances. | S |

#### Processing

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-PRO-01 | Processing orders: input lots → output products with a conversion ratio (for example cherry → green bean, fresh fruit bunches → CPO + PKO, cocoa beans → nibs/paste, logs → sawn timber). | M |
| FR-PRO-02 | Pass on plots of origin from input to output (forward and backward traceability). | M |
| FR-PRO-03 | Yield validation: output outside the reasonable ratio range → warning. | M |
| FR-PRO-04 | Map products to the HS codes in EUDR Annex I. | M |

#### Sales and shipping

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-SHP-01 | Buyer master data (including EU importers: name, address, EORI number, email). | M |
| FR-SHP-02 | Sales contracts and shipments: allocated lots, HS code, product description (including the scientific name for timber), quantity (net mass, volume, units), country of production, container, B/L, and date. | M |
| FR-SHP-03 | Automatic aggregation of all contributing plots and the production period for a shipment. | M |
| FR-SHP-04 | Block finalization of EU shipments if any lot has no plot of origin, a REJECTED/HIGH plot is not mitigated, or legality is incomplete. | M |
| FR-SHP-05 | Store DDS reference and verification numbers from upstream and downstream operators (downstream operators must keep the first reference number). | M |

#### Due diligence

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-DDW-01 | Workspace per shipment or batch with three stages: Information (Article 9), Risk Assessment (Article 10), and Mitigation (Article 11). | M |
| FR-DDW-02 | Article 9 checklist filled automatically from ERP data: description and HS code, quantity, country of production, geolocation of all plots, production date or range, suppliers, buyers, proof of no deforestation, and proof of legality. | M |
| FR-DDW-03 | Masked: internal company details | M |
| FR-DDW-04 | Record mitigation (Article 11): requests for more information, independent surveys or field audits, high-resolution imagery, and supplier capacity building; each action has an owner, due date, evidence, and status. | M |
| FR-DDW-05 | Two-step approval (maker–checker) before a shipment is declared NEGLIGIBLE. | M |
| FR-DDW-06 | Masked: internal company details | M |
| FR-DDW-07 | Repeat the assessment automatically when source data changes (changed plot, new alert, expired document). | S |

#### Due diligence statement export

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-DDS-01 | GeoJSON export (FeatureCollection, RFC 7946) following the EUDR Information System specification, including required properties (such as ProducerName, ProducerCountry, ProductionPlace, and Area for points). | M |
| FR-DDS-02 | Validate file size and split automatically when it exceeds the EU system's upload limit. | M |
| FR-DDS-03 | Evidence package (ZIP): GeoJSON, due diligence summary in PDF, analysis results per plot, list of legality documents, and audit trail. | M |
| FR-DDS-04 | EUDR Information System API integration (acceptance and production environments) to submit, amend, retract, and check DDS status with the client's own operator credentials. | S |
| FR-DDS-05 | Store DDS reference and verification numbers, linked to the shipment and customs declaration. | M |
| FR-DDS-06 | Support for the simplified declaration identifier (for supply chains from micro or small primary operators in low-risk countries) as an upstream reference. | S |

#### Buyer portal

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-BUY-01 | Share shipment packages with buyers through a secure, time-limited link and a buyer_guest account. | S |
| FR-BUY-02 | Read-only map of contributing plots, risk summary, and GeoJSON and document downloads. | S |
| FR-BUY-03 | Buyers can request more information (in a thread). | S |
| FR-BUY-04 | Privacy control: mask farmers' personal data according to their consent. | S |

#### Reports

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-RPT-01 | Dashboard: number of farmers and plots by status, percentage of traceable volume, risk score distribution, and alert heat map. | S |
| FR-RPT-02 | Annual due diligence system report (Article 12) in an editable template. | S |
| FR-RPT-03 | Data export (CSV/XLSX/GeoJSON/Shapefile). | M |
| FR-RPT-04 | Keep all data and evidence for at least 5 years from the DDS date. | M |

#### Integrations

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-INT-01 | Public REST API (OpenAPI 3.1) and webhooks (plot.approved, alert.created, shipment.finalized, dds.submitted). | C |
| FR-INT-02 | Masked: internal company details | C |
| FR-INT-03 | Integration with Indonesia's national commodity dashboard or data system when an official API is available. | C |
| FR-INT-04 | Masked: internal company details | C |
| FR-INT-05 | Masked: internal company details | C |

#### Internal data readiness tool (used by the team before the platform)

| ID | Requirement | Priority |
| --- | --- | --- |
| KD-FR-01 | Create a workspace for each client with data isolated from other clients | M |
| KD-FR-02 | User login with roles (Analyst, Developer, Tester, Business owner) and access rights for each role | M |
| KD-FR-03 | Audit log for every import, change, export, and deletion (who, when, what) | M |
| KD-FR-04 | Import CSV and Excel with column mapping to the client's data dictionary | M |
| KD-FR-05 | Import GeoJSON and KML; KML is converted to GeoJSON | M |
| KD-FR-06 | Keep the original source file unchanged, with a checksum | S |
| KD-FR-07 | Import report: accepted rows, rejected rows, and the reasons | M |
| KD-FR-08 | Check coordinates: latitude and longitude range, [longitude, latitude] order, at least 6 decimals, and signs of degree-minute-second values read as decimals | M |
| KD-FR-09 | Check geometry: Point, Polygon, or MultiPolygon type; closed polygon with at least 4 coordinate pairs; no crossing lines; no holes; no duplicate points after rounding to 6 decimals | M |
| KD-FR-10 | Masked: internal company details | M |
| KD-FR-11 | Masked: internal company details | M |
| KD-FR-12 | Check completeness: plot ID, commodity, country of production (ISO2), farmer group or supplier; every lot has at least one plot | M |
| KD-FR-13 | Masked: internal company details | S |
| KD-FR-14 | Check that the location is inside Indonesia and matches the declared province or regency | S |
| KD-FR-15 | Masked: internal company details | M |
| KD-FR-16 | Correction list per plot: status (failed, warning, passed), standard reason, and suggested action; export to Excel or PDF for the client's contact person | M |
| KD-FR-17 | Import corrections, validate again, and keep a version history per plot | M |
| KD-FR-18 | Weekly correction progress chart | S |
| KD-FR-19 | Lot model: code, commodity, volume (kg), date, destination, and list of source plots | M |
| KD-FR-20 | Link plots to lots (many to many); a lot cannot be released if any plot fails validation | M |
| KD-FR-21 | Import lot records from Excel | S |
| KD-FR-22 | A package per lot contains GeoJSON (ProductionPlace, Area, and ProducerCountry properties), a CSV plot list, and a summary (number of plots, area, validation status, date, rule version) | M |
| KD-FR-23 | Each package has a version number and hash; a change creates a new version and the old one is kept | M |
| KD-FR-24 | Split packages automatically when they exceed the destination system's limits on geolocation data size or producers per commodity | S |
| KD-FR-25 | Project dashboard: total plots, percentage passed, count by error category, and lots ready | M |
| KD-FR-26 | Interactive map colored by status | S |
| KD-FR-27 | Export the project archive (data, reports, logs) for handover | M |
| KD-FR-28 | Permanently delete client data as agreed, with proof of deletion | M |
| KD-FR-29 | Masked: internal company details | C |
| KD-FR-30 | DDS submission to the Information System and a client access portal (SaaS) | W |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Performance | Web page P95 &lt; 2 seconds; rendering a map of 10,000 plots &lt; 3 seconds (vector tiles). |
| NFR-02 | Performance | Deforestation analysis per plot P95 &lt; 5 minutes; a batch of 10,000 plots &lt; 6 hours. |
| NFR-03 | Performance | Create a shipment package with 5,000 plots in &lt; 2 minutes. |
| NFR-04 | Scalability | Support ≥ 1,000 tenants and ≥ 5 million plots; geospatial workers scale horizontally. |
| NFR-05 | Availability | SLA of 99.5% (Growth) and 99.9% (Enterprise); RPO ≤ 1 hour, RTO ≤ 4 hours. |
| NFR-06 | Security | TLS 1.2+, AES-256 encryption at rest, field-level encryption for national ID numbers and identity documents; OWASP ASVS Level 2 compliance. |
| NFR-07 | Security | PostgreSQL row-level security per tenant; annual penetration test. |
| NFR-08 | Privacy | Compliance with Indonesia's Personal Data Protection Law (27/2022) and GDPR: consent, access and deletion rights (except for the 5-year EUDR retention duty), and a Data Processing Agreement. |
| NFR-09 | Auditability | Append-only audit log signed with chained hashes; retention ≥ 5 years. |
| NFR-10 | Reproducibility | Every analysis result stores the dataset version, algorithm version, and parameters. |
| NFR-11 | Usability | Indonesian and English; field agents can use the mobile app after ≤ 2 hours of training. |
| NFR-12 | Offline | The mobile app works offline for ≥ 30 days and syncs ≥ 5,000 records without loss. |
| NFR-13 | Interoperability | Masked: internal company details |
| NFR-14 | Maintainability | Unit test coverage ≥ 70% in core modules (PLT, DEF, DDW, INV); automated CI/CD. |
| NFR-15 | Observability | Structured logging, metrics, tracing (OpenTelemetry), and on-call alerts. |

### Core data

| Data | Details |
| --- | --- |
| Suppliers | type, area, data consent |
| Plot | geometry, area, commodity, status, version |
| Analysis result | score, reason, dataset version |
| Legal document | type, issuer, validity period |
| Lot | compliance status, plot list, quantity |
| Shipment | lots, HS code, buyer |
| Due diligence case | risk, mitigation, approval |
| Audit log | actor, action, before, after |

### Acceptance tests

| ID | Scenario | Expected result |
| --- | --- | --- |
| AT-01 | Import a 5 ha plot as a point (coffee) | Status NEEDS_REVIEW, reason POLYGON_REQUIRED |
| AT-02 | Self-intersecting polygon | Rejected with a message showing where the error is |
| AT-03 | A plot that was 100% forest in 2020 and lost 2 ha in 2022 | HIGH score; the plot cannot be APPROVED without an override and evidence |
| AT-04 | Merge an EUDR_ELIGIBLE lot with a NON_EUDR lot | Rejected |
| AT-05 | Purchase above the plot's yield cap | Warning or block, depending on configuration |
| AT-06 | Shipment with one lot that has no plot of origin | Finalization is blocked |
| AT-07 | Export GeoJSON with 3,000 plots | Valid RFC 7946, 6-decimal precision, accepted by the TRACES acceptance environment |
| AT-08 | An agent works offline for 10 days, adds 300 plots, then syncs | All data syncs without loss; conflicts go to the review queue |
| AT-09 | A tenant A user opens a tenant B plot through the API | HTTP 404/403, recorded in the audit log |
| AT-10 | An STDB document expires | Notification sent; the legality score drops; related shipments are marked for re-assessment |
| KD-UAT-01 | Import a CSV with 100 rows, 5 of them badly formatted | 95 accepted and 5 rejected; the import report gives the reason for each row |
| KD-UAT-02 | Import KML, then export GeoJSON | Coordinates are identical to 6 decimals, in [longitude, latitude] order |
| KD-UAT-03 | Reference test file: one plot for each rule from VR-01 to VR-19 | Each plot triggers the right rule at the right severity |
| KD-UAT-04 | A valid 3 ha polygon and a point with a 5 ha area | The polygon passes; the point fails VR-09 |
| KD-UAT-05 | Two plots overlapping by 30% and two identical plots | VR-15 warning and VR-14 failure |
| KD-UAT-06 | Export the correction list, the client fixes 10 plots, import again | 10 plots change status; version history is kept |
| KD-UAT-07 | A lot of 20 plots, one of which failed | Package release is refused until the plot is fixed |
| KD-UAT-08 | Create a data package for each lot | GeoJSON opens in QGIS without errors; properties, hash, and version are recorded; it passes a public GeoJSON checker or the acceptance environment when available |
| KD-UAT-09 | Change one plot after the package is released | A new package version is issued; the old version stays intact |
| KD-UAT-10 | A developer without an assignment opens client data | Rejected; the attempt is recorded in the audit log |
| KD-UAT-11 | Masked: internal company details | Masked: internal company details |
| KD-UAT-12 | Load test with 5,000 plots | The NFR-01 performance target is met |
| KD-UAT-13 | Restore from backup | Full recovery within 24 hours |

### How problems, requirements, and tests connect

| Problem | Requirement | Tested by |
| --- | --- | --- |
| Plots above 4 ha must be polygons | FR-PLT-04, KD-FR-10 | AT-01, KD-UAT-04 |
| Lots must not be mixed | FR-INV-03, FR-INV-04 | AT-04 |
| Origin must be complete | FR-SHP-04, KD-FR-20 | AT-06, KD-UAT-07 |
| Client data is separated | FR-TEN-01, KD-FR-01 | AT-09, KD-UAT-10 |

## Part C. Plan (project manager)

### Phases

| Phase | Deliverable |
| --- | --- |
| 0. Qualification | Fit score for the prospective client |
| 1. Gap audit | Report on data findings |
| 3–5. Work and handover | Clean data, a package per lot, and a handover record |
| 6. Platform | Decision to build |

### Risks

| Risk | Impact | Response |
| --- | --- | --- |
| EUDR rules or dates change | Validation becomes outdated | Rules are stored as versioned configuration and reviewed every quarter |
| Client data is worse than the sample | Working hours grow beyond plan | Random check of 10% of the data and a limit on correction rounds |
| Farmer data leak | Breach of law | Encryption, role-based access, and retention limits |

### Decisions

| Decision | Reason |
| --- | --- |
| Sell the service before the platform | It brings income and proof of need sooner |
| People keep making the decisions | A system cannot carry legal responsibility |

## What is left out

Prices, capital, partner names, permits, security details, and source code are not included. 18 requirements are masked.

AI helped with the draft. I set and reviewed the scope, priorities, and decisions.
