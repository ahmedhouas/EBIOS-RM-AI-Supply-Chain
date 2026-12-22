# ISSP: Information Systems Security Policy (PSSI)

**System:** AI-Enabled Supply Chain Management Information System (AI-SCMIS)\
**Document:** Information Systems Security Policy (ISSP)\
**Method:** PSSI methodology of the course (strategic elements, chapters and articles, finalization), based on the five EBIOS-RM workshops.

## Contents

1. Strategic elements: 1.1 Perimeter and scope, 1.2 Security issues, 1.3 Strategic orientations, 1.4 Scale of security needs, 1.5 Expression of security needs, 1.6 Sources of threats
2. Chapters and articles: 2.1 Security chapters, 2.2 Security articles, 2.3 Synthesis of the articles and of the impacts
3. Action plan

## 1.1 System Perimeter and Scope

The **scope** is what the risk analysis evaluated. The **perimeter** is what this policy governs. This section defines both, the boundaries of the perimeter, and the exchanges with the outside.

### 1.1.1 Strategic Scope

**A. Business mission.** The mission of the AI-Enabled Supply Chain Management Information System (AI-SCMIS) is to optimize the supply chain of a spare-parts distributor with machine-learning models that complement manual or static estimation. The system combines internal operational records and external data (weather, public holidays) to give human decision-makers traceable, data-supported recommendations.

**B. Essential business objectives.**

1. **Demand forecasting:** predict product demand and seasonal variations.
2. **Inventory replenishment:** recommend replenishment quantities and timing.
3. **Fraud and anomaly detection:** identify abnormal orders, stock discrepancies and supplier anomalies.
4. **Logistical risk management:** anticipate delivery delays and suggest alternative plans.
5. **Traceable decision-making:** give managers auditable, data-supported decisions.

**C. Core business values.**

- **Financial viability and capital efficiency:** avoid overstock, stockouts and unauthorized financial commitments.
- **Reputation and customer trust:** keep delivery promises and protect personal data.
- **Regulatory compliance:** respect the personal data law (Law 18-07) and national security baselines.
- **Intellectual property:** protect the proprietary models, algorithms and curated training data.
- **Operational resilience and auditability:** keep full visibility of human overrides, model versions and administrative actions.

**D. Essential assets.** The classes come from Workshop 1 and are explained in section 1.4.

| Ref. | Essential asset                        | Type        | Role in the business                                                                           | Owner               | C      | I  | D      |
| ---- | -------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------- | ------------------- | ------ | -- | ------ |
| EA1  | Demand forecasting                     | Process     | Models estimate future demand by product and warehouse                                         | Planning manager    | C2     | I2 | D3     |
| EA2  | Replenishment and inventory management | Process     | Computes order quantities and timing from forecasts, stock, open orders, lead times and budget | Procurement manager | C2     | I2 | **D4** |
| EA3  | Order and delivery management          | Process     | From customer order to picking, dispatch and tracking                                          | Logistics manager   | **C3** | I2 | **D4** |
| EA4  | Anomaly detection and fraud indicators | Process     | Flags unusual orders, stock decreases and supplier invoices                                    | Control manager     | C2     | I2 | D3     |
| EA5  | Supplier and delivery risk assessment  | Process     | Estimates delay probability and suggests alternatives                                          | Purchasing manager  | C2     | I1 | D2     |
| EA6  | Business and historical data           | Information | Sales history, stock, purchase orders, customer delivery data, external feeds                  | Data owners         | **C3** | I2 | D3     |
| EA7  | AI models and training data            | Information | Trained models, version metadata and training datasets (proprietary)                           | Data / AI manager   | **C3** | I2 | D3     |
| EA8  | Decision traceability and auditability | Information | Logs of user activity, recommendations, model versions and overrides                           | CISO / governance   | C2     | I2 | D2     |

### 1.1.2 Operational Scope

**A. Workflow of seven stages.**

1. **Data collection:** records from ERP, WMS, TMS, supplier portals, carrier tracking and external sources.
2. **Data processing:** cleaning, standardizing and validating through the integration pipelines.
3. **AI model training:** retraining, drift evaluation and recording in the model registry.
4. **Inference and prediction:** forecasts, replenishment triggers, anomaly alerts and supplier risk scores.
5. **Decision-making:** recommendations shown on role-based dashboards for human review.
6. **Execution:** approved decisions sent to the operational systems (orders, inventory parameters, shipments).
7. **Continuous improvement:** outcomes, overrides and feedback for monitoring and retraining.

**B. Supporting assets.** The supporting assets are identified by the codes BS1 to BS10.

| Ref. | Supporting asset                         | Components                                                                          | Supported essential assets   |
| ---- | ---------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------- |
| BS1  | ERP, WMS, TMS and inventory systems      | ERP for planning, procurement and finance; WMS for picking; TMS for carrier routing | EA1, EA2, EA3, EA6           |
| BS2  | Sales platform and order API             | Customer web portal and API gateways receiving orders                               | EA3, EA4, EA6                |
| BS3  | Integration service (ETL/ELT)            | Pipelines that validate and structure data before the AI models                     | EA1, EA2, EA4, EA5, EA6, EA7 |
| BS4  | Operational database and data warehouse  | Current records and historical data lake used for retraining                        | EA1, EA2, EA4 to EA8         |
| BS5  | AI services layer                        | Containerized services for forecasting, optimization and risk detection             | EA1, EA2, EA4, EA5           |
| BS6  | Model registry and training pipeline     | Versions, performance, approval status, retraining                                  | EA1, EA2, EA4, EA5, EA7      |
| BS7  | Dashboards and logging infrastructure    | Role-based interfaces and log servers                                               | EA2, EA3, EA4, EA5, EA8      |
| BS8  | IoT sensors and warehouse terminals      | Scanners, RFID readers, GPS units                                                   | EA2 to EA6                   |
| BS9  | Server, cloud and network infrastructure | Servers, hosting, networks, security gateways                                       | EA1 to EA8                   |
| BS10 | Privileged users                         | System administrators (DSI), data scientists and ML engineers, procurement leads    | EA2, EA6, EA7, EA8           |

### 1.1.3 System Boundaries

**A. Boundary definitions.**

- **Functional:** forecasting, replenishment, supplier risk, anomaly detection, order fulfilment and the model lifecycle.
- **Organizational:** Administration, Information system Admin (DSI), warehouse operators, procurement and purchasing, logistics coordinators, Technical Service (Engineers).
  - **Administration:** the managers and directors. They monitor the system and report on work status (Workshop 3).
  - **Information system Admin (DSI):** the system administrators. They configure the system and its equipment and manage the roles and access levels of the other stakeholders (Workshop 3). In this policy, the word "administrator" always means these system administrators, never Administration.
- **Technical:** local servers, AI training and inference nodes, internal databases, integration middleware and operational workstations.

**B. Included domains (subject to the ISSP).**

- **Core supply chain and ERP operations:** ERP, WMS, TMS and inventory platforms.
- **AI analytics, inference and model lifecycle:** AI services, model registry and training pipelines.
- **Data integration and storage:** operational databases, data warehouse, ETL services.
- **Logging and governance infrastructure:** central logs, dashboards, audit trails.
- **Internal network and infrastructure:** servers, local networks, workstations, warehouse devices, privileged access channels.

**C. Excluded domains (managed through boundary interfaces and contracts).**

| Excluded domain                                                            | Justification                                                                                                             |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Public web hosting infrastructure                                          | Hosted by a third party and separated from the internal network. Its security is handled by the hosting SLA and contract. |
| Non-supply-chain administrative IT (HR, payroll, general ledger)           | Separate workflows with little coupling to supply chain decisions                                                         |
| Internal IT networks of suppliers, carriers and software vendors           | Outside the administrative control of the organization. Exchanges go through authenticated interfaces only.               |
| Public Internet and raw external data sources (weather, holidays, traffic) | Managed by third parties. The ISSP governs the ingestion gateway and the checks, not the sources.                         |

**D. Summary matrix.**

| Category                 | Included                                                                    | Excluded                                      | Boundary enforcement                                                  |
| ------------------------ | --------------------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------- |
| System operations and AI | AI services, model registry, training pipelines, data warehouse, ETL        | Web hosting infrastructure of the public site | Isolation by interfaces and gateways                                  |
| Core enterprise IT       | ERP, WMS, TMS, inventory systems                                            | HR, payroll, general ledger                   | Separate functional domains                                           |
| Data and infrastructure  | Operational DB, logs, local servers, networks, workstations                 | Public Internet and partner networks          | Authenticated, validated entry points                                 |
| Ecosystem and partners   | Internal terminals, warehouse scanners, managed carrier mobile applications | Supplier and carrier enterprise networks      | Security clauses, API authentication, input validation and quarantine |

### 1.1.4 External Interfaces and Data Exchanges

Internal supporting assets\
Gateways and interfaces\
External entities\
Clients\
Suppliers\
Carrier drivers\
External data providers\
Cloud / hosting provider\
Sales order API\
Supplier portal (EDI / REST)\
Mobile tracking / IoT gateway\
Secure ingestion feed\
Encrypted management VPN\
BS1 ERP / WMS / TMS\
BS2 Sales platform and order API\
BS3 Integration service\
BS4 Database and data warehouse\
BS5 AI services\
BS8 IoT devices\
BS9 Servers and cloud

| Flow                       | External entity                        | Interface                                                                                | Data exchanged                                                             |
| -------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Customer orders            | Clients (critical stakeholder)         | Sales order API and web gateway (BS2), then integration service (BS3) and database (BS4) | Orders, quantities, delivery details                                       |
| Supplier data              | Suppliers (critical stakeholder)       | Supplier portal, EDI and REST APIs                                                       | Stock availability, prices, lead times, for supplier risk assessment (EA5) |
| Carrier tracking           | Carrier drivers (critical stakeholder) | Mobile tracking gateway and IoT ingestion service                                        | GPS positions, scan events, delivery confirmations (WMS/TMS)               |
| External context feeds     | External data providers                | Secure ingestion feed API                                                                | Weather, public holidays, traffic, for demand forecasting (EA1)            |
| Physical and cloud hosting | Cleaning service and hosting provider  | Server room access control and cloud management gateway (VPN)                            | Physical access to servers and workstations, remote administration (BS9)   |

## 1.2 Security Issues

Security issues are the legal, operational and business reasons why the system must be protected. They explain **why** the organization protects its assets.

### 1.2.1 Census of Applicable Laws and Regulations

Compliance with national laws, international standards, ethical principles, and contractual obligations is a mandatory condition for operating the **AI-Enabled Supply Chain Management Information System (AI-SCMIS)**. This census lists the texts that frame the security requirements of the ISSP. It follows the referential of the organization: legal and regulatory aspects, ethical principles, the internal security framework, and contractual obligations.

#### 1. National Legislation on Personal Data

The system processes customer data (orders, delivery details) and some employee and partner data. Essential assets **EA3** (order and delivery management) and **EA6** (business and historical data) contain personal identifiers.

| Text                                                                                                                                                                    | Why it matters for AI-SCMIS                                                                   | Consequence for the ISSP                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Law No. 18-07 of 10 June 2018** on the protection of natural persons in the processing of personal data, **amended and completed by Law No. 25-11 of 24 July 2025**   | Customer orders and personal identifiers are processed                                        | Processing is declared to or authorized by the ANPDP before it starts. The persons concerned keep their rights of information, access, rectification and opposition. Penalties are defined in the law itself.               |
| **Autorité Nationale de Protection des Données à Caractère Personnel (ANPDP)**, with **Presidential Decree No. 23-73 of 14 February 2023** on its executive secretariat | Control authority for declarations, authorizations and breaches                               | The ISSP names the ANPDP as the authority to contact for declarations, authorizations and breach notifications.                                                                                                             |
| **Data Protection Officer** (articles 41 bis and 41 bis 1 of Law 18-07 as amended)                                                                                      | The organization is a data controller                                                         | A Data Protection Officer is designated, chosen for professional qualities and knowledge of data protection law. The officer informs and advises staff and informs the ANPDP and the persons concerned in case of a breach. |
| **Obligations added by Law 25-11**: record of processing activities, logging of operations, breach notification                                                         | Applies to all processing of personal data                                                    | The ISSP requires a processing register, automated logging of processing operations (consistent with **EA8**), and a breach notification procedure.                                                                         |
| **Transfer of personal data abroad and sharing with third parties**                                                                                                     | Cloud hosting and external AI or data providers may store or process data outside the country | A transfer requires prior authorization of the ANPDP, and the destination must offer an adequate level of protection. Sharing personal data with a third party also needs authorization.                                    |
| **New notions of Law 25-11** (biometric data, pseudonymization, profiling)                                                                                              | AI models profile products, orders and suppliers                                              | The ISSP states whether personal data is used to train or run the models and whether pseudonymization is applied.                                                                                                           |

#### 2. National Legislation on Cybercrime and Digital Services

| Text                                                                                                                                                              | Why it matters                                                                                              | Consequence for the ISSP                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Law No. 09-04 of 5 August 2009** (Official Journal No. 47) on the prevention of and fight against offences linked to information and communication technologies | Sets procedural rules for searching computer systems, preserving data, and cooperating with the authorities | Logs are kept and usable as evidence. The incident procedure says who cooperates with the judicial authorities. |
| **Penal Code, provisions on offences against automated data processing systems** (unauthorized access, data alteration, sabotage)                                 | Defines the offences that the ISSP rules aim to prevent                                                     | Basis for the rules against insider abuse and tampering with data, logs and models.                             |
| **Law No. 15-04 of 1 February 2015** on electronic signature and certification                                                                                    | Applies if approvals or contracts are signed electronically                                                 | Electronic approvals of large orders use recognized signature methods.                                          |
| **Law No. 18-04 of 10 May 2018** on post and electronic communications                                                                                            | Frames the electronic communications used by the sales platform and tracking services                       | Reference for the network and communications rules.                                                             |

#### 3. National Security Baselines

- **Référentiel de Sécurité Informatique (2016)** and **Référentiel National de Sécurité de l'Information (2020)**: Algerian national guides presented in the course as the national reference. They support defense in depth, logical network segmentation, least-privilege access, and continuous monitoring.

#### 4. International Standards

These are references of good practice, not legal obligations.

| Standard                        | Use in the ISSP                                                                                 |
| ------------------------------- | ----------------------------------------------------------------------------------------------- |
| ISO/IEC 27001                   | Information security management system                                                          |
| ISO/IEC 27002                   | Catalogue of security controls: access control, cryptography, logging, incident management      |
| ISO/IEC 27005                   | Information security risk management (frame of the risk analysis)                               |
| ISO/IEC 27701 and ISO/IEC 29100 | Privacy information management system and privacy framework                                     |
| ISO/IEC 27090                   | Security threats specific to AI systems: data poisoning, evasion, model theft, prompt injection |
| ISO/IEC 42001                   | Management system for AI                                                                        |

