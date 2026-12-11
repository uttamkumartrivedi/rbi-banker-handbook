# 06 — Circulars and Publications

> **Why this matters:** bankers live by circulars. Exams ask what a Master Direction is, how often RBI issues circulars, and which report is published when. The short answer: **circulars are event-driven; publications have a calendar.**

---

## 1. The short answer

**RBI circulars do not have a fixed monthly or quarterly schedule.** They are issued when a policy, risk, consultation, court order, or regulatory change requires it. Some instruments have a rhythm:

- **Monetary Policy Statement** — bi-monthly (six a year).
- **MPC minutes** — 14th day after the meeting.
- **Financial Stability Report** — half-yearly (June and December).
- **RBI Bulletin** — monthly.
- **Weekly Statistical Supplement** — weekly.
- **Master Circulars** — historically annual (often 1 July), but RBI is replacing them with **Master Directions**, which are updated as needed.

> **Exam trap:** "RBI issues circulars every month/quarter" is **false**. RBI issues them **as and when required**. The bi-monthly rhythm belongs to monetary policy, not to all circulars.

---

## 2. The circular family

```mermaid
flowchart TD
    RBI["RBI"] --> N["Notifications / circulars"]
    RBI --> MD["Master Directions"]
    RBI --> MC["Master Circulars"]
    RBI --> AD["Amendment Directions"]
    RBI --> DG["Draft guidelines"]
    RBI --> PR["Press releases"]
    RBI --> SC["Standalone circulars"]
    RBI --> WC["Withdrawn circulars"]

    N --> N1["Specific, binding instruction"]
    MD --> MD1["Topic-wise consolidation since 2016"]
    MC --> MC1["Annual consolidation; being phased out"]
    AD --> AD1["Amends a Master Direction"]
    DG --> DG1["Public consultation"]
    PR --> PR1["Information and decisions"]
    SC --> SC1["Not part of a Master Direction"]
    WC --> WC1["Superseded or withdrawn"]
```

### 2.1 Notifications and circulars

- The everyday instruments of regulation.
- Issued under statutory powers: RBI Act, BR Act, PSS Act, FEMA, etc.
- Binding on the addressees.
- Usually specify applicability, effective date, and supersession.
- "Notification" and "circular" are often used interchangeably; technically, a notification is issued under a statutory power, while a circular communicates instructions.

### 2.2 Master Directions

- RBI began issuing **Master Directions in January 2016**.
- They **consolidate instructions** on a subject into one document.
- They are updated as needed; each Master Direction has a "Updated as on" date.
- They **replace** the Master Circular on the same subject.
- Examples: KYC, priority sector lending, interest rate on deposits, NBFC scale-based regulation, Basel III capital, risk management and inter-bank dealings, digital lending, foreign investment.

### 2.3 Master Circulars

- Annual consolidations of circulars issued on a subject.
- Historically issued around **1 July**, consolidating instructions up to 30 June.
- Still exist for some subjects, but RBI is migrating to Master Directions.
- If a Master Direction exists on the subject, the Master Circular stands withdrawn.

### 2.4 Amendment Directions

- Amend a Master Direction.
- Often issued when only a few paragraphs change.
- Read the amendment with the parent Master Direction.

### 2.5 Draft guidelines

- RBI publishes proposals for public comments.
- The comment period varies; there is no fixed 30-day rule for every draft.
- After comments, RBI issues final directions, sometimes with changes.
- Drafts are **not binding** until finalized.

### 2.6 Press releases

- Informational: policy decisions, data releases, appointments, enforcement actions.
- Not a substitute for the legal circular.
- Useful for current affairs and exam preparation.

### 2.7 Standalone circulars and withdrawn circulars

- **Standalone circulars** are not part of a Master Direction.
- **Withdrawn circulars** are superseded or no longer operative.
- Always check whether a circular has been withdrawn before relying on it.

---

