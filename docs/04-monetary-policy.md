# 04 — Monetary Policy

> **Why this matters:** monetary policy is the RBI's most visible function. Exams ask the inflation target, MPC composition, repo rate, corridor, instruments, and current stance. This chapter connects them.

---

## 1. The framework in one page

| Element | Current position |
|---|---|
| Framework | **Flexible Inflation Targeting (FIT)** since 2016 |
| Target | **CPI inflation 4% ± 2%** (2%–6%) |
| Target notified under | **Section 45ZA, RBI Act, 1934** |
| Decision body | **Monetary Policy Committee (MPC)**, 6 members |
| Chair | **Governor** |
| Meetings | At least 4 a year; in practice **bi-monthly (6)** |
| Minutes | **14th day** after the meeting |
| Failure trigger | Average inflation outside 2%–6% for **3 consecutive quarters** → report to Government |
| Operating target | **Weighted Average Call Rate (WACR)** |
| Policy rate | **Repo 6.00%** (Dec 2026) |
| Corridor | **SDF 5.75% floor; MSF 6.25% ceiling** |
| Stance | **Calibrated tightening** |

---

## 2. Why inflation targeting?

Before 2016, India used a **multiple-indicator approach**: money supply, credit, inflation, exchange rate, and growth. In 2014, the **Urjit Patel Committee** recommended a formal inflation-targeting framework. The RBI Act was amended in 2016 to create the **MPC** and the **inflation target**.

### The logic

```mermaid
flowchart LR
    T["Inflation target<br/>4 per cent plus or minus 2 per cent"] --> MPC["MPC sets repo rate"]
    MPC --> LIQ["Liquidity and market rates"]
    LIQ --> CREDIT["Credit and demand"]
    CREDIT --> INFL["Inflation"]
    INFL --> T
```

- A nominal anchor helps households and firms form expectations.
- The MPC is accountable for the target.
- The "flexible" part allows RBI to support growth when inflation is within the band, and to look through temporary supply shocks.

### The failure protocol

If average CPI inflation stays outside the **2%–6%** band for **three consecutive quarters**:

1. RBI sends a report to the Central Government.
2. The report explains the causes.
3. It sets out remedial action and the expected time to return to the target.
4. The MPC's credibility is tested; the Government can review the framework.

> **Exam trap:** the target is **CPI headline inflation**, not WPI, not core inflation.

---

## 3. The MPC

### Composition

| Category | Members |
|---|---|
| RBI | Governor (Chair), Deputy Governor in charge of monetary policy, one RBI officer nominated by the Central Board |
| External | Three experts appointed by the Central Government |
| Total | **6** |

### Decision rules

- Each member has **one vote**.
- Majority decides the repo rate and stance.
- The **Governor has a casting vote** in a tie.
- Minutes record each member's vote and statement.
- The MPC must meet **at least four times a year**; RBI practices **six bi-monthly meetings**.

### Current members (December 2026)

| Member | Role |
|---|---|
| **Shri Sanjay Malhotra** | Governor; Chair |
| **Dr. Poonam Gupta** | Deputy Governor in charge of monetary policy |
| **Shri Indranil Bhattacharyya** | Executive Director; RBI nominee |
| **Dr. Nagesh Kumar** | External |
| **Shri Saugata Bhattacharya** | External |
| **Prof. Ram Singh** | External |

### The decision process

```mermaid
sequenceDiagram
    participant STAFF as RBI staff
    participant MPC as MPC
    participant GOV as Governor
    participant MARKET as Markets
    participant PUBLIC as Public

    STAFF->>MPC: Inflation, growth, credit, liquidity, global outlook
    MPC->>MPC: 2-3 day meeting, vote on rate and stance
    MPC->>GOV: Resolution
    GOV->>MARKET: Policy statement and press conference
    GOV->>PUBLIC: Communication
    MPC->>PUBLIC: Minutes on the 14th day
    MARKET-->>STAFF: Rate and liquidity response
```

---

## 4. The December 2026 decision

### What happened

- MPC's **64th meeting**, 2–4 December 2026.
- Repo raised **50 bps to 6.00%**.
- SDF **5.75%**; MSF and Bank Rate **6.25%**.
- Stance retained at **calibrated tightening**.
- Rate vote: **5–1**; Dr. Nagesh Kumar preferred a 25-bp hike.
- Stance vote: **5–1**; Prof. Ram Singh preferred neutral.

### Why

- Headline CPI rose to **6.1% in October 2026**, breaching the **6% upper tolerance limit**.
- Core inflation rose to **4.5%**.
- Inflation pressures broadened beyond food and fuel.
- Growth was resilient: Q2 FY27 real GDP grew **7.9%**.
- The MPC judged that a larger, front-loaded hike was needed to anchor expectations.

### Projections