#### 5. Ethical Principles for AI

- **Human oversight**: high-impact actions, such as large purchase orders or a change of critical supplier, require explicit human approval. AI output is decision support, not a fact.
- **Fairness and non-discrimination**: the supplier-risk model must not rely on variables that cause unjustified or discriminatory treatment of suppliers.
- **Transparency and explainability**: managers understand the inputs and the reasons behind a recommendation. Each recommendation records the model version, the input data, and the business rules used.
- **Data minimization**: personal data is limited to what is necessary for fulfilment and customer service.
- **Professional secrecy**: staff handling commercial conditions, supplier contracts (**EA5**) and customer data (**EA6**) respect confidentiality.

#### 6. Contractual Obligations

| Party                                        | Obligations to cover in contracts                                                           |
| -------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Web hosting and cloud providers              | Availability (SLA), location of data, security clauses, breach notification, return of data |
| External AI and data providers               | Origin and quality of data, security of the interface, confidentiality                      |
| Suppliers (critical stakeholders)            | Security of data exchanges (portals, APIs), confidentiality, penalties                      |
| Carriers and drivers (critical stakeholders) | Security of tracking applications and devices, confidentiality                              |
| Cleaning and maintenance services            | Rules for physical access to server rooms, confidentiality (NDA)                            |
| Clients                                      | Terms of use of the sales platform, privacy notice                                          |

---

### 1.2.2 Operational Issues

Operational issues describe the day-to-day challenges of keeping the business running, the data correct and the system trusted.

- **Detection time and data integrity.** The seriousness of an alteration of data or models depends on **when** it is detected. Silent data poisoning or model drift degrades replenishment recommendations over time and leads to stockouts or immobilized capital before staff notice. Anomaly detection (EA4) and validation controls must flag corrupted records before inference and execution.
- **Human and organizational factors.** Staff who handle commercial conditions, supplier contracts (EA5) and customer data (EA6) must respect professional secrecy. Privileged users (BS10) can misuse their rights, so dual authorization and least privilege are needed. Warehouse staff, procurement staff and drivers are exposed to phishing and social engineering.
- **AI pipeline and model safeguards.** The proprietary models, weights and training datasets (EA7) must be protected against extraction and theft. The public API (BS2) and the inference endpoints (BS5) must resist evasion that tries to bypass fraud detection. The data lineage from the integration pipelines (BS3) to the model registry (BS6) must be kept.
- **Cryptography and key management.** Sensitive data at rest (databases, data lakes) and in transit (TLS for APIs and IoT channels) is encrypted, with a central key management policy.
- **Traceability and auditability.** Every user action, model output and human override is recorded (EA8). Any recommendation can be reproduced and traced to its model version and input dataset.

### 1.2.3 Contribution, Constraints and Security Objectives

**A. Contribution of the information system to the quality of service.** The system aims to improve product availability and delivery reliability while reducing excess stock, avoidable transport costs and disruptions. It supports earlier detection of disruptions, more consistent planning and better traceability of decisions. A failure or a compromise of the system directly affects these results, which is why orders and replenishment have the highest availability need (class D4).

**B. Constraints.**

| Type                   | Constraint                                                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Legal                  | Law 18-07 on personal data, with declaration to the ANPDP and the rights of the persons concerned (section 1.2.1)                                                                           |
| Technical              | Data quality, integration with ERP, WMS and TMS, model drift, explainability, dependence on external feeds                                                                                  |
| Organizational         | Human review of important recommendations, approval thresholds, clear roles, availability of the security roles that do not exist yet (security manager, Data Protection Officer)           |
| Economic and financial | Integration costs. The case study recommends a pilot with a limited set of products and warehouses before extending. The budget for security measures is determined by management. |
| External               | Dependence on suppliers, carriers, hosting and data providers, managed through contracts                                                                                                    |

**C. Security objectives.** The objectives follow from the risk analysis report. Each one is linked to the essential assets it protects.

| Ref. | Objective                                                                               | Essential assets        |
| ---- | --------------------------------------------------------------------------------------- | ----------------------- |
| O1   | Protect the **integrity** of operational data, training data and AI models              | EA1, EA2, EA4, EA6, EA7 |
| O2   | Protect the **confidentiality** of sensitive data: customer data, business data, models | EA3, EA6, EA7           |
| O3   | Protect the **authenticity and traceability** of decisions, logs and model versions     | EA8                     |
| O4   | Ensure the **compliance** of personal data processing with Law 18-07                    | EA3, EA6                |
| O5   | Protect the **availability** of critical services: orders, replenishment, delivery      | EA2, EA3                |

**D. Recommendations of the existing ISSP.** The existing policy's recommendations on traceability, personal data protection and protection against theft are reflected in the security articles in section 2.2.

## 1.3 Strategic Orientations

The strategic orientations are the directions set by management. They link the security issues in section 1.2 to the articles in section 2.2.

### 1.3.1 Obligations

| Obligation                                                                                                                | Articles                             |
| ------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| Strong authentication: MFA and VPN for all remote and privileged access, MFA and login limits for customer accounts       | Art. 10, Art. 11, Art. 12   |
| Integrity of the AI pipeline: version control, integrity checks, review by a second engineer, quarantine of external data | Art. 31 to 33, Art. 39 |
| Dual authorization and separation of duties for changes to approval logic, thresholds, detection rules and roles          | Art. 13, Art. 15              |
| Tamper-proof logging, with a copy that system administrators (DSI) cannot modify                                                     | Art. 19 to 21            |
| Offline backups with regular restoration tests                                                                            | Art. 52, Art. 53              |

### 1.3.2 Prohibitions

| Prohibition                                                                                      | Articles     |
| ------------------------------------------------------------------------------------------------ | --------- |
| Direct administration of servers, databases or logs over the public Internet                     | Art. 10 |
| Shared, generic or anonymous accounts, especially for system administrators (DSI)                | Art. 5 |
| Uncontrolled removable media (USB ports are disabled, with approved exceptions)                  | Art. 27 |
| Upload of customer data, supplier contracts or AI models to personal or unapproved cloud storage | Art. 28 |
| Automatic execution of high-value purchase orders or threshold changes without human approval    | Art. 16 |

### 1.3.3 Permissions

| Permission and its condition                                                                                    | Articles                           |
| --------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Remote administration only through VPN with MFA, with logged sessions and alerts                                | Art. 10, Art. 22            |
| Access limited to the data and dashboards needed for the role (least privilege)                                 | Art. 6                       |
| Data exchange of suppliers and carriers only through authenticated interfaces and managed applications          | Art. 41, Art. 49, Art. 50 |
| Emergency rollback to the last validated model, or degraded operations, when poisoning or an outage is detected | Art. 34, Art. 54            |

### 1.3.4 Recommendations (from Workshop 5)

| Recommendation                                                                                                                      | Risks                         | Articles                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------------------------------- |
| Continuous awareness and phishing training                                                                                          | R1.2, R4.2, R5.2              | Art. 55, Art. 56                                  |
| Security clauses and availability guarantees with hosting providers; plausibility and cross-source checks on external data          | R11.2, R13.2, R14.1, R14.2    | Art. 48, Art. 49, Art. 40                       |
| Regular reviews: quarterly access rights, monthly threshold checks, continuous model drift monitoring, alerts on suspicious changes | R6.1, R7.1, R8.1, R9.1, R11.1 | Art. 7, Art. 17, Art. 18, Art. 22, Art. 35 |

## 1.4 Scale of Security Needs

The scale expresses how much protection an asset needs for each security criterion. It reuses the classes defined in Workshop 1. A higher number means a stronger need. It is used in section 1.5 to express the security needs of each area of activity.

### A. Security Criteria

| Criterion               | Question it answers           | What is lost if it fails (DAD term) |
| ----------------------- | ----------------------------- | ----------------------------------- |
| **Confidentiality (C)** | Who is allowed to see it?     | Disclosure                          |
| **Integrity (I)**       | Is it correct and unmodified? | Alteration                          |
| **Availability (D)**    | Can it be used when needed?   | Destruction or denial               |

### B. Confidentiality Scale

| Class | Level        | Meaning in simple words                                                      | Example in AI-SCMIS                                                | Typical protection                       |
| ----- | ------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------- |
| C1    | Public       | Anyone may see it; disclosure causes no harm                                 | Public product catalogue                                           | None specific                            |
| C2    | Secret       | Only authorized staff of the organization; disclosure harms the organization | Forecasts, replenishment plans, supplier risk scores, logs         | Access control, need-to-know             |
| C3    | Confidential | A named, very limited group; disclosure causes serious harm                  | Customer personal data, order records, AI models and training data | Named access, encryption, access logging |

### C. Integrity Scale

| Class | Level  | Meaning in simple words                                                              | Example in AI-SCMIS                                                | Typical protection                         |
| ----- | ------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------ |
| I1    | Normal | An error has limited consequences and can be corrected                               | Supplier risk assessment (a wrong score is corrected later)        | Standard checks, backups                   |
| I2    | Intact | Data must be exact; any alteration is unacceptable and must be prevented or detected | Stock records, forecasts, model files, audit logs, order approvals | Hashes, signatures, logging, dual approval |

### D. Availability Scale

| Class | Level    | Meaning in simple words                                             | Example in AI-SCMIS                                             | Typical protection                                  |
| ----- | -------- | ------------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------- |
| D1    | Normal   | Long interruptions are acceptable                                   | Not used by any essential asset                                 | Basic backups                                       |
| D2    | Moderate | Interruptions are tolerated for a limited time                      | Supplier risk assessment, decision traceability                 | Regular backups, restoration tests                  |
| D3    | High     | Interruptions are tolerated only for a short time                   | Demand forecasting, anomaly detection, business data, AI models | Redundancy, monitored recovery                      |
| D4    | Critical | Almost continuous availability; any interruption has a major impact | Replenishment, order and delivery management                    | Redundant systems, continuity plan, tested recovery |

### E. Needs of the Essential Assets (from Workshop 1)

| Asset                                      | C  | I  | D  | Highest need |
| ------------------------------------------ | -- | -- | -- | ------------ |
| EA1 Demand forecasting                     | C2 | I2 | D3 | D3, I2       |
| EA2 Replenishment and inventory management | C2 | I2 | D4 | D4           |
| EA3 Order and delivery management          | C3 | I2 | D4 | C3, D4       |
| EA4 Anomaly and fraud detection            | C2 | I2 | D3 | D3, I2       |
| EA5 Supplier and delivery risk assessment  | C2 | I1 | D2 | C2           |
| EA6 Business and historical data           | C3 | I2 | D3 | C3           |
| EA7 AI models and training data            | C3 | I2 | D3 | C3           |
| EA8 Decision traceability and auditability | C2 | I2 | D2 | I2           |

No essential asset is at C1 or D1, and only EA5 is at I1. These classes stay in the scale for completeness.

### F. Link with the Risk Map

The Risk Map measures impact with a gravity scale from G1 to G4. The gravity comes from the class of the asset that is hit (Workshops 2 and 3).

| Class of the asset | Gravity        | Meaning in the Risk Map                                  |
| ------------------ | -------------- | -------------------------------------------------------- |
| C1 or D1           | G1 Minor       | Negligible consequences                                  |
| C2, I1 or D2       | G2 Significant | Limited consequences the company can absorb or correct   |
| C3, I2 or D3       | G3 Serious     | Important losses for the business, the data or the image |
| D4                 | G4 Critical    | Major impact on the continuity of the business           |

**Consistency check with Workshop 5 (28 risks):**

| Risk level        | Gravity of the risks at this level        | Consistent with the scale? |
| ----------------- | ----------------------------------------- | -------------------------- |
| Avoid (6 risks)   | All G4 (D4 assets: orders, replenishment) | Yes                        |
| Reduce (16 risks) | All G3 (C3, I2 or D3 assets)              | Yes                        |
| Accept (6 risks)  | Four at G2 and two at G3                  | Yes                        |

The scale and the Risk Map give the same ranking: the assets with the highest class carry the most serious risks.

---

## 1.5 Expression of Security Needs

This section applies the scale of section 1.4 to each area of activity of the ISSP perimeter. The classes of the essential assets come from Workshop 1. The result shows where the strongest protection is needed, and it is the input of the security principles in Phase 2.

### 1. Method

1. Each area of activity is linked to the essential assets it uses.
2. The need of an area for each criterion (C, I, D) is the **highest class** among its linked assets. An area is only as protected as its most demanding asset.
3. The highest needs are identified and compared with the Workshop 5 risks.

### 2. Areas of Activity and Linked Essential Assets

| Area                     | What it covers                                                                   | Essential assets used |
| ------------------------ | -------------------------------------------------------------------------------- | --------------------- |
| A1 Orders                | Customer orders from the sales platform, order records, approval of large orders | EA3                   |
| A2 Replenishment         | Purchase plans, safety-stock thresholds, purchase orders                         | EA2                   |
| A3 Warehouse             | Stock records, receipts, picking, barcode scanners and IoT devices               | EA2, EA3              |
| A4 Delivery              | Shipment preparation, carrier events, delivery tracking                          | EA3                   |
| A5 Supplier management   | Supplier records, contracts, delay and risk assessment                           | EA5                   |
| A6 AI services           | Demand forecasting, anomaly and fraud detection, AI models and training data     | EA1, EA4, EA7         |
| A7 Data and traceability | Operational and historical data, audit trail of recommendations and decisions    | EA6, EA8              |

### 3. Security Needs of the Areas

| Area                     | C  | I  | D  | Highest need | Reason in simple words                                                                                                               |
| ------------------------ | -- | -- | -- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| A1 Orders                | C3 | I2 | D4 | C3, D4       | Orders contain personal data of customers. Approvals must not be altered. A stop of order taking has a major impact on the business. |
| A2 Replenishment         | C2 | I2 | D4 | D4           | Plans and thresholds are internal but must be exact. Without replenishment, stockouts follow quickly.                                |
| A3 Warehouse             | C3 | I2 | D4 | C3, D4       | Stock records must be exact and always available. The C3 comes from the delivery details linked to orders (EA3).                     |
| A4 Delivery              | C3 | I2 | D4 | C3, D4       | Delivery details contain personal identifiers. Falsified or blocked delivery events delay customers.                                 |
| A5 Supplier management   | C2 | I1 | D2 | C2           | Contracts and supplier scores are internal. A wrong score can be corrected later and short interruptions are tolerated.              |
| A6 AI services           | C3 | I2 | D3 | C3           | Models and training data are proprietary know-how. Model files must stay intact. Short interruptions are tolerated, not long ones.   |
| A7 Data and traceability | C3 | I2 | D3 | C3           | Historical data contains personal data. The audit trail must be intact to prove who decided what.                                    |

