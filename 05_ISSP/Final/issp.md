# Information Systems Security Policy (ISSP)

## Preamble

This Information Systems Security Policy (ISSP) defines the set of security rules, organizational controls, and technical measures applicable to the **AI-Enabled Supply Chain Management Information System (AI-SCMIS)** of the spare-parts distributor. It applies to all internal stakeholders (General Management, Administration, Information System Administrators / DSI, Technical Service / ML Engineers, Procurement and Purchasing, Logistics, Sales, and Warehouse operators) as well as to external partners, suppliers, carriers, and service providers accessing the system or exchanging data with it.

### Objectives of the ISSP

The policy is structured around five core security objectives derived from the EBIOS Risk Manager analysis:

* **O1 — Integrity:** Protect the integrity of operational data, training datasets, and AI models (EA1, EA2, EA4, EA6, EA7).

* **O2 — Confidentiality:** Protect sensitive customer data, supplier contracts, commercial conditions, and proprietary AI models (EA3, EA6, EA7).

* **O3 — Traceability and Authenticity:** Protect the authenticity and traceability of decisions, logs, human overrides, and model versions (EA8).

* **O4 — Regulatory Compliance:** Ensure full compliance of personal data processing with Law No. 18-07 (amended and completed by Law No. 25-11) and national security baselines (EA3, EA6).

* **O5 — Availability:** Ensure the continuous availability of critical services: orders, replenishment, and delivery (EA2, EA3 — class D4).

### Scope and Perimeter

The ISSP governs the internal IT and AI perimeter: core supply-chain platforms (ERP, WMS, TMS, inventory systems — BS1), sales platform and order API (BS2), ETL/ELT integration services (BS3), operational databases and data warehouse (BS4), AI services layer (BS5), model registry and training pipeline (BS6), dashboards and logging infrastructure (BS7), IoT sensors and warehouse terminals (BS8), servers, cloud and network infrastructure (BS9), and privileged users (BS10). Third-party public web hosting, non-supply-chain administrative IT (HR, payroll, general ledger), public Internet feeds, and partner internal networks are excluded from direct governance and managed through authenticated boundary interfaces and contractual SLAs.

### Legal and Normative Framework

This policy aligns with:
* **Personal Data Protection:** Law No. 18-07 of 10 June 2018 (amended and completed by Law No. 25-11 of 24 July 2025), supervised by the ANPDP.
* **Cybercrime & Digital Services:** Law No. 09-04 (ICT offences), Law No. 15-04 (electronic signature), and Law No. 18-04 (electronic communications).
* **National Baselines & International Standards:** Algerian *Référentiel National de Sécurité de l'Information* (2020), ISO/IEC 27001, 27002, 27005, 27701, 42001, and **ISO/IEC 27090** (AI security).

## Article 1: Governance and Accountability

* **1.1** General management designates an **information security manager** with the authority to enforce the ISSP, and a steering committee that validates the policy and the action plan. *(Art. 1)*

* **1.2** Each essential asset has a **named owner** responsible for its classification, access rights, and protection. Security roles (DSI, Technical Service / Engineers, Administration, Data Protection Officer) are written down and communicated. *(Art. 2)*

* **1.3** Security incidents are reported to the security manager without delay and handled with a documented procedure (detect, contain, recover, learn). A personal data breach is notified to the Data Protection Officer, who informs the ANPDP. *(Art. 3)*

* **1.4** The ISSP, its rules, and the action plans are audited (technical and organizational, including penetration tests and a red-team exercise on the AI pipeline) at least every \[12 months\] and after a major incident or change. Results go to the steering committee. *(Art. 4)*

## Article 2: Access Control and Least Privilege (Logical and Physical)

* **2.1** Every account is **named and individual**. Shared, generic, or anonymous accounts are forbidden, especially for system administrators (DSI) and Technical Service (Engineers). *(Art. 5)*

* **2.2** Each user can access only the data, applications, and dashboards needed for their role (least privilege). *(Art. 6)*

