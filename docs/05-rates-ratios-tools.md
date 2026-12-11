# 05 — Rates, Ratios, and Tools

> **Why this matters:** repo, CRR, SLR, SDF, MSF, and Bank Rate are the most examined numbers in banking. This chapter defines each, compares them, and shows how they connect.

---

## 1. The current rate card

**As on 11 December 2026** (RBI website):

| Instrument | Rate | Set by | Collateral | Role |
|---|---:|---|---|---|
| **Policy repo rate** | **6.00%** | MPC | Government securities/eligible collateral | Policy rate |
| **Standing Deposit Facility (SDF)** | **5.75%** | RBI | None | Floor |
| **Marginal Standing Facility (MSF)** | **6.25%** | RBI | Excess SLR | Ceiling |
| **Bank Rate** | **6.25%** | RBI | — | Penal/long-term; aligned to MSF |
| **Fixed reverse repo** | **3.35%** | RBI | Government securities | Legacy; not operative floor |
| **CRR** | **3.00%** of NDTL | RBI | Cash with RBI | Reserve requirement |
| **SLR** | **18.00%** of NDTL | RBI/statute | Cash, gold, approved securities | Reserve requirement |

### Other current rates

| Item | Rate |
|---|---:|
| Savings deposit rate | **2.50%** |
| Base rate | **8.40%–10.00%** |
| MCLR (overnight) | **7.85%–8.10%** |
| Term deposit rate (>1 year) | **6.00%–6.80%** |
| Call rate | **4.80%–5.95%** |
| USD/INR | **92.7148** (10 Dec 2026) |

> Rates move. Use this table for concepts and exam revision, not for a live quote.

---

## 2. The policy corridor

```mermaid
flowchart LR
    subgraph CORR["Liquidity corridor"]
        direction LR
        MSF["MSF 6.25 per cent<br/>Ceiling"] --> REPO["Repo 6.00 per cent<br/>Policy rate"] --> SDF["SDF 5.75 per cent<br/>Floor"]
    end

    BANK["Banks"] -->|"borrow overnight"| MSF
    BANK -->|"borrow at policy rate"| REPO
    BANK -->|"park surplus"| SDF
```

- **Floor:** SDF — the rate at which RBI absorbs surplus liquidity.
- **Policy rate:** repo — the rate at which RBI lends against collateral.
- **Ceiling:** MSF — the rate at which banks borrow against excess SLR.
- **Operating target:** WACR should trade near the repo rate when liquidity is neutral.

---

## 3. Repo rate

### Definition

The **repo rate** is the rate at which the **RBI lends money to banks** against eligible collateral (mainly Government securities) under the **Liquidity Adjustment Facility (LAF)**, with an agreement to repurchase the securities later.

- "Repo" = **repurchase agreement**.
- It is a **collateralised, short-term** lending rate.
- It is the **policy rate** that signals the stance of monetary policy.
- A repo **hike** makes borrowing costlier; a repo **cut** makes it cheaper.

### Current

**6.00%** — raised by 50 bps on **4 December 2026**; cumulative **+75 bps** in the current cycle (October +25 bps, December +50 bps).

### Why it matters

- Anchors overnight money-market rates.
- Influences T-bill and G-sec yields.
- Passes through to deposits and loans.
- Affects credit, demand, asset prices, and the rupee.

---

## 4. Reverse repo, SDF, and MSF

### Reverse repo

The **reverse repo rate** is the rate at which the **RBI borrows money from banks** against collateral. It absorbs liquidity.

- Fixed reverse repo rate: **3.35%**.
- It is a **legacy** standing facility rate.
- Since the **SDF** was introduced in **April 2022**, the SDF — not the fixed reverse repo — is the **operative floor** of the corridor.

### Standing Deposit Facility (SDF)

- Introduced on **8 April 2022**.
- Banks park **surplus liquidity** with RBI **without collateral**.
- Rate: **5.75%**.
- It is the **floor** of the corridor.
- It helps absorb liquidity when the system has a surplus.

### Marginal Standing Facility (MSF)

- Banks borrow **overnight** from RBI against **excess SLR** holdings.
- Rate: **6.25%**.
- It is the **ceiling** of the corridor.
- Limit: generally **2% of NDTL** (check current RBI instructions).
- It is a **safety valve** when interbank liquidity is tight.

### Comparison