### 4. Needs of the Essential Assets (from Workshop 1)

| Asset                                      | C  | I  | D  | Highest need | Used by    |
| ------------------------------------------ | -- | -- | -- | ------------ | ---------- |
| EA1 Demand forecasting                     | C2 | I2 | D3 | D3, I2       | A6         |
| EA2 Replenishment and inventory management | C2 | I2 | D4 | D4           | A2, A3     |
| EA3 Order and delivery management          | C3 | I2 | D4 | C3, D4       | A1, A3, A4 |
| EA4 Anomaly and fraud detection            | C2 | I2 | D3 | D3, I2       | A6         |
| EA5 Supplier and delivery risk assessment  | C2 | I1 | D2 | C2           | A5         |
| EA6 Business and historical data           | C3 | I2 | D3 | C3           | A7         |
| EA7 AI models and training data            | C3 | I2 | D3 | C3           | A6         |
| EA8 Decision traceability and auditability | C2 | I2 | D2 | I2           | A7         |

### 5. Highest Needs

| Need                          | Areas concerned                                                                          | Why it matters                                                                                                              |
| ----------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **D4, critical availability** | A1 Orders, A2 Replenishment, A3 Warehouse, A4 Delivery                                   | These areas carry the continuity of the business. They match the six risks of level Avoid in Workshop 5, all of gravity G4. |
| **C3, confidential**          | A1, A3, A4 (customer personal data), A6 (models and training data), A7 (historical data) | Disclosure of personal data engages Law 18-07. Theft of models means loss of proprietary know-how.                          |
| **I2, intact**                | All areas except A5                                                                      | Stock records, approvals, models and audit logs must be exact. Any alteration must be prevented or detected.                |

The lowest needs are in A5 Supplier management (C2, I1, D2). These areas are still covered by the security baseline.

---

## 1.6 Sources of Threats

This section lists the sources of threats that the ISSP articles must address. It reuses the results of Workshop 2 (sources of risk and retained SR/OV couples) and Workshop 3 (critical stakeholders). Each source is characterized by its type, its cause, its attack potential, and the security criteria it can affect.

### 1. Method

- The sources come from the **16 retained SR/OV couples** of Workshop 2 (out of 33).
- The **cause** is the reason the source acts (its motivation).
- The **attack potential** uses the Workshop 2 scores: Motivation (M), Resources (R) and Activity (A), each from 1 to 4. The potential of a source is the relevance of its strongest retained couple, with relevance = M × (R + A) / 2.
- Relevance levels: up to 4.5 Low, above 4.5 up to 8.5 Medium, above 8.5 up to 12.5 High, above 12.5 Very high.
- The **criteria** affected (C, I, D) and the **assets** targeted come from the objective of each retained couple. The asset is read from the number of the feared event (ER3.x concerns EA3).

### 2. Retained Sources

Eight of the eleven sources of Workshop 2 have at least one retained couple. They are sorted by attack potential.

| Source                                           | Type                            | Cause                                                 | Retained couples      | M      | R      | A      | Attack potential   | Criteria | Assets targeted |
| ------------------------------------------------ | ------------------------------- | ----------------------------------------------------- | --------------------- | ------ | ------ | ------ | ------------------ | -------- | --------------- |
| SR6 Organised cyber criminals                    | External, malicious             | Financial gain: ransom, resale or extortion of data   | OV9, OV20, OV23, OV29 | 3 to 4 | 3 to 4 | 4      | **Very high** (16) | D, C     | EA6, EA2, EA3   |
| SR2 Malicious system administrator (DSI)         | Internal, malicious, privileged | Direct financial gain, hiding fraud                   | OV3, OV4, OV21, OV25  | 2 to 3 | 4      | 2      | **High** (9)       | I        | EA8, EA2, EA4   |
| SR3 Malicious data scientist / ML engineer       | Internal, malicious, privileged | Commercial value of the models; sabotage              | OV5, OV6              | 2 to 3 | 4      | 2      | **High** (9)       | C, I     | EA7             |
| SR1 Malicious employee                           | Internal, malicious             | Resale value of personal data                         | OV1                   | 3      | 3      | 2      | Medium (7.5)       | C        | EA3             |
| SR5 Competitor                                   | External, malicious             | Commercial advantage                                  | OV8, OV28             | 3      | 2      | 2 to 3 | Medium (7.5)       | C        | EA1, EA5        |
| SR10 Adversarial AI attacker                     | External, malicious             | Evading fraud detection to commit fraud               | OV14                  | 3      | 3      | 2      | Medium (7.5)       | I        | EA4             |
| SR7 Fraudulent or compromised supplier / carrier | External third party            | Limited gain; or an account taken over by an attacker | OV24                  | 2      | 3      | 2      | Medium (5)         | I, D     | EA3             |
| SR11 Hacktivist                                  | External, malicious             | Ideological motive, weak against this company         | OV16                  | 2      | 2      | 3      | Medium (5)         | D        | EA3             |

Notes:

- SR7 and SR11 are retained through the severity exception (severity 4, class D4), not through the threshold of 6.
- The three ransomware couples of SR6 (OV9, OV20, OV23) describe the same attack on different assets.

**Reading of the table**

- **Availability (D)** is threatened by SR6, SR7 and SR11. SR6 is the only source of Very high potential, and it targets the assets of class D4.
- **Confidentiality (C)** is threatened by SR1, SR3, SR5 and SR6: personal data, models, sales and contract data.
- **Integrity (I)** is threatened by SR2, SR3, SR7 and SR10. The two sources of High potential besides SR6 (SR2 and SR3) are insiders with privileged access.

### 3. Non-malicious Sources and Excluded Sources

These sources act without intent or are not retained. They are not in the retained list, but the ISSP must still cover them through the security baseline.

| Source               | Description                                                                                                                    | Couples                           | Relevance        | Handled in                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------- | ---------------- | -------------------------------------------------------------------------------------------- |
| SR4 Human error      | Accidental mistakes of staff: wrong data handling, mislabelling, configuration errors, skipped validation, accidental deletion | OV7, OV18, OV22, OV26, OV31, OV33 | Low (2.5 to 3.5) | Security baseline: ED-H1 (OV7), ED-H5 (OV18), ED-H2 (OV22, OV26), ED-H4 (OV31), ED-H3 (OV33) |
| SR8 Provider failure | Unintentional outage or breach at a provider                                                                                   | OV11, OV19, OV27                  | Low (3)          | Supplier contracts and business continuity plan                                              |
| SR9 State actor      | Malicious source with no interest in a regional distributor                                                                    | OV12                              | Low (2.5)        | Not handled                                                                                  |

For the ISSP:

- Human errors lead to articles on training, validation steps and change control.
- Provider failures lead to contract clauses (availability, breach notification, return of data) and to the PCA articles handed to the BCP team in Phase 3.

### 4. Critical Stakeholders (from Workshop 3)

Workshop 3 identified five critical stakeholders (PPC, threat level of 2 or more). The last column proposes the related Workshop 2 source.

| Stakeholder               | Threat level | Zone     | Main threat                                                                                | Related source                    |
| ------------------------- | ------------ | -------- | ------------------------------------------------------------------------------------------ | --------------------------------- |
| Suppliers                 | 4.00         | Critical | Falsified or wrong data misleads the AI decisions; a compromised account is an entry point | SR7                               |
| Cleaning service provider | 3.00         | Critical | Physical access to servers and equipment: theft, rogue USB device, unplugging              | None retained (security baseline) |
| Warehouse service         | 2.00         | Critical | Wrong data entry, unintentional leak, misuse of IoT devices                                | SR4 (baseline)                    |
| Carrier drivers           | 2.00         | Critical | Falsified delivery data, lost or stolen devices and trackers                               | SR7                               |
| Clients                   | 2.00         | Critical | Fraudulent orders, account takeover, attacks through the sales website                     | SR6, SR11 (through the website)   |

Stakeholders to monitor (watch zone, maximum exposure of 6/6):

| Stakeholder                    | Threat level | Related source                    |
| ------------------------------ | ------------ | --------------------------------- |
| Information system Admin (DSI) | 1.20         | SR2                               |
| Technical Service (Engineers)  | 1.20         | SR3                               |
| Software providers             | 1.20         | None retained (supply chain risk) |

Competitors are not rated by the ratio. They are kept as a risk source (SR5).

### 5. Summary

- 8 retained sources of threats: 3 internal (SR1, SR2, SR3) and 5 external (SR5, SR6, SR7, SR10, SR11).
- Highest attack potential: SR6 Organised cyber criminals (Very high), then SR2 and SR3 (High).
- Non-malicious sources (SR4, SR8) and SR9 are not retained and are covered by the baseline, supplier contracts and the continuity plan.
- 5 critical stakeholders (PPC) and 3 stakeholders to monitor.

---

## 2.1 Security Chapters

A chapter is a general direction. The articles of section 2.2 turn each chapter into obligations that can be checked.

### 1. Basis of the Choice

The chapters follow the three inputs required by the method:

- **The perimeter** (section 1.1): orders, replenishment, warehouse, delivery, supplier management, AI services, data and traceability.
- **The security needs** (section 1.5): critical availability (D4) for orders, replenishment, warehouse and delivery; confidentiality (C3) for customer data, models, training data and historical data; integrity (I2) almost everywhere.
- **The threat sources** (section 1.6): organised cyber criminals (very high potential), privileged insiders (system administrator (DSI), data scientist / Technical Service engineer), competitors, adversarial AI attackers, suppliers and carriers, hacktivists, and non-malicious sources (human error, provider failure).
- **The Workshop 5 measures**: the 28 risks and their treatment measures. The chapters group these measures by theme.

### 2. The 12 Chapters

| Chapter | Title | Statement                                                                                                                     | Criterion | Articles | Risks addressed                                       | Reference                                                                                               |
| --- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------- | ----- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Ch. I  | Governance and accountability                             | Roles, owners, incident handling and audits are defined and assigned to named people.                                         | C, I, D   | 4     | R1.1, R2.1, R6.1, R7.2                                | ISO/IEC 27001 (leadership, roles); ISO/IEC 27002 organizational controls                                |
| Ch. II  | Access control and least privilege (logical and physical) | Each person and each account has only the access needed for the role, and every access is individual.                         | C, I, D   | 5     | R3.1, R5.2, R6.1, R7.2, R10.1, R11.1                  | ISO/IEC 27002 access control and physical controls                                                      |
| Ch. III  | Strong authentication and secure remote access            | Every remote or privileged access is strongly authenticated and goes only through protected channels.                         | C, I, D   | 3     | R1.1, R2.1, R2.2, R4.2, R5.1, R5.2, R8.2, R9.2, R12.2 | ISO/IEC 27002 technological controls (authentication, secure access)                                    |
| Ch. IV  | Change control and human validation                       | Critical changes and high-value actions need a second approval and a check afterwards. Humans decide, the AI recommends.      | I         | 6     | R6.1, R6.2, R7.1, R9.1                                | ISO/IEC 27002 change management; ethical principle of human oversight                                   |
| Ch. V  | Logging, traceability and monitoring                      | Actions are recorded in a way that cannot be altered, and abnormal events raise alerts.                                       | C, I      | 5     | R2.1, R4.1, R5.1, R7.1, R7.2, R8.1, R8.2, R9.2, R10.1 | ISO/IEC 27002 logging and monitoring; ISO/IEC 27090 logging and monitoring                              |
| Ch. VI  | Data protection and encryption                            | Data is classified, encrypted, and kept from leaving the organization without authorization. Personal data follows Law 18-07. | C         | 7     | R2.1, R3.1, R3.2, R10.1, R10.2                        | ISO/IEC 27002 cryptography and data leakage prevention; ISO/IEC 27701; Law 18-07                        |
| Ch. VII  | AI model and pipeline integrity                           | Models and the training pipeline are versioned, checked, reviewed and can be rolled back.                                     | C, I, D   | 8     | R2.1, R2.2, R3.2, R7.2, R11.1, R11.2, R12.1, R12.2    | ISO/IEC 27090 (model poisoning, model theft, development environment protection, degradation over time) |
| Ch. VIII  | Input validation and resistance to evasion                | External data is validated before use, and the order interface resists probing and manipulation.                              | I         | 5     | R4.1, R11.2, R12.1, R12.2, R14.1, R14.2               | ISO/IEC 27090 (data poisoning, evasion, malicious input detection, throttling)                          |
| Ch. IX  | Platform and network protection                           | Exposed services are patched and protected, and the network is segmented against ransomware and denial of service.            | C, I, D   | 4     | R1.1, R1.2, R5.1, R13.1                               | ISO/IEC 27002 network and technological controls                                                        |
| Ch. X | Third-party and ecosystem security                        | Providers, suppliers and carriers are bound by security clauses and connect through authenticated channels.                   | C, I, D   | 4     | R5.1, R11.2, R13.2, R14.1, R14.2                      | ISO/IEC 27002 supplier relationships; ISO/IEC 27090 supply chain management                             |
| Ch. XI | Backup, continuity and recovery                           | Critical services can be restored quickly, from backups that attackers cannot reach.                                          | D         | 3     | R1.1, R1.2, R13.1, R13.2                              | ISO/IEC 27002 backup and ICT continuity                                                                 |
| Ch. XII | Awareness and professional secrecy                        | Staff know the risks, report incidents, and respect confidentiality.                                                          | C, I, D   | 3     | R1.2, R3.1, R4.2, R5.2, R10.1                         | ISO/IEC 27002 people controls (awareness, confidentiality)                                              |

### 3. Link with the Strategic Orientations (section 1.3)

| Orientation of section 1.3                                           | Chapter    |
| -------------------------------------------------------------------- | ------------ |
| Obligation: clear responsibilities and roles                         | Ch. I           |
| Obligation: prior validation and later verification of modifications | Ch. IV, Ch. V       |
| Obligation: authentication and remote access                         | Ch. III           |
| Obligation: AI model and pipeline integrity                          | Ch. VII, Ch. VIII       |
| Obligation: logging, traceability and backups                        | Ch. V, Ch. XI      |
| Prohibition: direct public administration                            | Ch. III           |
| Prohibition: unauthorized media and external uploads                 | Ch. VI           |
| Prohibition: unverified automatic execution                          | Ch. IV           |
| Prohibition: shared or anonymous privileged accounts                 | Ch. II           |
| Recommendations: training, third parties, monitoring                 | Ch. XII, Ch. X, Ch. V |

### 4. Check Against ISO/IEC 27090

Workshop 4 (section 5) maps the attack techniques to clause 6. This comparison follows those correspondences (direct, conditional or none), using the case-study figure and course support.

