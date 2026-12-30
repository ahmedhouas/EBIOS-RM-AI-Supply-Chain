# 4. Action Plan



The challenge of implementing security measures is asymmetrical between "attack" and "defend":
- **The attack** can succeed by exploiting at least a single vulnerability;
- **While the defense** must take into account the entire system.

An **action plan** is a document resulting from the development of the PSSI. It contains operational guidelines (in terms of implementation) of security.

An action plan of security measures to be put in place following the risk analysis should respect the principle of **"defense in depth"** which recommends:
- To have several independent lines of defense;
- That each line constitutes an autonomous barrier against attacks;
- That the loss of a line of defense implies that we move to a stronger level of defense.

---

## Three Essential Action Plans 

- **Business Continuity Plan (PCA):** Containing the technical aspects to ensure the continuity of project activity even during perturbing incidents.
  - *Example:* At the beginning of each week, the network engineer must scan the network and check the addressing if it is maintained with the `NMAP` tool.
- **Resumption of Activity Plan (PRA):** Indicating what to do after resuming a normal break (annual leave of the engineer for example).
  - *Example:* After resuming leave, a data integrity analysis must be carried out via `OPENSSL`.
- **Disaster Recovery Plan (DRP – PRS in French):** Showing what to do in the event of damage caused by an attack.
  - *Example:* Update and report antivirus status in case of a successful attack.

> **Note:** It is important to note that a periodic audit of the action plans as well as the PSSI is mandatory to ensure maximum coverage of security issues to be prevented.

---

## Action Plan Methodology 

1. Identify structure characteristics
2. Identify critical activities
3. Collecting necessary resources to maintain activities
4. Design business continuity strategy

---

## 1. Identify Structure Characteristics

It is about identifying the main points leading to understand the criticality of activities:
- **Structure location and missions** in order to understand its strategic importance in the organism, and even its accessibility.
- **Exposition of risks** by identifying the high severity risks that this structure is exposed to.
- **Other useful important information.**

---

## 2. Identify Critical Activities 

The main objective is to prioritise activities according to their criticality. This criticality is determined by the **Maximum Acceptable Interruption Duration (MADI / DIMA)**.

| Activité (par ordre de criticité) | Rythme | Réalisable à distance | Période critique | Dépendances (Amont / Aval) | Impacts de l'interruption de l'activité en fonction du temps | DIMA | Niveau de service minimum | Impacts de l'interruption de l'activité au-delà de la DIMA (H, O, J, F, I, S) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Exemple: Gestion de la paie | 8h/j-5j/7 | Oui | Fin du mois | Finance | 0, 0, 0, 2, 2, 3 (2s-1m: 3) | 48h | 25% | H: 0, O: 0, J: 0, F: 0, I: 1, S: 2 |

**Impact Legend:**
- **H:** Humain (Human)
- **O:** Opérationnel (Operational)
- **I:** Image de marque (Brand Image)
- **S:** Social
- **F:** Finance
- **J:** Juridique (Legal)

---

## 3. Collecting Necessary Resources to Maintain Activities

It consists of collecting information about essential resources of critical activities.

### Human Resources 
For the critical activities identified above, it is essential to determine the essential human resources per position. *Who do you need to operate at a minimum?*

| Activité critique | Poste | Nombre d'agents | Dont en capacité de travailler à distance | Effectif minimum requis (0-4h) | 4-12h | 12-24h | 24-48h | 48-72h | 72-1s | >1s |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gérer la paie** | Chargé de mission | 3 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 2 |
| | Chef de bureau | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Effectif total Activité** | | **4** | **2** | **0** | **0** | **0** | **0** | **1** | **1** | **2** |
| **Effectif total structure** | | | | | | | | | | |

### Material Resources
We must identify the material resources essential to maintaining the activity. *What do you need to operate at a minimum?*

| Activité critique | Matériel usuel | Nombre minimum requis (0-4h) | 4-12h | 12-24h | 24-48h | 48-72h | 72-1s | >1s |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gérer la paie** | Ordinateur | 0 | 0 | 0 | 0 | 1 | 1 | 2 |
| | Téléphonie | 0 | 0 | 0 | 0 | 1 | 1 | 2 |
| | Imprimante | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| **Toutes** | | | | | | | | |

### Information System Resources 
It is necessary to identify the essential information systems resources (software, network access, internet access, etc.).

- **RTO (Recovery Time Objective):** The maximum time during which the software can be unavailable.
- **RPO (Recovery Point Objective):** The maximum period during which data recorded before the incident can be permanently lost.

*(Diagram Overview - Page 67: Shows a timeline with a **Sauvegarde** (Backup), followed by the **RPO** period leading up to an **Incident**. After the incident, the **RTO** period elapses before reaching **Service dégradé** (Degraded Service) and finally returning to **Service opérationnel** (Operational Service).)*

| Nom | Activité critique | DIMA | RTO | RTO avec solution de secours: Nom de la solution | RTO avec solution | RPO |
| :--- | :--- | :---: | :---: | :--- | :---: | :---: |
| **SAP** | Gérer la paie | 48h | 48h | Mode papier | 72h | 4h |
| **Word** | Gérer la paie | 48h | 72h | Libre Office | 2 semaines | 24h |
| **Accès réseau interne** | Gérer la paie | 48h | 72h | N/A | N/A | 4h |
| **Accès internet** | Gérer la paie | 48h | 5 jours | Partage de connexion | 1 semaine | N/A |

### Resources for Service Providers, Suppliers, and Partners (Page 69)
These are the external and internal dependencies of an organization.

| Type de fournisseur | Prestation critique | Type de marché | Nom du fournisseur | Monopole? | Activité critique concernée |
| :--- | :--- | :--- | :--- | :---: | :--- |
| Service | Mise à disposition | Gré à gré | Genysoft | Non | Gestion de la paie |

---

## 4. Design Business Continuity Strategy

This strategy consists of all action plans to be developed: **PCA, PRA, PRS**.

### Example: `Proc PCA-3.2: Backup`
- **Trigger event:** Each end of day
- **Tasks:**
  1. Check last backup
  2. Launch request for backup
  3. Check backup
  4. If error launch `proc PRA-2.1`

#### RACI Matrix
| Task | CISO | Eng | DSI | DG |
| :--- | :---: | :---: | :---: | :---: |
| **1- Check last backup** | C | A | R | |
| **2- Launch request for backup** | | A | R | |
| **3- Check backup** | R | A | R | |
| **4- If error launch proc PRA-2.1** | RI | A | I | |