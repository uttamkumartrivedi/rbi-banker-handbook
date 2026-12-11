# 03 — Functions, Objectives, and Role

> **Why this matters:** "What are the functions of RBI?" is a guaranteed interview question. The trick is to separate **functions** (what it does), **objectives** (why it does it), and **role** (what it is in the system).

---

## 1. The one-line answer

RBI is India's **central bank**: it issues currency, runs monetary policy, regulates and supervises the financial system, manages foreign exchange, operates payment systems, acts as banker to the Government and to banks, and serves as lender of last resort.

---

## 2. The seven statutory functions

The RBI's own "About Us" page lists seven main functions. Learn these first; then add the related functions.

```mermaid
flowchart TD
    RBI["Reserve Bank of India"]

    RBI --> F1["1. Monetary authority"]
    RBI --> F2["2. Regulator and supervisor of the financial system"]
    RBI --> F3["3. Manager of foreign exchange"]
    RBI --> F4["4. Issuer of currency"]
    RBI --> F5["5. Developmental role"]
    RBI --> F6["6. Regulator and supervisor of payment and settlement systems"]
    RBI --> F7["7. Related functions"]

    F1 --> F1a["Formulate, implement, monitor monetary policy"]
    F2 --> F2a["Prescribe operating parameters; protect depositors; public confidence"]
    F3 --> F3a["Administer FEMA, 1999; orderly forex market"]
    F4 --> F4a["Issue notes; circulate coins; clean note policy"]
    F5 --> F5a["Promote financial inclusion and national objectives"]
    F6 --> F6a["Safe and efficient payment systems"]
    F7 --> F7a["Banker to Government"]
    F7 --> F7b["Banker to banks"]
    F7 --> F7c["Lender of last resort"]
```

### 1. Monetary authority

- Formulates and implements monetary policy.
- Sets the policy repo rate through the MPC.
- Manages liquidity through SDF, MSF, OMO, variable rate operations, and CRR.
- Objective: **price stability while keeping growth in mind**.

### 2. Regulator and supervisor of the financial system

- Prescribes prudential norms: capital, liquidity, asset classification, exposure, governance.
- Licenses banks, NBFCs, co-operative banks, payment banks, small finance banks.
- Supervises through inspections, off-site monitoring, CAMELS, risk-based supervision, and PCA.
- Objective: **public confidence, depositor protection, cost-effective banking services**.

### 3. Manager of foreign exchange

- Administers **FEMA, 1999**.
- Manages India's **foreign exchange reserves**.
- Facilitates external trade and payments.
- Promotes orderly development of the forex market.
- Objective: **external sector stability**, not a fixed exchange rate.

### 4. Issuer of currency

- Issues notes (except the ₹1 note).
- Puts coins minted by the Government into circulation.
- Maintains currency chests; exchanges soiled notes; destroys unfit notes.
- Objective: **adequate supply of good-quality currency**.

### 5. Developmental role

- Priority sector lending.
- Financial inclusion: Jan Dhan, Mudra, SHG-bank linkage, business correspondents.
- Development of financial markets and institutions.
- Payments infrastructure: UPI, RTGS, NEFT, CBDC.
- Objective: **support national objectives** without compromising stability.

### 6. Regulator and supervisor of payment and settlement systems

- Under the **PSS Act, 2007**.
- Authorizes and regulates payment systems and operators.
- Oversees RTGS, NEFT, UPI, IMPS, card networks, prepaid instruments, and CBDC.
- Objective: **safe, efficient, and interoperable payments**.

### 7. Related functions

- **Banker to the Government** — Central and State Governments.
- **Banker to banks** — maintains accounts of scheduled banks.
- **Lender of last resort** — emergency liquidity to solvent but illiquid banks.

---

## 3. Objectives: why RBI exists

### The Preamble

> "to regulate the issue of Bank notes and keeping of reserves with a view to securing monetary stability in India and generally to operate the currency and credit system of the country to its advantage; to have a modern monetary policy framework to meet the challenge of an increasingly complex economy, to maintain price stability while keeping in mind the objective of growth."

### The objective hierarchy