#### 4.1 Attacks on AI systems (clause 6)

| Clause                      | Attack                                        | Applies to AI-SCMIS?                                                                             | Articles                                                 |
| --------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| 6.2                         | Data poisoning                                | Yes: supplier feeds and training data                                                            | Art. 39, Art. 40, Art. 51, Art. 34, Art. 35 |
| 6.3                         | Evasion                                       | Yes: fraud detection through the order API                                                       | Art. 42, Art. 43, Art. 36                       |
| 6.7                         | Direct model poisoning                        | Yes: privileged Technical Service (Engineers) and system administrators (DSI)                                               | Art. 8, Art. 32, Art. 33                       |
| 6.5 and direct model theft  | Model exfiltration and theft                  | Yes: theft of files by insiders. Extraction through queries is conditional (Workshop 4, SS2)     | Art. 27, Art. 28, Art. 8, Art. 36, Art. 38 |
| Direct training data leak   | Unauthorized access to training data          | Yes                                                                                              | Art. 25, Art. 27, Art. 28, Art. 8            |
| Model input and output leak | Loss of confidentiality of inputs and outputs | Yes, in transit                                                                                  | Art. 25, Art. 36                                  |
| 6.4                         | Membership inference                          | Conditional (Workshop 4, SS2, decision Reduce): the attacker must be able to query the model     | Art. 38, Art. 36, Art. 42, Art. 23            |
| 6.6                         | Model inversion                               | Conditional (Workshop 4, SS2, decision Reduce): same condition                                   | Art. 38, Art. 36, Art. 42, Art. 23            |
| 6.8                         | Sensitive model output                        | Conditional (Workshop 4, SS3): an employee could obtain sensitive information from model outputs | Art. 36, Art. 38                                  |
| 6.9 and 6.10                | Prompt injection and output injection         | No: the case study has no chatbot or LLM                                                         | Not covered. Review if an LLM is added                |

#### 4.2 Mitigations (clauses 5 and 7)

| Clause              | Mitigation                                             | Articles                                      | Decision                                                                                                                     |
| ------------------- | ------------------------------------------------------ | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| 5.2                 | AI governance programme                                | Art. 1, Art. 2, Art. 31            | Covered                                                                                                                      |
| 5.3                 | Zero trust and least privilege                         | Art. 5 to 8, Art. 10          | Covered                                                                                                                      |
| 5.5                 | Supply chain management (AI bill of materials)         | Art. 51                                  | Covered                                                                                                                      |
| 5.6                 | Threat modelling                                       | The risk analysis (EBIOS-RM) and Art. 4 | Covered by the study. Repeat it at each audit                                                                                |
| 5.7                 | Red teaming                                            | Art. 4                                  | Added: the audit includes a red-team exercise on the AI pipeline                                                             |
| 7.2 and 7.3         | Conflicting interactions and continuity of mitigations | Art. 37                                  | Article added                                                                                                                   |
| 7.4                 | Degradation over time                                  | Art. 34, Art. 35                       | Covered                                                                                                                      |
| 7.5                 | Logging and monitoring                                 | Art. 19 to 23                     | Covered                                                                                                                      |
| 7.6                 | Development environment protection                     | Art. 8, Art. 31 to 33          | Covered                                                                                                                      |
| 7.7                 | Malicious input detection and filtering                | Art. 39, Art. 42, Art. 43            | Covered                                                                                                                      |
| 7.8                 | Throttling model use                                   | Art. 42                                  | Covered. Applies to the order API, as no model is exposed                                                                    |
| Secondary source, category 9 | Hiding or rounding confidence levels                   | Art. 36                                  | Article added                                                                                                                   |
| 7.9                 | Optimising the size of the model                       | None                                       | Not applied: the models are forecasting and detection models, not large models that retain data. Review if the models change |

## 2.2 Security Articles

This section turns the 12 security chapters of section 2.1 into articles that can be checked. Each article says who must do what. It is linked to a chapter, to the threat sources it covers (section 1.6), to the Workshop 5 risks it reduces, and to the essential assets it protects.

**Total: 57 articles, in 12 chapters.** Articles are numbered from 1 to 57 across the chapters. The Workshop 5 risk codes (R1.1 to R14.2) keep their own numbering.

### Chapter I: Governance and accountability

| Article | Text | Type       | Responsible                  | Criterion | Sources  | Risks                | Assets     |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ---------------------------- | --------- | -------- | -------------------- | ---------- |
| Art. 1 | General management designates an **information security manager** with the authority to enforce the ISSP, and a steering committee that validates the policy and the action plan.                                                                                  | Preventive | General management           | C, I, D   | All      | (frame of all risks) | EA1 to EA8 |
| Art. 2 | Each essential asset has a **named owner** responsible for its classification, access rights and protection. Security roles (system administrators (DSI), Technical Service (Engineers), managers (Administration), Data Protection Officer) are written down and communicated.                                      | Preventive | Asset owners                 | C, I, D   | SR2, SR3 | R6.1, R7.2           | EA1 to EA8 |
| Art. 3 | Security incidents are reported to the security manager without delay and handled with a documented procedure (detect, contain, recover, learn). A personal data breach is notified to the Data Protection Officer, who informs the ANPDP.                         | Corrective | Information security manager | C, I, D   | All      | R1.1, R2.1           | EA1 to EA8 |
| Art. 4 | The ISSP, the rules and the action plans are audited (technical and organizational, including penetration tests and a red-team exercise on the AI pipeline) at least every [12 months] and after a major incident or change. Results go to the steering committee. | Detective  | Information security manager | C, I, D   | All      | (all risks)          | EA1 to EA8 |

### Chapter II: Access control and least privilege (logical and physical)

| Article | Text | Type       | Responsible               | Criterion | Sources                                 | Risks                           | Assets        |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------- | --------- | --------------------------------------- | ------------------------------- | ------------- |
| Art. 5 | Every account is **named and individual**. Shared, generic or anonymous accounts are forbidden, especially for system administrators (DSI) and Technical Service (Engineers).                                      | Preventive | Administration            | C, I      | SR2, SR3                                | R6.1, R7.2                      | EA2, EA7, EA8 |
| Art. 6 | Each user can access only the data, applications and dashboards needed for their role (least privilege).                                                                          | Preventive | Information system Admin (DSI)       | C, I      | SR1, SR2                                | R3.1, R5.2                      | EA3, EA6      |
| Art. 7 | Access rights are reviewed **every quarter** by the manager of each area, and unneeded rights are removed.                                                                        | Detective  | Administration            | C, I      | SR2, SR1                                | R6.1                            | EA2, EA6      |
| Art. 8 | The AI servers, the model registry and the training pipeline are accessible only to authorized engineers, with their named accounts.                                              | Preventive | Head of Technical Service | C, I      | SR3                                     | R7.2, R10.1, R11.1              | EA7           |
| Art. 9 | Access to server rooms is controlled and recorded. Cleaning and maintenance staff are accompanied or supervised, and no external person stays alone near servers or workstations. | Preventive | Information system Admin (DSI)       | C, I, D   | Cleaning service (critical stakeholder) | (Workshop 3, threat level 3.00) | EA1 to EA8    |

### Chapter III: Strong authentication and secure remote access

| Article | Text | Type       | Responsible         | Criterion | Sources   | Risks                        | Assets        |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------- | --------- | --------- | ---------------------------- | ------------- |
| Art. 10 | Every remote access to servers, databases, ERP and procurement systems, and the data warehouse goes only through a **VPN with multi-factor authentication (MFA)**. No server, database or logging system is administered directly over the public Internet. | Preventive | Information system Admin (DSI) | C, I, D   | SR6, SR2  | R1.1, R2.1, R5.1, R8.2, R9.2 | EA2, EA3, EA6 |
| Art. 11 | All privileged accounts, and managers who access the contract repository or the data warehouse, use MFA.                                                                                                                                                    | Preventive | Information system Admin (DSI) | C         | SR6, SR1  | R4.2, R5.2                   | EA5, EA6      |
| Art. 12 | Customer accounts on the sales website use MFA, login rate limiting, and an alert on a new device.                                                                                                                                                          | Preventive | Website management  | C, I      | SR6, SR10 | R2.2, R12.2                  | EA3           |

### Chapter IV: Change control and human validation

| Article | Text | Type       | Responsible         | Criterion | Sources   | Risks            | Assets   |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------- | --------- | --------- | ---------------- | -------- |
| Art. 13 | Any change to order-approval rules, safety-stock thresholds, anomaly-detection rules or user roles needs the **prior approval of a second authorized person**.                               | Preventive | Administration      | I         | SR2       | R6.1, R7.1, R9.1 | EA2, EA4 |
| Art. 14 | Each change is recorded in a tamper-proof history (who, what, when, why) and is **verified afterwards** by a person who did not make it.                                                     | Detective  | Administration      | I         | SR2       | R6.1, R9.1       | EA2, EA8 |
| Art. 15 | Ordering and approval are separated. A system administrator (DSI) cannot validate purchase orders or audit their own actions.                                                                      | Preventive | Administration      | I         | SR2       | R6.1, R6.2       | EA2      |
| Art. 16 | High-value purchase orders and changes of a critical supplier are **never executed automatically**. They need explicit human approval above a threshold defined by management. | Preventive | Procurement manager | I         | SR2, SR10 | R6.1, R6.2       | EA2      |
| Art. 17 | Safety-stock thresholds are compared **monthly** with the AI proposals. Orders are checked at random, and an alert is raised on repeated small orders.                                       | Detective  | Administration      | I         | SR2       | R6.2, R9.1       | EA2      |
| Art. 18 | Anomaly-detection rules are versioned and tested **every quarter**.                                                                                                                          | Detective  | Administration      | I         | SR2, SR10 | R7.1             | EA4      |

### Chapter V: Logging, traceability and monitoring

| Article | Text | Type       | Responsible                                | Criterion | Sources       | Risks                        | Assets        |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------ | --------- | ------------- | ---------------------------- | ------------- |
| Art. 19 | Every user action, AI recommendation, approval, override and privileged action is logged, with the user, the time, the model version and a reference to the input data. Logs are kept according to the organization's retention schedule and can be provided as evidence to the authorities (Law 09-04). | Detective  | Information system Admin (DSI) and Administration     | I         | SR2, SR3      | R8.1                         | EA8           |
| Art. 20 | Logs are write-once and copied **in real time** to a separate log server that system administrators (DSI) cannot modify. This server is under the authority of Administration, not of the Information system Admin (DSI) whose actions are logged.                                                                  | Preventive | Administration                             | I         | SR2           | R8.1, R8.2                   | EA8           |
| Art. 21 | Deleting or modifying a log needs the approval of a second authorized person.                                                                                                                                                                                                          | Preventive | Administration                             | I         | SR2           | R8.1                         | EA8           |
| Art. 22 | An alert is raised on any change to logs, rules or thresholds, on remote privileged sessions, and on large data exports. Alerts are reviewed within the response time defined by the organization.                                                                                                                  | Detective  | Administration                             | I, C      | SR2, SR1, SR6 | R2.1, R7.1, R8.1, R8.2, R9.2 | EA6, EA8      |
| Art. 23 | Calls to the order API, access to the contract repository, and access to the AI servers and the model registry are logged.                                                                                                                                                             | Detective  | Website management and Information system Admin (DSI) | C, I      | SR5, SR3      | R4.1, R5.1, R7.2, R10.1      | EA3, EA5, EA7 |

### Chapter VI: Data protection and encryption

| Article | Text | Type       | Responsible                                       | Criterion | Sources          | Risks       | Assets        |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------- | --------- | ---------------- | ----------- | ------------- |
| Art. 24 | Data and documents are classified with the confidentiality scale (C1 to C3) and handled according to their class.                                                                                                                                                     | Preventive | Data owners                                       | C         | All              | R3.1, R3.2  | EA3, EA6      |
| Art. 25 | C3 data is **encrypted at rest** (databases, data warehouse, tables with customer and supplier data) and **in transit** (TLS for APIs and IoT channels).                                                                                                              | Preventive | Information system Admin (DSI)                               | C         | SR6, SR1         | R2.1        | EA3, EA6      |
| Art. 26 | A **key management policy** defines how keys are created, stored apart from the data, accessed, rotated at defined intervals and revoked when necessary.                                                                                                                         | Preventive | Information system Admin (DSI)                               | C         | SR6, SR3         | R2.1        | EA6, EA7      |
| Art. 27 | USB ports are disabled on servers, on workstations that hold C3 data, and on engineer machines. Any exception needs approval, and removable media use is logged.                                                                                                      | Preventive | Information system Admin (DSI) and Head of Technical Service | C         | SR1, SR3         | R3.1, R10.1 | EA6, EA7      |
| Art. 28 | Uploading customer data, supplier contracts or AI models to personal or unapproved cloud storage is **blocked**. Outbound access is traced and the traces are analysed.                                                                                               | Preventive | Information system Admin (DSI)                               | C         | SR1, SR3         | R3.2, R10.2 | EA5, EA6, EA7 |
| Art. 29 | Exporting customer or supplier data needs an authorization, is logged, and large exports raise an alert (see Art. 22).                                                                                                                                              | Preventive | Data owners                                       | C         | SR1, SR6         | R2.1, R3.1  | EA6           |
| Art. 30 | Personal data processing follows Law 18-07: declaration or authorization from the ANPDP, a designated Data Protection Officer, a register of processing, respect of the rights of the persons concerned, authorization for transfers abroad, and breach notification. | Preventive | Data Protection Officer (to be designated)        | C         | Legal obligation | R2.1, R3.1  | EA3, EA6      |

### Chapter VII: AI model and pipeline integrity

