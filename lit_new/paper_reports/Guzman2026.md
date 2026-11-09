# Guzman2026 — Guzmán, Andrés & Poler (2026), IJPE 295:109927 (key `Guzman2026HybridMILPDeep`)

## 1. Summary
Second-tier plastic-injection supplier (single production cell, 2–3 machines, 3–5 molds) shipping parts in customer-owned reusable plastic containers to ONE first-tier customer that assembles bumpers (Sec. 3, p. 5). An operational MILP (Pyomo + Gurobi) over |T| = 10–16 periods jointly decides mold sequencing/changeovers, filling of reusable containers, purchase of disposable cardboard containers when empties run out, transshipment cardboard→plastic, shipments, backorders and CO2 (eqs. 1–41). A DQN-type DRL agent sets the initial empty-container stock IOE before each cycle (Alg. 1, Sec. 4). Synthetic instances (Stable/Peaks/Volatile demand); MILP-DRL keeps total cost competitive and cuts backorders against static container policies (Sec. 5).

## 2. Verdict on our draft sentence (ES \Pending)
"MILP operativo para un proveedor de segundo nivel de automoción que integra secuenciación de producción, inventario de piezas y de contenedores reutilizables y desechables y transbordos, con un agente DRL que fija el inventario inicial de contenedores vacíos; no modelan la carga del camión."
- **Accurate.** All claims are backed (abstract; constraints 5–12 mold sequencing, 14–21 container inventories, 24–25 transshipment; Alg. 1 step 5–6 for IOE).
- **Missing facts that matter for the contrast:**
  - The return flow is **not a decision**: empties come back automatically, `r_t = s_{t−Delay}` (eqs. 26–27), with a fixed delay of 3–10 periods. Our model decides the return leg (folded RTIs in trucks).
  - Shipments are counted in **containers**: `Shipmin = 3 ≤ s_t ≤ Shipmax = 10`, with Shipmax described as the "dock/vehicle capacity" (Table 3). Transport cost is **per container movement** (`Ctransp`, €10–22, in CT2). There are no trucks, no FTL and no loading geometry.
  - There is **a single reusable container type**: one capacity `CapP` and an aggregate demand `D_t` that is not indexed by part (eqs. 4, 13, 22). "Multiple container types" in the conclusions means reusable plus disposable, not several RTI types.
  - There is no safety stock. Shortages become backorders (eq. 13) penalised by `Cbo`.

## 3. Classification for table:ComProTra
| Column | Value | Evidence |
|---|---|---|
| SC config | **SS** (one 2nd-tier supplier → one 1st-tier customer) | Sec. 3: "supplied to a first-tier supplier that assembles bumpers"; single cell |
| Decision level | **O** (MILP operational; DRL sets a strategic baseline IOE) | Abstract, Sec. 4 |
| Transport mode | **none explicit**: shipments of 3–10 containers per period with a per-container cost. This is not FTL, LTL or MR. Suggest "—" or a new code for direct per-unit shipment | eqs. 33–35; Table 3 |
| Transport capacity | **UH** (Shipmax = 10 containers per dispatch window) | eq. 35; Table 3 "dock/vehicle capacity" |
| Transport cost | **X** (per container, both legs: `Ctransp(s_t + r_t^P)`) | CT2, eq. 3 |
| Inventory capacity | **X** (`StorFmax`, full-container storage limit) | eq. 16 |
| RTIs | **S\|?**: one reusable plastic type plus disposable cardboard. Foldability is never mentioned (no "fold/collaps/nest" in the text) → treat as **NF** or leave the F/NF part blank | Table 2/3; grep |
| Inventory costs | **X** (`Cstor`, `Cfp`) | CT2 |
| Safety stocks | **blank** (backorders instead) | eq. 13 |
| Framework | **MILP + DRL** (DQN with prioritised replay) | Sec. 4 |

The current row in sec_litreview.tex reads `SS | O | ? | ? | ? | ? | M | X | ? | MILP`. Suggested row: `SS | O | — | UH | X | X | S | X |  | MILP+DRL`. The **M** is wrong: there is only one reusable type, and the disposable cardboard box is not an RTI.

## 4. Recommendation
**(a) Table row + sentence** in the RTI paragraph. It is the closest operational automotive closed-loop RTI MILP, and it is relevant to the authors' own group (Andrés and Poler at CIGIP-UPV; Guzmán is at UAM).
Contrast that matters most: Guzmán et al. take the supplier's production view. Transport is a per-container shipment bounded by a container count, and the empty-container return is an exogenous fixed delay. In our model both legs are truck dispatch decisions whose admissibility is a 3D packing condition with erected and folded volumes.
**Gap check:** it does not narrow our gap. There is no truck loading, no geometry, no foldable RTIs and no decomposition.

## 5. Bib check
The references.bib entry `Guzman2026HybridMILPDeep` matches the front matter: authors Guzmán, E.; Andrés, B.; Poler, R.; IJPE vol. 295, article 109927, 2026, doi 10.1016/j.ijpe.2026.109927, title identical. It is open access (CC BY). **No changes needed.**
