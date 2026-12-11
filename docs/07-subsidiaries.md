# 07 — Subsidiaries and Associated Institutions

> **Why this matters:** exams ask "Which of the following is a subsidiary of RBI?" and "What does DICGC do?" The list is short but easy to confuse with institutions RBI helped create but does not own.

---

## 1. The five wholly owned subsidiaries

RBI's official "About Us" page lists **five fully owned subsidiaries**:

| Subsidiary | Full name | Core function |
|---|---|---|
| **DICGC** | Deposit Insurance and Credit Guarantee Corporation | Deposit insurance |
| **BRBNMPL** | Bharatiya Reserve Bank Note Mudran Private Limited | Banknote printing |
| **ReBIT** | Reserve Bank Information Technology Private Limited | IT and cybersecurity |
| **IFTAS** | Indian Financial Technology and Allied Services | IT infrastructure and services |
| **RBIH** | Reserve Bank Innovation Hub | Innovation and financial inclusion |

```mermaid
flowchart TD
    RBI["Reserve Bank of India"]

    RBI --> DICGC["DICGC<br/>Deposit insurance up to Rs 5 lakh"]
    RBI --> BRBNMPL["BRBNMPL<br/>Banknote printing"]
    RBI --> REBIT["ReBIT<br/>IT and cybersecurity"]
    RBI --> IFTAS["IFTAS<br/>IT infrastructure and services"]
    RBI --> RBIH["RBIH<br/>Innovation hub"]

    DICGC --> D1["Protects depositors of failed banks"]
    BRBNMPL --> B1["Presses at Mysuru and Salboni"]
    REBIT --> R1["Supports RBI's IT systems"]
    IFTAS --> I1["Runs shared financial-sector IT services"]
    RBIH --> H1["Fintech and inclusion experiments"]
```

---

## 2. DICGC

### What it is

The **Deposit Insurance and Credit Guarantee Corporation (DICGC)** is a wholly owned subsidiary of RBI, established under the **DICGC Act, 1961**. It is the institution that insures bank deposits in India.

- Deposit insurance began in India in **1962**.
- DICGC was formed in **1978** by amalgamating the Deposit Insurance Corporation and the Credit Guarantee Corporation.
- It is headquartered in **Mumbai**.

### What it covers

- **₹5 lakh per depositor per bank**, for both **principal and interest**.
- The cover applies to deposits held in the **same capacity and same right** across all branches of the bank.
- It covers commercial banks, regional rural banks, co-operative banks, small finance banks, and other insured banks.
- It does **not** cover deposits of foreign governments, deposits outside India, or certain exempted deposits.

### How it works

```mermaid
flowchart LR
    BANKS["Insured banks"] -->|"premium"| DICGC["DICGC"]
    DICGC -->|"insurance cover"| DEPOSITORS["Depositors up to Rs 5 lakh"]
    BANKFAIL["Bank failure / liquidation"] --> CLAIM["DICGC pays insured depositors"]
    CLAIM --> DEPOSITORS
```

- Banks pay a **premium** to DICGC. Historically the flat rate was **12 paise per ₹100 per annum**; DICGC introduced a **risk-based premium framework in 2026**, so check the current DICGC directions for the applicable rate.
- If a bank fails, DICGC pays the insured amount to depositors, subject to the statutory process.
- DICGC's cover is **per depositor per bank**, not per branch.
- Joint accounts, trusts, and different capacities are treated separately under the rules.

> **Exam trap:** DICGC insures **deposits**, not loans, mutual funds, insurance policies, or bank shares. The limit is **₹5 lakh per depositor per bank**, not per account.

---

## 3. BRBNMPL

### What it is

**Bharatiya Reserve Bank Note Mudran Private Limited (BRBNMPL)** is a wholly owned subsidiary of RBI, incorporated in **1995**, that prints banknotes.

### Presses

| Press | Location |
|---|---|
| **Mysuru** | Karnataka |
| **Salboni** | West Bengal |

- BRBNMPL supplies banknotes to RBI.
- It works alongside **SPMCIL** (Security Printing and Minting Corporation of India Limited), a Government of India company with presses at **Nashik** and **Dewas**.
- Coins are minted by the Government, not by BRBNMPL.

> **Exam trap:** BRBNMPL prints **notes**, not coins. Coins are minted by the Government of India.

---

## 4. ReBIT

### What it is

**Reserve Bank Information Technology Private Limited (ReBIT)** is a wholly owned subsidiary of RBI, incorporated in **2016**.

### What it does

- Provides **IT services, cybersecurity, and technology risk management** to RBI.
- Supports RBI's digital infrastructure, applications, and security operations.
- Helps RBI adopt secure, resilient technology.

> **Exam trap:** ReBIT is not a payment system operator. It is RBI's IT and cybersecurity arm.

---

## 5. IFTAS

### What it is

**Indian Financial Technology and Allied Services (IFTAS)** is a wholly owned subsidiary of RBI.

### What it does

- Designs, deploys, and maintains **IT infrastructure and allied services** for RBI and the financial sector.
- Supports shared infrastructure used by banks and financial institutions.
- Helps improve the reliability, security, and efficiency of financial-sector technology.