| Article | Text | Type       | Responsible               | Criterion | Sources        | Risks            | Assets        |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | ------------------------- | --------- | -------------- | ---------------- | ------------- |
| Art. 31 | Each model is recorded in the model registry before deployment, with its version, owner, evaluation results, approval status and deployment date.                                                                                                                                                                  | Preventive | Head of Technical Service | I         | SR3            | R11.1            | EA7           |
| Art. 32 | Model files and the training pipeline are under **version control** with cryptographic integrity checks, run at each deployment and at regular intervals.                                                                                                                                                      | Detective  | Head of Technical Service | I         | SR3            | R7.2, R11.1      | EA7           |
| Art. 33 | A change to a model or to the pipeline is **reviewed by a second engineer** before it goes into production.                                                                                                                                                                                                        | Preventive | Head of Technical Service | I         | SR3            | R11.1            | EA7           |
| Art. 34 | A **rollback** to the last validated model is always possible. A designated engineer can trigger it immediately if poisoning, drift or an outage is detected.                                                                                                                                                      | Corrective | Head of Technical Service | I, D      | SR3, SR10      | R11.1, R11.2     | EA1, EA4, EA7 |
| Art. 35 | Prediction error and drift are **monitored continuously**, with alert thresholds defined and approved by the organization.                                                                                                                                                                                                            | Detective  | Head of Technical Service | I         | SR3, SR10      | R11.1            | EA1, EA4, EA7 |
| Art. 36 | Model confidence scores, anomaly scores and the reasons for an alert are shown **only to authorized internal roles**. They are never exposed to customers, suppliers or carriers.                                                                                                                                  | Preventive | Head of Technical Service | I, C      | SR10, SR5      | R12.1, R12.2     | EA4, EA7      |
| Art. 37 | Before a new protection (filter, throttling, detection rule) is put into production, its effect on the accuracy of the models and on the other protections is **tested and recorded**.                                                                                                                             | Preventive | Head of Technical Service | I         | SR3, SR10      | R11.1, R12.1     | EA4, EA7      |
| Art. 38 | No model can be queried directly by customers, suppliers, carriers or other outside parties. Any model interface, even internal, requires authentication, a limit on the number of queries, logging of queries, and an alert on repeated or systematic queries. Answers are limited to the fields that are needed. | Preventive | Head of Technical Service | C         | SR6, SR10, SR1 | R2.1, R2.2, R3.2 | EA6, EA7      |

### Chapter VIII: Input validation and resistance to evasion

| Article | Text | Type       | Responsible                                       | Criterion | Sources   | Risks              | Assets   |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------- | --------- | --------- | ------------------ | -------- |
| Art. 39 | Data from suppliers, carriers and external feeds is **validated** (format, range, plausibility) and goes to a **quarantine area** before it enters the integration pipeline or a training set. Only clean, validated copies are used for training, and the data lineage from source to model is kept. | Preventive | Head of Technical Service                         | I         | SR7, SR10 | R11.2, R14.2       | EA6, EA7 |
| Art. 40 | Delivery and route information from partners and external feeds is **cross-checked** with a second source (IoT or GPS data, another feed). If a feed looks suspect, a fallback applies and a person checks the data before it is used.                                                                | Detective  | Information system Admin (DSI) and Head of Technical Service | I         | SR7       | R14.1, R14.2       | EA3, EA5 |
| Art. 41 | External APIs and partner access use **authentication**, and partners connect only through authenticated interfaces.                                                                                                                                                                                  | Preventive | Information system Admin (DSI)                               | I         | SR7       | R4.1, R14.1, R14.2 | EA3, EA5 |
| Art. 42 | The public order API is **throttled**, access is controlled per account, probing patterns are detected, and several detection rules are kept **confidential** (not shown to users or partners).                                                                                                       | Preventive | Website management                                | I         | SR10, SR5 | R4.1, R12.1        | EA3, EA4 |
| Art. 43 | An order flagged as unusual, or coming from an account with signs of takeover, is **reviewed by a person** before execution.                                                                                                                                                                          | Preventive | Website management                                | I         | SR10      | R12.2              | EA3, EA4 |

### Chapter IX: Platform and network protection

| Article | Text | Type       | Responsible         | Criterion | Sources   | Risks            | Assets        |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------- | --------- | --------- | ---------------- | ------------- |
| Art. 44 | Services exposed to the Internet (remote access, website, order API) are inventoried and **patched** within the timeframe defined by the organization's patch-management policy.                                                      | Preventive | Information system Admin (DSI) | C, I, D   | SR6       | R1.1             | EA1 to EA8    |
| Art. 45 | The sales website and the order API have **anti-DoS** protection, a firewall and rate limiting, and an external service monitors their availability.                                                     | Preventive | Website management  | D         | SR11, SR6 | R13.1            | EA3           |
| Art. 46 | The network is **segmented**: the website is separated from the internal network (DMZ), warehouse and sales workstations are separated from servers, and the ERP and procurement databases are isolated. | Preventive | Information system Admin (DSI) | C, I, D   | SR6       | R1.1, R1.2, R5.1 | EA2, EA3, EA6 |
| Art. 47 | Mail filtering (malicious links and attachments) and antimalware run on all workstations and servers.                                                                                                    | Preventive | Information system Admin (DSI) | C, D      | SR6       | R1.2             | EA1 to EA8    |

### Chapter X: Third-party and ecosystem security

| Article | Text | Type       | Responsible               | Criterion | Sources   | Risks              | Assets   |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------- | --------- | --------- | ------------------ | -------- |
| Art. 48 | Contracts with hosting and cloud providers include an availability **SLA**, security clauses, breach notification, data location, and return of data.                                                                                                                                                                               | Preventive | Administration            | D, C      | SR8, SR11 | R13.2              | EA3      |
| Art. 49 | Contracts with suppliers, carriers, external data and API providers, and service providers (cleaning and maintenance included) include security and confidentiality clauses (NDA), quality and authentication requirements for the data or feeds they supply, and the duty to **notify a compromise** of their accounts or devices. | Preventive | Administration            | C, I      | SR7       | R5.1, R14.1, R14.2 | EA3, EA5 |
| Art. 50 | Carrier mobile applications and trackers are registered and managed (MDM), with remote lock or wipe if a device is lost or stolen.                                                                                                                                                                                                  | Corrective | Information system Admin (DSI)       | I, C      | SR7       | R14.1              | EA3      |
| Art. 51 | The origin of external models, libraries and datasets is recorded (an AI bill of materials) and their security is assessed before use.                                                                                                                                                                                              | Preventive | Head of Technical Service | I         | SR7, SR10 | R11.2              | EA7      |

### Chapter XI: Backup, continuity and recovery

| Article | Text | Type       | Responsible         | Criterion | Sources        | Risks        | Assets        |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------- | --------- | -------------- | ------------ | ------------- |
| Art. 52 | Operational databases, the data warehouse, AI servers and the model registry are backed up regularly, with at least one **offline copy** that cannot be reached from the network.                                                                          | Corrective | Information system Admin (DSI) | D         | SR6            | R1.1, R1.2   | EA2, EA6, EA7 |
| Art. 53 | Restoration is **tested regularly** and the results are recorded. Recovery time and data-loss objectives are defined for D4-level order and replenishment services.                                                                            | Corrective | Information system Admin (DSI) | D         | SR6, SR11      | R1.1         | EA2, EA3      |
| Art. 54 | A **degraded mode** exists for orders and replenishment (manual procedures, last validated rules), and the website can be **redeployed** on another host, tested every [period]. The continuity, resumption and recovery plans are handed to the BCP team. | Corrective | Administration      | D         | SR6, SR8, SR11 | R13.1, R13.2 | EA2, EA3      |

### Chapter XII: Awareness and professional secrecy

| Article | Text | Type       | Responsible                           | Criterion | Sources       | Risks            | Assets             |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------- | --------- | ------------- | ---------------- | ------------------ |
| Art. 55 | All staff receive security awareness training at hiring and every [period]\: data handling, phishing, reporting incidents.                                                                  | Preventive | Information security manager          | C, I      | SR4, SR6      | R1.2, R4.2, R5.2 | EA1 to EA8         |
| Art. 56 | **Targeted phishing training and simulations** for the sales service, the warehouse, managers and privileged users.                                                                         | Preventive | Head of Sales and Information system Admin (DSI) | C, D      | SR6           | R1.2, R4.2, R5.2 | EA3, EA6           |
| Art. 57 | Every employee signs a **professional secrecy and acceptable use** commitment (customer data, supplier contracts, AI models). Honest reports of mistakes are encouraged and not sanctioned. | Preventive | General management                    | C         | SR1, SR3, SR4 | R3.1, R10.1      | EA3, EA5, EA6, EA7 |

### Balance of the Articles by Type

A preventive article lowers the chance that the attack succeeds. A detective article finds it quickly. A corrective article limits the damage and restores the service.

| Type       | Articles | Share |
| ---------- | ----- | ----- |
| Preventive | 40    | 70.2% |
| Detective  | 11    | 19.3% |
| Corrective | 6     | 10.5% |

| Chapter                                                    | Preventive | Detective | Corrective |
| ------------------------------------------------------------ | ---------- | --------- | ---------- |
| Ch. I Governance and accountability                             | 2          | 1         | 1          |
| Ch. II Access control and least privilege (logical and physical) | 4          | 1         | 0          |
| Ch. III Strong authentication and secure remote access            | 3          | 0         | 0          |
| Ch. IV Change control and human validation                       | 3          | 3         | 0          |
| Ch. V Logging, traceability and monitoring                      | 2          | 3         | 0          |
| Ch. VI Data protection and encryption                            | 7          | 0         | 0          |
| Ch. VII AI model and pipeline integrity                           | 5          | 2         | 1          |
| Ch. VIII Input validation and resistance to evasion                | 4          | 1         | 0          |
| Ch. IX Platform and network protection                           | 4          | 0         | 0          |
| Ch. X Third-party and ecosystem security                       | 3          | 0         | 1          |
| Ch. XI Backup, continuity and recovery                          | 0          | 0         | 3          |
| Ch. XII Awareness and professional secrecy                       | 3          | 0         | 0          |

Check on the 22 risks of level Avoid and Reduce:

- Risks with **no detective article**: R1.1, R1.2, R13.1, R13.2, R2.2, R3.1, R3.2, R10.2, R11.2, R12.1, R12.2.
- Risks with **no corrective article**: R14.2, R2.2, R3.1, R3.2, R6.1, R7.1, R8.1, R8.2, R9.1, R9.2, R10.1, R10.2, R12.1, R12.2.

### Coverage of the Workshop 5 Risks

Every risk of the Workshop 5 treatment table is covered by at least one article.

| Level  | Risks covered                                                                                        | Number of risks |
| ------ | ---------------------------------------------------------------------------------------------------- | --------------- |
| Avoid  | R1.1, R1.2, R13.1, R13.2, R14.1, R14.2                                                               | 6               |
| Reduce | R2.1, R2.2, R3.1, R3.2, R6.1, R7.1, R8.1, R8.2, R9.1, R9.2, R10.1, R10.2, R11.1, R11.2, R12.1, R12.2 | 16              |
| Accept | R4.1, R4.2, R5.1, R5.2, R6.2, R7.2                                                                   | 6               |

| Risk  | Level  | Articles                                                                                  |
| ----- | ------ | -------------------------------------------------------------------------------------- |
| R1.1  | Avoid  | Art. 3, Art. 10, Art. 44, Art. 46, Art. 52, Art. 53                       |
| R1.2  | Avoid  | Art. 46, Art. 47, Art. 52, Art. 55, Art. 56                                  |
| R13.1 | Avoid  | Art. 45, Art. 54                                                                   |
| R13.2 | Avoid  | Art. 48, Art. 54                                                                   |
| R14.1 | Avoid  | Art. 40, Art. 41, Art. 49, Art. 50                                             |
| R14.2 | Avoid  | Art. 39, Art. 40, Art. 41, Art. 49                                             |
| R2.1  | Reduce | Art. 3, Art. 10, Art. 22, Art. 25, Art. 26, Art. 29, Art. 30, Art. 38 |
| R2.2  | Reduce | Art. 12, Art. 38                                                                   |
| R3.1  | Reduce | Art. 6, Art. 24, Art. 27, Art. 29, Art. 30, Art. 57                       |
| R3.2  | Reduce | Art. 24, Art. 28, Art. 38                                                        |
| R6.1  | Reduce | Art. 2, Art. 5, Art. 7, Art. 13, Art. 14, Art. 15, Art. 16            |
| R7.1  | Reduce | Art. 13, Art. 18, Art. 22                                                        |
| R8.1  | Reduce | Art. 19, Art. 20, Art. 21, Art. 22                                             |
| R8.2  | Reduce | Art. 10, Art. 20, Art. 22                                                        |
| R9.1  | Reduce | Art. 13, Art. 14, Art. 17                                                        |
| R9.2  | Reduce | Art. 10, Art. 22                                                                   |
| R10.1 | Reduce | Art. 8, Art. 23, Art. 27, Art. 57                                             |
| R10.2 | Reduce | Art. 28                                                                              |
| R11.1 | Reduce | Art. 8, Art. 31, Art. 32, Art. 33, Art. 34, Art. 35, Art. 37            |
| R11.2 | Reduce | Art. 34, Art. 39, Art. 51                                                        |
| R12.1 | Reduce | Art. 36, Art. 37, Art. 42                                                        |
| R12.2 | Reduce | Art. 12, Art. 36, Art. 43                                                        |
| R4.1  | Accept | Art. 23, Art. 41, Art. 42                                                        |
| R4.2  | Accept | Art. 11, Art. 55, Art. 56                                                        |
| R5.1  | Accept | Art. 10, Art. 23, Art. 46, Art. 49                                             |
| R5.2  | Accept | Art. 6, Art. 11, Art. 55, Art. 56                                             |
| R6.2  | Accept | Art. 15, Art. 16, Art. 17                                                        |
| R7.2  | Accept | Art. 2, Art. 5, Art. 8, Art. 23, Art. 32                                  |

---

## 2.3 Synthesis of the Articles and of the Impacts

### 2.3.1 Articles Synthesis

**Inputs used:** sections 1.1 (perimeter), 1.3 (strategic orientations), 1.5 (security needs), 1.6 (threat sources), 2.1 (chapters) and 2.2 (articles).

**Version:** updated for **57 articles** (after D8). The detailed data of each article (responsible, criterion, sources) is in section 2.2. This note keeps the traceability and the justification.

#### 1. Justification of the Chosen Chapters

##### 1.1 Basis of the choice

The chapters follow the three inputs required by the method:

- **The perimeter (1.1):** orders, replenishment, warehouse, delivery, supplier management, AI services, data and traceability.
- **The security needs (1.5):** critical availability (D4) for orders, replenishment, warehouse and delivery; confidentiality (C3) for customer data, models, training data and historical data; integrity (I2) almost everywhere.
- **The threat sources (1.6):** organised cyber criminals (very high potential), privileged insiders (system administrator (DSI), data scientist / Technical Service engineer), competitors, adversarial AI attackers, suppliers and carriers, hacktivists, and non-malicious sources (human error, provider failure).
- **The Workshop 5 measures:** the 28 risks and their treatment measures. The chapters group these measures by theme.

##### 1.2 The 12 chapters and the risks they address

