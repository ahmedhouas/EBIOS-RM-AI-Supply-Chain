# Workshop 4 - Operational Scenarios

*EBIOS RM - AI-Enabled Supply Chain Management Information System (AI-SCMIS)*

## 1. Method

Each strategic scenario of Workshop 3 is broken down into operational scenarios. Every operational scenario has a code SO[scenario].[number], for example SO1.1 is the first operational scenario of SS1. For each one, the table gives the vulnerability that is exploited, its vulnerability score, the attack path in four steps (Know, Enter, Find, Exploit), and its likelihood. The 14 strategic scenarios give 28 operational scenarios.

### 1.1 Hypotheses

- **Network:** the sales website is separated from the internal network. Attacks through the website or its hosting provider reach only the data and services of the website.
- **Gravity:** taken from Workshop 3 for each strategic scenario (G2 to G4, scale of section 1.2).
- **Impact class:** the impact criterion is High when the targeted asset is class C3, I2, D3 or D4 (gravity G3 and G4) and Medium when it is class C2, I1 or D2 (gravity G2).
- **Selection rule:** for each strategic scenario, the two paths with the highest likelihood and different entry points are developed (in case of a tie: the direct path, then the most threatening relay of Workshop 3). SS3, SS8, SS9 and SS10 have only a direct path in Workshop 3 (the insider uses his own access), so their two operational scenarios are two different execution channels (local access, then remote or Internet access).
- The attack paths and the weaknesses are hypotheses built from the case study, as stated in Workshop 3. They are not measured facts.

### 1.2 Gravity scale

| Gravity | Level | Meaning | Assets concerned (classes of Workshop 1) |
|---|---|---|---|
| G1 | Minor | Negligible consequences, absorbed by normal operations. No scenario of this workshop is at this level. | - |
| G2 | Significant | Limited consequences that the company can absorb or correct. | C2, I1, D2 |
| G3 | Serious | Important losses or damage to the business, the data or the image of the company. | C3, I2, D3 |
| G4 | Critical | Major impact on the continuity of the business. | D4 |

### 1.3 Vulnerability score (out of 10)

The score is the sum of five criteria. The best case for the attacker is 10 and the worst case is 4.5.

| Criterion | Option | Value | Meaning |
|---|---|---|---|
| Attack vector | Network | 2 | The attack is possible remotely (Internet, supplier portal, email) |
|  | Local | 0.5 | The attack needs physical access or a local session (USB, workstation, admin console) |
| Attack complexity | Low | 2 | No special condition, easy to repeat |
|  | High | 1 \* | Needs preparation, a second weakness or the agreement of another person |
| Privileges required | No | 2 | The attacker needs no account on the target |
|  | Yes | 1 | The attacker needs an account or access rights |
| User interaction | No | 2 | No action from a legitimate user is needed |
|  | Yes | 1 \* | A legitimate user must act (open an attachment, install an update) |
| Impact on the targeted criterion | High | 2 | Targeted asset of class C3, I2, D3 or D4 |
|  | Medium | 1 | Targeted asset of class C2, I1 or D2 |

*\* Value not given in the handwritten notes, assumed by symmetry with the other options. To be confirmed by the team.*

### 1.4 Likelihood and decision

**Likelihood = Gravity x Vulnerability score.** The maximum is 40 (G4 x 10). The result is placed on the scale below, which gives the treatment decision.

| Likelihood | Decision | Meaning |
|---|---|---|
| 0 to less than 7 | Neglect | The scenario is ignored |
| 7 to less than 20 | Accept | The scenario is accepted and monitored |
| 20 to 33 (included) | Reduce | Security measures are needed to bring the scenario down (Workshop 5) |
| more than 33 | Avoid | The scenario is not tolerable; the cause must be removed or the activity changed |

## 2. Operational Scenarios