| Variable | FY27 | Q3 FY27 | Q4 FY27 | Q1 FY28 | Q2 FY28 |
|---|---:|---:|---:|---:|---:|
| **CPI inflation** | **5.3%** | 6.3% | 6.1% | 5.8% | 5.3% |
| **Real GDP growth** | **7.5%** | 7.5% | 7.1% | 7.2% | 7.3% |

> These are policy-time projections, not guarantees. For the latest, read the MPC resolution on RBI's website.

### The stance

**Calibrated tightening** means:

- Rate cuts are off the table in the near term.
- The next move can be a **hike or a pause**, depending on data.
- The quantum and duration of hikes depend on inflation, its diffusion, and second-round effects.

---

## 5. Instruments of monetary policy

### 5.1 Quantitative instruments

| Instrument | What it does | Current |
|---|---|---|
| **Repo** | RBI lends to banks against collateral; sets the cost of overnight funds | **6.00%** |
| **SDF** | RBI absorbs surplus liquidity without collateral; floor | **5.75%** |
| **MSF** | Banks borrow overnight against excess SLR; ceiling | **6.25%** |
| **Bank Rate** | Long-term/penal lending rate; aligned to MSF | **6.25%** |
| **CRR** | Cash reserve with RBI; no interest | **3.00%** |
| **SLR** | Liquid assets with banks; interest-bearing | **18.00%** |
| **OMO** | Outright purchase/sale of G-secs; durable liquidity | As needed |
| **Variable rate repo/reverse repo** | Liquidity injection/absorption at auction | As needed |
| **FX swaps** | Manage rupee liquidity and forward premia | As needed |

### 5.2 Qualitative instruments

| Instrument | What it does |
|---|---|
| **Margin requirements** | Raise the down payment for certain loans; curb speculative credit |
| **Selective credit control** | Direct credit away from speculative or undesirable uses |
| **Moral suasion** | Persuade banks to follow RBI's priorities |
| **Direct action** | Penalties, directions, restrictions on erring banks |
| **Priority sector lending** | Mandate credit to agriculture, MSMEs, weaker sections |
| **Consumer credit regulation** | Set terms for consumer loans, cards, etc. |

### 5.3 The toolkit map

```mermaid
flowchart TD
    MP["Monetary policy toolkit"] --> Q["Quantitative"]
    MP --> L["Qualitative"]

    Q --> R["Policy rate<br/>Repo"]
    Q --> C["Corridor<br/>SDF and MSF"]
    Q --> RES["Reserve ratios<br/>CRR and SLR"]
    Q --> O["Liquidity ops<br/>OMO, VRR, FX swaps"]

    L --> M["Margin requirements"]
    L --> S["Selective credit control"]
    L --> P["Priority sector lending"]
    L --> MS["Moral suasion"]
    L --> D["Direct action"]
```

---

## 6. The liquidity corridor

```mermaid
flowchart LR
    subgraph CORR["Corridor"]
        direction LR
        MSF["MSF 6.25 per cent<br/>Ceiling"] --> REPO["Repo 6.00 per cent<br/>Policy rate"] --> SDF["SDF 5.75 per cent<br/>Floor"]
    end

    BANKS["Banks"] -->|"borrow at ceiling"| MSF
    BANKS -->|"borrow at policy rate"| REPO
    BANKS -->|"park at floor"| SDF
```

### Why a corridor?

- The corridor bounds overnight rates.
- The **SDF** absorbs surplus liquidity and sets the floor.
- The **MSF** supplies emergency liquidity and sets the ceiling.
- The **repo** is the policy signal inside the corridor.
- The **WACR** should trade close to the repo rate when liquidity is neutral.

### The legacy reverse repo

The **fixed reverse repo rate is 3.35%**, but it is **not** the operative floor after the SDF's introduction in 2022. The SDF is the floor. Exams may still ask the fixed reverse repo rate; know both facts.

---

## 7. Liquidity management

### Durable vs frictional liquidity

| Type | Cause | Tools |
|---|---|---|
| **Durable** | Structural: currency demand, forex intervention, Government cash balances | OMO, FX swaps, CRR, outright operations |
| **Frictional** | Temporary: tax outflows, festival demand, quarter-end | Variable rate repo/reverse repo, MSF, SDF |

### How RBI manages liquidity

```mermaid
flowchart LR
    DEMAND["Currency demand"] --> LIQ["Liquidity in banking system"]
    FX["Forex intervention"] --> LIQ
    GOV["Government cash balances"] --> LIQ
    LIQ --> OMO["OMO purchase/sale"]
    LIQ --> VRR["Variable rate repo/reverse repo"]
    LIQ --> SWAP["FX swaps"]
    LIQ --> CRR["CRR changes"]
```

