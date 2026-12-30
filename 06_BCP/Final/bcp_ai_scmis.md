# Business Continuity Plan (BCP)
**AI-Enabled Supply Chain Management Information System (AI-SCMIS)**

## 1. Introduction
This Business Continuity Plan (BCP) describes how the organization keeps its essential supply-chain activities running when the AI-SCMIS, its data, or its partners are unavailable or cannot be trusted. It extends the EBIOS RM study: Workshop 5 reduces the likelihood of the risks, and this plan prepares the response when one of them happens anyway.

### 1.1 Objectives
* Keep orders, stock, and deliveries under control, even in a degraded mode.
* Stop relying on AI recommendations as soon as their integrity is in doubt, and switch to controlled manual estimation.
* Keep human approval, traceability, and personal data protection during the crisis.
* Restore services in order of priority and return to normal operation safely.

### 1.2 Scope of this plan
This document is the Business Continuity Plan (PCA) only: it keeps activities running during a disruption. The Resumption of Activity Plan (PRA) and the Disaster Recovery Plan (PRS) are outside its scope. Annex A lists what is handed over to them.

### 1.3 Definitions and Hypotheses
* **DIMA (Maximum Acceptable Interruption Duration):** time after which the impact of an interruption becomes unacceptable.
* **RTO (Recovery Time Objective):** target time to restore the service, always shorter than the DIMA.
* **RPO (Recovery Point Objective):** maximum data loss, expressed in time.
* **Degraded mode:** minimum way of working used until the service is restored.
* Degraded-mode times, RTO and DIMA are all counted from the start of the interruption (or from its detection for an integrity incident).
* DIMA, service levels, staffing figures, RTO, RPO, activation thresholds, and test frequencies are proposed values, to be validated by management.
* The plan assumes that offline backups, restore tests, and the other Workshop 5 measures it relies on are in place. Until then, the targets below are not guaranteed.

---

## 2. Scope: Critical Activities and Recovery Objectives

| Priority | Essential asset | D class | Degraded mode by | RTO | DIMA | RPO | Minimum service level |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | EA3 - Order and delivery management | D4 | 1 h | 4 h | 8 h | 15 min | 100% of urgent and confirmed orders due within 24 h; 50% of normal daily volume |
| 2 | EA2 - Replenishment and inventory management | D4 | 2 h | 8 h | 24 h | 15 min | 100% of critical products reviewed daily |
| 3 | EA6 - Business and historical data | D3 | 1 h | 4 h (operational), 72 h (history) | 8 h (operational), 1 week (history) | 15 min (operational), 24 h (history) | Current orders, stock, suppliers, and deliveries available |
| 4 | EA4 - Anomaly and fraud detection | D3 | 1 h | 8 h | 24 h | 1 h | 100% of high-value and unusual orders checked by hand |
| 5 | EA7 - AI models and training data | D3 | 4 h | 24 h | 72 h | Last verified version | A verified model version, or AI disabled |
| 6 | EA1 - Demand forecasting | D3 | 24 h | 24 h | 72 h | 24 h | Forecast for critical products, adjusted by the planning manager |
| 7 | EA8 - Decision traceability and auditability | D2 | Immediately | 24 h | 48 h | Near zero | 100% of manual decisions recorded |
| 8 | EA5 - Supplier and delivery risk assessment | D2 | 24 h | 48 h | 72 h | 24 h | Critical suppliers and carriers followed directly |

*The activities are the eight essential assets of Workshop 1. The priority follows their availability class (D4 first). EA6 supports EA3 and EA2, so its operational data is restored together with them.*

### 2.1 Business Impact Analysis
Impact scale: **0** none, **1** limited, **2** serious, **3** unacceptable. The DIMA is the first point where the impact reaches 3. Impact types: H human, O operational, J legal, F financial, I image, S social.