| Code | Strategic scenario | Vulnerability | Score | Attack path | Likelihood<br>(G x score) | Decision |
|---|---|---|---|---|---|---|
| SO1.1 | SS1 - Ransomware<br>(Direct) | Remote-access service of the local servers reachable from the Internet and not fully patched | 9 | Know: scan of the company's public addresses. Enter: exploit the unpatched service or reuse stolen credentials. Find: locate the database and data-warehouse server, the AI server and the ERP/WMS hosts. Exploit: delete backups, encrypt the servers, demand a ransom. | 9 x 4 = 36 | Avoid |
| SO1.2 | SS1 - Ransomware<br>(Indirect: Warehouse service, Sales Service) | Staff not trained against phishing; workstations on the same local network as the servers | 9 | Know: collect employee names and email addresses. Enter: phishing email with a malicious attachment. Find: from the workstation, discover the servers on the Wi-Fi/Ethernet network and reuse saved credentials. Exploit: encrypt the ERP/WMS data and shared folders. | 9 x 4 = 36 | Avoid |
| SO2.1 | SS2 - Data theft and extortion<br>(Direct) | Database and data-warehouse server reachable through a remote-access service with weak access control | 9 | Know: scan of public services. Enter: exploit the remote service or use stolen credentials. Find: customer and supplier tables in the operational database and the data warehouse. Exploit: export the data, then sell it or extort the company. | 9 x 3 = 27 | Reduce |
| SO2.2 | SS2 - Data theft and extortion<br>(Indirect: Clients) | Customer accounts without multi-factor authentication, passwords reused elsewhere | 9 | Know: leaked credential lists. Enter: credential stuffing on the sales website. Find: customer profiles and order history in the accounts. Exploit: collect personal data (limited to the website, which is separated from the internal network) and sell it. | 9 x 3 = 27 | Reduce |
| SO3.1 | SS3 - Malicious employee, personal data<br>(Direct, local access) | Workstation with access to customer data and active USB ports, with no control of removable media | 7.5 | Know: the employee knows which workstation gives access to customer data. Enter: legitimate login. Find: customer personal data in the order tools. Exploit: copy the data to a USB drive and take it out. | 7.5 x 3 = 22.5 | Reduce |
| SO3.2 | SS3 - Malicious employee, personal data<br>(Direct, Internet access) | Open Internet access from workstations, with no filtering of uploads to external storage | 9 | Know: the employee knows the data is reachable. Enter: legitimate login. Find: export of customer data. Exploit: upload the data to a personal cloud space or send it by email. | 9 x 3 = 27 | Reduce |
| SO4.1 | SS4 - Competitor, sales data<br>(Direct) | Sales website and order API return order and sales history without strict access control per account | 8 | Know: the competitor identifies the public sales website and the order API. Enter: creates a normal client account and calls the API with modified identifiers. Find: the endpoints that return the sales history (volumes, prices, customers). Exploit: downloads the data (the internal network is not reached, the website being separated). | 8 x 2 = 16 | Accept |
| SO4.2 | SS4 - Competitor, sales data<br>(Indirect: Sales Service) | Sales staff not trained against targeted phishing; workstations with direct access to the sales history | 8 | Know: collect names, roles and email addresses of the sales staff (public sources). Enter: targeted phishing email with a malicious attachment or a fake login page. Find: from the workstation, the sales history files and the saved data warehouse access. Exploit: copy the historical sales and strategic data out of the company. | 8 x 2 = 16 | Accept |
| SO5.1 | SS5 - Competitor, supplier contracts<br>(Direct) | Remote-access service of the local servers reachable from the Internet and not fully patched | 8 | Know: scan of the company's public addresses. Enter: exploit the unpatched service or reuse stolen credentials. Find: the ERP / procurement database that holds the supplier contracts. Exploit: copy the contracts and the commercial conditions. | 8 x 2 = 16 | Accept |
| SO5.2 | SS5 - Competitor, supplier contracts<br>(Indirect: Administration) | Managers who hold contracts are targeted by phishing, with no strong authentication (no MFA) | 8 | Know: identify the managers in charge of supplier contracts (organization chart, professional networks). Enter: targeted phishing (fake login page) to steal credentials. Find: the contracts in the mailbox, the shared folders or the ERP. Exploit: exfiltrate the contracts and the commercial conditions. | 8 x 2 = 16 | Accept |
| SO6.1 | SS6 - Administrator bypasses order validation<br>(Direct, local access) | Administrator can change approval thresholds and roles without double approval or change history | 7.5 | Know: the administrator knows the approval rules. Enter: legitimate admin login on the local console. Find: approval rules and role rights in the configuration. Exploit: remove the validation step or grant approval rights, then place high-value orders unchecked. | 7.5 x 3 = 22.5 | Reduce |
| SO6.2 | SS6 - Administrator bypasses order validation<br>(Indirect variant: collusion with a Supplier contact) | No independent check of orders linked to a supplier contact | 6.5 | Know: the administrator and the supplier contact agree on the scheme. Enter: admin login. Find: orders from that supplier that fall under the approval threshold. Exploit: orders are placed and paid without human validation. | 6.5 x 3 = 19.5 | Accept |
| SO7.1 | SS7 - Administrator weakens anomaly detection<br>(Direct, local access) | Anomaly-detection rules and thresholds editable by the administrator without control or alert | 7.5 | Know: the administrator knows the detection rules. Enter: legitimate admin login on the local console. Find: configuration of the anomaly-detection service. Exploit: raise thresholds or disable rules so fraud is no longer flagged. | 7.5 x 3 = 22.5 | Reduce |
| SO7.2 | SS7 - Administrator weakens anomaly detection<br>(Indirect: Technical Service) | Administrator can use engineer accounts to reach the AI layer | 6.5 | Know: the administrator identifies who can modify the model. Enter: use engineer credentials or access to the AI server. Find: the anomaly-detection model and its deployment. Exploit: weaken or replace the model. | 6.5 x 3 = 19.5 | Accept |
| SO8.1 | SS8 - Administrator alters logs<br>(Direct, local access) | Logs stored on the server that the DSI administers, with no write-once storage, no separate copy and no double approval for deletion | 7.5 | Know: the administrator knows where the decision and activity logs are stored and how long they are kept. Enter: opens a local session on the administration console of the log server with his privileged account. Find: the entries that record his malicious actions. Exploit: edits or deletes these entries so the activity can no longer be traced. | 7.5 x 3 = 22.5 | Reduce |
| SO8.2 | SS8 - Administrator alters logs<br>(Direct, remote access) | Remote administration of the logging system with a single privileged account and no alert when logs are changed | 9 | Know: the administrator knows where the decision and activity logs are stored. Enter: opens a remote administration session from outside the premises. Find: the entries that record his malicious actions. Exploit: edits or deletes these entries without leaving a trace. | 9 x 3 = 27 | Reduce |
| SO9.1 | SS9 - Administrator changes stock thresholds<br>(Direct, local access) | Safety-stock thresholds can be changed in the ERP / inventory configuration without double approval or change history | 7.5 | Know: the administrator knows the threshold parameters and how the replenishment AI uses them. Enter: opens a local session on the ERP / WMS administration console. Find: the thresholds of the targeted products. Exploit: lowers or raises the thresholds, causing stockouts or excess stock. | 7.5 x 3 = 22.5 | Reduce |
| SO9.2 | SS9 - Administrator changes stock thresholds<br>(Direct, remote access) | ERP / WMS configuration reachable remotely with the same privileged account, with no approval from a second manager | 9 | Know: the administrator knows the threshold parameters and how the replenishment AI uses them. Enter: connects remotely to the ERP / WMS configuration interface. Find: the thresholds of the targeted products. Exploit: changes the thresholds without authorization, causing stockouts or excess stock. | 9 x 3 = 27 | Reduce |
| SO10.1 | SS10 - Engineer steals AI models<br>(Direct, local access) | Active USB ports on the engineers' workstations and the training server, with no control of removable media | 7.5 | Know: the engineer knows where the model registry and the training pipeline are. Enter: logs in to the model registry with his own account. Find: the proprietary models (weights, code, parameters). Exploit: copies them to a removable disk and takes them out of the company. | 7.5 x 3 = 22.5 | Reduce |
| SO10.2 | SS10 - Engineer steals AI models<br>(Direct, Internet access) | Open Internet access from the workstations and the AI server, with no filtering of uploads to external storage | 9 | Know: the engineer knows where the model registry and the training pipeline are. Enter: logs in to the model registry with his own account. Find: the proprietary models (weights, code, parameters). Exploit: uploads them to a personal cloud storage through the open Internet access. | 9 x 3 = 27 | Reduce |
| SO11.1 | SS11 - Engineer tampers with models / training data<br>(Direct) | Model registry and training pipeline with no version control, no integrity check and no review of changes; engineers have write access | 9 | Know: the engineer knows the training pipeline and the datasets used. Enter: logs in to the model registry or the pipeline with his own account. Find: the model version or the dataset that drives the targeted decisions. Exploit: modifies the model or inserts poisoned data so that the recommendations are distorted. | 9 x 3 = 27 | Reduce |
| SO11.2 | SS11 - Engineer tampers with models / training data<br>(Indirect: Suppliers, external API providers) | Supplier and external API data (stocks, prices, delays, route status) enter the training data without validation or anomaly detection | 8 | Know: the engineer identifies the supplier and API feeds used for training. Enter: uses or injects falsified data through an authorized supplier or API access, as cover. Find: the training set built from these feeds. Exploit: the poisoned data is learned by the model and the action looks like an external data error. | 8 x 3 = 24 | Reduce |
| SO12.1 | SS12 - Evasion of anomaly detection<br>(Direct) | Public order API accepts well-formed orders; detection thresholds can be guessed by probing | 8 | Know: probe the platform with test orders to learn what is flagged. Enter: submit orders through the public order API. Find: an order pattern that stays under the detection thresholds. Exploit: place harmful orders that are not flagged. | 8 x 3 = 24 | Reduce |
| SO12.2 | SS12 - Evasion of anomaly detection<br>(Indirect: Clients) | Fraudulent or taken-over client accounts | 9 | Know: obtain stolen client accounts. Enter: log in to the sales website. Find: the profile of normal orders for that account. Exploit: submit crafted orders through the account. | 9 x 3 = 27 | Reduce |
| SO13.1 | SS13 - Denial of service on the sales platform<br>(Direct) | Sales website and order API without rate limiting or denial-of-service protection | 10 | Know: identify the public website and the order API. Enter: send a flood of requests from many sources. Find: the endpoint that saturates first. Exploit: the sales platform and order API become unavailable (the internal network is not reached, the website being separated). | 10 x 4 = 40 | Avoid |
| SO13.2 | SS13 - Denial of service on the sales platform<br>(Indirect: Hosting service provider) | Website runs on shared hosting infrastructure | 9 | Know: identify the hosting provider. Enter: attack the shared infrastructure. Find: the website's resources on it. Exploit: the website goes down together with the infrastructure. | 9 x 4 = 36 | Avoid |
| SO14.1 | SS14 - Falsified or blocked delivery events<br>(Direct) | Delivery events from suppliers and carriers accepted without strong authentication or cross-check | 9 | Know: identify the interface used to send delivery events. Enter: use an authorised supplier or carrier access. Find: the delivery events used by the AI and the managers. Exploit: send false or blocking events so that false delays appear or information is missing. | 9 x 4 = 36 | Avoid |
| SO14.2 | SS14 - Falsified or blocked delivery events<br>(Indirect: Suppliers, external API providers) | External route-status feed trusted by the system without checks | 9 | Know: identify the route-status feed. Enter: compromise the provider or the feed. Find: the feed that goes to the AI layer. Exploit: false route data causes wrong delay predictions. | 9 x 4 = 36 | Avoid |