* **2.3** Access rights are reviewed **every quarter** by the manager of each area, and unneeded rights are removed. *(Art. 7)*

* **2.4** The AI servers, the model registry, and the training pipeline are accessible only to authorized engineers, with their named accounts. *(Art. 8)*

* **2.5** Access to server rooms is controlled and recorded. Cleaning and maintenance staff are accompanied or supervised, and no external person stays alone near servers or workstations. *(Art. 9)*

## Article 3: Strong Authentication and Secure Remote Access

* **3.1** Every remote access to servers, databases, ERP and procurement systems, and the data warehouse goes only through a **VPN with multi-factor authentication (MFA)**. No server, database, or logging system is administered directly over the public Internet. *(Art. 10)*

* **3.2** All privileged accounts, and managers who access the contract repository or the data warehouse, use MFA. *(Art. 11)*

* **3.3** Customer accounts on the sales website use MFA, login rate limiting, and an alert on a new device. *(Art. 12)*

## Article 4: Change Control and Human Validation

* **4.1** Any change to order-approval rules, safety-stock thresholds, anomaly-detection rules, or user roles needs the **prior approval of a second authorized person**. *(Art. 13)*

* **4.2** Each change is recorded in a tamper-proof history (who, what, when, why) and is **verified afterwards** by a person who did not make it. *(Art. 14)*

* **4.3** Ordering and approval are separated. A system administrator (DSI) cannot validate purchase orders or audit their own actions. *(Art. 15)*

* **4.4** High-value purchase orders and changes of a critical supplier are **never executed automatically**. They need explicit human approval above a threshold defined by management. *(Art. 16)*

* **4.5** Safety-stock thresholds are compared **monthly** with the AI proposals. Orders are checked at random, and an alert is raised on repeated small orders. *(Art. 17)*

* **4.6** Anomaly-detection rules are versioned and tested **every quarter**. *(Art. 18)*

## Article 5: Logging, Traceability, and Monitoring

* **5.1** Every user action, AI recommendation, approval, override, and privileged action is logged, with the user, the time, the model version, and a reference to the input data. Logs are kept according to the organization's retention schedule and can be provided as evidence to the authorities (Law 09-04). *(Art. 19)*

* **5.2** Logs are write-once and copied **in real time** to a separate log server that system administrators (DSI) cannot modify. This server is under the authority of Administration, not of the DSI whose actions are logged. *(Art. 20)*

* **5.3** Deleting or modifying a log needs the approval of a second authorized person. *(Art. 21)*

* **5.4** An alert is raised on any change to logs, rules, or thresholds, on remote privileged sessions, and on large data exports. Alerts are reviewed within the response time defined by the organization. *(Art. 22)*

* **5.5** Calls to the order API, access to the contract repository, and access to the AI servers and the model registry are logged. *(Art. 23)*

## Article 6: Data Protection and Encryption

* **6.1** Data and documents are classified with the confidentiality scale (C1 to C3) and handled according to their class. *(Art. 24)*

* **6.2** C3 data is **encrypted at rest** (databases, data warehouse, tables with customer and supplier data) and **in transit** (TLS for APIs and IoT channels). *(Art. 25)*

* **6.3** A **key management policy** defines how keys are created, stored apart from the data, accessed, rotated at defined intervals, and revoked when necessary. *(Art. 26)*

* **6.4** USB ports are disabled on servers, on workstations that hold C3 data, and on engineer machines. Any exception needs approval, and removable media use is logged. *(Art. 27)*

* **6.5** Uploading customer data, supplier contracts, or AI models to personal or unapproved cloud storage is **blocked**. Outbound access is traced and the traces are analysed. *(Art. 28)*

* **6.6** Exporting customer or supplier data needs an authorization, is logged, and large exports raise an alert. *(Art. 29)*

* **6.7** Personal data processing follows Law 18-07 (amended by Law 25-11): declaration or authorization from the ANPDP, a designated Data Protection Officer, a register of processing, respect of the rights of the persons concerned, authorization for transfers abroad, and breach notification. *(Art. 30)*