| Activity | Main impacts | 1 h | 4 h | 8 h | 24 h | 48 h | 72 h | 1 week | Depends on |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| EA3 Orders and delivery | O, F, I | 1 | 2 | 3 | 3 | 3 | 3 | 3 | EA6, carriers, sales platform |
| EA2 Replenishment | O, F | 0 | 1 | 2 | 3 | 3 | 3 | 3 | EA6, EA1, suppliers |
| EA6 Operational data | O, F, J | 1 | 2 | 3 | 3 | 3 | 3 | 3 | Servers, backups |
| EA4 Anomaly and fraud control | F, J | 1 | 1 | 2 | 3 | 3 | 3 | 3 | EA6, written rules |
| EA7 AI models | O, F | 0 | 0 | 1 | 1 | 2 | 3 | 3 | Model registry, AI server |
| EA1 Demand forecasting | O, F | 0 | 0 | 0 | 1 | 2 | 3 | 3 | EA6, EA7 |
| EA8 Traceability | J, O | 0 | 1 | 1 | 2 | 3 | 3 | 3 | Logging system, register |
| EA5 Supplier risk | O, F | 0 | 0 | 0 | 1 | 2 | 3 | 3 | EA6, external feeds |

---

## 3. Triggering Scenarios

| Triggering scenario | Risks (Workshop 5) | Main impact | Activation threshold | Response |
| :--- | :--- | :--- | :--- | :--- |
| Ransomware on the servers | R1.1, R1.2 | EA1 to EA8 unavailable | Immediately on confirmed encryption | Cards A, B, C, D, and F |
| Denial of service or hosting outage | R13.1, R13.2 | No online orders | Website or order API down for 30 min | Card A (orders by phone or email) |
| False or blocked delivery events, false route feed | R14.1, R14.2 | Wrong delays, missing information | First confirmed inconsistency | Cards A and E |
| Data theft or leak | R2.1, R2.2, R3.1, R3.2, R4.1, R4.2, R5.1, R5.2 | Loss of confidentiality | Confirmed or strongly suspected extraction | Card F and Section 7 |
| Model theft | R10.1, R10.2 | Loss of intellectual property | Confirmed or strongly suspected extraction | Card D and Section 7 |
| Tampered model or poisoned data | R11.1, R11.2 | Distorted recommendations | Failed integrity check or unexplained drift | Card D |
| Weakened or evaded anomaly detection | R7.1, R7.2, R12.1, R12.2 | Fraud not flagged | Unapproved rule change or confirmed missed fraud | Card C (and Card D for R7.2) |
| Privileged abuse (approvals, logs, thresholds) | R6.1, R6.2, R8.1, R8.2, R9.1, R9.2 | Unreliable decisions and evidence | Unauthorized change detected | Cards B and F |
| Fire, water damage, or power cut at the server room | Outside the EBIOS scenarios | Local infrastructure lost | Server room unusable for 30 min | Recovery site (Section 6) and all cards |
| Absence of key staff | Outside the EBIOS scenarios | Decisions and operations delayed | Critical role without cover for 1 h | Deputy takes over (Section 4) |
| Internet or internal network outage | Outside the EBIOS scenarios | Partners and applications unreachable | Outage for 30 min | Backup link, then Cards A, B, and E |
| Cloud or AI provider outage | SR8 (excluded in Workshop 2 and handed to the BCP) | Data warehouse, forecasting, or supplier risk service unavailable | Outage for 1 h | Cards B, D, E, and F |
| Loss of warehouse or offices (earthquake, fire, flood) | Outside the EBIOS scenarios | Staff, stock, and equipment unavailable | Immediately on evacuation or access ban | People's safety first, then alternate work location and all cards |

---

## 4. Business Continuity Team

> **Note:** For incidents that involve administrator accounts, the DSI must not investigate or approve its own actions: an external incident response provider, appointed in advance, replaces the DSI and reports to the crisis director. The suspect account holder and their direct reports are not alerted and do not take part in steps 1, 2, and 4.