- **OMO purchase** injects durable liquidity; **OMO sale** absorbs it.
- **Variable rate repo** injects short-term liquidity; **VRRR** absorbs.
- **FX swaps** can ease rupee liquidity and manage forward premia.
- **CRR cuts** release liquidity; **CRR hikes** absorb it.

---

## 8. Transmission

### The chain

```mermaid
flowchart LR
    REPO["Repo rate"] --> WACR["Call rate / WACR"]
    WACR --> TBILL["T-bill and G-sec yields"]
    TBILL --> DEP["Deposit rates"]
    TBILL --> LOAN["Lending rates<br/>EBLR, MCLR, base rate"]
    DEP --> CREDIT["Credit and deposits"]
    LOAN --> CREDIT
    CREDIT --> DEMAND["Aggregate demand"]
    DEMAND --> CPI["Inflation"]
```

### Lending-rate regimes

| Regime | How it works |
|---|---|
| **Base rate** | Minimum rate based on cost of funds; legacy; less transparent. |
| **MCLR** | Marginal cost of funds-based lending rate; tenor-linked; internal benchmark. |
| **EBLR** | External benchmark lending rate; linked to repo, T-bill, or CD rate; faster transmission. |

- Retail loans are increasingly **EBLR-linked**, so repo changes pass through faster.
- Corporate loans may be **MCLR/base-rate-linked**, so transmission is slower.
- Deposit rates adjust with a lag; banks protect margins.

### Why transmission is imperfect

- Fixed-rate deposits and loans.
- Bank competition and funding costs.
- Credit risk and capital constraints.
- Liquidity surplus/deficit.
- Global spillovers.

---

## 9. Monetary policy and the economy

### Channels of transmission

| Channel | How it works |
|---|---|
| **Interest rate** | Higher repo → higher borrowing costs → lower consumption/investment. |
| **Credit** | Tighter liquidity → slower credit growth. |
| **Asset price** | Higher rates → lower bond/equity/real estate prices → wealth effect. |
| **Exchange rate** | Higher rates → capital inflows → rupee appreciation (or less depreciation). |
| **Expectations** | Communication anchors inflation expectations. |

### Limitations

- **Supply shocks** (food, fuel, global commodity prices) are not directly controlled by RBI.
- **Fiscal dominance** can weaken monetary transmission.
- **Global spillovers** (US Fed, oil, geopolitics) constrain policy.
- **Informal economy** and **financial inclusion gaps** weaken transmission.
- **Long lags**: monetary policy affects inflation with a lag of several quarters.

> This is why the RBI says it "looks through" temporary supply shocks but acts when inflation becomes generalised or expectations de-anchor.

---

## 10. Current policy debates (2026)

| Debate | Why it matters |
|---|---|
| **Inflation vs growth** | CPI above 6%, but GDP growth is strong at 7.5%. How much tightening? |
| **Rupee and capital flows** | A weaker rupee and global rate hikes complicate the policy mix. |
| **Liquidity vs rate** | The corridor can be tightened through liquidity operations even without rate hikes. |
| **Transmission** | EBLR-linked retail loans transmit faster than MCLR-linked corporate loans. |
| **Fiscal policy** | Government borrowing and spending affect liquidity and demand. |
| **Climate and supply shocks** | Food and energy shocks are becoming more frequent. |

---

## 11. Exam pointers

1. **FIT** adopted in **2016**; target **4% CPI ± 2%**.
2. Target notified under **Section 45ZA**; MPC under **Section 45ZB**.
3. MPC has **6 members**; **3 external**; Governor has a **casting vote**.
4. MPC meets **at least 4 times**; in practice **6**.
5. Minutes are published on the **14th day**.
6. Failure to meet the target for **3 consecutive quarters** triggers a report to the Government.
7. **Repo** is the policy rate; **SDF** is the floor; **MSF** is the ceiling.
8. **Bank Rate** is aligned with **MSF**.
9. **CRR** is a cash reserve; **SLR** is a liquid-asset reserve.
10. **OMO** is an outright G-sec operation; **VRR/VRRR** are auction-based liquidity operations.
11. The **WACR** is the operating target.
12. Current stance: **calibrated tightening**; repo **6.00%**.

---

## 12. One-page revision

```mermaid
flowchart TD
    A["FIT: 4 per cent plus or minus 2 per cent"] --> B["MPC: 6 members"]
    B --> C["Repo 6.00 per cent"]
    C --> D["SDF 5.75 per cent floor"]
    C --> E["MSF 6.25 per cent ceiling"]
    C --> F["CRR 3.00 per cent"]
    C --> G["SLR 18.00 per cent"]
    D --> H["Call rate near repo"]
    E --> H
    H --> I["Deposit and lending rates"]
    I --> J["Credit, demand, inflation"]
```

**Memory line:** *“Target 4, band 2–6, six members, fourteen days, repo 6.”*