## 3. Score Breakdown

| Code | Attack vector | Attack complexity | Privileges required | User interaction | Impact | Score |
|---|---|---|---|---|---|---|
| SO1.1 | Network (2) | High (1) | No (2) | No (2) | High (2) | 9 |
| SO1.2 | Network (2) | Low (2) | No (2) | Yes (1) | High (2) | 9 |
| SO2.1 | Network (2) | High (1) | No (2) | No (2) | High (2) | 9 |
| SO2.2 | Network (2) | High (1) | No (2) | No (2) | High (2) | 9 |
| SO3.1 | Local (0.5) | Low (2) | Yes (1) | No (2) | High (2) | 7.5 |
| SO3.2 | Network (2) | Low (2) | Yes (1) | No (2) | High (2) | 9 |
| SO4.1 | Network (2) | Low (2) | Yes (1) | No (2) | Medium (1) | 8 |
| SO4.2 | Network (2) | Low (2) | No (2) | Yes (1) | Medium (1) | 8 |
| SO5.1 | Network (2) | High (1) | No (2) | No (2) | Medium (1) | 8 |
| SO5.2 | Network (2) | Low (2) | No (2) | Yes (1) | Medium (1) | 8 |
| SO6.1 | Local (0.5) | Low (2) | Yes (1) | No (2) | High (2) | 7.5 |
| SO6.2 | Local (0.5) | High (1) | Yes (1) | No (2) | High (2) | 6.5 |
| SO7.1 | Local (0.5) | Low (2) | Yes (1) | No (2) | High (2) | 7.5 |
| SO7.2 | Local (0.5) | High (1) | Yes (1) | No (2) | High (2) | 6.5 |
| SO8.1 | Local (0.5) | Low (2) | Yes (1) | No (2) | High (2) | 7.5 |
| SO8.2 | Network (2) | Low (2) | Yes (1) | No (2) | High (2) | 9 |
| SO9.1 | Local (0.5) | Low (2) | Yes (1) | No (2) | High (2) | 7.5 |
| SO9.2 | Network (2) | Low (2) | Yes (1) | No (2) | High (2) | 9 |
| SO10.1 | Local (0.5) | Low (2) | Yes (1) | No (2) | High (2) | 7.5 |
| SO10.2 | Network (2) | Low (2) | Yes (1) | No (2) | High (2) | 9 |
| SO11.1 | Network (2) | Low (2) | Yes (1) | No (2) | High (2) | 9 |
| SO11.2 | Network (2) | High (1) | Yes (1) | No (2) | High (2) | 8 |
| SO12.1 | Network (2) | High (1) | Yes (1) | No (2) | High (2) | 8 |
| SO12.2 | Network (2) | High (1) | No (2) | No (2) | High (2) | 9 |
| SO13.1 | Network (2) | Low (2) | No (2) | No (2) | High (2) | 10 |
| SO13.2 | Network (2) | High (1) | No (2) | No (2) | High (2) | 9 |
| SO14.1 | Network (2) | Low (2) | Yes (1) | No (2) | High (2) | 9 |
| SO14.2 | Network (2) | High (1) | No (2) | No (2) | High (2) | 9 |