## Article 7: AI Model and Pipeline Integrity

* **7.1** Each model is recorded in the model registry before deployment, with its version, owner, evaluation results, approval status, and deployment date. *(Art. 31)*

* **7.2** Model files and the training pipeline are under **version control** with cryptographic integrity checks, run at each deployment and at regular intervals. *(Art. 32)*

* **7.3** A change to a model or to the pipeline is **reviewed by a second engineer** before it goes into production. *(Art. 33)*

* **7.4** A **rollback** to the last validated model is always possible. A designated engineer can trigger it immediately if poisoning, drift, or an outage is detected. *(Art. 34)*

* **7.5** Prediction error and drift are **monitored continuously**, with alert thresholds defined and approved by the organization. *(Art. 35)*

* **7.6** Model confidence scores, anomaly scores, and the reasons for an alert are shown **only to authorized internal roles**. They are never exposed to customers, suppliers, or carriers. *(Art. 36)*

* **7.7** Before a new protection (filter, throttling, detection rule) is put into production, its effect on the accuracy of the models and on the other protections is **tested and recorded**. *(Art. 37)*

* **7.8** No model can be queried directly by customers, suppliers, carriers, or other outside parties. Any model interface, even internal, requires authentication, a limit on the number of queries, logging of queries, and an alert on repeated or systematic queries. Answers are limited to the fields that are needed. *(Art. 38)*

## Article 8: Input Validation and Resistance to Evasion

* **8.1** Data from suppliers, carriers, and external feeds is **validated** (format, range, plausibility) and goes to a **quarantine area** before it enters the integration pipeline or a training set. Only clean, validated copies are used for training, and the data lineage from source to model is kept. *(Art. 39)*

* **8.2** Delivery and route information from partners and external feeds is **cross-checked** with a second source (IoT or GPS data, another feed). If a feed looks suspect, a fallback applies and a person checks the data before it is used. *(Art. 40)*

* **8.3** External APIs and partner access use **authentication**, and partners connect only through authenticated interfaces. *(Art. 41)*

* **8.4** The public order API is **throttled**, access is controlled per account, probing patterns are detected, and several detection rules are kept **confidential** (not shown to users or partners). *(Art. 42)*

* **8.5** An order flagged as unusual, or coming from an account with signs of takeover, is **reviewed by a person** before execution. *(Art. 43)*

## Article 9: Platform and Network Protection

* **9.1** Services exposed to the Internet (remote access, website, order API) are inventoried and **patched** within the timeframe defined by the organization's patch-management policy. *(Art. 44)*

* **9.2** The sales website and the order API have **anti-DoS** protection, a firewall, and rate limiting, and an external service monitors their availability. *(Art. 45)*

* **9.3** The network is **segmented**: the website is separated from the internal network (DMZ), warehouse and sales workstations are separated from servers, and the ERP and procurement databases are isolated. *(Art. 46)*

* **9.4** Mail filtering (malicious links and attachments) and antimalware run on all workstations and servers. *(Art. 47)*

## Article 10: Third-Party and Ecosystem Security

* **10.1** Contracts with hosting and cloud providers include an availability **SLA**, security clauses, breach notification, data location, and return of data. *(Art. 48)*

* **10.2** Contracts with suppliers, carriers, external data and API providers, and service providers (cleaning and maintenance included) include security and confidentiality clauses (NDA), quality and authentication requirements for the data or feeds they supply, and the duty to **notify a compromise** of their accounts or devices. *(Art. 49)*

* **10.3** Carrier mobile applications and trackers are registered and managed (MDM), with remote lock or wipe if a device is lost or stolen. *(Art. 50)*

* **10.4** The origin of external models, libraries, and datasets is recorded (an AI bill of materials) and their security is assessed before use. *(Art. 51)*

## Article 11: Backup, Continuity, and Recovery

* **11.1** Operational databases, the data warehouse, AI servers, and the model registry are backed up regularly, with at least one **offline copy** that cannot be reached from the network. *(Art. 52)*

