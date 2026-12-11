# 08 — Regulatory Ecosystem

> **Why this matters:** RBI is not the only regulator in India, but it is the regulator of the financial system's core. Exams ask which entity regulates what, what PSL targets are, what Basel III requires, and how NPAs are classified.

---

## 1. The regulatory map

```mermaid
flowchart TD
    RBI["RBI"] --> BANKS["Commercial banks<br/>public, private, foreign, RRBs, SFBs, payment banks"]
    RBI --> COOP["Co-operative banks<br/>UCBs, StCBs, DCCBs"]
    RBI --> NBFC["NBFCs and HFCs"]
    RBI --> PAY["Payment system operators"]
    RBI --> FX["Authorised persons and forex market"]
    RBI --> CIC["Credit information companies"]
    RBI --> PD["Primary dealers"]

    SEBI["SEBI"] --> SEC["Securities market<br/>stocks, mutual funds, brokers"]
    IRDAI["IRDAI"] --> INS["Insurance"]
    PFRDA["PFRDA"] --> PEN["Pensions"]
    CCI["CCI"] --> COMP["Competition"]
    MCA["MCA"] --> CORP["Companies"]
```

| Entity | Regulator |
|---|---|
| Commercial banks | **RBI** |
| Co-operative banks | **RBI** (with Registrar for incorporation/management) |
| RRBs | **RBI** (NABARD supervises) |
| NBFCs, HFCs | **RBI** |
| Payment systems | **RBI** (PSS Act) |
| Forex market | **RBI** (FEMA) |
| Credit information companies | **RBI** |
| Primary dealers | **RBI** |
| Securities market | **SEBI** |
| Insurance | **IRDAI** |
| Pensions | **PFRDA** |
| Competition | **CCI** |
| Companies | **MCA** |

> **Exam trap:** RBI regulates **banking, NBFCs, payments, and forex**. It does **not** regulate the stock market, insurance, or pensions.

---

## 2. Types of banks

| Type | Key features | Regulator |
|---|---|---|
| **Public sector banks** | Majority Government-owned | RBI |
| **Private sector banks** | Privately owned; licensed by RBI | RBI |
| **Foreign banks** | Branches/subsidiaries in India | RBI |
| **Regional Rural Banks (RRBs)** | Rural focus; Centre, State, sponsor bank ownership | RBI; NABARD supervises |
| **Small Finance Banks (SFBs)** | Financial inclusion; high PSL | RBI |
| **Payment Banks** | Deposits and payments; no lending | RBI |
| **Co-operative banks** | Member-owned; UCBs, StCBs, DCCBs | RBI + Registrar |
| **Local Area Banks** | Restricted geography | RBI |
| **Scheduled banks** | Included in the Second Schedule of the RBI Act | RBI |

### Scheduled vs non-scheduled banks

- A **scheduled bank** is included in the **Second Schedule of the RBI Act, 1934**.
- It must satisfy conditions on paid-up capital, reserves, and operations.
- Scheduled banks enjoy access to RBI facilities, clearing, and lender-of-last-resort support.
- A **non-scheduled bank** is licensed but not in the Second Schedule; it has fewer RBI facilities.

> **Exam trap:** "Scheduled" does not mean "Government-owned." Private and foreign banks can be scheduled.

---

## 3. Priority Sector Lending (PSL)

### What is PSL?

RBI requires banks to lend a minimum share of credit to **priority sectors** that may not get adequate credit from the market:

- agriculture;
- micro, small, and medium enterprises (MSMEs);
- export credit;
- education;
- housing;
- social infrastructure;
- renewable energy;
- other specified sectors.

### Targets for scheduled commercial banks

| Category | Target |
|---|---:|
| **Total priority sector** | **40% of ANBC/CEOBSE** |
| **Agriculture** | **18%** |
| **Weaker sections** | **12%** |
| **Micro enterprises** | **7.5%** |

- **ANBC** = Adjusted Net Bank Credit.
- **CEOBSE** = Credit Equivalent of Off-Balance Sheet Exposures.
- The target is computed on the higher of ANBC or CEOBSE, as per RBI's directions.
- **RRBs, SFBs, and UCBs** have a higher overall target of **75%**, subject to RBI's latest PSL directions.
- Foreign banks have separate branch-based norms.

```mermaid
flowchart TD
    PSL["Priority sector lending"] --> TOTAL["40 per cent of ANBC/CEOBSE"]
    TOTAL --> AGRI["Agriculture 18 per cent"]
    TOTAL --> WEAK["Weaker sections 12 per cent"]
    TOTAL --> MICRO["Micro enterprises 7.5 per cent"]
    TOTAL --> OTHER["Other priority sectors"]
    PSL --> HIGH["RRBs, SFBs, UCBs: 75 per cent overall"]
```

### Why PSL?

- Directed credit to sectors with market failures.
- Financial inclusion and rural development.
- Support for small businesses and exports.
- Banks that miss targets may need to park funds in **RIDF** or other funds.

> **Exam trap:** PSL is a **regulatory mandate**, not a monetary policy instrument. It is a credit-allocation tool.