```mermaid
flowchart TD
    P["Primary objective<br/>price stability"] --> S["Secondary objective<br/>growth"]
    P --> M["Monetary stability"]
    P --> F["Financial stability"]
    S --> E["Employment and output"]
    F --> D["Depositor protection"]
    F --> C["Confidence in the system"]
    M --> X["External stability"]
    C --> P2["Efficient payments"]
    D --> P2
```

| Objective | What it means | Main tools |
|---|---|---|
| **Price stability** | Keep CPI inflation near 4% (band 2%–6%) | Repo, SDF, MSF, liquidity, communication |
| **Growth** | Support sustainable output and employment | Price stability, credit flow, financial inclusion |
| **Monetary stability** | Stable value of the rupee; orderly money market | Policy rate, liquidity management, forex intervention |
| **Financial stability** | Resilient banks and markets; no systemic crisis | Capital, liquidity, supervision, PCA, stress tests |
| **Depositor protection** | Safeguard small depositors | DICGC, supervision, ombudsman |
| **Efficient payments** | Safe, fast, low-cost payment systems | PSS Act, authorization, oversight, CBDC |
| **Orderly forex market** | Facilitate trade and capital flows without disorderly volatility | FEMA, reserves, intervention, swaps |
| **Financial inclusion** | Access to formal finance | PSL, BCs, Jan Dhan, Mudra, digital payments |

> **Exam trap:** the RBI's primary objective is **price stability**, but the Act says "while keeping in mind the objective of growth." Do not say RBI only targets inflation; the framework is **flexible** inflation targeting.

---

## 4. Role of RBI in India

### 4.1 Monetary authority

- Sets the cost of money.
- Manages liquidity and credit conditions.
- Anchors inflation expectations.
- Coordinates with the Government's fiscal policy.

### 4.2 Regulator and supervisor

- Licenses and regulates banks, NBFCs, UCBs, payment banks, small finance banks.
- Supervises solvency, liquidity, governance, and conduct.
- Takes corrective action: directions, penalties, PCA, amalgamation, licence cancellation.
- Runs deposit insurance through DICGC.

### 4.3 Currency authority

- Monopoly over note issue (except ₹1 note).
- Manages currency demand, distribution, and quality.
- Fights counterfeiting with security features and public awareness.

### 4.4 Banker to the Government

- Maintains Government accounts.
- Receives and pays on behalf of the Government.
- Issues and manages Government securities (G-secs, T-bills, SDLs).
- Provides **Ways and Means Advances (WMA)** and overdraft facilities.
- Advises on borrowing and debt management.

```mermaid
flowchart LR
    GOI["Central and State Governments"] -->|"accounts, receipts, payments"| RBI["RBI"]
    RBI -->|"WMA, overdraft"| GOI
    RBI -->|"issues G-secs, T-bills, SDLs"| MKT["Government securities market"]
    MKT -->|"subscription"| INVEST["Banks, institutions, retail"]
```

### 4.5 Banker to banks

- Maintains accounts of scheduled banks.
- Settles interbank transactions.
- Provides liquidity through LAF, MSF, SDF.
- Acts as **lender of last resort** in a liquidity crisis.
- Does **not** accept deposits from the public.

### 4.6 Lender of last resort

- Provides emergency liquidity to **solvent but illiquid** banks.
- Lends against eligible collateral, at a penalty rate.
- Helps prevent bank runs and contagion.
- Does not bail out insolvent banks; resolution and deposit insurance handle failure.

### 4.7 Manager of foreign exchange

- Administers FEMA.
- Manages forex reserves: foreign currency assets, gold, SDRs, reserve tranche position.
- Intervenes to curb disorderly volatility (not to target a level).
- Facilitates trade, FDI, FPI, ECB, NRI deposits, and remittances.

### 4.8 Payment systems regulator

- Authorizes payment systems under the PSS Act.
- Oversees RTGS, NEFT, UPI, IMPS, cards, prepaid instruments, and CBDC.
- Sets security, interoperability, and customer-protection standards.
- Promotes digital payments and financial inclusion.

### 4.9 Developmental role

- Priority sector lending targets.
- Financial inclusion and literacy.
- Support for MSMEs, agriculture, infrastructure, and affordable housing.
- Development of money, bond, and forex markets.
- Institution-building: NABARD, NHB, SIDBI, NPCI, IDRBT (RBI played a role in their creation, even if they are not subsidiaries today).