## 4. Summary by Strategic Scenario

| Rank | Strategic scenario | Gravity | Paths | Highest likelihood | Decision |
|---|---|---|---|---|---|
| 1 | SS13 - Denial of service on the sales platform | G4 | 2 | 40 (SO13.1) | Avoid |
| 2 | SS1 - Ransomware | G4 | 2 | 36 (SO1.1, SO1.2) | Avoid |
| 3 | SS14 - Falsified or blocked delivery events | G4 | 2 | 36 (SO14.1, SO14.2) | Avoid |
| 4 | SS2 - Data theft and extortion | G3 | 2 | 27 (SO2.1, SO2.2) | Reduce |
| 5 | SS10 - Engineer steals AI models | G3 | 2 | 27 (SO10.2) | Reduce |
| 6 | SS3 - Malicious employee, personal data | G3 | 2 | 27 (SO3.2) | Reduce |
| 7 | SS12 - Evasion of anomaly detection | G3 | 2 | 27 (SO12.2) | Reduce |
| 8 | SS8 - Administrator alters logs | G3 | 2 | 27 (SO8.2) | Reduce |
| 9 | SS9 - Administrator changes stock thresholds | G3 | 2 | 27 (SO9.2) | Reduce |
| 10 | SS11 - Engineer tampers with models / training data | G3 | 2 | 27 (SO11.1) | Reduce |
| 11 | SS6 - Administrator bypasses order validation | G3 | 2 | 22.5 (SO6.1) | Reduce |
| 12 | SS7 - Administrator weakens anomaly detection | G3 | 2 | 22.5 (SO7.1) | Reduce |
| 13 | SS4 - Competitor, sales data | G2 | 2 | 16 (SO4.1, SO4.2) | Accept |
| 14 | SS5 - Competitor, supplier contracts | G2 | 2 | 16 (SO5.1, SO5.2) | Accept |