---

## 4. Basel III and capital adequacy

### The basics

Basel III is the global regulatory framework for bank capital, liquidity, and leverage, set by the Basel Committee on Banking Supervision. RBI implements it for Indian banks.

| Requirement | India |
|---|---:|
| **Minimum CET1 ratio** | **5.5%** of RWAs |
| **Minimum Tier 1 ratio** | **7.0%** |
| **Minimum total CRAR** | **9.0%** |
| **Capital Conservation Buffer (CCB)** | **2.5%** (CET1) |
| **Liquidity Coverage Ratio (LCR)** | ≥ **100%** |
| **Net Stable Funding Ratio (NSFR)** | ≥ **100%** |

- **CRAR** = Capital to Risk-Weighted Assets Ratio.
- **CET1** = Common Equity Tier 1.
- **D-SIBs** (Domestic Systemically Important Banks) carry an additional capital surcharge.
- RBI publishes the **D-SIB list** annually.

### Why capital matters

- Absorbs losses without taxpayer bailouts.
- Protects depositors.
- Supports confidence in the banking system.
- Constrains excessive leverage and risk-taking.

```mermaid
flowchart LR
    CAP["Capital"] --> LOSS["Absorb losses"]
    LOSS --> DEP["Protect depositors"]
    DEP --> TRUST["Public confidence"]
    LIQ["Liquidity"] --> RUN["Prevent runs"]
    RUN --> TRUST
```

---

## 5. Asset quality and NPAs

### NPA definition

A loan is a **Non-Performing Asset (NPA)** if interest or principal is overdue for **more than 90 days**.

### Classification

| Category | Meaning |
|---|---|
| **SMA-0** | Overdue 1–30 days |
| **SMA-1** | Overdue 31–60 days |
| **SMA-2** | Overdue 61–90 days |
| **Substandard** | NPA for up to 12 months |
| **Doubtful** | NPA for more than 12 months |
| **Loss** | Identified as uncollectible; little security |

### Why NPAs matter

- They reduce bank profitability and capital.
- They constrain credit growth.
- They can trigger **PCA**.
- They require provisioning and recovery action.

### Recovery tools

- **SARFAESI Act, 2002** — enforce security without court intervention.
- **Debt Recovery Tribunals (DRTs)**.
- **Insolvency and Bankruptcy Code (IBC), 2016**.
- **Asset Reconstruction Companies (ARCs)**.
- **One-time settlements / restructuring**.
- **Bad bank / NARCL** (National Asset Reconstruction Company).

> **Exam trap:** 90 days is the NPA threshold. SMA-2 is 61–90 days, so it is not yet an NPA.

---

## 6. Prompt Corrective Action (PCA)

### What is PCA?

PCA is RBI's early-intervention framework for banks with weak financial indicators. It imposes restrictions before the bank reaches crisis.

### Triggers

- Low **CRAR**.
- High **net NPA**.
- Weak **leverage**.
- Other supervisory concerns.

### Restrictions

- Dividend restrictions.
- Branch expansion restrictions.
- Management compensation caps.
- Capital-raising requirements.
- Restrictions on riskier lending.
- Resolution plan.

```mermaid
flowchart LR
    WEAK["Weak capital / high NPA"] --> PCA["PCA framework"]
    PCA --> RESTR["Restrictions: dividends, branches, pay"]
    RESTR --> PLAN["Capital and recovery plan"]
    PLAN --> IMPROVE["Restore health"]
    PLAN --> RESOLVE["Resolution / amalgamation"]
```

> **Exam trap:** PCA is a **supervisory** tool, not a monetary policy tool.

---

## 7. Foreign exchange and FEMA

### The framework

- **FEMA, 1999** replaced **FERA, 1973**.
- **Current account transactions** are fully convertible.
- **Capital account transactions** are partially convertible, subject to RBI/Government rules.
- RBI administers FEMA through **authorised persons** (AD banks).

### Key rules

| Item | Rule |
|---|---|
| **Liberalised Remittance Scheme (LRS)** | Up to **USD 250,000** per resident per financial year for permitted purposes |
| **FDI** | Subject to sectoral caps and rules |
| **FPI** | Portfolio investment in Indian securities |
| **ECB** | External commercial borrowings under RBI's framework |
| **NRI deposits** | FCNR(B), NRE, NRO accounts |
| **Forex reserves** | Foreign currency assets, gold, SDRs, reserve tranche position |

```mermaid
flowchart LR
    RESIDENT["Resident"] -->|"LRS USD 250,000"| FOREIGN["Foreign exchange"]
    FOREIGN -->|"current account"| TRADE["Trade and services"]
    FOREIGN -->|"capital account"| INVEST["FDI, FPI, ECB"]
    RBI["RBI"] -->|"FEMA rules"| RESIDENT
    RBI -->|"reserves"| FOREIGN
```

> **Exam trap:** FEMA is a **civil law** framework; FERA was criminal. FEMA does not prohibit all forex transactions; it regulates them.

---

## 8. Payment and settlement systems

### The legal framework