### 4.10 Consumer protection

- Integrated Ombudsman Scheme, 2021.
- Complaint Management System (CMS).
- Internal Ombudsman for banks.
- Financial literacy: **RBI Kehta Hai**.
- Fair practices, transparency, and grievance redress.

### 4.11 Research and statistics

- RBI Bulletin, Annual Report, FSR, Report on Currency and Finance.
- Surveys: inflation expectations, consumer confidence, OBICUS.
- Data: DBIE, BSR, WSS.
- Supports evidence-based policy.

### 4.12 International representation

- IMF, World Bank, BIS, G20, BRICS, SAARC.
- Manages India's quota/constituency issues with the Government.
- Shares supervisory and regulatory best practices.

---

## 5. What RBI does *not* do

| Area | Regulator |
|---|---|
| Securities market, mutual funds, stock exchanges | **SEBI** |
| Insurance | **IRDAI** |
| Pensions | **PFRDA** |
| Competition | **CCI** |
| Companies and corporate law | **MCA** |
| Fiscal policy, taxation, government spending | **Government of India** |
| Deposit insurance | **DICGC** (RBI subsidiary) |
| Payment systems operation | **NPCI and banks** (RBI regulates) |

> RBI regulates **money, banking, payments, and forex**. It does not run the stock market, insurance, or pensions.

---

## 6. Functions vs objectives vs role: the exam table

| Question | Answer in one line |
|---|---|
| What are RBI's functions? | Monetary authority; regulator/supervisor; forex manager; currency issuer; developmental role; payments regulator; banker to Government and banks. |
| What are RBI's objectives? | Price stability with growth; monetary and financial stability; depositor protection; efficient payments; orderly forex market; inclusion. |
| What is RBI's role? | Central bank, lender of last resort, banker's bank, Government's banker, currency authority, macroprudential regulator. |
| What is RBI's primary objective? | **Price stability** (CPI 4% ± 2%), keeping growth in mind. |
| What is RBI's most important tool? | **Policy repo rate**, supported by liquidity and reserve ratios. |

---

## 7. The "banker's bank" explained

```mermaid
flowchart TD
    PUB["Public"] -->|"deposits"| BANKS["Commercial banks"]
    BANKS -->|"CRR cash"| RBI["RBI"]
    BANKS -->|"SLR securities"| GSEC["Government securities"]
    RBI -->|"liquidity: repo, MSF, SDF"| BANKS
    RBI -->|"settlement accounts"| BANKS
    BANKS -->|"loans"| PUB
    RBI -->|"currency"| PUB
    RBI -->|"banker, debt manager"| GOV["Government"]
```

- Banks hold **CRR** balances with RBI.
- Banks settle interbank obligations through RBI accounts.
- Banks borrow from RBI under **LAF/MSF** and park funds under **SDF**.
- RBI is the **lender of last resort**.
- The public does **not** hold accounts with RBI (except specified schemes/retail direct for G-secs).

---

## 8. Exam pointers

1. RBI has **seven main functions**; banker to Government and banker to banks are "related functions."
2. **Price stability** is the primary objective; growth is explicitly kept in mind.
3. RBI is the **lender of last resort**, but only for **solvent but illiquid** banks.
4. RBI is **banker to the Government**, not the Government's fiscal policy maker.
5. RBI **issues notes**, but the **₹1 note and coins** are Government-issued.
6. RBI regulates **payment systems**, but **NPCI operates UPI**.
7. RBI does **not** regulate SEBI, IRDAI, or PFRDA.
8. **DICGC** is the deposit-insurance subsidiary; it is not the regulator.
9. **Financial inclusion** is a developmental function, not a separate statutory objective.
10. **Section 7** directions are the extreme legal limit on RBI's autonomy.

---

## 9. One-page revision

```mermaid
flowchart LR
    RBI["RBI"] --> A["Monetary"]
    RBI --> B["Regulate"]
    RBI --> C["Currency"]
    RBI --> D["Forex"]
    RBI --> E["Payments"]
    RBI --> F["Develop"]
    RBI --> G["Banker"]
    A --> H["Price stability + growth"]
    B --> H
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

**Memory line:** *“Money, banks, currency, forex, payments, development, banker.”*