## 3. The circular lifecycle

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

### Who is bound?

- **Banks** — commercial banks, co-operative banks, RRBs, SFBs, payment banks.
- **NBFCs** — including HFCs, MFIs, factors, and scale-based layers.
- **Payment system operators** — under the PSS Act.
- **Authorised persons** — under FEMA.
- **Credit information companies**.
- **Primary dealers**.
- The addressee list at the top of the circular tells you who must comply.

---

## 4. Legal basis for directions

| Statute | Provision | Use |
|---|---|---|
| **RBI Act, 1934** | Section 45JA | Directions to NBFCs |
| **RBI Act, 1934** | Section 45ZB | MPC constitution |
| **Banking Regulation Act, 1949** | Section 35A | Directions to banks |
| **Banking Regulation Act, 1949** | Section 22 | Licensing |
| **PSS Act, 2007** | Relevant provisions | Payment system directions |
| **FEMA, 1999** | Relevant provisions | Forex directions |
| **DICGC Act, 1961** | Relevant provisions | Deposit insurance directions |

> **Exam trap:** Section 35A of the **BR Act** is the general power to issue directions to banks. Section 45JA of the **RBI Act** is the corresponding power for NBFCs.

---

## 5. How to read a circular

```mermaid
flowchart TD
    A["Open the circular"] --> B["Check addressee: who is bound?"]
    B --> C["Check date and reference number"]
    C --> D["Check effective date"]
    D --> E["Check what it amends or supersedes"]
    E --> F["Read the parent Master Direction"]
    F --> G["Identify the compliance action"]
    G --> H["Assign owner and deadline"]
    H --> I["Update policy, systems, and training"]
    I --> J["Report and audit"]
```

### The checklist

1. **Addressee** — all banks, NBFCs, UCBs, payment operators, or a subset.
2. **Reference number** — e.g., `RBI/2025-26/123`; the year indicates the policy year.
3. **Date** — issue date, not necessarily the effective date.
4. **Effective date** — immediate, next month, next quarter, or a specified date.
5. **Supersession** — does it withdraw an earlier circular or Master Circular?
6. **Applicability** — entity type, size, sector, geography.
7. **Compliance action** — board approval, policy change, system change, reporting, customer communication.
8. **Penalty risk** — non-compliance can attract penalties, directions, or licence action.
9. **Documentation** — keep the circular, board note, and implementation evidence.
10. **Review** — check for amendments and withdrawals.

### Reading a reference number

A typical central reference looks like:

```
RBI/2025-26/123
```

- `RBI` — issuer.
- `2025-26` — policy year.
- `123` — serial number.

Departmental references add codes for the department, subject, and year, e.g.:

```
DoS.CO.RSK.OM.No.123/21.01.001/2025-26
```

You do not need to decode every code for exams; know that the **year and department** matter.

---

## 6. Publication calendar

| Publication | Frequency | What it covers |
|---|---|---|
| **Monetary Policy Statement** | **Bi-monthly** (6/year) | MPC resolution, repo rate, stance, projections |
| **MPC minutes** | **14th day after meeting** | Each member's vote and statement |
| **Monetary Policy Report** | **Half-yearly** | Inflation and growth outlook, policy analysis |
| **Annual Report** | **Annual** | RBI's operations, accounts, regulatory developments |
| **Financial Stability Report** | **Half-yearly** (June and December) | Systemic risks, stress tests, financial stability |
| **Trend and Progress of Banking in India** | **Annual** (December) | Banking-sector performance and regulation |
| **Report on Currency and Finance** | **Annual** | Thematic monetary/economic analysis |
| **RBI Bulletin** | **Monthly** | Articles, data, speeches, policy notes |
| **Weekly Statistical Supplement** | **Weekly** | Key monetary and banking statistics |
| **Handbook of Statistics on Indian Economy** | **Annual** | Long time series |
| **Consumer Confidence Survey** | **Bi-monthly** | Household perceptions and expectations |
| **Inflation Expectations Survey** | **Bi-monthly** | Household inflation expectations |
| **OBICUS** | **Quarterly** | Order books, inventories, capacity utilisation |
| **Basic Statistical Return (BSR)** | **Quarterly/annual** | Deposits and credit data |
| **Financial Inclusion Index** | **Annual** | Access, usage, and quality of financial inclusion |