| Feature | Reverse repo | SDF | MSF |
|---|---|---|---|
| Direction | RBI absorbs | RBI absorbs | RBI lends |
| Collateral | Government securities | **None** | Excess SLR |
| Corridor role | Legacy | **Floor** | **Ceiling** |
| Current rate | **3.35%** | **5.75%** | **6.25%** |
| Tenor | Short-term | Short-term | Overnight |

---

## 5. Bank Rate

### Definition

The **Bank Rate** is the rate at which the RBI is prepared to **lend long-term** or **discount bills of exchange** or other eligible commercial paper. It is also used as a **penal rate** for shortfalls and certain facilities.

- Current: **6.25%**.
- Aligned with the **MSF rate**.
- It is not the main policy rate; the repo is.
- Used in penal interest calculations, e.g., CRR/SLR shortfalls.

> **Exam trap:** Bank Rate and MSF are often equal (6.25%), but they are not the same instrument. MSF is an overnight collateralised facility; Bank Rate is a broader discount/penal rate.

---

## 6. CRR

### Definition

The **Cash Reserve Ratio (CRR)** is the percentage of a bank's **Net Demand and Time Liabilities (NDTL)** that it must maintain as **cash balances with the RBI**.

- Legal basis: **Section 42, RBI Act, 1934**.
- Current: **3.00%** of NDTL.
- **No interest** is paid on CRR balances.
- Maintained on a **fortnightly average** basis; the daily minimum is generally **90%** of the requirement (check the current notification).
- A CRR **cut** releases lendable funds; a CRR **hike** absorbs them.

### Why CRR exists

- Monetary control: changes lendable resources.
- Liquidity buffer: ensures banks can meet withdrawals.
- Safety: reduces the risk of a bank run.

### CRR and NDTL

**NDTL** = Net Demand and Time Liabilities. It includes deposits and other liabilities, net of interbank balances, as defined by RBI.

**Example:** NDTL = ₹100 crore; CRR = 3% → **₹3 crore** must be kept with RBI.

---

## 7. SLR

### Definition

The **Statutory Liquidity Ratio (SLR)** is the percentage of NDTL that a bank must maintain in **liquid assets** such as cash, gold, and approved securities (Government securities, State Development Loans, etc.).

- Legal basis: **Section 24, Banking Regulation Act, 1949**.
- Current: **18.00%** of NDTL.
- SLR assets **earn interest** (unlike CRR).
- A higher SLR reduces lendable resources and supports Government borrowing.
- A lower SLR releases funds for lending.

**Example:** NDTL = ₹100 crore; SLR = 18% → **₹18 crore** in approved liquid assets.

### CRR vs SLR

| Feature | CRR | SLR |
|---|---|---|
| Full form | Cash Reserve Ratio | Statutory Liquidity Ratio |
| Legal basis | Section 42, RBI Act | Section 24, BR Act |
| Held as | Cash with RBI | Cash, gold, approved securities |
| Interest | No | Yes |
| Current | 3.00% | 18.00% |
| Purpose | Liquidity/monetary control | Liquidity/solvency/government borrowing |
| Maintenance | Fortnightly average; daily minimum generally 90% | Approved liquid assets |

> **Memory trick:** **C**RR = **C**ash with RBI; **S**LR = **S**ecurities with banks.

---

## 8. LAF, OMO, and variable rate operations

### Liquidity Adjustment Facility (LAF)

- The RBI's framework for managing short-term liquidity.
- Includes **repo** and **reverse repo** windows.
- Now complemented by **SDF** and **MSF**.

### Open Market Operations (OMO)

- Outright **purchase or sale of Government securities** by RBI.
- **OMO purchase** injects durable liquidity.
- **OMO sale** absorbs durable liquidity.
- Used to manage liquidity and, at times, to support the G-sec market.

### Variable Rate Repo (VRR) and Variable Rate Reverse Repo (VRRR)

- Auction-based liquidity operations.
- **VRR** injects liquidity; **VRRR** absorbs liquidity.
- The rate is discovered in the auction, within the corridor.
- Used for frictional liquidity management.

### Standing facilities vs auctions vs open market

| Tool | Nature | Tenor | Purpose |
|---|---|---|---|
| Repo/SDF/MSF | Standing facilities | Overnight/short-term | Set corridor; meet liquidity needs |
| VRR/VRRR | Auctions | Short-term | Fine-tune liquidity |
| OMO | Outright | Durable | Structural liquidity |
| CRR | Reserve requirement | Ongoing | Monetary control |
| SLR | Reserve requirement | Ongoing | Liquidity/solvency |

---

## 9. Base rate, MCLR, and EBLR

These are **bank lending rates**, not RBI policy rates.

