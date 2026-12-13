# ISSP Review Report

**Subject:** ISSP draft for the AI-Enabled Supply Chain Management Information System (AI-SCMIS)

**Status:** review of a draft. Nothing in this report has been applied to the ISSP yet.

---

## 1. Summary of decisions and verdicts

| Part of the draft | Decision | Verdict |
|---|---|---|
| **Section 1** Strategic elements (1.1 to 1.6) | **Keep as is.** The methodology is retained, with no reform or rewrite. | Solid. Matches Workshops 1 to 3. Two small clarifications are needed in 1.1.3 (see 2.3). |
| **Section 2** Principles and rules (2.1 to 2.3) | **Rewrite and reform** in the final version, following the skeleton: chapters and articles. | Content is a good base (57 rules cover all 28 risks), but the form, several gaps and several contradictions must be fixed. |
| **Section 3** Action plan | **Not demanded** by the skeleton. | Has weaknesses and contradictions (section 5). Recommended: leave out of the final ISSP. |

**Overall:** no single flaw invalidates the ISSP, and its counts and cross-references are internally consistent. Three problems are serious enough to fix before anything else:

1. **"Administration" is ambiguous** (equated with the DSI in 1.1.3, but treated as separate everywhere else), and the anti-insider design depends on it.
2. **The website and hosting perimeter contradicts itself.** It is excluded in 1.1.3, yet 6 of the 28 risks and 5 rules concern it.
3. **Consent is missing**, although the data protection law requires it and the skeleton has a dedicated consent article.

---

## 2. Section 1: Strategic elements (retained)

### 2.1 Decision recorded

Section 1 uses a different methodology from the skeleton (issues, objectives, orientations, scales, threat sources taken from the risk analysis). It is judged better suited to this project and is **kept without reform or rewrite**.

*Point to confirm with the instructor:* the skeleton's notes say Phase 1 must not appear in the final report. Since the decision is to keep Section 1, confirm whether it stays in the main body or moves to an annex. This does not change its content.

### 2.2 Why it holds up (verified against the risk analysis)

| Check | Result |
|---|---|
| 8 essential assets (EA1 to EA8) with their C/I/D classes | Identical to Workshop 1 |
| Scales C1 to C3, I1 to I2, D1 to D4 | Identical to Workshop 1 |
| 16 retained risk source / objective couples, 8 retained sources (SR1, SR2, SR3, SR5, SR6, SR7, SR10, SR11) | Match Workshop 2 |
| Attack potentials (SR6 Very high, SR2 and SR3 High, others Medium) | Match Workshop 2 relevance scores |
| Excluded sources (SR4, SR8, SR9) | Handled as Workshop 2 decided |
| 5 critical stakeholders and 3 to monitor, gravity scale | Match Workshop 3 |
| 28 risks (6 Avoid, 16 Reduce, 6 Accept) | Match Workshop 5 |
| Legal framework | Law 18-07 of 10 June 2018 as amended by Law 25-11 of 24 July 2025 is correct (checked against public legal sources, see section 8) |

### 2.3 Two targeted clarifications (not a rewrite)

Section 2 will depend on these two points, so they should be settled when the section is rebuilt.

| # | Where | Issue | Needed |
|---|---|---|---|
| S1-a | 1.1.3 A (organizational boundary) | Writes "administration (DSI)", which equates Administration with the IT department. The rest of the ISSP relies on them being **different** (logs under Administration so the IT Department does not control its own logs, change approval, separation of duties for R6 to R9). | One sentence defining "Administration" and stating it is distinct from the DSI and from the system administrators. |
| S1-b | 1.1.3 B/C and 1.1.4 | The public web hosting infrastructure is excluded, and the included list does not name the sales platform and order API (BS2), although 1.1.4 lists them as interfaces. Yet 6 of 28 risks concern them (R13.1, R13.2, R2.2, R12.1, R12.2, R4.1). | State explicitly whether the sales platform and order API are inside the perimeter, and what is required of the excluded hosting. |

Minor: remove any working-notes residue that appears in Section 1 (references such as G8, G19, G22, G23, G27, D7, D8 are never defined in the document).

---

## 3. Section 2: Principles and rules (to be rewritten)

### 3.1 Why it must change

| Aspect | Skeleton | Draft |
|---|---|---|
| Form | Normative text: **Chapter = Article** | Analytical tables: 12 principles, then 57 rules such as `RS-GOV-01` with columns for criteria, sources, risks, assets |
| Reader | The staff who sign and apply it | The analyst who audits it |
| Wording | "It is strictly forbidden…", obligations, prohibitions, recommendations | Rules typed preventive / detective / corrective, with no obligation / prohibition / recommendation label |
| General provisions | Chapter I: scope, scale of needs and essential assets, roles matrix | Content exists in 1.1 and 1.4 but not as articles. No standalone roles matrix. |
| Personal data | Chapter II with explicit consent and a signed form (Annex A) | No consent article |
| Accounts and passwords | A chapter with everyday-behavior articles | One mention of passwords; no public Wi-Fi rule |