- **Payment and Settlement Systems Act, 2007**.
- RBI authorizes and regulates payment systems.
- RBI operates **RTGS** and **NEFT**.
- **NPCI** operates UPI, IMPS, AePS, BBPS, NACH, FASTag, etc.
- **CBDC** pilots: e₹-W (wholesale) and e₹-R (retail), 2022.

### Key systems

| System | What it does |
|---|---|
| **RTGS** | Real-time gross settlement for high-value payments |
| **NEFT** | 24x7 retail/business payments in batches |
| **IMPS** | Immediate mobile payment service |
| **UPI** | Instant interoperable retail payments |
| **AePS** | Aadhaar-enabled payment system |
| **BBPS** | Bharat Bill Payment System |
| **NACH** | National Automated Clearing House |
| **FASTag** | Electronic toll collection |
| **CBDC** | Digital rupee pilot |

> **Exam trap:** RBI regulates payment systems, but **NPCI operates UPI**. RBI does not run UPI.

---

## 9. Consumer protection and financial inclusion

### Consumer protection

- **Integrated Ombudsman Scheme, 2021** — one portal for complaints against banks, NBFCs, and payment system participants.
- **Complaint Management System (CMS)**.
- **Internal Ombudsman** for banks.
- **RBI Kehta Hai** — financial literacy.
- Fair practices, transparency, and grievance redress.

### Financial inclusion

- **Pradhan Mantri Jan Dhan Yojana (PMJDY)**.
- **Mudra** loans.
- **SHG-Bank linkage**.
- **Business Correspondents (BCs)**.
- **Priority Sector Lending**.
- **Financial Inclusion Index (FI-Index)**.
- **Digital payments** and **Account Aggregator**.

```mermaid
flowchart LR
    FI["Financial inclusion"] --> ACCESS["Access"]
    FI --> USAGE["Usage"]
    FI --> QUALITY["Quality"]
    ACCESS --> BANK["Bank account, BC, branch"]
    USAGE --> PAY["Payments, credit, savings"]
    QUALITY --> TRUST["Affordability, safety, grievance redress"]
```

---

## 10. Regulatory sandbox and fintech

- RBI's **Regulatory Sandbox** framework (2019) allows fintechs to test innovative products in a controlled environment.
- Themes have included payments, lending, wealth management, and financial inclusion.
- **Account Aggregator** framework enables consent-based financial data sharing.
- **Digital Lending** guidelines govern lending service providers and recovery practices.
- **RBIH** supports innovation and inclusion.

> **Exam trap:** a regulatory sandbox is not a licence. It is a time-bound testing arrangement with safeguards.

---

## 11. Compliance obligations

| Area | What banks must do |
|---|---|
| **Licensing** | Obtain RBI licence; meet fit-and-proper criteria |
| **Capital** | Maintain CRAR, CET1, Tier 1, CCB |
| **Liquidity** | Maintain CRR, SLR, LCR, NSFR |
| **Asset quality** | Classify NPAs; provision; recover |
| **KYC/AML** | Identify customers; report suspicious transactions |
| **PSL** | Meet targets and sub-targets |
| **Reporting** | Submit returns to RBI |
| **Consumer protection** | Fair practices; grievance redress |
| **Governance** | Board composition, risk management, audits |
| **Cybersecurity** | Protect systems and data |

### Consequences of non-compliance

- Penalties.
- Directions.
- Restrictions on business.
- PCA.
- Licence cancellation.
- Criminal action in serious cases.

---

## 12. Exam pointers

1. RBI regulates banks, NBFCs, UCBs, payment systems, forex, and credit information companies.
2. **SEBI** regulates securities; **IRDAI** insurance; **PFRDA** pensions.
3. **PSL target for SCBs: 40%**; agriculture **18%**; weaker sections **12%**; micro enterprises **7.5%**.
4. **RRBs, SFBs, UCBs: 75%** overall PSL target.
5. **Basel III CRAR: 9%**; CET1 **5.5%**; Tier 1 **7%**; CCB **2.5%**.
6. **NPA: 90 days** overdue.
7. **SMA-2: 61–90 days**; not yet NPA.
8. **PCA** is a supervisory early-intervention framework.
9. **FEMA, 1999** replaced FERA, 1973.
10. **LRS: USD 250,000** per resident per financial year.
11. **PSS Act, 2007** governs payment systems.
12. **RB-IOS, 2021** is the integrated ombudsman scheme.

---

## 13. One-page revision

```mermaid
flowchart TD
    RBI["RBI regulation"] --> B["Banks"]
    RBI --> N["NBFCs"]
    RBI --> P["Payments"]
    RBI --> F["Forex"]
    B --> CAP["Capital: CRAR 9 per cent"]
    B --> PSL["PSL: 40 per cent"]
    B --> NPA["NPA: 90 days"]
    B --> PCA["PCA"]
    N --> SBR["Scale-based regulation"]
    P --> PSS["PSS Act 2007"]
    F --> FEMA["FEMA 1999, LRS USD 250,000"]
```

**Memory line:** *“40–18–12–7.5; 9–5.5–7–2.5; 90 days.”*