| Rate | Meaning | Link to policy |
|---|---|---|
| **Base rate** | Minimum lending rate based on cost of funds; legacy | Weak/slow |
| **MCLR** | Marginal Cost of Funds-based Lending Rate; tenor-linked | Moderate |
| **EBLR** | External Benchmark Lending Rate; linked to repo/T-bill/CD | Strong/fast |

- RBI requires banks to price retail loans off an **external benchmark** in many cases.
- EBLR loans reprice quickly when the repo changes.
- MCLR loans reprice when the bank revises its MCLR.
- Base-rate loans are older and less transparent.

---

## 10. Worked examples

### Example 1: CRR and SLR

A bank has NDTL of **₹500 crore**.

- CRR at 3% = **₹15 crore**.
- SLR at 18% = **₹90 crore**.
- Rough lendable resources before other constraints = **₹395 crore**.

### Example 2: Repo transmission

A home loan is linked to EBLR = repo + 2.50%.

- Repo 6.00% → EBLR 8.50%.
- If repo rises 50 bps → EBLR 9.00%.
- On a ₹50 lakh, 20-year loan, EMI rises; the exact EMI depends on the reset terms.

### Example 3: CRR cut

If CRR is cut by 50 bps on NDTL of ₹1,000 crore:

- Release = 0.50% × ₹1,000 crore = **₹5 crore** of lendable funds.

### Example 4: MSF

A bank has NDTL of ₹1,000 crore and excess SLR.

- MSF limit at 2% of NDTL = **₹20 crore**.
- It can borrow up to ₹20 crore overnight at **6.25%**.

---

## 11. Which rate applies?

```mermaid
flowchart TD
    Q["What is the bank doing?"] --> A["Needs overnight funds"]
    Q --> B["Has surplus funds"]
    Q --> C["Needs emergency funds against SLR"]
    Q --> D["Wants long-term/penal rate"]
    Q --> E["Wants to buy/sell G-secs outright"]
    Q --> F["Must keep reserves"]

    A --> A1["Repo at 6.00 per cent"]
    B --> B1["SDF at 5.75 per cent"]
    C --> C1["MSF at 6.25 per cent"]
    D --> D1["Bank Rate at 6.25 per cent"]
    E --> E1["OMO"]
    F --> F1["CRR 3.00 per cent and SLR 18.00 per cent"]
```

---

## 12. Impact of a repo hike

| Channel | Effect |
|---|---|
| **Borrowing** | Loans become costlier; EMIs rise on EBLR-linked loans. |
| **Deposits** | Banks may raise deposit rates to retain funds. |
| **Credit** | Credit growth may slow, especially in rate-sensitive sectors. |
| **Markets** | Bond yields rise; bond prices fall; equity valuations may compress. |
| **Rupee** | Higher rates can attract capital inflows and support the rupee. |
| **Inflation** | Demand cools; inflation pressures ease with a lag. |

> A repo hike is **not** instantly disinflationary. It works through credit, demand, expectations, and the exchange rate, with a lag.

---

## 13. Exam pointers

1. **Repo** = RBI lends; **reverse repo/SDF** = RBI absorbs.
2. **SDF is the floor; MSF is the ceiling; repo is inside.**
3. **Bank Rate = MSF = 6.25%** currently, but they are different facilities.
4. **CRR = 3.00%**; **SLR = 18.00%**.
5. **CRR** is cash with RBI, no interest; **SLR** is liquid assets, interest-bearing.
6. **CRR** is under **Section 42 RBI Act**; **SLR** under **Section 24 BR Act**.
7. **NDTL** is the base for both CRR and SLR.
8. **Repo** is collateralised; **SDF** is uncollateralised.
9. **MSF** is against excess SLR, generally up to **2% of NDTL**.
10. **OMO** is outright; **VRR/VRRR** are auctions.
11. **EBLR** transmits repo changes faster than **MCLR**.
12. **Fixed reverse repo 3.35%** is a legacy rate, not the floor.

---

## 14. One-page revision

```mermaid
flowchart LR
    MSF["MSF 6.25"] --> REPO["Repo 6.00"] --> SDF["SDF 5.75"]
    REPO --> CRR["CRR 3.00"]
    REPO --> SLR["SLR 18.00"]
    CRR --> LOAN["Lendable funds"]
    SLR --> LOAN
    LOAN --> ECONOMY["Credit and demand"]
```

**Memory line:** *“6–5.75–6.25 corridor; 3 cash; 18 securities.”*