Result: 28 operational scenarios in total. Avoid: 6. Reduce: 16. Accept: 6. Neglect: 0. The ranking follows the highest likelihood; scenarios with the same value follow the order of Workshop 3 (gravity, then relevance of Workshop 2). The scenarios to reduce or avoid are the input of Workshop 5 (risk treatment).

## 5. Mapping to AI Threats (ISO/IEC 27090, Clause 6)

This section links the attack techniques of the operational scenarios to the AI-specific threats of Clause 6 of ISO/IEC 27090. It separates conventional cybersecurity attacks from attacks that compromise AI components (training data, models, inputs and outputs). The likelihood is the one of the operational scenarios of the strategic scenario (highest value), calculated with the method of section 1.

- **Direct:** the attack technique corresponds directly to an AI-specific threat.
- **Conditional:** the correspondence depends on the actual attack path and on whether an AI component is targeted.
- **None:** no direct AI-specific correspondence; the attack concerns conventional cybersecurity or business-process controls.

### 5.1 Detailed mapping

| Strategic scenario | Attack technique | AI threat (ISO/IEC 27090) | Clause | Correspondence | Likelihood | Decision | Justification |
|---|---|---|---|---|---|---|---|
| SS2 - Data theft and extortion | Unauthorized extraction of customer and business data | No direct AI-specific correspondence | - | None | 27 (SO2.1, SO2.2) | Reduce | Conventional data theft is not an AI-specific attack by itself. |
| SS2 - Data theft and extortion | Inferring whether customer records were used during model training | Membership inference | 6.4 | Conditional | 27 (SO2.1, SO2.2) | Reduce | The attacker tries to determine whether specific customer records belong to the training set. It requires the ability to query the model. |
| SS2 - Data theft and extortion | Reconstructing confidential training information through model queries | Model inversion | 6.6 | Conditional | 27 (SO2.1, SO2.2) | Reduce | The attacker uses model responses to rebuild sensitive information from the training data. |
| SS2 - Data theft and extortion | Reconstructing a functionally equivalent AI model through repeated queries | Model exfiltration | 6.5 | Conditional | 27 (SO2.1, SO2.2) | Reduce | Applies only if the attacker tries to replicate the model rather than steal customer records. It is not established by the original scenario. |
| SS3 - Malicious employee, personal data | Abuse of legitimate access to extract customer records (USB copy, upload to the cloud) | No direct AI-specific correspondence | - | None | 27 (SO3.2) | Reduce | The employee misuses authorized access: a conventional insider threat. |
| SS3 - Malicious employee, personal data | Disclosure of confidential information through AI-generated responses | Sensitive model output | 6.8 | Conditional | 27 (SO3.2) | Reduce | Applies if the employee obtains sensitive customer information exposed by the outputs of the model. |
| SS6 - Administrator bypasses order validation | Abuse of administrative privileges and modification of business validation procedures | No direct AI-specific correspondence | - | None | 22.5 (SO6.1) | Reduce | Bypassing order validation is primarily a conventional privilege abuse. |
| SS6 - Administrator bypasses order validation | Manipulation of AI inputs to obtain incorrect validation results | Evasion attack | 6.3 | Conditional | 22.5 (SO6.1) | Reduce | Applies if manipulated inputs make the AI model approve unauthorized orders. |
| SS6 - Administrator bypasses order validation | Direct modification of the AI model's logic | Direct model poisoning | 6.7 | Conditional | 22.5 (SO6.1) | Reduce | Applies if the administrator modifies the model to bypass the validation. |
| SS7 - Administrator weakens anomaly detection | Modification of detection thresholds and security configuration | No direct AI-specific correspondence | - | None | 22.5 (SO7.1) | Reduce | Changing thresholds or rules alone is not model poisoning, although it weakens the detection. |
| SS7 - Administrator weakens anomaly detection | Direct manipulation of the AI detection model itself | Direct model poisoning | 6.7 | Conditional | 22.5 (SO7.1) | Reduce | Applies if the administrator modifies the model itself, for example with the access of the engineers (SO7.2). |
| SS12 - Evasion of anomaly detection | Manipulation of transaction inputs to bypass anomaly detection | Evasion attack | 6.3 | Direct | 27 (SO12.2) | Reduce | Crafted orders are made to look legitimate to the model. No privileged access is needed. |