| Role | Main holder | Deputy | Responsibilities |
| :--- | :--- | :--- | :--- |
| Crisis director | Administration (senior manager) | Designated second manager | Activates and closes the plan, arbitrates priorities, approves external communication. |
| IT recovery lead | Information System Admin (DSI) | Second system administrator or external provider | Isolates systems, preserves evidence, restores services. |
| AI lead | Head of Technical Service | Senior engineer | Disables or rolls back models, checks data and model integrity. |
| Order and warehouse lead | Warehouse service manager | Shift supervisor | Runs manual reception, picking, and dispatch. |
| Procurement lead | Procurement manager | Planning manager | Manual replenishment and supplier follow-up. |
| Sales and client lead | Sales Service manager | Website management | Informs clients, takes orders through other channels. |
| Control and finance lead | Finance and accountants service | Control manager | Checks high-value orders, invoices, and payments. |
| Data protection and traceability lead | CISO/governance | Data protection officer | Keeps the incident register, handles legal notification. |

### 4.1 Activation Procedure

| Step | Time | Action | Owner |
| :--- | :--- | :--- | :--- |
| **1. Alert** | 0 to 15 min | Report the incident by phone to the IT recovery lead and the crisis director (crisis director only if an administrator may be involved). Activity leads may start their continuity card at once. | Any employee |
| **2. Assess** | 15 to 30 min | Identify the affected assets, the scenario of Section 3, and whether data or models can still be trusted. | IT recovery lead (or external provider), AI lead |
| **3. Activate** | 30 to 45 min | Declare the BCP, call the team, open the incident register. | Crisis director |
| **4. Contain** | From 30 min | Isolate systems, block accounts, stop automatic actions, preserve logs. | IT recovery lead (or external provider) |
| **5. Continue** | From alert, at the latest by the times of Section 2 | Apply the continuity cards in priority order. | Activity leads |
| **6. Recover** | From 45 min, alongside containment | Restore and verify services (Section 6 and Annex A). | IT recovery lead, AI lead |
| **7. Close** | After return | Reconcile data, hold the review, update the plan and the risk study. | Crisis director |

### 4.2 RACI Matrix
R = Responsible, A = Accountable, C = Consulted, I = Informed. For administrator incidents, the external provider takes the DSI column.

| Task | Crisis director | DSI | AI lead | Activity leads | Data protection lead |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Activate and close the plan | A/R | C | C | I | I |
| Contain the incident | A | R | C | I | C |
| Run degraded mode | A | C | C | R | I |
| Disable or roll back a model | I | C | A/R | C | I |
| Restore services | A | R | R | C | I |
| Legal notification | A | C | C | I | R |

---

## 5. Continuity Cards by Activity

### Card A - Orders and deliveries (EA3)
| Item | Content |
| :--- | :--- |
| **Owner** | Order and warehouse lead, with Sales and client lead |
| **Start** | Order system, API, or order data unavailable or untrusted |
| **Degraded mode** | 1. Get the latest order and stock export. 2. Take orders by phone or email with identity check. 3. Use printed or offline pick lists. 4. Book carriers directly by phone. |
| **Priority** | Confirmed orders due within 24 h, then critical customers, then other orders. |
| **Controls** | Number every manual order; a second person checks quantities and addresses; do not accept unverified delivery events. |
| **Return to normal** | Enter manual orders into the system, remove duplicates, reconcile stock with a physical count of the affected products. |

### Card B - Replenishment and inventory (EA2, EA1, EA5)
| Item | Content |
| :--- | :--- |
| **Owner** | Procurement lead |
| **Start** | ERP, forecasting, or supplier risk service unavailable or untrusted |
| **Degraded mode** | 1. Take the last forecast produced before the suspected compromise. 2. Calculate reorder points in an offline spreadsheet with the last approved safety-stock thresholds. 3. Submit orders for approval. 4. Send approved orders by phone or email. |
| **Priority** | Fast-moving and critical products; suppliers with long lead times. |
| **Controls** | Double approval for large or exceptional orders; thresholds frozen during the crisis; confirm supplier delays by direct contact. |
| **Return to normal** | Compare manual orders with the restored AI proposals before automatic suggestions are used again. |

