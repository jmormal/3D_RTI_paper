# Chen2025_b — Chen, Chu, Liu & Huang (2025), IJPR 63(7):2526–2555 (bib key Chen2025DistributionFreeFoodCLSC)

## 1. Summary
Food closed-loop supply chain with RTIs (CLSC-RTI) under perishability, facility location and uncertain demand **and** uncertain production capacity with only partial distribution information (mean, std, bounds). Decisions: number/location of manufacturers, production and product-inventory plans per (weekly) period, RTI purchasing and loaded/empty RTI flows manufacturer↔retailer (Sect. 1, p. 2527; 3.1). A non-linear chance-constrained programme (CCP, model P1) is turned into a MILP by **either** SAA (P2) **or** the distribution-free (DF) method (P3); DF needs 10.50% of SAA's time (abstract). Large instances: improved Lagrangian relaxation (LR) — CPLEX gap 75.57% vs LR 1.22% using 31.82% of CPLEX time (abstract).

## 2. Verdict on our English paragraph (sec_litreview.tex, RTI subsection)
- "food closed-loop supply chain network design problem incorporating RTIs, product perishability, facility location and demand uncertainty" — **accurate**, but omits uncertain **production capacity**, which is half of the stochastic model ("only partial probability distribution information on uncertain demand and production capacity", p. 2527).
- "**two-stage** non-linear chance-constrained programming model" — **wrong**. The paper never calls P1 two-stage; it presents "a non-linear chance-constrained programming model" (abstract; Sect. 3.2) and discusses TSSP/MSSP only as alternatives in the review (Sect. 2, p. 2529). Drop "two-stage".
- "minimizes fixed facility, production, transport, inventory holding and RTI costs" — accurate in substance; full list also has equipment acquisition, setup, perishability value loss and RTI cleaning ("facility opening, production, inventory, RTI purchasing, RTI cleaning, and transportation costs", p. 2527).
- "while ensuring a target service level" — loose: the chance constraints ensure demand is met with probability ≥ 1−β ("risk level of demand", eqs. 10, p. 2533) and production stays within capacity with probability ≥ 1−α. "Service level" is only an ex-post metric in Sect. 5. Acceptable if softened to "with given risk levels".
- "linearized via sample average approximation **and** distribution-free methods" — misleading: they are **two alternative** reformulations (P2 vs P3) compared against each other, and DF is the one adopted. Say "linearized by the distribution-free method (compared with SAA)".
- "to capture forward RTI-based shipments and reverse flows for reuse" — fine (loaded RTIs manufacturer→retailer, empties back after one period for washing; assumptions 6–7).
- "improved Lagrangian relaxation algorithm decomposes facility-location and flow decisions" — **imprecise**: the relaxation of constraints (11) and (17) splits the model into P5 (non-RTI variables: location X, equipment Y, production, product inventory) and P6 (RTI variables: purchases, loaded/empty RTI flows, RTI inventory), with P6 reformulated as a min-cost network flow and solved in polynomial time; redundant cut (34) is added first (Sect. 4.2.1). Better: "decomposes product-side (location, production, inventory) from RTI-flow decisions".
- "outperforming CPLEX on solution quality and speed" — accurate (1.22% vs 75.57% gap, 31.82% of the time).
- Style issues (not factual): contraction "It's", plain "RTIs" instead of `\acp{RTI}`, "minimizes/linearized" (US) vs the British spelling used elsewhere ("optimise", "minimise"), no subject-verb start like the other entries, and length ~4× the other RTI entries.

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | **MM** (several candidate manufacturers → several retailers; distribution, not procurement) | sets M, R; "ship products directly to the retailers" (3.1) |
| Decision level | **Strategic + tactical** (S\|T); location + weekly production/inventory/RTI plans | Sect. 1 "strategic-level decisions"; period = a week (3.1) |
| Transport mode | direct shipments by a 3PL (FTL-like direct, but no vehicles modelled) | assumption 7; "3PL … selects the appropriate type of trucks" (3.1.1) |
| Transport capacity | **none** — cost per loaded/empty RTI (C^L_mr, C^E_rm); only an RTI's load capacity V^R in kg (product→RTI conversion) | parameters list; constraint (11) |
| Transport cost | X (per RTI, loaded and empty) | objective (1), last term |
| Inventory capacity | X (products V^IP_mp, RTIs V^IR_n at manufacturers and retailers) | constraints (9), (18) |
| RTIs | **S**, NF (single standard RTI type; no folding) | assumption 4 "We use a single type of RTIs" |
| Inventory costs | X (product and RTI holding) | objective (1) |
| Safety stocks | — (no explicit safety stock; uncertainty handled by chance constraints) | — |
| Modelling framework | CCP → MILP (DF / SAA); improved LR | abstract |

## 4. Recommendation
**(b) sentence only, not a table row.** It is a strategic network-design / distribution problem with no vehicle capacity at all, so its row would be mostly blanks/“none” and would dilute the operational procurement-transport comparison in table:ComProTra; if the user wants every RTI paper in the table, the row is: `MM & S|T & Direct (3PL) & -- & X & X & S & X & & CCP/MILP`. Shorten the paragraph to one or two sentences in the style of the neighbouring entries (e.g. "\autocite{…} design a food closed-loop supply chain network with \acp{RTI}, perishability, facility location and uncertain demand and production capacity, solved by a distribution-free chance-constrained \ac{MILP} and an improved Lagrangian relaxation."). Main contrast: strategic, per-RTI transport cost with no truck capacity vs our operational FTL with 3D loading. Does **not** narrow our gap (single non-foldable RTI type, no loading).

Note: the paper's intro cites Iassinovskaia et al. 2017, Mahmoudi & Parviziomran 2020, Soysal 2016, Glock & Kim 2016, Y. Zhang et al. 2024 (= our Zhang17012024) and D. Chen, Chu & Tian (2023) (production-transportation food CLSC-RTI, uncertain capacity) — the last is a possible extra citation not in papers/.

## 5. Bib check
references.bib entry matches the front matter: Chen, D.; Chu, F.; Liu, M.; Huang, Y.; "A distribution-free-based approach for stochastic food closed-loop supply chain"; IJPR 2025, 63(7), 2526–2555; doi 10.1080/00207543.2024.2406994. No mismatch (author first names abbreviated — consistent with other new entries).