*Model exfiltration is kept as an additional conditional possibility for SS2. Likewise, the AI-specific correspondences of SS3, SS6 and SS7 depend on the actual attack path.*

### 5.2 Consolidated mapping for the 14 strategic scenarios

| Strategic scenario | Main corresponding AI threat | Clause | Correspondence | Highest likelihood | Decision |
|---|---|---|---|---|---|
| SS1 - Ransomware | None (conventional ransomware; the AI server and the data are hit, but the attack is not AI-specific) | - | None | 36 (SO1.1, SO1.2) | Avoid |
| SS2 - Data theft and extortion | Membership inference, model inversion, model exfiltration | 6.4 / 6.6 / 6.5 | Conditional | 27 (SO2.1, SO2.2) | Reduce |
| SS3 - Malicious employee, personal data | Sensitive model output | 6.8 | Conditional | 27 (SO3.2) | Reduce |
| SS4 - Competitor, sales data | None (conventional data theft) | - | None | 16 (SO4.1, SO4.2) | Accept |
| SS5 - Competitor, supplier contracts | None (conventional data theft) | - | None | 16 (SO5.1, SO5.2) | Accept |
| SS6 - Administrator bypasses order validation | Evasion attack, direct model poisoning | 6.3 / 6.7 | Conditional | 22.5 (SO6.1) | Reduce |
| SS7 - Administrator weakens anomaly detection | Direct model poisoning | 6.7 | Conditional | 22.5 (SO7.1) | Reduce |
| SS8 - Administrator alters logs | None (conventional alteration of logs) | - | None | 27 (SO8.2) | Reduce |
| SS9 - Administrator changes stock thresholds | None (the thresholds are changed in the ERP configuration, not in the model) | - | None | 27 (SO9.2) | Reduce |
| SS10 - Engineer steals AI models | Model exfiltration (closest clause: the model files are copied directly instead of being rebuilt by queries) | 6.5 | Conditional | 27 (SO10.2) | Reduce |
| SS11 - Engineer tampers with models / training data | Data poisoning (SO11.2), direct model poisoning (SO11.1) | 6.2 / 6.7 | Direct | 27 (SO11.1) | Reduce |
| SS12 - Evasion of anomaly detection | Evasion attack | 6.3 | Direct, if the inputs are manipulated to fool the AI model | 27 (SO12.2) | Reduce |
| SS13 - Denial of service on the sales platform | None (conventional denial of service on the sales platform) | - | None | 40 (SO13.1) | Avoid |
| SS14 - Falsified or blocked delivery events | Evasion attack, or data poisoning if the events are reused for training | 6.3 / 6.2 | Conditional | 36 (SO14.1, SO14.2) | Avoid |