* **11.2** Restoration is **tested regularly** and the results are recorded. Recovery time and data-loss objectives are defined for D4-level order and replenishment services. *(Art. 53)*

* **11.3** A **degraded mode** exists for orders and replenishment (manual procedures, last validated rules), and the website can be **redeployed** on another host, tested every \[period\]. The continuity, resumption, and recovery plans are handed to the BCP team. *(Art. 54)*

## Article 12: Awareness and Professional Secrecy

* **12.1** All staff receive security awareness training at hiring and every \[period\]: data handling, phishing, and reporting incidents. *(Art. 55)*

* **12.2** **Targeted phishing training and simulations** are conducted for the sales service, the warehouse, managers, and privileged users. *(Art. 56)*

* **12.3** Every employee signs a **professional secrecy and acceptable use** commitment (customer data, supplier contracts, AI models). Honest reports of mistakes are encouraged and not sanctioned. *(Art. 57)*

## Coverage of EBIOS Risk Manager Workshop 5 Risks

Every risk from the Workshop 5 treatment table (6 Avoid, 16 Reduce, and 6 Accept — 28 risks total) is covered by at least one ISSP rule.

| Risk | Level | Corresponding ISSP Rule(s) |
| --- | --- | --- |
| R1.1 | Avoid | Art. 3, Art. 10, Art. 44, Art. 46, Art. 52, Art. 53 |
| R1.2 | Avoid | Art. 46, Art. 47, Art. 52, Art. 55, Art. 56 |
| R13.1 | Avoid | Art. 45, Art. 54 |
| R13.2 | Avoid | Art. 48, Art. 54 |
| R14.1 | Avoid | Art. 40, Art. 41, Art. 49, Art. 50 |
| R14.2 | Avoid | Art. 39, Art. 40, Art. 41, Art. 49 |
| R2.1 | Reduce | Art. 3, Art. 10, Art. 22, Art. 25, Art. 26, Art. 29, Art. 30, Art. 38 |
| R2.2 | Reduce | Art. 12, Art. 38 |
| R3.1 | Reduce | Art. 6, Art. 24, Art. 27, Art. 29, Art. 30, Art. 57 |
| R3.2 | Reduce | Art. 24, Art. 28, Art. 38 |
| R6.1 | Reduce | Art. 2, Art. 5, Art. 7, Art. 13, Art. 14, Art. 15, Art. 16 |
| R7.1 | Reduce | Art. 13, Art. 18, Art. 22 |
| R8.1 | Reduce | Art. 19, Art. 20, Art. 21, Art. 22 |
| R8.2 | Reduce | Art. 10, Art. 20, Art. 22 |
| R9.1 | Reduce | Art. 13, Art. 14, Art. 17 |
| R9.2 | Reduce | Art. 10, Art. 22 |
| R10.1 | Reduce | Art. 8, Art. 23, Art. 27, Art. 57 |
| R10.2 | Reduce | Art. 28 |
| R11.1 | Reduce | Art. 8, Art. 31, Art. 32, Art. 33, Art. 34, Art. 35, Art. 37 |
| R11.2 | Reduce | Art. 34, Art. 39, Art. 51 |
| R12.1 | Reduce | Art. 36, Art. 37, Art. 42 |
| R12.2 | Reduce | Art. 12, Art. 36, Art. 43 |
| R4.1 | Accept | Art. 23, Art. 41, Art. 42 |
| R4.2 | Accept | Art. 11, Art. 55, Art. 56 |
| R5.1 | Accept | Art. 10, Art. 23, Art. 46, Art. 49 |
| R5.2 | Accept | Art. 6, Art. 11, Art. 55, Art. 56 |
| R6.2 | Accept | Art. 15, Art. 16, Art. 17 |
| R7.2 | Accept | Art. 2, Art. 5, Art. 8, Art. 23, Art. 32 |

## Implementation Action Plan