### 3.2 Target structure (following the skeleton)

The 12 principles and 57 rules are reused as the content base. One rule becomes one article unless it must be split (see problem Q-07).

| Chapter | Title | Articles built from | Notes |
|---|---|---|---|
| **I** | General provisions (present in every ISSP) | Art. 1 Scope (from 1.1). Art. 2 Scale of needs and table of essential assets (from 1.4). Art. 3 Roles and responsibilities matrix (new, from the "who carries which rules" table, with Administration defined). | Required by the skeleton |
| **II** | Personal data | Art. 4 Consent (new, Annex A). Then RS-DAT-07 split into ANPDP formalities, DPO and register, data subject rights, transfers and sharing. | Consent is new. Breach notification cross-refers to RS-GOV-03. |
| **III** | Governance and accountability (P1) | RS-GOV-01 to RS-GOV-04 | |
| **IV** | Professional accounts and access control (P2) | RS-ACC-01 to RS-ACC-05, plus new everyday articles on passwords | New: no password sharing, authenticator app, public Wi-Fi, password change |
| **V** | Authentication and remote access (P3) | RS-AUT-01 to RS-AUT-03 | |
| **VI** | Change control and human validation (P4) | RS-CHG-01 to RS-CHG-06 | |
| **VII** | Logging, traceability and monitoring (P5) | RS-LOG-01 to RS-LOG-05 | Needs new detective rules |
| **VIII** | Data protection and encryption (P6) | RS-DAT-01 to RS-DAT-06 | Needs an integrity rule |
| **IX** | AI models and pipelines (P7) | RS-AIM-01 to RS-AIM-08 | |
| **X** | Input validation and resistance to evasion (P8) | RS-INP-01 to RS-INP-05 | |
| **XI** | Platform and network protection (P9) | RS-NET-01 to RS-NET-04 | Add wireless and IoT |
| **XII** | Third parties and ecosystem (P10) | RS-TPS-01 to RS-TPS-04 | |
| **XIII** | Backup, continuity and recovery (P11) | RS-BCK-01 to RS-BCK-03 | |
| **XIV** | Awareness and professional secrecy (P12) | RS-AWR-01 to RS-AWR-03 | |
| **XV** | Final provisions (new) | Audit and review (from RS-GOV-04), exceptions and derogations, approval, version, entry into force | Lifecycle was missing |
| **Annexes** | A Consent form. B Traceability matrix (rule, risk, asset, threat source, criterion). C Table of parameter values. D Glossary. | | Moves the analytical columns out of the policy text |

Section 2.3 of the draft (synthesis, traceability matrix, impacts on staff, friction analysis, justification of rule variation) is analysis, not policy. It belongs in annexes or in the risk analysis side of the report, not in the articles.

### 3.3 Problems to correct in the reform

Priority: **Critical** = fix first. **High** = required for a sound ISSP. **Medium** = should be fixed. **Low** = polish.