### Card C - Anomaly and fraud control (EA4)
| Item | Content |
| :--- | :--- |
| **Owner** | Control and finance lead |
| **Start** | Detection unavailable or untrusted, or any time orders are processed by hand |
| **Degraded mode** | Apply fixed written rules: review orders above the approval limit, unusual quantities, repeated changes, duplicate invoices, and new delivery addresses. |
| **Priority** | High-value orders and payments. |
| **Controls** | Reviewer is different from the person who entered the order; hold payment when in doubt. |
| **Return to normal** | Restore the approved rules and thresholds, then re-analyse the transactions of the crisis period. |

### Card D - AI models and training data (EA7)
| Item | Content |
| :--- | :--- |
| **Owner** | AI lead |
| **Start** | Failed integrity check, unexplained drift, suspected theft, or AI service outage |
| **Degraded mode** | 1. Disable the suspect AI service. 2. Roll back to the last version verified as clean in the model registry, if one is available. 3. Otherwise managers decide manually. |
| **Priority** | Models that trigger or propose purchases and fraud alerts. |
| **Controls** | Stop retraining and automatic data ingestion; quarantine suspect datasets; verify model file integrity. |
| **Return to normal** | Re-test on a trusted reference dataset; approval by the AI lead and the business owner before redeployment. |

### Card E - Suppliers, carriers and external feeds
| Item | Content |
| :--- | :--- |
| **Owner** | Procurement lead, with AI lead for data feeds |
| **Start** | Inconsistent, blocked, or unavailable delivery or external data |
| **Degraded mode** | Cut the suspect feed; confirm delivery status by phone, IoT, or GPS data; use an approved alternative carrier. |
| **Priority** | Deliveries of critical products and urgent client orders. |
| **Controls** | Cross-check two independent sources before changing a delivery plan. |
| **Return to normal** | Reconnect only after new credentials are issued and the data is validated. |

### Card F - Data, logs and traceability (EA6, EA8)
| Item | Content |
| :--- | :--- |
| **Owner** | Data protection and traceability lead, with IT recovery lead |
| **Start** | Database or logs unavailable, altered, or exposed |
| **Degraded mode** | Record decisions, approvals, and overrides in a manual register; work from the latest verified data export. |
| **Priority** | Current orders, stock, and the evidence of the incident. |
| **Controls** | Keep a separate write-once copy of logs; restrict access to the register; never erase an affected machine before evidence is saved. |
| **Return to normal** | Import the register into the system and keep the signed original for audit. |

---

## 6. Resources and Recovery

### 6.1 Minimum Resources

| Resource | Requirement | Owner |
| :--- | :--- | :--- |
| **Backups** | Operational data: immutable replication every 15 min, plus a daily offline copy. History: daily. If replicas are also compromised, the offline copy applies and up to 24 h of data may have to be re-entered. | DSI |
| **Degraded-mode export** | Orders, stock, forecasts, thresholds, and suppliers exported every 4 h to an encrypted, isolated laptop; later orders rebuilt from emails, pick lists, and carrier records. | DSI |
| **Recovery environment** | Spare or cloud servers at a different location, able to run the database, ERP/WMS/TMS, integration service, order API, and AI services. | DSI |
| **Clean workstations** | Preconfigured spare laptops, not joined to the affected network. | DSI |
| **Offline kit** | Printed contact list, order and register forms, last stock export, supplier and carrier contacts, approved thresholds. | Activity leads |
| **AI reference set** | Last approved model versions, their integrity hashes, and a trusted test dataset, stored apart. | Head of Technical Service |
| **Backup Internet link** | Second provider or mobile connection. | DSI |
| **Alternate work location** | Site able to receive orders and coordinate warehouse work. | Administration |
| **Communication** | Mobile phones and a messaging group independent of company servers. | Administration |