> **Exam trap:** IFTAS is not the same as NPCI. IFTAS provides IT infrastructure/services; NPCI operates retail payment systems such as UPI.

---

## 6. RBIH

### What it is

The **Reserve Bank Innovation Hub (RBIH)** is a wholly owned subsidiary of RBI, set up as a **Section 8 company** to promote innovation in financial services.

### What it does

- Supports **fintech innovation** and **financial inclusion**.
- Runs experiments, pilots, and collaborations with startups, banks, and academia.
- Focuses on accessible, affordable, and secure financial products.
- Based in **Bengaluru**.

> **Exam trap:** RBIH is an innovation hub, not a regulator. It does not license fintechs.

---

## 7. Funded and associated institutions

These are **not subsidiaries**, but RBI funds or associates with them:

| Institution | Relationship |
|---|---|
| **CAFRAL** | Centre for Advanced Financial Research and Learning; fully funded by RBI. |
| **IGIDR** | Indira Gandhi Institute of Development Research; fully funded by RBI. |
| **IDRBT** | Institute for Development and Research in Banking Technology; autonomous, associated with RBI. |
| **IIBM** | Indian Institute of Bank Management; RBI is a sponsor along with other banks/FIs. |
| **NIBM** | National Institute of Bank Management; RBI is an ordinary member. |

### Training establishments

| Establishment | Purpose |
|---|---|
| **College of Agricultural Banking (CAB), Pune** | Rural and agricultural finance training. |
| **Reserve Bank Staff College (RBSC), Chennai** | RBI staff training. |
| **College of Supervisors (CoS)** | Supervision and regulation training. |

---

## 8. What is *not* an RBI subsidiary?

This is a favourite exam trap. The following are **separate institutions**, even though RBI helped create them or regulates them:

| Institution | Status |
|---|---|
| **NABARD** | National Bank for Agriculture and Rural Development; separate institution, not an RBI subsidiary. |
| **NHB** | National Housing Bank; separate institution, not an RBI subsidiary. |
| **SIDBI** | Small Industries Development Bank of India; separate institution. |
| **NPCI** | National Payments Corporation of India; industry umbrella organisation, not an RBI subsidiary. |
| **SEBI** | Securities and Exchange Board of India; separate regulator. |
| **IRDAI** | Insurance Regulatory and Development Authority of India; separate regulator. |
| **PFRDA** | Pension Fund Regulatory and Development Authority; separate regulator. |

> **Memory:** RBI's **five** subsidiaries are **DICGC, BRBNMPL, ReBIT, IFTAS, RBIH**. If an institution is not on this list, it is not a wholly owned RBI subsidiary.

---

## 9. Why subsidiaries?

```mermaid
flowchart LR
    RBI["RBI"] --> CORE["Core policy and regulation"]
    RBI --> SUBS["Specialised subsidiaries"]
    SUBS --> INS["Deposit insurance: DICGC"]
    SUBS --> PRINT["Currency printing: BRBNMPL"]
    SUBS --> TECH["Technology: ReBIT, IFTAS"]
    SUBS --> INNOV["Innovation: RBIH"]
    CORE --> FOCUS["Focus on mandate"]
    INS --> TRUST["Depositor confidence"]
    PRINT --> CURRENCY["Currency supply"]
    TECH --> SECURITY["Resilient infrastructure"]
    INNOV --> INCLUSION["Financial inclusion"]
```

- Subsidiaries let RBI deliver **specialised functions** without diluting its regulatory focus.
- They are **wholly owned**, so RBI retains control.
- They are **not regulators**; they provide services or execute specific mandates.

---

## 10. Exam pointers

1. RBI has **five wholly owned subsidiaries**: DICGC, BRBNMPL, ReBIT, IFTAS, RBIH.
2. **DICGC** insures deposits up to **₹5 lakh** per depositor per bank.
3. **BRBNMPL** prints notes at **Mysuru** and **Salboni**.
4. **ReBIT** handles RBI's **IT and cybersecurity**.
5. **IFTAS** provides **IT infrastructure and services**.
6. **RBIH** is an **innovation hub** based in **Bengaluru**.
7. **NABARD, NHB, SIDBI, NPCI** are **not** RBI subsidiaries.
8. **CAFRAL** and **IGIDR** are fully funded by RBI but are not subsidiaries.
9. **IDRBT** is autonomous and associated with RBI.
10. **DICGC** is not a regulator; it is a deposit insurer.

---

## 11. One-page revision

```mermaid
flowchart TD
    A["RBI subsidiaries"] --> B["DICGC"]
    A --> C["BRBNMPL"]
    A --> D["ReBIT"]
    A --> E["IFTAS"]
    A --> F["RBIH"]
    B --> B1["Deposit insurance Rs 5 lakh"]
    C --> C1["Notes: Mysuru, Salboni"]
    D --> D1["IT and cybersecurity"]
    E --> E1["IT infrastructure"]
    F --> F1["Innovation, Bengaluru"]
```

**Memory line:** *“D-B-R-I-R: DICGC, BRBNMPL, ReBIT, IFTAS, RBIH.”*
