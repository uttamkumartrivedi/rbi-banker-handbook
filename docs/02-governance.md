# 02 — Governance

> **Why this matters:** exams ask who appoints the Governor, how many Deputy Governors exist, what the Central Board looks like, who chairs the MPC, and what the BFS does. This chapter maps the power structure.

---

## 1. The governance pyramid

```mermaid
flowchart TD
    GOI["Government of India<br/>appoints the Central Board"] --> CB["Central Board of Directors<br/>general superintendence and direction"]

    CB --> GOV["Governor<br/>chief executive; ex-officio Chair"]
    CB --> MPC["Monetary Policy Committee<br/>statutory, 6 members"]
    CB --> BFS["Board for Financial Supervision<br/>committee of the Central Board"]
    CB --> LB["4 Local Boards<br/>Mumbai, Kolkata, Chennai, New Delhi"]
    CB --> ACB["Audit Committee of the Central Board"]

    GOV --> DG["Up to 4 Deputy Governors<br/>full-time official directors"]
    GOV --> DEPT["Departments and offices<br/>policy, regulation, supervision, operations"]

    DG --> PORT["Portfolios: monetary policy, supervision, markets, currency, IT, etc."]
    MPC --> RATE["Policy rate and stance"]
    BFS --> SUP["Integrated supervision"]
```

### The legal position

- RBI's affairs are governed by a **Central Board of Directors**, appointed by the Government of India under the RBI Act.
- The Board's role is **general superintendence and direction** of the Bank's affairs.
- The **Governor** is the chief executive and ex-officio Chair of the Central Board.
- **Deputy Governors** are full-time official directors; RBI can have **up to four**.
- The Board is not a day-to-day management committee; executive power rests with the Governor and the senior management.

---

## 2. Central Board composition

| Category | Number | Who |
|---|---:|---|
| **Official directors** | 1 Governor + up to 4 Deputy Governors | Full-time |
| **Non-official directors** | 10 | Nominated by the Government from various fields |
| **Government officials** | 2 | Represent the Central Government |
| **Local board directors** | 4 | One each from the four local boards |
| **Total** | Up to 21 | — |

- Directors are appointed/nominated for **four years**.
- The Central Board meets periodically to approve policy, budgets, and major decisions.
- The **Board for Financial Supervision (BFS)** and the **Audit Committee** are committees of the Central Board.

> **Exam trap:** the Central Board does **not** set the repo rate. That is the **MPC's** statutory job. The Board oversees the Bank; the MPC sets monetary policy.

---

## 3. Governor

### Role

- Chief executive of RBI and **ex-officio Chair** of the Central Board.
- **Chair of the MPC**; has a **casting vote** if the MPC is tied.
- Represents RBI in international fora (IMF, G20, BIS, BRICS, SAARC).
- Signs currency notes (except the ₹1 note).
- Ultimately responsible for regulation, supervision, currency, payments, and reserves.

### Appointment and tenure

- Appointed by the **Government of India** (Appointments Committee of the Cabinet).
- Term is typically **up to five years**, with eligibility for reappointment; no fixed statutory age in the Act.
- Can be removed by the Government under the RBI Act's provisions.
- Rank equivalent to a **Minister of State** by convention.

### Current Governor

**Shri Sanjay Malhotra** — 26th Governor, took office on **11 December 2024**.

- IAS officer (Rajasthan cadre, 1990).
- Former Secretary, Department of Revenue, Ministry of Finance.
- Appointed for a **three-year term** from 11 December 2024.
- Succeeded **Shri Shaktikanta Das**.

---

## 4. Deputy Governors

### Role

- Full-time official directors; assist the Governor and hold specific portfolios.
- Typically oversee clusters such as monetary policy, regulation, supervision, financial markets, currency management, IT, and human resources.
- Represent RBI in domestic and international forums.
- Act for the Governor when delegated.

### Appointment and tenure

- Appointed by the Government of India under the RBI Act.
- Typical term: **three years**, extendable; the Act permits up to five years in appropriate cases.
- RBI can have **up to four** Deputy Governors.

### Current Deputy Governors (December 2026)