## 6. Interpretation and Conclusion

The 14 strategic scenarios give 28 operational scenarios: 6 to avoid, 16 to reduce, 6 to accept, none to neglect. By strategic scenario, 3 are to avoid (SS13, SS1, SS14), 9 are to reduce (SS2, SS10, SS3, SS12, SS8, SS9, SS11, SS6, SS7) and 2 are to accept (SS4, SS5). The mapping to ISO/IEC 27090 shows that 6 scenarios are conventional attacks with no AI-specific correspondence (SS1, SS4, SS5, SS8, SS9, SS13), while AI-specific threats appear in 8 scenarios: 2 direct (SS11, SS12) and 6 conditional (SS2, SS3, SS6, SS7, SS10, SS14).

### 1. Risks to avoid (likelihood above 33)

Only the three scenarios of gravity G4 are above the limit: SS13 (denial of service on the sales platform), SS1 (ransomware) and SS14 (falsified or blocked delivery events). Their 6 operational scenarios reach 36 to 40, because the gravity of 4 multiplies a score of 9 or 10. They are the priority of Workshop 5.

### 2. Risks to reduce (20 to 33)

Nine strategic scenarios of gravity G3 are in this class, with 16 operational scenarios. The remote or Internet channels reach 27 (data theft by criminals SS2, upload of data or models to the cloud SS3 and SS10, remote administration of logs and thresholds SS8 and SS9, training pipeline SS11, evasion through client accounts SS12). The local channels and the other paths reach 22.5 or 24. For SS3, SS8, SS9 and SS10, both channels are to reduce, but the remote or Internet channel has the higher score and is treated first.