| Chapter | Title | Criterion | Articles | Risks addressed                                       | Reference                                                                                               |
| --- | --------------------------------------------------------- | --------- | ----- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Ch. I  | Governance and accountability                             | C, I, D   | 4     | R1.1, R2.1, R6.1, R7.2                                | ISO/IEC 27001 (leadership, roles); ISO/IEC 27002 organizational controls                                |
| Ch. II  | Access control and least privilege (logical and physical) | C, I, D   | 5     | R3.1, R5.2, R6.1, R7.2, R10.1, R11.1                  | ISO/IEC 27002 access control and physical controls                                                      |
| Ch. III  | Strong authentication and secure remote access            | C, I, D   | 3     | R1.1, R2.1, R2.2, R4.2, R5.1, R5.2, R8.2, R9.2, R12.2 | ISO/IEC 27002 technological controls (authentication, secure access)                                    |
| Ch. IV  | Change control and human validation                       | I         | 6     | R6.1, R6.2, R7.1, R9.1                                | ISO/IEC 27002 change management; ethical principle of human oversight                                   |
| Ch. V  | Logging, traceability and monitoring                      | C, I      | 5     | R2.1, R4.1, R5.1, R7.1, R7.2, R8.1, R8.2, R9.2, R10.1 | ISO/IEC 27002 logging and monitoring; ISO/IEC 27090 logging and monitoring                              |
| Ch. VI  | Data protection and encryption                            | C         | 7     | R2.1, R3.1, R3.2, R10.1, R10.2                        | ISO/IEC 27002 cryptography and data leakage prevention; ISO/IEC 27701; Law 18-07                        |
| Ch. VII  | AI model and pipeline integrity                           | C, I, D   | 8     | R2.1, R2.2, R3.2, R7.2, R11.1, R11.2, R12.1, R12.2    | ISO/IEC 27090 (model poisoning, model theft, development environment protection, degradation over time) |
| Ch. VIII  | Input validation and resistance to evasion                | I         | 5     | R4.1, R11.2, R12.1, R12.2, R14.1, R14.2               | ISO/IEC 27090 (data poisoning, evasion, malicious input detection, throttling)                          |
| Ch. IX  | Platform and network protection                           | C, I, D   | 4     | R1.1, R1.2, R5.1, R13.1                               | ISO/IEC 27002 network and technological controls                                                        |
| Ch. X | Third-party and ecosystem security                        | C, I, D   | 4     | R5.1, R11.2, R13.2, R14.1, R14.2                      | ISO/IEC 27002 supplier relationships; ISO/IEC 27090 supply chain management                             |
| Ch. XI | Backup, continuity and recovery                           | D         | 3     | R1.1, R1.2, R13.1, R13.2                              | ISO/IEC 27002 backup and ICT continuity                                                                 |
| Ch. XII | Awareness and professional secrecy                        | C, I, D   | 3     | R1.2, R3.1, R4.2, R5.2, R10.1                         | ISO/IEC 27002 people controls (awareness, confidentiality)                                              |

##### 1.3 Link with the strategic orientations (section 1.3)

| Orientation of section 1.3                                           | Chapter    |
| -------------------------------------------------------------------- | ------------ |
| Obligation: clear responsibilities and roles                         | Ch. I           |
| Obligation: prior validation and later verification of modifications | Ch. IV, Ch. V       |
| Obligation: authentication and remote access                         | Ch. III           |
| Obligation: AI model and pipeline integrity                          | Ch. VII, Ch. VIII       |
| Obligation: logging, traceability and backups                        | Ch. V, Ch. XI      |
| Prohibition: direct public administration                            | Ch. III           |
| Prohibition: unauthorized media and external uploads                 | Ch. VI           |
| Prohibition: unverified automatic execution                          | Ch. IV           |
| Prohibition: shared or anonymous privileged accounts                 | Ch. II           |
| Recommendations: training, third parties, monitoring                 | Ch. XII, Ch. X, Ch. V |

##### 1.4 AI-specific justification

The comparison with ISO/IEC 27090 (section 2.1, part 4) and with Workshop 4 led to:

- **Three added articles:** Art. 36 (restricting confidence scores and alert reasons), Art. 37 (testing the effect of new protections), and Art. 38 (no direct querying of models by outside parties).
- **One changed article:** Art. 4 (red-team exercise on the AI pipeline).
- **Conditional attacks:** membership inference, model inversion, model exfiltration through queries and sensitive model output are *conditional* in Workshop 4 (decision Reduce). They are covered by Art. 38, Art. 36, Art. 42 and Art. 23.
- **Not applied, with reasons:** limiting the size of the model (the models are not large models that retain data); prompt injection and output injection (the case study has no chatbot or LLM). Review them if the system changes.

#### 2. Justification of the Variation of the Articles

##### 2.1 Article count

- Articles are numbered from 1 to 57 across the chapters. The former identifiers of the form RS-XXX-nn are listed in `Terminology_Mapping.md`.
- Duplicate articles were merged: **60 articles became 54**.
- Two articles were added after the comparison with ISO/IEC 27090 (D7): Art. 36 and Art. 37. This gives 56 articles.
- One article was added after the check with Workshop 4 (D8): Art. 38.
- **Total: 57 articles.**
- Responsibility for the logs moved to Administration (Art. 19, Art. 20, Art. 22), so that the Information system Admin (DSI) does not control the logs of its own actions (D8).

##### 2.2 Update-and-reduce exercise and its limit

| Old item (from the photos)                                          | Decision                                             | Where it is in the new ISSP     |
| ------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------- |
| Trace the modifications made to the data                            | Kept, extended to models and AI recommendations      | Art. 14, Art. 19            |
| Clear rules for the processing of personal data                     | Kept, made more precise                              | Art. 30                       |
| Protect the designs and models against theft                        | Modified: covers AI models and training data         | Art. 27, Art. 28, Art. 8 |
| Clear definition of responsibilities and roles                      | Kept                                                 | Art. 1, Art. 2            |
| Prior validation of modifications on the data                       | Kept, extended to rules, thresholds and large orders | Art. 13, Art. 16            |
| Verification and validation afterwards                              | Kept                                                 | Art. 14                       |
| Sensitive data protected by encryption with a key management policy | Kept                                                 | Art. 25, Art. 26            |
| Employees respect professional secrecy                              | Kept                                                 | Art. 57                       |

##### 2.3 Balance by type

A preventive article lowers the chance that the attack succeeds. A detective article finds it quickly. A corrective article limits the damage and restores the service.

| Type       | Articles | Share |
| ---------- | ----- | ----- |
| Preventive | 40    | 70.2% |
| Detective  | 11    | 19.3% |
| Corrective | 6     | 10.5% |

| Chapter                                                    | Preventive | Detective | Corrective |
| ------------------------------------------------------------ | ---------- | --------- | ---------- |
| Ch. I Governance and accountability                             | 2          | 1         | 1          |
| Ch. II Access control and least privilege (logical and physical) | 4          | 1         | 0          |
| Ch. III Strong authentication and secure remote access            | 3          | 0         | 0          |
| Ch. IV Change control and human validation                       | 3          | 3         | 0          |
| Ch. V Logging, traceability and monitoring                      | 2          | 3         | 0          |
| Ch. VI Data protection and encryption                            | 7          | 0         | 0          |
| Ch. VII AI model and pipeline integrity                           | 5          | 2         | 1          |
| Ch. VIII Input validation and resistance to evasion                | 4          | 1         | 0          |
| Ch. IX Platform and network protection                           | 4          | 0         | 0          |
| Ch. X Third-party and ecosystem security                       | 3          | 0         | 1          |
| Ch. XI Backup, continuity and recovery                          | 0          | 0         | 3          |
| Ch. XII Awareness and professional secrecy                       | 3          | 0         | 0          |

#### 3. Traceability Matrix (Article, Chapter, Risk, Essential Asset)

*Compiled from the article tables of section 2.2. The responsible person, the criterion and the threat sources of each article are given in section 2.2.*

| Article      | Chapter | Type       | Risk(s)                         | Essential asset(s) |
| --------- | --------- | ---------- | ------------------------------- | ------------------ |
| Art. 1 | Ch. I        | Preventive | (frame of all risks)            | EA1 to EA8         |
| Art. 2 | Ch. I        | Preventive | R6.1, R7.2                      | EA1 to EA8         |
| Art. 3 | Ch. I        | Corrective | R1.1, R2.1                      | EA1 to EA8         |
| Art. 4 | Ch. I        | Detective  | (all risks)                     | EA1 to EA8         |
| Art. 5 | Ch. II        | Preventive | R6.1, R7.2                      | EA2, EA7, EA8      |
| Art. 6 | Ch. II        | Preventive | R3.1, R5.2                      | EA3, EA6           |
| Art. 7 | Ch. II        | Detective  | R6.1                            | EA2, EA6           |
| Art. 8 | Ch. II        | Preventive | R7.2, R10.1, R11.1              | EA7                |
| Art. 9 | Ch. II        | Preventive | (Workshop 3, threat level 3.00) | EA1 to EA8         |
| Art. 10 | Ch. III        | Preventive | R1.1, R2.1, R5.1, R8.2, R9.2    | EA2, EA3, EA6      |
| Art. 11 | Ch. III        | Preventive | R4.2, R5.2                      | EA5, EA6           |
| Art. 12 | Ch. III        | Preventive | R2.2, R12.2                     | EA3                |
| Art. 13 | Ch. IV        | Preventive | R6.1, R7.1, R9.1                | EA2, EA4           |
| Art. 14 | Ch. IV        | Detective  | R6.1, R9.1                      | EA2, EA8           |
| Art. 15 | Ch. IV        | Preventive | R6.1, R6.2                      | EA2                |
| Art. 16 | Ch. IV        | Preventive | R6.1, R6.2                      | EA2                |
| Art. 17 | Ch. IV        | Detective  | R6.2, R9.1                      | EA2                |
| Art. 18 | Ch. IV        | Detective  | R7.1                            | EA4                |
| Art. 19 | Ch. V        | Detective  | R8.1                            | EA8                |
| Art. 20 | Ch. V        | Preventive | R8.1, R8.2                      | EA8                |
| Art. 21 | Ch. V        | Preventive | R8.1                            | EA8                |
| Art. 22 | Ch. V        | Detective  | R2.1, R7.1, R8.1, R8.2, R9.2    | EA6, EA8           |
| Art. 23 | Ch. V        | Detective  | R4.1, R5.1, R7.2, R10.1         | EA3, EA5, EA7      |
| Art. 24 | Ch. VI        | Preventive | R3.1, R3.2                      | EA3, EA6           |
| Art. 25 | Ch. VI        | Preventive | R2.1                            | EA3, EA6           |
| Art. 26 | Ch. VI        | Preventive | R2.1                            | EA6, EA7           |
| Art. 27 | Ch. VI        | Preventive | R3.1, R10.1                     | EA6, EA7           |
| Art. 28 | Ch. VI        | Preventive | R3.2, R10.2                     | EA5, EA6, EA7      |
| Art. 29 | Ch. VI        | Preventive | R2.1, R3.1                      | EA6                |
| Art. 30 | Ch. VI        | Preventive | R2.1, R3.1                      | EA3, EA6           |
| Art. 31 | Ch. VII        | Preventive | R11.1                           | EA7                |
| Art. 32 | Ch. VII        | Detective  | R7.2, R11.1                     | EA7                |
| Art. 33 | Ch. VII        | Preventive | R11.1                           | EA7                |
| Art. 34 | Ch. VII        | Corrective | R11.1, R11.2                    | EA1, EA4, EA7      |
| Art. 35 | Ch. VII        | Detective  | R11.1                           | EA1, EA4, EA7      |
| Art. 36 | Ch. VII        | Preventive | R12.1, R12.2                    | EA4, EA7           |
| Art. 37 | Ch. VII        | Preventive | R11.1, R12.1                    | EA4, EA7           |
| Art. 38 | Ch. VII        | Preventive | R2.1, R2.2, R3.2                | EA6, EA7           |
| Art. 39 | Ch. VIII        | Preventive | R11.2, R14.2                    | EA6, EA7           |
| Art. 40 | Ch. VIII        | Detective  | R14.1, R14.2                    | EA3, EA5           |
| Art. 41 | Ch. VIII        | Preventive | R4.1, R14.1, R14.2              | EA3, EA5           |
| Art. 42 | Ch. VIII        | Preventive | R4.1, R12.1                     | EA3, EA4           |
| Art. 43 | Ch. VIII        | Preventive | R12.2                           | EA3, EA4           |
| Art. 44 | Ch. IX        | Preventive | R1.1                            | EA1 to EA8         |
| Art. 45 | Ch. IX        | Preventive | R13.1                           | EA3                |
| Art. 46 | Ch. IX        | Preventive | R1.1, R1.2, R5.1                | EA2, EA3, EA6      |
| Art. 47 | Ch. IX        | Preventive | R1.2                            | EA1 to EA8         |
| Art. 48 | Ch. X       | Preventive | R13.2                           | EA3                |
| Art. 49 | Ch. X       | Preventive | R5.1, R14.1, R14.2              | EA3, EA5           |
| Art. 50 | Ch. X       | Corrective | R14.1                           | EA3                |
| Art. 51 | Ch. X       | Preventive | R11.2                           | EA7                |
| Art. 52 | Ch. XI       | Corrective | R1.1, R1.2                      | EA2, EA6, EA7      |
| Art. 53 | Ch. XI       | Corrective | R1.1                            | EA2, EA3           |
| Art. 54 | Ch. XI       | Corrective | R13.1, R13.2                    | EA2, EA3           |
| Art. 55 | Ch. XII       | Preventive | R1.2, R4.2, R5.2                | EA1 to EA8         |
| Art. 56 | Ch. XII       | Preventive | R1.2, R4.2, R5.2                | EA3, EA6           |
| Art. 57 | Ch. XII       | Preventive | R3.1, R10.1                     | EA3, EA5, EA6, EA7 |

**Reverse check (assets):** the number of articles that protect each essential asset. Articles marked EA1 to EA8 (Art. 1 to 4, Art. 9, Art. 44, Art. 47, Art. 55) count for every asset.

| EA1 | EA2 | EA3 | EA4 | EA5 | EA6 | EA7 | EA8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 10  | 20  | 28  | 16  | 15  | 26  | 26  | 14  |

No essential asset is left without an article.

#### 4. Coverage Check of the Workshop 5 Risks

| Level  | Risks covered                                                                                        | Number of risks |
| ------ | ---------------------------------------------------------------------------------------------------- | --------------- |
| Avoid  | R1.1, R1.2, R13.1, R13.2, R14.1, R14.2                                                               | 6               |
| Reduce | R2.1, R2.2, R3.1, R3.2, R6.1, R7.1, R8.1, R8.2, R9.1, R9.2, R10.1, R10.2, R11.1, R11.2, R12.1, R12.2 | 16              |
| Accept | R4.1, R4.2, R5.1, R5.2, R6.2, R7.2                                                                   | 6               |