### 6.2 Minimum Staff and Equipment over Time
Proposed figures, to be adjusted to the real headcount.

| Resource | 0 to 4 h | 4 to 24 h | 24 to 72 h | After 72 h |
| :--- | :---: | :---: | :---: | :---: |
| Warehouse staff | 4 | 6 | 6 | 8 |
| Sales staff | 2 | 3 | 3 | 3 |
| Procurement and planning staff | 1 | 2 | 2 | 3 |
| Control and finance staff | 1 | 1 | 2 | 2 |
| IT and AI staff | 3 | 4 | 4 | 4 |
| Clean laptops | 4 | 8 | 10 | 12 |
| Phones | 6 | 8 | 8 | 8 |

### 6.3 Critical Providers
Names and contacts to be completed and kept in the offline kit.

| Provider type | Critical service | Fallback | Activities |
| :--- | :--- | :--- | :--- |
| Internet provider | Connectivity | Second link or mobile | All |
| Web hosting provider | Sales website and API | Phone and email orders, redeployment | EA3 |
| Cloud or AI provider | Hosted data and AI services | Local export, manual decisions | EA1, EA5, EA6, EA7 |
| ERP/WMS/TMS vendor | Support and clean installation | Offline forms and spreadsheets | EA2, EA3 |
| Carriers | Delivery and tracking | Approved alternative carrier | EA3 |
| Incident response provider | Investigation, DSI replacement | Second provider | All |

---

## 7. Crisis Communication

| Audience | Message | Channel | Deadline | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Continuity team | Incident, impact, first actions | Phone, messaging group | 15 min | IT recovery lead |
| Employees | Degraded mode instructions, what not to do | SMS, team briefing | 1 h | Crisis director |
| Affected clients | Effect on orders and next update | Email, phone | 4 h | Sales and client lead |
| Suppliers and carriers | Temporary procedure and verification contacts | Phone, email | 4 h | Procurement lead |
| Hosting and software providers | Incident ticket and requested actions | Provider support line | 1 h | IT recovery lead |
| ANPDP | Personal data breach notification (Law 18-07 as amended by Law 25-11), completed later if facts are missing | Official procedure | Within 5 days of becoming aware | Data protection lead |
| Affected persons | What happened and how to protect themselves, when the risk to them requires it | Email, phone, letter | Without delay (confirm conditions in the law) | Data protection lead |

*Only the crisis director, or a person named by the director, speaks to the press or publishes a public message. No technical detail about the weakness is disclosed.*

---

## 8. Tests, Indicators and Maintenance

### 8.1 Exercise Programme

| Exercise | Scenario | Participants | Frequency |
| :--- | :--- | :--- | :--- |
| **Restore test** | Restore the operational database and measure RTO and RPO | DSI | Quarterly |
| **Manual operations drill** | Process orders and replenishment without the system | Warehouse, Sales, Procurement | Every 6 months |
| **AI fallback drill** | Disable a model and roll back to the approved version | Technical Service, business owners | Every 6 months |
| **Full crisis exercise** | Ransomware with data leak | Whole continuity team | Yearly |
| **Call-tree test** | Reach all holders and deputies by phone | Whole continuity team | Quarterly |
| **Recovery site switch** | Run order processing from the recovery environment | DSI, Warehouse, Sales | Yearly |

### 8.2 Performance Indicators

| Indicator | Target |
| :--- | :--- |
| Time to activate the plan | 45 min or less |
| Activities reaching degraded mode within the time of Section 2 | 100% of D4 activities |
| Restore tests meeting RTO and RPO | 100% |
| Degraded-mode exports completed on schedule | 100% |
| Manual decisions recorded in the register | 100% |
| Team members who joined at least one exercise in the year | 100% |

### 8.3 Maintenance
The plan is owned by the Administration. It is reviewed every year, after each exercise or real incident, and after any major change to the system, the models, the suppliers, or the team. Contact lists are checked every three months. Lessons learned are fed back into the Workshop 5 treatment plan.

---