> **Exam tip:** if the question asks "how often does RBI issue circulars?", answer **as and when required**, not monthly. If it asks "how often is the monetary policy statement issued?", answer **bi-monthly**.

---

## 7. Major Master Directions you should know

| Master Direction | Subject |
|---|---|
| **KYC** | Customer identification, due diligence, beneficial ownership |
| **Priority Sector Lending** | Targets, categories, reporting |
| **Interest Rate on Deposits** | Deposit products, premature withdrawal, penalties |
| **Basel III Capital Regulations** | Capital adequacy, risk weights, buffers |
| **Liquidity Risk Management** | LCR, NSFR, liquidity buffers |
| **NBFC Scale-Based Regulation** | Four layers: Base, Middle, Upper, Top |
| **Risk Management and Inter-Bank Dealings** | Forex and interbank market |
| **Digital Lending** | LSPs, disbursement, recovery, data privacy |
| **Foreign Investment in India** | FDI, FPI, NRI investments |
| **External Commercial Borrowings** | ECB framework |
| **Liberalised Remittance Scheme** | Resident remittances |
| **Credit Information Reporting** | Credit bureaus and reporting |
| **Regulatory Sandbox** | Fintech experimentation |
| **Payment Systems** | Authorization, operations, security |

> The list is illustrative, not exhaustive. Always search the RBI Master Directions page for the current version.

---

## 8. Circulars vs publications: the difference

| Feature | Circular / direction | Publication |
|---|---|---|
| Purpose | Regulate and instruct | Inform, analyse, disclose |
| Binding? | **Yes**, on addressees | **No** |
| Frequency | Event-driven | Calendar-based |
| Example | Master Direction on KYC | Financial Stability Report |
| Consequence of ignoring | Penalty/direction | Reputational/analytical only |

```mermaid
flowchart LR
    RBI["RBI"] --> REG["Regulatory stream"]
    RBI --> PUB["Publication stream"]
    REG --> C["Circulars, Master Directions, amendments"]
    PUB --> R["Reports, surveys, bulletins, minutes"]
    C --> COMP["Compliance by regulated entities"]
    R --> INFO["Information for markets and public"]
```

---

## 9. Exam pointers

1. RBI circulars are **event-driven**, not monthly or quarterly.
2. **Master Directions** started in **January 2016**; they consolidate instructions.
3. **Master Circulars** were annual consolidations; being phased out.
4. A **draft guideline** is not binding until finalized.
5. **MPC minutes** are published on the **14th day**.
6. The **Monetary Policy Statement** is **bi-monthly**.
7. The **Financial Stability Report** is **half-yearly**.
8. The **RBI Bulletin** is **monthly**; the **WSS** is **weekly**.
9. **Section 35A BR Act** = directions to banks; **Section 45JA RBI Act** = directions to NBFCs.
10. Always check the **addressee**, **effective date**, and **supersession** before applying a circular.

---

## 10. One-page revision

```mermaid
flowchart TD
    A["Circulars"] --> B["Event-driven"]
    A --> C["Master Directions since 2016"]
    A --> D["Master Circulars annual, being phased out"]
    A --> E["Draft, final, amend, withdraw"]
    F["Publications"] --> G["MPC bi-monthly"]
    F --> H["Minutes 14th day"]
    F --> I["FSR half-yearly"]
    F --> J["Bulletin monthly, WSS weekly"]
```

**Memory line:** *“Circulars by need; publications by calendar.”*