| Risk  | Level  | Articles                                                                                  |
| ----- | ------ | -------------------------------------------------------------------------------------- |
| R1.1  | Avoid  | Art. 3, Art. 10, Art. 44, Art. 46, Art. 52, Art. 53                       |
| R1.2  | Avoid  | Art. 46, Art. 47, Art. 52, Art. 55, Art. 56                                  |
| R13.1 | Avoid  | Art. 45, Art. 54                                                                   |
| R13.2 | Avoid  | Art. 48, Art. 54                                                                   |
| R14.1 | Avoid  | Art. 40, Art. 41, Art. 49, Art. 50                                             |
| R14.2 | Avoid  | Art. 39, Art. 40, Art. 41, Art. 49                                             |
| R2.1  | Reduce | Art. 3, Art. 10, Art. 22, Art. 25, Art. 26, Art. 29, Art. 30, Art. 38 |
| R2.2  | Reduce | Art. 12, Art. 38                                                                   |
| R3.1  | Reduce | Art. 6, Art. 24, Art. 27, Art. 29, Art. 30, Art. 57                       |
| R3.2  | Reduce | Art. 24, Art. 28, Art. 38                                                        |
| R6.1  | Reduce | Art. 2, Art. 5, Art. 7, Art. 13, Art. 14, Art. 15, Art. 16            |
| R7.1  | Reduce | Art. 13, Art. 18, Art. 22                                                        |
| R8.1  | Reduce | Art. 19, Art. 20, Art. 21, Art. 22                                             |
| R8.2  | Reduce | Art. 10, Art. 20, Art. 22                                                        |
| R9.1  | Reduce | Art. 13, Art. 14, Art. 17                                                        |
| R9.2  | Reduce | Art. 10, Art. 22                                                                   |
| R10.1 | Reduce | Art. 8, Art. 23, Art. 27, Art. 57                                             |
| R10.2 | Reduce | Art. 28                                                                              |
| R11.1 | Reduce | Art. 8, Art. 31, Art. 32, Art. 33, Art. 34, Art. 35, Art. 37            |
| R11.2 | Reduce | Art. 34, Art. 39, Art. 51                                                        |
| R12.1 | Reduce | Art. 36, Art. 37, Art. 42                                                        |
| R12.2 | Reduce | Art. 12, Art. 36, Art. 43                                                        |
| R4.1  | Accept | Art. 23, Art. 41, Art. 42                                                        |
| R4.2  | Accept | Art. 11, Art. 55, Art. 56                                                        |
| R5.1  | Accept | Art. 10, Art. 23, Art. 46, Art. 49                                             |
| R5.2  | Accept | Art. 6, Art. 11, Art. 55, Art. 56                                             |
| R6.2  | Accept | Art. 15, Art. 16, Art. 17                                                        |
| R7.2  | Accept | Art. 2, Art. 5, Art. 8, Art. 23, Art. 32                                  |

**Result:** every risk of level Avoid (6), Reduce (16) and Accept (6) is covered by at least one article.

**Secondary check (type of article):**

- Risks of level Avoid or Reduce with **no detective article**: R1.1, R1.2, R13.1, R13.2, R2.2, R3.1, R3.2, R10.2, R11.2, R12.1, R12.2.
- Risks of level Avoid or Reduce with **no corrective article**: R14.2, R2.2, R3.1, R3.2, R6.1, R7.1, R8.1, R8.2, R9.1, R9.2, R10.1, R10.2, R12.1, R12.2.
- Among these, the Avoid-level risks without a detective article are R1.1, R1.2, R13.1 and R13.2 .

### 2.3.2 Impacts Synthesis

**Purpose:** show what the security articles change for the staff, for the external parties (suppliers, carriers, providers, customers) and for the systems. It supports the validation of the articles by the steering committee, which needs to know the cost and the friction of each measure.

**Inputs used:** the 57 articles of section 2.2, the 12 chapters of section 2.1, the system perimeter and the Workshop 5 treatment table.

#### 1. Impact on Staff and Internal Roles

##### 1.1 Who carries which articles

Each article has a responsible role. An article shared by two roles counts for both.

| Role                                                      | Articles carried                                                                                                                                                                                                   | Number |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| General management                                        | Art. 1, Art. 57                                                                                                                                                                                            | 2      |
| Information security manager                              | Art. 3, Art. 4, Art. 55                                                                                                                                                                                 | 3      |
| Asset owners and data owners                              | Art. 2, Art. 24, Art. 29                                                                                                                                                                                 | 3      |
| Administration                                            | Art. 5, Art. 7, Art. 13, Art. 14, Art. 15, Art. 17, Art. 18, Art. 19, Art. 20, Art. 21, Art. 22, Art. 48, Art. 49, Art. 54                                                        | 14     |
| Information system Admin (DSI)                                       | Art. 6, Art. 9, Art. 10, Art. 11, Art. 19, Art. 23, Art. 25, Art. 26, Art. 27, Art. 28, Art. 40, Art. 41, Art. 44, Art. 46, Art. 47, Art. 50, Art. 52, Art. 53, Art. 56 | 19     |
| Head of Technical Service (ML engineers, data scientists) | Art. 8, Art. 27, Art. 31, Art. 32, Art. 33, Art. 34, Art. 35, Art. 36, Art. 37, Art. 38, Art. 39, Art. 40, Art. 51                                                                   | 13     |
| Procurement manager                                       | Art. 16                                                                                                                                                                                                       | 1      |
| Website management                                        | Art. 12, Art. 23, Art. 42, Art. 43, Art. 45                                                                                                                                                           | 5      |
| Data Protection Officer                                   | Art. 30                                                                                                                                                                                                       | 1      |
| Head of Sales                                             | Art. 56                                                                                                                                                                                                       | 1      |

The Information system Admin (DSI) carries the largest share, followed by Administration and the Head of Technical Service. The **information security manager** and the **Data Protection Officer** must be formally designated to ensure clear ownership of the related articles.

##### 1.2 What changes in daily work

| Group                               | What changes in practice                                                                                                                                                                                                                                                                                         | Main articles                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| All staff                           | Training on data handling and phishing at hiring and regularly. A signed commitment on professional secrecy and acceptable use. Data and documents are classified (C1 to C3) and handled according to their class. Incidents must be reported without delay.                                                     | Art. 55, Art. 57, Art. 24, Art. 3                                  |
| Managers and privileged users       | Multi-factor authentication on privileged accounts and on access to the contract repository and the data warehouse. Remote access only through a VPN with MFA. Targeted phishing training and simulations.                                                                                                       | Art. 10, Art. 11, Art. 56                                             |
| System administrators (DSI) and Technical Service (Engineers) | Named, individual accounts only: no shared accounts. Access rights reviewed every quarter. No administration over the public Internet. USB ports disabled and uploads to personal storage blocked. A second approval for changes to articles and thresholds. Their actions are logged in a copy they cannot modify. | Art. 5, Art. 7, Art. 10, Art. 27, Art. 28, Art. 13, Art. 20 |
| Procurement and purchasing          | High-value orders and changes of a critical supplier always need explicit human approval above a threshold. Ordering and approval are separated. Monthly comparison of safety-stock thresholds with the AI proposals.                                                                                            | Art. 15, Art. 16, Art. 17                                             |
| Data scientists and ML engineers    | Every model is registered with its version and owner. A second engineer reviews each change before production. Integrity checks, drift monitoring and a rollback procedure. The effect of any new protection is tested and recorded.                                                                             | Art. 31 to 38                                                      |
| Sales and website team              | MFA and login limits for customer accounts. Throttling of the order API. A person reviews unusual orders before execution.                                                                                                                                                                                       | Art. 12, Art. 42, Art. 43                                             |
| Warehouse and logistics staff       | Role-based access to their dashboards and data only. Carrier and tracking information is cross-checked with a second source.                                                                                                                                                                                     | Art. 6, Art. 40                                                        |
| Management                          | Designates the security manager and the steering committee. Sets the open values (amounts, periods, thresholds). Decides on the audit cycle.                                                                                                                                                                     | Art. 1, Art. 4, and the values of D5                                  |

##### 1.3 Where the articles may create friction

The course notes that security can reduce productivity, and that users then find workarounds (for example writing down passwords or using a personal file-sharing service). The articles below carry that risk, so each one has a way to reduce it.

| Article                                                                        | Possible friction                                       | How to reduce it                                                                                               |
| --------------------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Art. 10, Art. 11 (MFA, VPN)                                             | Extra login steps for every remote or privileged access | Choose a simple second factor, and train users                                                                 |
| Art. 27, Art. 28 (USB, uploads)                                         | Staff lose a convenient way to move files               | Offer an approved way to share files and a quick exception process                                             |
| Art. 13, Art. 16 (second approval, human approval of high-value orders) | Orders and changes take longer                          | Set the threshold at a level that keeps routine orders fast, and define who can approve when someone is absent |
| Art. 43 (human review of unusual orders)                                  | Delays for some customers                               | Review only flagged orders, and set a maximum review time                                                      |
| Art. 7 (quarterly rights review)                                         | Extra work for managers                                 | Provide a short list per manager and use the same date each quarter                                            |
| Art. 56 (phishing simulations)                                            | Staff may feel tested                                   | Present them as training, and do not sanction honest reports (Art. 57)                                       |

The course also advises listening to users, testing the procedures, and avoiding more protections than people will respect. A short test period for the articles with the highest friction is recommended.

#### 2. Impact on External Parties

| Party                             | What they must do or accept                                                                                                                                                                                                               | Main articles                      |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Suppliers                         | Security and confidentiality clauses, authenticated access to the portal and APIs, quality requirements for the data they send, and the duty to notify a compromise. Their data goes through validation and a quarantine area before use. | Art. 49, Art. 39, Art. 41 |
| Carriers and drivers              | Tracking applications and trackers are registered and managed, with remote lock or wipe if a device is lost. Delivery and route information is cross-checked with a second source.                                                        | Art. 49, Art. 50, Art. 40 |
| Hosting and cloud providers       | An availability SLA, security clauses, breach notification, data location, and return of data. Redeployment tests of the website on another host.                                                                                         | Art. 48, Art. 54            |
| External data and API providers   | Authentication of the feeds, quality requirements, and plausibility checks on the data they supply.                                                                                                                                       | Art. 49, Art. 39, Art. 40 |
| Cleaning and maintenance services | Supervised or accompanied access near servers and workstations, and a confidentiality clause.                                                                                                                                             | Art. 9, Art. 49            |
| Customers                         | MFA and login limits on their account, and an alert on a new device. Their personal data is processed under Law 18-07, with their rights respected. Some unusual orders may be reviewed before execution.                                 | Art. 12, Art. 30, Art. 43 |
| ANPDP (authority)                 | Declarations or authorizations of processing, authorization for transfers abroad, and notification of breaches by the Data Protection Officer.                                                                                            | Art. 30, Art. 3            |

**Consequence for contracts:** most of the impact on external parties passes through contracts. The contract clauses (Art. 48, Art. 49) are a prerequisite for the other articles to be enforceable, so contracts with the critical suppliers, the carriers and the hosting provider should be reviewed first.

#### 3. Impact on Systems

| System                                            | What changes                                                                                                                                                                         | Main articles                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| ERP, WMS, TMS and inventory                       | Approval rules, thresholds and roles are changed only with a second approval and a change history. Updates are patched within a set delay. Access by role.                           | Art. 13, Art. 14, Art. 17, Art. 44, Art. 6 |
| Sales website and order API                       | MFA, throttling, anti-DoS protection, a firewall and confidential detection rules. Separation from the internal network.                                                             | Art. 12, Art. 42, Art. 45, Art. 46            |
| Integration service (ETL)                         | Validation and a quarantine area for external data, and data lineage kept. Authenticated interfaces for partners.                                                                    | Art. 39, Art. 41                                  |
| Databases and data warehouse                      | Encryption at rest and in transit, key management, controlled exports, offline backups and restoration tests.                                                                        | Art. 25, Art. 26, Art. 29, Art. 52, Art. 53 |
| AI services, model registry and training pipeline | Version control, integrity checks, second review of changes, rollback, drift monitoring. Models cannot be queried directly by outside parties. Restricted access for engineers only. | Art. 31 to 38, Art. 8                     |
| Logging and monitoring                            | A protected log copy on a separate server under Administration. Alerts on changes, remote privileged sessions and large exports.                                                     | Art. 19 to 23                                |
| Network and workstations                          | Segmentation (website, workstations, servers, databases), mail filtering, antimalware, disabled USB ports.                                                                           | Art. 46, Art. 47, Art. 27                       |
| Mobile and IoT devices                            | Carrier applications under device management. Warehouse scanners and terminals in the controlled network.                                                                            | Art. 50, Art. 46                                  |
| Continuity                                        | Degraded mode for orders and replenishment, and redeployment of the website on another host. Handed to the BCP team.                                                                 | Art. 52 to 54                                |

#### 4. Impact by Chapter

| Chapter                                                    | Articles | Main beneficiaries of the protection      | Main burden carried by                |
| ------------------------------------------------------------ | ----- | ----------------------------------------- | ------------------------------------- |
| Ch. I Governance and accountability                             | 4     | The whole organization                    | General management, security manager  |
| Ch. II Access control and least privilege (logical and physical) | 5     | Customer and business data, models        | Information system Admin (DSI), managers               |
| Ch. III Strong authentication and secure remote access            | 3     | Servers, databases, ERP                   | Information system Admin (DSI), privileged users       |
| Ch. IV Change control and human validation                       | 6     | Orders, stock thresholds, detection rules | Administration, procurement           |
| Ch. V Logging, traceability and monitoring                      | 5     | Audit trail, investigations               | Information system Admin (DSI), Administration         |
| Ch. VI Data protection and encryption                            | 7     | Customer data, models, contracts          | Information system Admin (DSI), all staff              |
| Ch. VII AI model and pipeline integrity                           | 8     | Forecasting and detection models          | Technical Service                     |
| Ch. VIII Input validation and resistance to evasion                | 5     | Training data, detection, order API       | Technical Service, website management |
| Ch. IX Platform and network protection                           | 4     | Website, order API, internal network      | Information system Admin (DSI)                         |
| Ch. X Third-party and ecosystem security                       | 4     | Delivery chain, hosting continuity        | Administration, Information system Admin (DSI)         |
| Ch. XI Backup, continuity and recovery                          | 3     | Orders and replenishment (D4)             | Information system Admin (DSI), Administration         |
| Ch. XII Awareness and professional secrecy                       | 3     | All essential assets                      | All staff, security manager           |

#### 5. Effort and Priorities (Estimate)

The estimate classifies the articles by the kind of work they need. It is not a cost. It helps the action plan to start with measures that are quick and protect the most serious risks.