| ID | Priority | Where | Problem | What to do |
|---|---|---|---|---|
| Q-01 | **Critical** | "Administration", RS-LOG-01 to -04, RS-CHG, RS-TPS, RS-BCK-03 (14 rules) | Administration is equated with the DSI in 1.1.3. Workshop 3 describes it as a function that monitors the system and reports on work status, not a technical operator. RS-LOG-02 does not say who holds administrator rights on the log server. If Administration is the DSI, the defense against the malicious administrator (SR2) collapses. The name also collides with "system administrator". | Define Administration in Art. 3. State who operates the log server and that administrators cannot alter it (for example immutable storage). Consider a different label from "administrator". |
| Q-02 | **Critical** | RS-NET-02, RS-TPS-01, RS-AUT-03, RS-INP-04, RS-INP-05, R13.1, R13.2 | Website and hosting excluded from the perimeter but heavily regulated. The boundary decisions (G22, G23) are never defined. R13.2 is "Avoid" but its only measures are an SLA and redeployment. | Fix the perimeter (S1-b). Write the website separation as an explicit precondition (Workshop 4 assumed it). Re-label R13.2 treatment honestly or add real avoidance measures. |
| Q-03 | **Critical** | Chapter II | No consent article. Public legal summaries describe explicit consent as a requirement of Law 18-07, and one law firm lists breaching it as a criminal offence. RS-DAT-07 lists declaration, DPO, register, rights, transfers and breach notification but not consent. | Add Art. 4 on explicit consent with the signed Annex A form. |
| Q-04 | High | Whole section | Rules are table rows written for the analyst. | Rewrite each as a short normative article using "must", "is forbidden", "is recommended". Label each as obligation, prohibition or recommendation (the framing of Section 1.3 is not carried into the rules). |
| Q-05 | High | Missing Chapter I | No scope, scale or roles articles. | Build Chapter I (3.2). |
| Q-06 | High | Chapters VII and others | Detection and correction are thin. 11 of the 22 Avoid and Reduce risks have no detective rule and 14 have no corrective rule: R1.1, R1.2, R13.1, R13.2, R2.2, R3.1, R3.2, R10.2, R11.2, R12.1, R12.2 lack detection. The draft's own defense-in-depth check says "Not defined" for ransomware detection. | Write new rules: ransomware and malware detection with alerting, availability monitoring of the order API, ERP and WMS, exfiltration detection beyond RS-DAT-05, abnormal order and login detection for R12.x. Workshop 5 has the same gap, so update it too. |
| Q-07 | High | RS-DAT-07, RS-TPS-02, others | Some rules bundle many obligations (RS-DAT-07 carries six, RS-TPS-02 five), which makes them hard to audit. | Split into separate articles, each verifiable. |
| Q-08 | High | Placeholders | `[12 months]` in RS-GOV-04, `[period]` twice, and "threshold defined by management" or "timeframe defined by the organization" with no value. | Create Annex C with every parameter, its value, its owner and a decision date. |
| Q-09 | High | Chapter VIII | Integrity of internal operational data has no dedicated rule. Principle P6 only covers confidentiality, yet EA6 is class I2, objective O1 covers operational data integrity, and feared events ER6.1 and ER3.5 are not otherwise addressed. | Add an integrity article (hashes, controlled write access, reconciliation). |
| Q-10 | Medium | Chapters VII and XIII | Feared events ER8.3 and ER8.4 (access to logs, availability of logs): RS-BCK-01 does not list the log server, and there is no explicit access control article for logs. | Add the log server to backups and add a log access rule. |
| Q-11 | Medium | Chapter XI | Workshop 3 lists Wi-Fi and Ethernet in the ecosystem and Workshop 1 lists IoT devices as supporting assets. There is no wireless or IoT device security rule beyond TLS and carrier mobile device management. | Add wireless network and IoT device rules (scanners, terminals, sensors). |
| Q-12 | Medium | Chapter IV | Skeleton prohibitions and behavior rules are partly missing: no password sharing prohibition, no public Wi-Fi guidance, thin password rotation, removable media exception process not described. | Add the articles from the skeleton (3.2 notes), with values to confirm. |
| Q-13 | Medium | RS-AUT-02 | Rule scope is wider than its risk tags. It covers all privileged accounts, which matters for the Reduce risks R6 to R9, but it is tagged only to R4.2 and R5.2 (Accept). That is why it was scheduled last. | Re-tag the rule to the risks it really mitigates. |
| Q-14 | Medium | Coverage links | RS-NET-02 (external availability monitoring) is not linked to R13.2. Tracing of remote accesses for R3.2 is only partly covered. | Fix the links and complete the R3.2 measure. |
| Q-15 | Medium | Residual risk | No evaluation of risk left after treatment, and no named authority accepts the 6 Accept risks (R4.1, R4.2, R5.1, R5.2, R6.2, R7.2). R6.2 and R7.2 sit only 0.5 below the Reduce threshold. | Add a risk acceptance statement with a named signatory in Chapter XV or an annex. |
| Q-16 | Medium | Roles | The information security manager, the DPO and the steering committee do not exist yet. Four rules depend on them: RS-GOV-03, RS-GOV-04, RS-AWR-01 (security manager) and RS-DAT-07 (DPO). | State in Art. 3 how and when they are designated. |
| Q-17 | Low | Whole section | Working-notes language: "from the photos", "professor", "course", "checklist", undefined references D7 and D8, mentions of `Rules_Synthesis.md` and `Impacts_Synthesis.md`. | Remove from the policy text. |

### 3.4 What to keep from the current Section 2

- The 12 principles (P1 to P12) as the backbone of the thematic chapters.
- The 57 rules as the content base. All 28 Workshop 5 risks are covered, and every Workshop 5 treatment measure has a matching rule.
- The traceability work, moved to Annex B.
- The ownership design: the Workshop 5 owner owns at least one rule for every risk, and the Administration/DSI separation principle (once defined, Q-01).

---

## 4. Alignment with the risk analysis (Workshops 1 to 5)

### 4.1 What matches

All 28 risks have at least one rule. No rule points to a non-existent risk. The traceability matrix agrees with the rule tables for all 57 rules. Measure-level coverage of Workshop 5 is strong.

### 4.2 Gaps and mismatches