To deploy the 57 rules effectively, implementation is phased into four waves prioritizing the six Avoid-level risks first.

### Overview of the Waves

| Wave | Scope | Articles | Risks Addressed | Target |
| --- | --- | --- | --- | --- |
| 0 | Prerequisites and decisions (designate security manager & DPO, set parameters) | 1 (Art. 1) | Frame of all risks | T0 + 2 weeks |
| 1 | Avoid risks: ransomware, continuity, outages, external data chain | 18 | R1.1, R1.2, R13.1, R13.2, R14.1, R14.2 | T0 + 3 months |
| 2 | Reduce risks: change control, logs, data, AI pipeline, website | 34 | R2.1 to R12.2 | T0 + 6 months |
| 3 | Remaining articles, physical security, audit, and AI red-team exercise | 4 | R4.2, R5.2, physical access, all risks | T0 + 9 months |

### Detailed Actions Summary

| ID | Action | Articles | Owner | Effort | Target Wave |
| --- | --- | --- | --- | --- | --- |
| A0.1–A0.3 | Designate security manager & DPO; define thresholds, retention & hosting decisions | Art. 1 & key params | General management / Steering committee | Low | Wave 0 |
| A1.1 | Harden access & network against ransomware (VPN+MFA, patching, segmentation, mail filtering) | Art. 10, 44, 46, 47 | DSI | High | Wave 1 |
| A1.2 | Awareness training, phishing simulations, and incident response | Art. 3, 55, 56 | Security manager, DSI, Head of Sales | Low | Wave 1 |
| A1.3 | Extend website & system monitoring for ransomware/outage detection | Art. 23 | Website management, DSI | Medium | Wave 1 |
| A1.4 | Offline backups, restoration tests, degraded mode & website redeployment (BCP handover) | Art. 52–54 | DSI, Administration | High | Wave 1 |
| A1.5 | Anti-DoS protection, hosting SLA, and security clauses | Art. 45, 48 | Website management, Administration | High | Wave 1 |
| A1.6 | Validate/quarantine external data, cross-check feeds, partner contracts & MDM | Art. 39–41, 49, 50 | Head of Technical Service, DSI, Admin | High | Wave 1 |
| A2.1 | Named accounts, quarterly rights review, dual approval & threshold checks | Art. 2, 5, 7, 13–18 | Administration, Procurement, Owners | Medium | Wave 2 |
| A2.2 | Write-once protected log server under Administration & alerting | Art. 19–22 | Administration, DSI | High | Wave 2 |
| A2.3 | Data classification, encryption, key management, USB/cloud block & Law 18-07 compliance | Art. 6, 24–30 | DSI, Data owners, DPO | High | Wave 2 |
| A2.4 | AI registry, version control, peer review, drift monitoring, rollback & no external queries | Art. 8, 31–38, 51 | Head of Technical Service | High | Wave 2 |
| A2.5 | Customer MFA, order API throttling & human review of unusual orders | Art. 12, 42, 43 | Website management | Medium | Wave 2 |
| A3.1–A3.3 | Privileged MFA on repositories, physical access/NDAs, first AI red team & ISSP audit | Art. 4, 9, 11, 57 | DSI, General mgmt, Security manager | High | Wave 3 |

## Defense-in-Depth & BCP Handover Notes

* **Defense-in-Depth Priority:** The six Avoid-level risks (`R1.1`, `R1.2`, `R13.1`, `R13.2`, `R14.1`, `R14.2`) require layered preventive, detective, and corrective controls. Ransomware and outage detection are reinforced via extended monitoring (`Art. 23`), and post-use poisoned data triggers rollback (`Art. 34`) and quarantine (`Art. 39`/`Art. 41`).
* **Handover to BCP Team:** Continuity articles (`Art. 52–54`) and hosting SLAs (`Art. 48`) are formally handed over to the Business Continuity Plan (PCA) team to maintain the degraded mode procedures, offline backup schemes, and redeployment tests for D4 critical assets (`EA2` Replenishment and `EA3` Orders).