| Effort | Kind of work                                                  | Articles                                                                                                                                                                                                                                                                                                                         |
| ------ | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Low    | Decisions, procedures, contracts and training. No new tool    | Art. 1, Art. 2, Art. 3, Art. 13, Art. 14, Art. 15, Art. 16, Art. 5, Art. 7, Art. 24, Art. 48, Art. 49, Art. 55, Art. 56, Art. 57                                                                                                                                                           |
| Medium | Configuration or adjustment of existing systems and processes | Art. 10, Art. 11, Art. 12, Art. 6, Art. 8, Art. 9, Art. 25, Art. 27, Art. 28, Art. 29, Art. 19, Art. 21, Art. 22, Art. 23, Art. 44, Art. 47, Art. 17, Art. 18, Art. 41, Art. 42, Art. 43, Art. 31, Art. 33, Art. 34, Art. 36, Art. 37, Art. 38, Art. 50, Art. 51 |
| High   | Projects: new infrastructure, separation or integration work  | Art. 4, Art. 20, Art. 26, Art. 30, Art. 32, Art. 35, Art. 39, Art. 40, Art. 45, Art. 46, Art. 52, Art. 53, Art. 54                                                                                                                                                                                 |

The high-effort articles include network segmentation, the protected log server, key management, validation and quarantine of external data, version control and drift monitoring of the models, anti-DoS protection, offline backups with restoration tests, and the degraded mode. The articles that address the six Avoid risks (R1.1, R1.2, R13.1, R13.2, R14.1, R14.2) should be started first, even when they are high effort, because they protect the continuity of orders and replenishment (class D4).

Check: 15 low, 29 medium and 13 high, which gives 57 of 57 articles.

---

## 3. Action Plan

**Purpose:** turn the 57 security articles of the ISSP into a sequence of actions, with an owner, a target date and a dependency for each. The plan starts with the six Avoid risks, then the sixteen Reduce risks, then the rest.

**Inputs used:** the article traceability matrix and coverage check, the impact analysis, and the Workshop 5 treatment table.

### 1. Priority Logic

1. **Avoid risks first** (R1.1, R1.2, R13.1, R13.2, R14.1, R14.2), even when the effort is high, because they threaten orders and replenishment (class D4).
2. **Reduce risks second** (16 risks), grouped by theme so that one team handles one block of work.
3. **Accept-level and remaining articles last**, except where one of them is the only detective line for a higher risk (Art. 23).
4. **Prerequisites before everything:** roles, parameter values and open decisions (Wave 0). Without them, many articles have no owner or no measurable value.
5. **Friction control:** articles with the highest friction (MFA, USB, second approval, order review) are tested with a pilot group before generalization (see `Impacts_Synthesis.md`, part 1.3).

### 2. Overview of the Waves

| Wave  | Scope                                                          | Articles     | Risks addressed                                                                        | Target        |
| ----- | -------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------- | ------------- |
| 0     | Prerequisites and decisions                                    | Art. 1 | Frame of all risks                                                                     | T0 + 2 weeks  |
| 1     | Avoid risks: ransomware, continuity, outages, external data    | 18 articles  | R1.1, R1.2, R13.1, R13.2, R14.1, R14.2 (and R4.1, R5.1, R7.2, R10.1 through Art. 23) | T0 + 3 months |
| 2     | Reduce risks: change control, logs, data, AI pipeline, website | 34 articles  | R2.1 to R12.2                                                                          | T0 + 6 months |
| 3     | Remaining articles, audit and red team                            | 4 articles   | R4.2, R5.2, physical access, all risks (audit)                                         | T0 + 9 months |
| Total |                                                                | 57 articles  | 28 risks                                                                               |               |

Check: 1 + 18 + 34 + 4 = 57 articles.

### 3. Detailed Actions

Effort comes from `Impacts_Synthesis.md`, part 5 (the highest level among the articles of the action). Owners are roles; the names are to be filled in when the roles are designated.

#### Wave 0: Prerequisites (T0 + 2 weeks)

| ID   | Action                                                                                                                                                                                                                                                  | Articles                                              | Owner                                                               | Effort | Depends on |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- | ------ | ---------- |
| A0.1 | Designate the information security manager and the Data Protection Officer, and publish the responsibilities                                                                                                                                    | Art. 1                                          | General management                                                  | Low    | None       |
| A0.2 | Define the operational parameters for order thresholds, alert review, log retention, key rotation, integrity checks, drift monitoring, patching, restoration tests, recovery objectives, audits and awareness training  | All articles with a value                             | General management, with the security manager and the Information system Admin (DSI) | Low    | A0.1       |
| A0.3 | Finalize the remaining implementation decisions: detection coverage for Avoid-level risks, website and hosting boundaries, infrastructure hosting model, finance perimeter, removable-media controls, software updates and log ownership                        | Art. 45, Art. 48, Art. 52 to 54, Art. 27, Art. 19 | Steering committee                                                  | Low    | A0.1       |

#### Wave 1: Avoid risks (T0 + 3 months)

| ID   | Action                                                                                                                                                                                                         | Articles                                                 | Risks                                             | Owner                                                      | Effort | Depends on                              |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------------- | ------ | --------------------------------------- |
| A1.1 | Harden access and the network against ransomware: authentication on privileged and remote access, patching, network segmentation, mail filtering and antimalware                                               | Art. 10, Art. 44, Art. 46, Art. 47            | R1.1, R1.2, R5.1                                  | Information system Admin (DSI)                                              | High   | A0.2, A0.3                |
| A1.2 | Prepare people and incident response: training, phishing simulations, incident reporting and response                                                                                                          | Art. 55, Art. 56, Art. 3                       | R1.1, R1.2, R2.1, R4.2, R5.2                      | Information security manager, Information system Admin (DSI), Head of Sales | Low    | A0.1                                    |
| A1.3 | Add detection of ransomware and outage signals by extending the website and system monitoring (proposal for G1, which keeps the article count at 57)                                                              | Art. 23                                             | R1.1, R1.2, R13.1, R13.2, R4.1, R5.1, R7.2, R10.1 | Website management, Information system Admin (DSI)                          | Medium | A0.2 (alert review time), A0.3          |
| A1.4 | Continuity of orders and replenishment: offline backups with restoration tests, degraded mode, redeployment of the website on another host. **Handed to the BCP team** (part 5)                                | Art. 52, Art. 53, Art. 54                       | R1.1, R1.2, R13.1, R13.2                          | Information system Admin (DSI), Administration                              | High   | A0.2 (recovery objectives, test period) |
| A1.5 | Protect the availability of the website and the order API: anti-DoS protection, hosting SLA and security clauses, return of data                                                                               | Art. 45, Art. 48                                  | R13.1, R13.2                                      | Website management, Administration                         | High   | A0.3 (G22, G23)                         |
| A1.6 | Secure the data chain with suppliers, carriers and external feeds: validation and quarantine, plausibility checks with a second source, security clauses, registered tracking devices with remote lock or wipe | Art. 39, Art. 40, Art. 41, Art. 49, Art. 50 | R14.1, R14.2, R11.2, R5.1                         | Head of Technical Service, Information system Admin (DSI), Administration   | High   | Contract review (see section 7)         |

#### Wave 2: Reduce risks (T0 + 6 months)

| ID   | Action                                                                                                                                                                                                  | Articles                                                   | Risks                                                     | Owner                                               | Effort | Depends on                                      |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------- | ------ | ----------------------------------------------- |
| A2.1 | Change control and privileged accounts: named accounts only, quarterly rights review, second approval of changes, separation of ordering and approval, monthly comparison of thresholds                 | Art. 2, Art. 5, Art. 7, Art. 13 to 18 | R6.1, R6.2, R7.1, R7.2, R9.1                              | Administration, Procurement manager, asset owners   | Medium | A0.2 (order amount, review period)              |
| A2.2 | Protected logs: copy under Administration that the Information system Admin (DSI) cannot modify, logging of system administrator (DSI) actions, alerts on changes and large exports                                                   | Art. 19 to 22                                  | R7.1, R8.1, R8.2, R9.2, R2.1                              | Administration, Information system Admin (DSI)                       | High   | A0.2 (retention), A0.3 (G27)                    |
| A2.3 | Data protection and Law 18-07: classification, encryption and key management, controlled exports, USB and upload control, personal data processing, role-based access                                   | Art. 24 to 30, Art. 6                       | R2.1, R3.1, R3.2, R10.1, R10.2, R5.2                      | Information system Admin (DSI), data owners, Data Protection Officer | High   | A0.1 (DPO), A0.2 (key rotation)                 |
| A2.4 | Protect the AI pipeline: model registry and versions, integrity checks, second review, drift monitoring, rollback, restricted access, no direct querying by outside parties, testing of new protections | Art. 31 to 38, Art. 8, Art. 51            | R11.1, R11.2, R12.1, R12.2, R2.1, R2.2, R3.2, R7.2, R10.1 | Head of Technical Service                           | High   | A0.2 (drift thresholds, integrity-check period) |
| A2.5 | Protect customer accounts and the order API: MFA and login limits, throttling, review of unusual orders                                                                                                 | Art. 12, Art. 42, Art. 43                         | R2.2, R4.1, R12.1, R12.2                                  | Website management                                  | Medium | Pilot test of the order review                  |

#### Wave 3: Remaining articles, audit and red team (T0 + 9 months)

| ID   | Action                                                                                                     | Articles                | Risks                                     | Owner                             | Effort | Depends on         |
| ---- | ---------------------------------------------------------------------------------------------------------- | -------------------- | ----------------------------------------- | --------------------------------- | ------ | ------------------ |
| A3.1 | MFA on the contract repository and the data warehouse, VPN with MFA for remote access                      | Art. 11            | R4.2, R5.2                                | Information system Admin (DSI)                     | Medium | Pilot test, A1.1   |
| A3.2 | Physical access control (including cleaning and maintenance services) and professional secrecy commitments | Art. 9, Art. 57 | R3.1, R10.1, Workshop 3 threat level 3.00 | Information system Admin (DSI), General management | Medium | A0.1               |
| A3.3 | First red-team exercise on the AI pipeline and first audit of the ISSP (part 6)                            | Art. 4            | All risks                                 | Information security manager      | High   | Waves 1 and 2 done |

### 4. Defense in Depth Check (Avoid Risks)

Each Avoid risk should be covered by independent lines of defense: preventive, detective and corrective. The table comes from the traceability matrix of `Rules_Synthesis.md`.

| Risk                           | Preventive                                 | Detective                 | Corrective                      | Result                                             |
| ------------------------------ | ------------------------------------------ | ------------------------- | ------------------------------- | -------------------------------------------------- |
| R1.1 Ransomware (servers)      | Art. 10, Art. 44, Art. 46            | Not defined | Art. 3, Art. 52, Art. 53 | Detection coverage required                                   |
| R1.2 Ransomware (workstations) | Art. 46, Art. 47, Art. 55, Art. 56 | Not defined | Art. 52                       | Detection coverage required                                   |
| R13.1 Outage (website)         | Art. 45                                  | Not defined | Art. 54                       | Detection coverage required; only one preventive and one corrective line |
| R13.2 Outage (hosting)         | Art. 48                                  | Not defined | Art. 54                       | Detection coverage required; only one preventive and one corrective line |
| R14.1 Altered supplier data    | Art. 41, Art. 49                       | Art. 40                 | Art. 50                       | Covered                                            |
| R14.2 Poisoned external data   | Art. 39, Art. 41, Art. 49            | Art. 40                 | None                            | **Corrective coverage required**             |

**Coverage improvements:**

1. Detection of ransomware and service outages should be added to system monitoring and incident alerting.
2. The rollback procedure for Art. 34 and the quarantine procedure for Art. 41 should also apply when poisoned data is discovered after it has been used.

### 5. Handover to the BCP Team

The checklist asks to hand the Business Continuity Plan (PCA) articles to the BCP team and to identify the recovery articles if they are in scope.

| Item handed over                            | Source article             | What the BCP team receives                                                                                                 | What the ISSP expects back                        |
| ------------------------------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| Offline backups and restoration tests       | Art. 52, Art. 53    | Critical assets (orders, replenishment, warehouse, delivery: class D4), the data to restore (databases, models, contracts) | Backup scheme, restoration test results and dates |
| Degraded mode for orders and replenishment  | Art. 54               | Services that must keep running, minimum level of service                                                                  | Written degraded-mode procedures                  |
| Redeployment of the website on another host | Art. 54, Art. 48    | Website and order API boundary (G22), hosting SLA                                                                          | Redeployment test report                          |
| Recovery objectives (time and data loss)    | Business continuity requirements | Define recovery objectives for validation | Approved recovery objectives |
| Resumption plan and disaster recovery plan  | Art. 52 to 54  | Scope of the project (G23 decides on-premise or cloud)                                                                     | Confirmation of what stays in the project scope   |

The ISSP keeps the three business continuity articles (Art. 52 to 54) as requirements. The detailed plans belong to the BCP team (decision G8).

### 6. Periodic Audit and Review

| Control                                                                                 | Frequency                                                        | Owner                                                   | Trigger for an extra review                                    |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------- | -------------------------------------------------------------- |
| Audit of the ISSP and of the action plan (articles applied, actions closed, gaps resolved) | At regular intervals; first audit at the end of Wave 3 | Information security manager                            | Major incident, new critical supplier, change of the perimeter |
| Red-team exercise on the AI pipeline                                                    | Defined by Art. 4                                             | Information security manager, Head of Technical Service | New model in production                                        |
| Follow-up of the action plan (status per action)                                        | Monthly during Waves 0 to 3, then quarterly                      | Information security manager                            | Delay of more than one month on a Wave 1 action                |
| Review of the rights and thresholds                                                     | Periods set in A0.2                                              | Administration                                          | Staff departure                                                |
| Review of excluded attacks (prompt injection, output injection, large models)           | At each change of the system                                     | Head of Technical Service                               | Addition of a chatbot or a language model                      |
| Redo the old-ISSP comparison (G19)                                                      | After the next professor session                                 | Whole team                                              | Professor presents Phases 2 and 3                              |

### 7. Dependencies and Risks of the Plan

- **Roles first.** Without the information security manager and the Data Protection Officer (A0.1), the articles Art. 1, Art. 3, Art. 4, Art. 30 and Art. 55 have no owner, and the plan cannot start.
- **Contracts are a prerequisite.** Most of the impact on suppliers, carriers and the hosting provider passes through contracts (Art. 48, Art. 49). The contracts with the critical suppliers, the carriers and the hosting provider should be reviewed in Wave 0 or at the start of Wave 1. They are not described in the case study.
- **Load on the Information system Admin (DSI).** It carries 19 articles, including most of the high-effort work of Waves 1 and 2. If resources are limited, the Wave 2 data work (A2.3) can be split in two, with encryption and key management after the USB and upload controls.
- **Friction.** MFA, USB control, second approval and order review are piloted before generalization.

---
