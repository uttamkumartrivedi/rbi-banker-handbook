# RBI Banker's Handbook

**The Reserve Bank of India, explained with diagrams — for banking-exam aspirants, bankers, and anyone who wants to understand the institution that runs India's money.**

> **Data snapshot: 11 December 2026.** Policy rates change after every MPC meeting. Always verify the latest numbers on [rbi.org.in](https://www.rbi.org.in/) before an exam, interview, or credit decision.

### How to use the diagrams

GitHub renders every Mermaid block automatically. Read the diagram first, then the table beneath it. To zoom, edit, or export a diagram, copy its code block into [mermaid.live](https://mermaid.live/). The source of every diagram lives beside the explanation, so you can update it when a rate or officeholder changes.

---

## What is inside

| Track | What you will learn | File |
|---|---|---|
| 1 | History, Hilton Young Commission, RBI Act 1934, nationalisation, key milestones | [docs/01-history-and-law.md](docs/01-history-and-law.md) |
| 2 | Governor, Deputy Governors, Central Board, MPC, BFS, departments, local boards | [docs/02-governance.md](docs/02-governance.md) |
| 3 | Functions, objectives, and the RBI's role in India | [docs/03-functions-objectives-role.md](docs/03-functions-objectives-role.md) |
| 4 | Flexible Inflation Targeting, MPC process, instruments, transmission, liquidity | [docs/04-monetary-policy.md](docs/04-monetary-policy.md) |
| 5 | Repo, SDF, MSF, Bank Rate, CRR, SLR, OMO, LAF, calculations, current rates | [docs/05-rates-ratios-tools.md](docs/05-rates-ratios-tools.md) |
| 6 | RBI circulars, Master Directions, Master Circulars, publications, frequency | [docs/06-circulars-publications.md](docs/06-circulars-publications.md) |
| 7 | DICGC, BRBNMPL, ReBIT, IFTAS, RBIH, funded institutes, what is *not* a subsidiary | [docs/07-subsidiaries.md](docs/07-subsidiaries.md) |
| 8 | Regulatory perimeter, acts, PSL, Basel III, NPA, PCA, forex, payments | [docs/08-regulatory-ecosystem.md](docs/08-regulatory-ecosystem.md) |
| 9 | 60+ exam one-liners, mnemonics, 10 MCQs, revision dashboard | [docs/09-exam-revision.md](docs/09-exam-revision.md) |
| 10 | A–Z glossary and 30 FAQs | [docs/10-glossary-faq.md](docs/10-glossary-faq.md) |

---

## 1. Current snapshot

| Item | Status on 11 Dec 2026 |
|---|---|
| Established | **1 April 1935** |
| Legal basis | **Reserve Bank of India Act, 1934** |
| Recommended by | **Royal Commission on Indian Currency and Finance (Hilton Young Commission), 1926** |
| Nationalised | **1 January 1949** |
| Owner | **Government of India** (fully owned) |
| Central Office | **Mumbai** (initially Kolkata; moved in 1937) |
| Governor | **Shri Sanjay Malhotra** (26th Governor, from 11 Dec 2024) |
| Deputy Governors | **Shri Swaminathan Janakiraman, Dr. Poonam Gupta, Shri Shirish Chandra Murmu, Shri Rohit Jain** |
| Policy repo rate | **6.00%** |
| Standing Deposit Facility (SDF) | **5.75%** |
| Marginal Standing Facility (MSF) | **6.25%** |
| Bank Rate | **6.25%** |
| Fixed Reverse Repo Rate | **3.35%** (legacy rate; SDF is the operative floor) |
| Cash Reserve Ratio (CRR) | **3.00%** of NDTL |
| Statutory Liquidity Ratio (SLR) | **18.00%** of NDTL |
| Inflation target | **4% CPI ± 2%** (2%–6%) |
| MPC meetings | **Bi-monthly** (six a year; at least four by law) |
| Current stance | **Calibrated tightening** |
| FY27 CPI projection | **5.3%** |
| FY27 real GDP projection | **7.5%** |
| Policy action | Repo raised **50 bps to 6.00%** on 4 Dec 2026; cumulative **+75 bps** in the current cycle |

> **Exam trap:** the repo rate is the **policy rate**, but the **SDF is the floor** and the **MSF is the ceiling** of the liquidity corridor. The old fixed reverse repo rate is not the operative floor after the SDF's introduction in 2022.

---

## 2. The knowledge map: 12 tracks

The RBI is not one topic; it is a network of history, law, institutions, instruments, and current policy. This repository treats it as 12 linked tracks:

1. **Origins** — Hilton Young Commission (1926), RBI Act (1934), commencement (1935), nationalisation (1949).
2. **Governance** — Central Board, Governor, four Deputy Governors, local boards, departments.
3. **Mandate** — preamble, functions, objectives, role in the economy.
4. **Monetary policy** — Flexible Inflation Targeting, MPC, repo, liquidity, transmission.
5. **Rates and ratios** — repo, SDF, MSF, Bank Rate, CRR, SLR, OMO, LAF.
6. **Regulation** — banks, NBFCs, UCBs, payment systems, forex, credit information.
7. **Supervision** — BFS, inspections, CAMELS, PCA, stress tests, D-SIBs.
8. **Circulars** — notifications, Master Directions, Master Circulars, draft guidelines, compliance.
9. **Publications** — monetary policy statements, Annual Report, FSR, Bulletin, WSS.
10. **Subsidiaries** — DICGC, BRBNMPL, ReBIT, IFTAS, RBIH; funded institutes.
11. **Development and inclusion** — priority sector, financial inclusion, payments, consumer protection.
12. **Exam layer** — one-liners, comparisons, mnemonics, MCQs, glossary.

```mermaid
flowchart TD
    RBI["Reserve Bank of India<br/>Established 1 April 1935"]

    RBI --> H["1. History and law"]
    RBI --> G["2. Governance"]
    RBI --> M["3. Mandate: functions, objectives, role"]
    RBI --> MP["4. Monetary policy"]
    RBI --> R["5. Rates and ratios"]
    RBI --> REG["6. Regulation"]
    RBI --> SUP["7. Supervision"]
    RBI --> C["8. Circulars"]
    RBI --> P["9. Publications"]
    RBI --> S["10. Subsidiaries"]
    RBI --> D["11. Development and inclusion"]
    RBI --> E["12. Exam revision"]

    H --> H1["Hilton Young Commission 1926"]
    H --> H2["RBI Act 1934"]
    H --> H3["Nationalisation 1949"]

    G --> G1["Central Board"]
    G --> G2["Governor plus 4 Deputy Governors"]
    G --> G3["MPC and BFS"]

    M --> M1["Monetary authority"]
    M --> M2["Currency issuer"]
    M --> M3["Banker to government and banks"]
    M --> M4["Forex and payments"]

    MP --> MP1["Inflation target 4 per cent plus or minus 2 per cent"]
    MP --> MP2["Repo, SDF, MSF corridor"]
    MP --> MP3["CRR, SLR, OMO, LAF"]

    R --> R1["Repo 6.00 per cent"]
    R --> R2["CRR 3.00 per cent"]
    R --> R3["SLR 18.00 per cent"]

    C --> C1["Notifications"]
    C --> C2["Master Directions"]
    C --> C3["Master Circulars"]

    S --> S1["DICGC"]
    S --> S2["BRBNMPL"]
    S --> S3["ReBIT, IFTAS, RBIH"]

    REG --> REG1["Banks, NBFCs, UCBs"]
    REG --> REG2["Payments and forex"]

    E --> E1["One-liners"]
    E --> E2["Comparisons"]
    E --> E3["MCQs and glossary"]
```

---

## 3. RBI in one page

### Establishment and law

The Reserve Bank of India was established on **1 April 1935** under the **Reserve Bank of India Act, 1934**, following the recommendation of the **Royal Commission on Indian Currency and Finance (Hilton Young Commission), 1926**. It began as a privately owned institution and was **nationalised on 1 January 1949**, since when it has been fully owned by the Government of India. The Central Office started in **Kolkata** and moved permanently to **Mumbai in 1937**.

### Preamble

> "to regulate the issue of Bank notes and keeping of reserves with a view to securing monetary stability in India and generally to operate the currency and credit system of the country to its advantage; to have a modern monetary policy framework to meet the challenge of an increasingly complex economy, to maintain price stability while keeping in mind the objective of growth."

### The seven functions

1. **Monetary authority** — formulates, implements, and monitors monetary policy.
2. **Regulator and supervisor of the financial system** — banks, NBFCs, co-operative banks, and other regulated entities.
3. **Manager of foreign exchange** — administers FEMA, 1999, and manages reserves.
4. **Issuer of currency** — issues notes (except the ₹1 note) and circulates coins minted by the Government.
5. **Developmental role** — promotes financial inclusion, priority sectors, and financial infrastructure.
6. **Regulator and supervisor of payment and settlement systems** — under the PSS Act, 2007.
7. **Related functions** — banker to the Government, banker to banks, and lender of last resort.

### Objectives

- Maintain **price stability** while keeping **growth** in mind.
- Preserve **monetary stability** and public confidence in the currency.
- Maintain **financial stability** and depositor protection.
- Ensure safe, efficient **payment and settlement systems**.
- Promote an orderly **foreign exchange market**.
- Support **financial inclusion** and development of financial markets.

### Role in India

The RBI is India's **central bank**, **monetary authority**, **bank regulator**, **currency authority**, **forex manager**, **payment-system regulator**, **banker to the Government**, **banker to banks**, and **lender of last resort**. It does not regulate the securities market (SEBI), insurance (IRDAI), or pensions (PFRDA).

### The RBI system map

```mermaid
flowchart LR
    GOV["Government of India"] <-->|"accounts, borrowing, WMA"| RBI["Reserve Bank of India"]
    RBI <-->|"repo, SDF, MSF, CRR"| BANKS["Banks"]
    BANKS <-->|"deposits, loans"| PUBLIC["Households and firms"]
    RBI -->|"currency"| PUBLIC
    RBI <-->|"G-secs, OMO"| MARKET["Money and bond markets"]
    RBI <-->|"FEMA, reserves"| FX["Forex market"]
    RBI <-->|"PSS Act"| PAY["Payment systems"]
    RBI -->|"regulation"| NBFC["NBFCs and co-operative banks"]
    RBI -->|"deposit insurance"| DICGC["DICGC"]
    RBI -->|"policy, data, communication"| PUBLIC
```

This is the whole system in one picture: the Government borrows and banks with RBI; RBI supplies currency and liquidity to banks; banks intermediate between savers and borrowers; markets price risk; RBI manages forex and payments; and DICGC protects depositors.

---

## 4. Timeline

```mermaid
timeline
    title RBI milestones
    1926 : Hilton Young Commission recommends a central bank called the Reserve Bank of India
    1934 : Reserve Bank of India Act passed
    1935 : RBI begins operations on 1 April in Kolkata
    1937 : Central Office moves permanently to Mumbai
    1949 : Nationalisation on 1 January; Banking Regulation Act enacted
    1957 : Minimum reserve system replaces proportional reserve system
    1969 : 14 major commercial banks nationalised
    1975 : Regional Rural Banks established
    1980 : 6 more commercial banks nationalised
    1991 : Narasimham Committee begins financial-sector reforms
    1994 : Board for Financial Supervision constituted
    2007 : Payment and Settlement Systems Act
    2016 : Monetary Policy Committee and Flexible Inflation Targeting; demonetisation
    2020 : COVID-19 liquidity measures; DICGC cover raised to Rs 5 lakh
    2022 : Standing Deposit Facility introduced
    2023 : Rs 2000 notes withdrawn from circulation
    2024 : Sanjay Malhotra becomes the 26th Governor
    2026 : Repo raised to 6.00 per cent; calibrated tightening
```

---

## 5. Governance at a glance

```mermaid
flowchart TD
    GOI["Government of India<br/>appoints Central Board"] --> CB["Central Board of Directors<br/>Governor plus up to 4 Deputy Governors<br/>10 nominated directors, 2 government officials, 4 local-board directors"]

    CB --> GOV["Governor<br/>Sanjay Malhotra<br/>26th Governor"]
    CB --> MPC["Monetary Policy Committee<br/>6 members"]
    CB --> BFS["Board for Financial Supervision<br/>constituted 1994"]
    CB --> LB["4 Local Boards<br/>Mumbai, Kolkata, Chennai, New Delhi"]

    GOV --> DG1["Deputy Governor<br/>Swaminathan Janakiraman"]
    GOV --> DG2["Deputy Governor<br/>Dr. Poonam Gupta<br/>in charge of monetary policy"]
    GOV --> DG3["Deputy Governor<br/>Shirish Chandra Murmu"]
    GOV --> DG4["Deputy Governor<br/>Rohit Jain"]

    GOV --> DEPT["Departments and offices<br/>34 locations"]
    MPC --> MPC1["3 RBI members: Governor, DG-MP, RBI officer"]
    MPC --> MPC2["3 external members"]
    BFS --> SUP["Integrated supervision of banks, FIs, NBFCs"]
    LB --> LOCAL["Regional advisory role"]
```

### Current leadership

| Office | Name | Since | Notes |
|---|---|---|---|
| Governor | **Shri Sanjay Malhotra** | 11 Dec 2024 | 26th Governor; IAS (Rajasthan cadre, 1990); former Revenue Secretary |
| Deputy Governor | **Shri Swaminathan Janakiraman** | June 2023 | Reappointed June 2026 for two years; former SBI managing director |
| Deputy Governor | **Dr. Poonam Gupta** | April 2025 | Economist; DG in charge of monetary policy; former NCAER Director General |
| Deputy Governor | **Shri Shirish Chandra Murmu** | 9 Oct 2025 | Former Comptroller and Auditor General; former J&K Lieutenant Governor |
| Deputy Governor | **Shri Rohit Jain** | 4 May 2026 | Three-year term; succeeded Shri T. Rabi Sankar |

Full list of all 26 Governors → [docs/01-history-and-law.md#7-governors-the-full-list](docs/01-history-and-law.md#7-governors-the-full-list).

### Monetary Policy Committee (December 2026)

| Member | Role |
|---|---|
| **Shri Sanjay Malhotra** | Governor; Chair (casting vote) |
| **Dr. Poonam Gupta** | Deputy Governor in charge of monetary policy |
| **Shri Indranil Bhattacharyya** | Executive Director; RBI officer nominated by the Central Board |
| **Dr. Nagesh Kumar** | External member; Director and CE, Institute for Studies in Industrial Development |
| **Shri Saugata Bhattacharya** | External member; economist |
| **Prof. Ram Singh** | External member; Director, Delhi School of Economics |

**December 2026 decision:** repo raised **50 bps to 6.00%**; SDF **5.75%**; MSF and Bank Rate **6.25%**; stance **calibrated tightening**. The rate vote was **5–1** (Dr. Nagesh Kumar preferred 25 bps); the stance vote was **5–1** (Prof. Ram Singh preferred neutral).

---

## 6. Functions and objectives map

```mermaid
flowchart LR
    RBI["Reserve Bank of India"]

    RBI --> MON["Monetary authority"]
    RBI --> REG["Regulator and supervisor"]
    RBI --> CUR["Currency issuer"]
    RBI --> FX["Forex manager"]
    RBI --> PAY["Payments regulator"]
    RBI --> DEV["Developmental role"]
    RBI --> BANK["Banker to government<br/>Banker to banks<br/>Lender of last resort"]

    MON --> OBJ["Objectives"]
    REG --> OBJ
    CUR --> OBJ
    FX --> OBJ
    PAY --> OBJ
    DEV --> OBJ
    BANK --> OBJ

    OBJ --> O1["Monetary stability"]
    OBJ --> O2["Price stability with growth"]
    OBJ --> O3["Financial stability"]
    OBJ --> O4["Depositor protection"]
    OBJ --> O5["Efficient payments and forex market"]
    OBJ --> O6["Financial inclusion and development"]
```

### Functions vs objectives vs role

| Question | Answer |
|---|---|
| **What does RBI do?** | Functions: monetary authority, regulator, supervisor, currency issuer, forex manager, payments regulator, banker, developmental role. |
| **Why does RBI do it?** | Objectives: price stability, monetary stability, financial stability, depositor protection, efficient payments, orderly forex market, growth. |
| **What is RBI in the system?** | Role: central bank, lender of last resort, banker's bank, Government's banker, currency authority, macroprudential regulator. |

---

## 7. Monetary policy: the corridor and the toolkit

### The liquidity corridor

```mermaid
flowchart LR
    subgraph CORR["Liquidity Adjustment Facility corridor"]
        direction LR
        MSF["MSF 6.25 per cent<br/>Ceiling"] --> REPO["Repo 6.00 per cent<br/>Policy rate"] --> SDF["SDF 5.75 per cent<br/>Floor"]
    end

    BANKS["Banks"] -->|"borrow overnight at the ceiling"| MSF
    BANKS -->|"park surplus at the floor"| SDF
    BANKS -->|"borrow against collateral at the policy rate"| REPO
```

- **Repo (6.00%)** — RBI lends to banks against eligible collateral; the policy rate.
- **SDF (5.75%)** — banks park surplus liquidity with RBI without collateral; the floor.
- **MSF (6.25%)** — banks borrow overnight against excess SLR; the ceiling.
- **Bank Rate (6.25%)** — aligned with MSF; used for penal/long-term facilities.
- **Fixed reverse repo (3.35%)** — a legacy standing facility rate; not the operative floor after SDF.

### The toolkit

| Type | Instruments | What they do |
|---|---|---|
| **Policy rate** | Repo, SDF, MSF | Set the price of overnight liquidity |
| **Reserve ratios** | CRR, SLR | Set the quantity of lendable resources |
| **Liquidity operations** | OMO, variable rate repo/reverse repo, FX swaps | Manage durable and frictional liquidity |
| **Credit controls** | Priority sector lending, margin requirements, selective credit control | Direct credit to sectors or curb speculative credit |
| **Signalling** | Monetary policy statement, stance, speeches, minutes | Shape expectations |
| **Macroprudential** | Capital, liquidity, exposure norms, PCA | Build resilience |

### Transmission

```mermaid
sequenceDiagram
    participant DATA as Data and forecasts
    participant MPC as MPC (6 members)
    participant RBI as RBI
    participant MKT as Money and bond markets
    participant BANKS as Banks
    participant ECON as Economy

    DATA->>MPC: CPI, GDP, credit, liquidity, global outlook
    MPC->>MPC: Meet, debate, vote
    MPC->>RBI: Repo rate and stance
    RBI->>MKT: SDF/MSF corridor, OMO, VRR
    MKT->>BANKS: Call rate, T-bill and G-sec yields
    BANKS->>ECON: Deposit and lending rates, credit supply
    ECON-->>DATA: Inflation, growth, credit outcomes
```

---

## 8. Rates and ratios: the exam table

| Instrument | Current rate | Paid by | Collateral | Corridor role |
|---|---:|---|---|---|
| **Policy repo** | **6.00%** | Banks | Government securities/eligible collateral | Policy rate |
| **SDF** | **5.75%** | RBI | None | Floor |
| **MSF** | **6.25%** | Banks | Excess SLR | Ceiling |
| **Bank Rate** | **6.25%** | Banks | — | Aligned to MSF; penal/long-term |
| **Fixed reverse repo** | **3.35%** | RBI | Government securities | Legacy; not operative floor |
| **CRR** | **3.00%** | Banks (no interest) | Cash with RBI | Quantity control |
| **SLR** | **18.00%** | Banks (interest-bearing) | Cash, gold, approved securities | Quantity control |

**Other current rates (RBI website, 11 Dec 2026):** savings deposit **2.50%**; base rate **8.40%–10.00%**; overnight MCLR **7.85%–8.10%**; term deposit above one year **6.00%–6.80%**; USD/INR **92.7148** (10 Dec 2026); call rate **4.80%–5.95%**.

### CRR vs SLR

| Feature | CRR | SLR |
|---|---|---|
| Full form | Cash Reserve Ratio | Statutory Liquidity Ratio |
| Legal basis | Section 42, RBI Act, 1934 | Section 24, Banking Regulation Act, 1949 |
| Maintained as | Cash balance with RBI | Cash, gold, approved securities |
| Interest | **No** | **Yes** |
| Current | **3.00%** of NDTL | **18.00%** of NDTL |
| Purpose | Liquidity and monetary control | Liquidity, solvency, government borrowing |
| Maintenance | Fortnightly average; daily minimum generally 90% | Approved liquid assets |

**Quick calculation:** if NDTL is ₹100 crore, CRR at 3% = **₹3 crore**; SLR at 18% = **₹18 crore**; rough lendable resources before other constraints = **₹79 crore**.

---

## 9. Circulars and publications: what comes when

### The short answer

**RBI circulars do not have a fixed monthly or quarterly schedule.** They are issued **when needed** — after a policy decision, a risk event, a consultation, a court order, or a regulatory change. What *does* have a rhythm is the **publication calendar** (monetary policy statements, minutes, reports, surveys).

### The circular family

```mermaid
flowchart TD
    NEED["Need: policy change, risk, consultation, court order"] --> DRAFT["Draft guideline or notification"]
    DRAFT --> COMMENTS["Public comments, if draft"]
    COMMENTS --> FINAL["Final notification or Master Direction"]
    FINAL --> IMPL["Regulated entities implement"]
    IMPL --> SUP["RBI supervision and enforcement"]
    SUP --> REVIEW["Review, amend, or withdraw"]
    REVIEW --> FINAL
    FINAL --> CONSOL["Consolidated into Master Direction"]
    CONSOL --> SITE["RBI website: Notifications, Master Directions, Master Circulars"]
```

| Instrument | What it is | Frequency |
|---|---|---|
| **Notification/circular** | Binding instruction on a specific subject | Event-driven; no fixed monthly/quarterly cycle |
| **Master Direction** | Topic-wise consolidated instructions, issued since January 2016 | Issued/updated as needed; replaces Master Circulars |
| **Master Circular** | Annual consolidation of circulars on a subject | Historically annual (often 1 July); being phased out |
| **Amendment Direction** | Changes a Master Direction | As needed |
| **Draft guideline** | Proposal for public comments | As needed; comment period varies |
| **Press release** | Information, decisions, data | As needed |
| **Standalone circular** | Circular not part of a Master Direction | As needed |
| **Withdrawn circular** | Superseded/withdrawn instructions | As needed |

### Publication rhythm

| Publication | Frequency |
|---|---|
| Monetary Policy Statement | **Bi-monthly** (six a year) |
| MPC minutes | **14th day** after the meeting |
| Annual Report | Annual |
| Financial Stability Report | **Half-yearly** (June and December) |
| Trend and Progress of Banking in India | Annual (December) |
| Report on Currency and Finance | Annual |
| RBI Bulletin | **Monthly** |
| Weekly Statistical Supplement | **Weekly** |
| Handbook of Statistics on Indian Economy | Annual |
| Consumer Confidence Survey | Bi-monthly |
| Inflation Expectations Survey | Bi-monthly |
| Order Books, Inventories and Capacity Utilisation Survey (OBICUS) | Quarterly |
| Basic Statistical Return (BSR) | Quarterly/annual |
| Financial Inclusion Index | Annual |

### How to read an RBI circular

1. **Check the addressee** — all banks, NBFCs, UCBs, payment system operators, or a specific class.
2. **Check the date and reference number** — the year in the reference tells you the policy year.
3. **Check the effective date** — some instructions apply immediately, others from a future date.
4. **Check what it amends/supersedes** — read the Master Direction, not just the circular.
5. **Check the compliance action** — board approval, policy revision, reporting, customer communication.
6. **Check the penalty risk** — non-compliance can attract penalties, directions, or licence action.

---

## 10. Subsidiaries: the RBI family

```mermaid
flowchart TD
    RBI["Reserve Bank of India"]

    RBI --> DICGC["DICGC<br/>Deposit insurance up to Rs 5 lakh per depositor per bank"]
    RBI --> BRBNMPL["BRBNMPL<br/>Banknote printing at Mysuru and Salboni"]
    RBI --> REBIT["ReBIT<br/>IT and cybersecurity services"]
    RBI --> IFTAS["IFTAS<br/>IT infrastructure and allied services"]
    RBI --> RBIH["RBIH<br/>Innovation hub, Bengaluru"]

    RBI -.-> FUND["Funded/associated institutes<br/>CAFRAL, IGIDR, IDRBT, IIBM, NIBM"]
    RBI -.-> NOT["Not RBI subsidiaries<br/>NABARD, NHB, SIDBI, NPCI"]
```

| Subsidiary | Function |
|---|---|
| **DICGC** | Insures deposits up to **₹5 lakh** per depositor per bank (principal + interest); pays insured depositors of failed banks; premium paid by banks. |
| **BRBNMPL** | Wholly owned banknote printing company; presses at **Mysuru (Karnataka)** and **Salboni (West Bengal)**; supplies notes to RBI. |
| **ReBIT** | Reserve Bank Information Technology Pvt Ltd; provides IT, cybersecurity, and related services to RBI. |
| **IFTAS** | Indian Financial Technology and Allied Services; designs, deploys, and maintains IT infrastructure/services for RBI and the financial sector. |
| **RBIH** | Reserve Bank Innovation Hub; promotes innovation and financial inclusion; based in Bengaluru. |

**Not subsidiaries:** NABARD, NHB, SIDBI, and NPCI are separate institutions. **Funded/associated:** CAFRAL and IGIDR are fully funded by RBI; IDRBT is autonomous; IIBM and NIBM have RBI as sponsor/member.

---

## 11. Regulatory perimeter

```mermaid
flowchart LR
    RBI["RBI"]

    RBI --> BANKS["Commercial banks<br/>public, private, foreign, SFBs, payment banks"]
    RBI --> COOP["Co-operative banks<br/>UCBs, StCBs, DCCBs"]
    RBI --> NBFC["NBFCs and HFCs"]
    RBI --> PAY["Payment system operators"]
    RBI --> FX["Authorised dealers and forex market"]
    RBI --> CIC["Credit information companies"]
    RBI --> PD["Primary dealers"]

    RBI -.-> NOT["Not RBI<br/>SEBI: securities<br/>IRDAI: insurance<br/>PFRDA: pensions"]
```

| Regulated entity | Key legal framework |
|---|---|
| Commercial banks | Banking Regulation Act, 1949; RBI Act, 1934 |
| Co-operative banks | BR Act (as amended), State Co-operative Societies Acts |
| NBFCs | RBI Act, Chapter IIIB; scale-based regulation |
| Payment system operators | Payment and Settlement Systems Act, 2007 |
| Forex market participants | FEMA, 1999 |
| Credit information companies | CIC (Regulation) Act, 2005 |
| Primary dealers | RBI Act; government securities market regulations |

---

## 12. Exam revision dashboard

```mermaid
flowchart TD
    EXAM["RBI for banking exams"] --> A["History and law"]
    EXAM --> B["Governance"]
    EXAM --> C["Functions and objectives"]
    EXAM --> D["Monetary policy"]
    EXAM --> E["Rates and ratios"]
    EXAM --> F["Circulars and publications"]
    EXAM --> G["Subsidiaries"]
    EXAM --> H["Regulation"]

    A --> A1["1926 recommendation, 1934 Act, 1935 start, 1949 nationalisation"]
    B --> B1["Governor, 4 DGs, Central Board, MPC, BFS"]
    C --> C1["7 functions, price stability plus growth"]
    D --> D1["FIT 4% plus or minus 2%, 6-member MPC, bi-monthly"]
    E --> E1["Repo 6.00, SDF 5.75, MSF 6.25, CRR 3.00, SLR 18.00"]
    F --> F1["Event-driven circulars, Master Directions, annual Master Circulars"]
    G --> G1["DICGC, BRBNMPL, ReBIT, IFTAS, RBIH"]
    H --> H1["Banks, NBFCs, UCBs, payments, forex"]
```

### Ten facts that decide many MCQs

1. RBI was established on **1 April 1935** under the **RBI Act, 1934**.
2. It was recommended by the **Hilton Young Commission (1926)**.
3. It was nationalised on **1 January 1949**.
4. The **Governor signs currency notes**, except the **₹1 note**, which is issued by the Government.
5. **CRR** is under **Section 42 of the RBI Act**; **SLR** is under **Section 24 of the BR Act**.
6. **Repo** is RBI's lending rate; **reverse repo/SDF** are absorption rates.
7. **SDF is the floor**, **MSF is the ceiling**, and **repo is the policy rate**.
8. **MPC has 6 members** — 3 RBI and 3 external; the Governor has a **casting vote**.
9. **Inflation target is 4% CPI ± 2%**; failure for three consecutive quarters triggers a report to the Government.
10. **DICGC covers deposits up to ₹5 lakh** per depositor per bank.

---

## 13. Repository map

```
rbi-banker-handbook/
├── README.md                      ← you are here
├── docs/
│   ├── 01-history-and-law.md
│   ├── 02-governance.md
│   ├── 03-functions-objectives-role.md
│   ├── 04-monetary-policy.md
│   ├── 05-rates-ratios-tools.md
│   ├── 06-circulars-publications.md
│   ├── 07-subsidiaries.md
│   ├── 08-regulatory-ecosystem.md
│   ├── 09-exam-revision.md
│   └── 10-glossary-faq.md
├── CONTRIBUTING.md
└── LICENSE
```

---

## 14. Sources

All current facts are cross-checked against official RBI sources as of **11 December 2026**:

- [RBI homepage — current policy rates, reserve ratios, exchange rates](https://www.rbi.org.in/)
- [RBI About Us — establishment, preamble, Central Board, functions, subsidiaries](https://rbi.org.in/scripts/aboutusdisplay.aspx/1000)
- [RBI Governors](https://rbi.org.in/Scripts/governors.aspx)
- [RBI Deputy Governors](https://rbi.org.in/Scripts/deputygovernors.aspx)
- [RBI chronology — Hilton Young Commission, 1926](https://www.rbi.org.in/Scripts/chro_1926.aspx)
- [RBI Master Directions](https://www.rbi.org.in/Scripts/BS_ViewMasterDirections.aspx)
- [RBI notifications](https://www.rbi.org.in/Scripts/NotificationUser.aspx)
- [RBI press release — December 2026 MPC resolution](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64116)
- [RBI press release — October 2026 MPC minutes](https://www.rbi.org.in/SCRIPTs/BS_PressReleaseDisplay.aspx?prid=63839)
- [Business Standard — December 2026 policy coverage, projections, and votes](https://www.business-standard.com/finance/news/rbi-mpc-december-2026-repo-rate-hike-inflation-gdp-growth-126120400246_1.html)
- [DICGC — deposit insurance](https://www.dicgc.org.in/)
- [DICGC — risk-based premium framework, 2026](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=62183)
- [BRBNMPL](https://brbnmpl.co.in/)
- [ReBIT](https://rebit.org.in/)
- [IFTAS](https://www.iftas.in/)
- [RBIH](https://rbihub.in/)

**Disclaimer:** This is an educational reference, not legal or investment advice. RBI instructions, rates, and officeholders change. For compliance, rely on the latest RBI notification/Master Direction and your institution's compliance team.

---

## Contributing

Corrections, clearer diagrams, and exam-oriented additions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Keep the data snapshot date current and cite the RBI source for every factual change.

**License:** Content is released under [CC BY 4.0](LICENSE). You may reuse it with attribution.