| Topic | Finding | Related problem |
|---|---|---|
| **Deadlines** | Seven risks have a 3-month deadline in Workshop 5 but all their rules are in Wave 2 (6 months): R3.1, R6.1, R8.1, R2.2, R3.2, R10.2, R12.2. R7.2, R8.2 and R9.2 are only partly on time. MFA for R4.2, R5.2 (and part of R10.1) is in Wave 3 (9 months) against a 6-month deadline. Workshop 5 calls its periods hypotheses, so either move the rules or update Workshop 5. | Section 5, C-04 |
| **Detection / correction** | Gaps listed in Q-06. | Q-06 |
| **Feared events** | The ISSP never cites ER codes. 15 of the 31 feared events have no strategic scenario and were sent to the "baseline" by Workshop 3: ER1.1, ER1.2, ER1.4, ER2.1, ER3.5, ER4.2, ER5.1, ER5.2, ER6.1, ER6.3, ER7.3, ER7.4, ER8.2, ER8.3, ER8.4. Some are well covered (ER1.4 and ER8.2 by RS-LOG-01, ER7.4 by RS-AIM-05, ER7.3 by RS-AIM-06 and RS-AIM-08). Others have no dedicated rule: ER6.1, ER3.5, ER8.3, ER8.4, ER4.2. | Q-09, Q-10 |
| **Ecosystem and assets** | No Wi-Fi or IoT rule. | Q-11 |
| **Residual risk** | No acceptance authority. | Q-15 |
| **Workshop 4 assumptions** | "Website separated from the internal network" and two vulnerability values "assumed by symmetry" are unconfirmed upstream. The ISSP turns the first into RS-NET-03 but should state it as a precondition. | Q-02 |
| **Terminology (Workshop 4)** | Gravity × Vulnerability is called "likelihood", which is closer to a risk level. Worth clarifying in the report. | Upstream, not an ISSP error |

---

## 5. Section 3: Action plan (not demanded)

### 5.1 Status

The skeleton does not include an action plan, and your decision is that it was not demanded. Its content is time-bound (waves, T0 + 3 months), so it becomes obsolete once executed, while a policy stays in force. Staff who read and sign the ISSP do not need dependencies and effort estimates.

**Recommendation:** leave it out of the final ISSP and keep it, if useful, as a separate management document for the implementation phase. If it stays in any form, the weaknesses below must be fixed.

### 5.2 Weaknesses and contradictions

| ID | Type | Finding |
|---|---|---|
| C-01 | **Contradiction** | Action A1.1 (Wave 1) promises "authentication on privileged and remote access", but privileged-account MFA (RS-AUT-02) is in Wave 3 (9 months). Privileged accounts are exposed for 9 months. |
| C-02 | **Contradiction** | Action A3.1 lists RS-AUT-02 but describes "VPN with MFA for remote access", which is RS-AUT-01 and already in Wave 1. The same measure appears in two waves with different dates. |
| C-03 | **Contradiction** | Action A1.3 says RS-LOG-05 provides ransomware and outage detection for R1.1, R1.2, R13.1 and R13.2. The text of RS-LOG-05 only logs API calls, the contract repository and AI server access, and the draft's own coverage table does not link it to those four risks. The plan "keeps the rule count at 57" by relabelling instead of writing the missing detective rules. |
| C-04 | **Contradiction with Workshop 5** | Deadlines in Workshop 5 are missed for at least 7 risks (see 4.2). |
| C-05 | Weakness | Wave 0 gives two weeks to designate roles, set all parameter values and take the open decisions (hosting model, website boundary), with only one rule in the wave. The decisions G22 and G23 are never defined in the document. |
| C-06 | Weakness | The plan starts before its owners exist (security manager, DPO, steering committee). |
| C-07 | Weakness | The IT Department carries 19 of the 57 rules, and the plan does not test whether that load is feasible. |
| C-08 | Weakness | The audit frequency is a placeholder (`[12 months]`). |
| C-09 | Weakness | No residual risk assessment or acceptance sign-off for the Accept risks (Q-15). |
| C-10 | Weakness | The defense-in-depth check admits "Not defined" detection for several Avoid risks, but the plan does not add rules to fix it (see C-03). |

---

## 6. Internal consistency checks that passed

These checks were run and found no discrepancy:

- Total of 57 rules, per-principle counts, and per-principle type balance (40 preventive, 11 detective, 6 corrective).
- Rule count history: 60 became 54, plus 2, plus 1, giving 57.
- Waves: 1 + 18 + 34 + 4 = 57, and every rule appears in exactly one action.
- The roles table (for example IT Department 19, Head of Technical Service 13) agrees with the responsible roles in the rule tables.
- The traceability matrix matches the rule tables for all 57 rules.
- No rule ID referenced in the document is undefined.
- Each principle's criteria and risk list agree with those of its rules.
- The lists of risks without detective and corrective rules agree with the rule tables.

---