| Deputy Governor | Since | Background / portfolio note |
|---|---|---|
| **Shri Swaminathan Janakiraman** | June 2023 | Reappointed June 2026 for two years; former managing director, State Bank of India. |
| **Dr. Poonam Gupta** | April 2025 | Economist; **Deputy Governor in charge of monetary policy**; former Director General, NCAER; World Bank/IMF experience. |
| **Shri Shirish Chandra Murmu** | 9 October 2025 | Former Comptroller and Auditor General of India; former Lieutenant Governor of Jammu and Kashmir; IAS (Gujarat cadre). |
| **Shri Rohit Jain** | 4 May 2026 | Three-year term; succeeded Shri T. Rabi Sankar. |

> **Portfolios change.** RBI issues a formal "Portfolios of Deputy Governors" press release when they are reallocated. For an interview, know the current names and the monetary-policy portfolio; do not guess the rest.

### First woman Deputy Governor

**K. J. Udeshi** — the first woman to hold the post (2003–2008). India has not yet had a woman Governor.

---

## 5. Monetary Policy Committee (MPC)

### Composition

| Category | Members |
|---|---|
| **RBI members (3)** | Governor (Chair), Deputy Governor in charge of monetary policy, one RBI officer nominated by the Central Board |
| **External members (3)** | Appointed by the Central Government |
| **Total** | **6** |

### Current members (December 2026)

| Member | Category |
|---|---|
| **Shri Sanjay Malhotra** | Governor; Chair |
| **Dr. Poonam Gupta** | Deputy Governor in charge of monetary policy |
| **Shri Indranil Bhattacharyya** | Executive Director; RBI nominee |
| **Dr. Nagesh Kumar** | External |
| **Shri Saugata Bhattacharya** | External |
| **Prof. Ram Singh** | External |

### How the MPC works

```mermaid
sequenceDiagram
    participant DATA as RBI staff and data
    participant MPC as MPC
    participant GOV as Governor
    participant PUB as Public

    DATA->>MPC: Inflation, growth, credit, liquidity, global outlook
    MPC->>MPC: Two-to-three-day meeting, each member votes
    MPC->>GOV: Resolution on repo rate and stance
    GOV->>PUB: Policy statement and press conference
    MPC->>PUB: Minutes on the 14th day after the meeting
```

- Meets **at least four times a year**; in practice **bi-monthly (six times)**.
- Each member has one vote; the **Governor has a casting vote** in a tie.
- Decisions are by majority; minutes record each member's vote and statement.
- The MPC is accountable for the **inflation target**; if average inflation stays outside the tolerance band for **three consecutive quarters**, RBI must report to the Government.

### December 2026 decision

- Repo raised **50 bps to 6.00%**.
- SDF **5.75%**; MSF and Bank Rate **6.25%**.
- Stance: **calibrated tightening**.
- Rate vote: **5–1** (Dr. Nagesh Kumar preferred 25 bps).
- Stance vote: **5–1** (Prof. Ram Singh preferred neutral).

---

## 6. Board for Financial Supervision (BFS)

- Constituted in **November 1994** as a committee of the Central Board under the RBI (BFS) Regulations, 1994.
- Chaired by the **Governor**; Deputy Governors are members.
- Provides **integrated supervision** over commercial banks, financial institutions, and non-banking financial intermediaries.
- The **Department of Supervision** provides secretarial and analytical support.
- Focus areas: asset quality, capital adequacy, liquidity, risk management, governance, consumer protection, and crisis response.

```mermaid
flowchart LR
    CB["Central Board"] --> BFS["Board for Financial Supervision"]
    BFS --> DOS["Department of Supervision"]
    BFS --> RISK["Risk Monitoring Department"]
    BFS --> ENF["Enforcement Department"]
    DOS --> BANKS["Banks"]
    DOS --> NBFC["NBFCs"]
    DOS --> UCB["Co-operative banks"]
```

> **Exam trap:** BFS is **not** the MPC. BFS supervises institutions; MPC sets monetary policy.

---

## 7. Local boards

RBI has **four local boards**:

| Local board | Headquarters |
|---|---|
| Western | Mumbai |
| Eastern | Kolkata |
| Southern | Chennai |
| Northern | New Delhi |

- Local boards advise the Central Board on regional issues.
- They do not run monetary policy.
- One director from each local board sits on the Central Board.

---

## 8. Departments and offices

RBI's work is divided into departments. The exact list changes, but the core groups are:

| Function | Key departments |
|---|---|
| **Monetary policy** | Monetary Policy Department (MPD); Economic Research (DER); Statistics and Information Management (DSIM) |
| **Regulation** | Department of Regulation (DoR); Department of Supervision (DoS) |
| **Financial markets** | Financial Markets Regulation (FMRD); Internal Debt Management (IDMD); Foreign Exchange (FED) |
| **Currency** | Currency Management (DCM) |
| **Payments** | Payment and Settlement Systems (DPSS) |
| **Financial inclusion** | Financial Inclusion and Development (FIDD) |
| **Consumer protection** | Consumer Education and Protection (CEPD) |
| **Enforcement** | Enforcement (DoE) |
| **Risk and IT** | Risk Monitoring (RMD); Information Technology (DIT) |
| **HR and services** | Human Resources, Premises, Rajbhasha, etc. |

- RBI has offices at **34 locations**.
- Training establishments: **College of Agricultural Banking (Pune)**, **Reserve Bank Staff College (Chennai)**, **College of Supervisors**.
- Museums: **RBI Monetary Museum (Mumbai)** and **RBI Museum (Kolkata)**.

---

## 9. Autonomy and accountability

### Autonomy

- RBI is a **statutory body**, not a Government department.
- It has operational autonomy over monetary policy, regulation, supervision, and currency.
- The Governor and Deputy Governors are appointed by the Government, but day-to-day decisions are RBI's.
- **Section 7** of the RBI Act allows the Government to give directions to RBI after consultation. It is rarely used; its existence is the ultimate legal limit on autonomy.

### Accountability

- **MPC minutes** and policy statements are public.
- **Annual Report** to the Government and Parliament.
- **Financial Stability Report** and other publications.
- Governor appears before **Parliamentary committees**.
- **Comptroller and Auditor General (CAG)** audits RBI.
- **Right to Information** applies, subject to exemptions.

```mermaid
flowchart LR
    GOV["Government of India"] -->|"appoints; Section 7 directions"| RBI["RBI"]
    RBI -->|"reports, surplus transfer"| GOV
    RBI -->|"policy statements, minutes"| PUB["Public and markets"]
    PARL["Parliament"] -->|"oversight"| RBI
    CAG["CAG"] -->|"audit"| RBI
```

---

## 10. Committees that shaped RBI

| Committee | Year | Contribution |
|---|---|---|
| **Hilton Young Commission** | 1926 | Recommended the RBI. |
| **Narasimham Committee I** | 1991 | Financial-sector reforms; prudential norms; SLR/CRR reduction. |
| **Narasimham Committee II** | 1998 | Bank consolidation; stronger capital; NPA resolution. |
| **Raghuram Rajan Committee** | 2009 | Financial-sector reforms; financial inclusion; regulatory architecture. |
| **Urjit Patel Committee** | 2014 | Recommended the inflation-targeting framework and MPC. |
| **Bimal Jalan Committee** | 2019 | RBI's economic capital framework; surplus transfer norms. |
| **Nachiket Mor Committee** | 2013 | Financial inclusion; payments banks; differentiated banks. |
| **P. J. Nayak Committee** | 2014 | Bank governance and board reforms. |
| **Malegam Committee** | 2011 | Microfinance regulation. |

> For exams, the most important are **Hilton Young (RBI)**, **Narasimham (1991/1998)**, **Urjit Patel (FIT/MPC)**, and **Bimal Jalan (ECF)**.

---

## 11. Exam pointers

1. RBI can have **one Governor and up to four Deputy Governors**.
2. The Governor is appointed by the **Government of India**, not by RBI's board.
3. The Governor is the **ex-officio Chair of the Central Board** and the **MPC**.
4. The MPC has **six members**: three RBI and three external.
5. The Governor has a **casting vote** in the MPC.
6. The MPC meets **at least four times a year**; in practice **six**.
7. **BFS** was constituted in **1994** and is chaired by the Governor.
8. **Four local boards**: Mumbai, Kolkata, Chennai, New Delhi.
9. RBI has **34 offices**.
10. **Section 7** is the Government's direction power — the autonomy question.

---

## 12. One-page revision

```mermaid
flowchart TD
    A["Central Board"] --> B["Governor"]
    A --> C["MPC"]
    A --> D["BFS"]
    A --> E["4 Local Boards"]
    B --> F["4 Deputy Governors"]
    B --> G["Departments and 34 offices"]
    C --> H["Repo rate and stance"]
    D --> I["Supervision of banks and NBFCs"]
    E --> J["Regional advice"]
```

**Memory line:** *“One Governor, four DGs, six MPC members, four local boards, 34 offices.”*