### 3. Risks to accept (7 to 20)

SS4 and SS5 (competitor, gravity G2) reach 16 because the impact criterion is Medium. The collusion path SO6.2 and the engineer-account path SO7.2 reach 19.5, half a point under the limit of 20. Accepted means monitored: these scenarios stay in the follow-up. The score is a hypothesis (the protections already in place are not described in the case study), so a small change would move SO6.2 and SO7.2 to Reduce and the team should confirm them.

### 4. AI-specific threats

The scenarios with a direct or conditional correspondence concentrate on the training data, the model registry, the model inputs and the model outputs: SS11 (data poisoning, direct model poisoning), SS12 (evasion), SS6 and SS7 (evasion, direct model poisoning), SS2 and SS3 (membership inference, model inversion, sensitive model output) and SS10 (model theft). They need AI-specific measures in addition to conventional controls, for example logging and monitoring (clause 7.5), protection of the development environment (7.6), malicious input detection and filtering (7.7) and throttling of model use (7.8).

### Directions for Workshop 5

- **Priority:** SS13, SS1 and SS14, then the scenarios at 27 in the order of the ranking in section 4.
- **Administrator privileges (SS6 to SS9):** separation of duties, double approval, change history, write-once logs with a separate copy, alert on log or threshold changes, no remote administration with a single account.
- **Data leaving the company (SS3, SS10):** control of removable media and filtering of uploads to external storage.
- **Training pipeline (SS11):** version control, integrity checks, review of changes, validation and anomaly detection of supplier and external API data.
- **Inputs and public services (SS2, SS12, SS13):** multi-factor authentication of customer accounts, rate limiting, protection against denial of service, input validation and monitoring of model behaviour.
- **Ransomware and delivery data (SS1, SS14):** patching of exposed services, phishing awareness, backups, strong authentication and cross-checking of supplier, carrier and external feed data.

*These are directions, not decisions: the measures are chosen and their residual risk is reassessed in Workshop 5.*
