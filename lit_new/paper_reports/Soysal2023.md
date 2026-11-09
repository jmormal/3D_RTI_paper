# Soysal2023 — Soysal, Koç, Çimen, İbiş (2023), SEPS 86:101504 (bib key SOYSAL2023101504)

## 1. Summary
Multi-period closed-loop inventory routing problem (CIRP) under VMI: a single vendor depot delivers fully-loaded plastic crates to customers and collects empties (forward and backward routes), deciding delivery/collection quantities, filling (production) and RTIs to buy, with normally distributed demand and a per-customer service level. MILP (CPLEX) plus a period-based Relax-and-Fix heuristic. Case: fruit-and-vegetable distributor, 1 depot, 9 customers, 6 periods; hypothetical instances up to 100 customers, where R&F beats the time-limited MILP (on average 13.1% lower cost).

## 2. Verdict on our sentence (sec_litreview.tex)
"develop a tactical-level, multi-period closed-loop VMI system for RTIs in an agro-food supply chain. The SM supply chain integrates forward flows of full RTIs from a single vendor to multiple customers and reverse flows of empties back to the vendor for cleaning."
- **"tactical-level" is not supported.** The paper never uses "tactical"; it builds per-period vehicle routes and quantities over 6 periods (§2, §4.1): operational (routing) decisions. → change to operational (or drop the level).
- "develop a … VMI system" is loose: they formulate a MILP for a CIRP *under* a VMI policy, plus a R&F heuristic.
- SM, agro-food (fruit & vegetables), forward full / reverse empty, cleaning: correct.
- Missing key facts worth one clause: demand uncertainty handled by explicit per-customer **safety stock** (constraint 15, service level α), and R&F heuristic for large instances.
- The old (pre-condensation) sentence's "sustainable plans … energy spent and empty crates collected" matches §4.4 (cost of greener plans) — fine if restored.

## 3. Row check — current: SM | T | MR | UH | X | | S | X | | MILP

| Column | Current | Correct | Evidence |
|---|---|---|---|
| SC config | SM | **SM** ✓ | "single vendor depot and nine customers" (§4.1) |
| Decision level | T | **O** | per-period routes (X_ijt), delivery/collection quantities; no "tactical" in text |
| Transport mode | MR | **MR** ✓ | homogeneous fleet, one route per vehicle per period, customers visited ≤ once (§2) |
| Transp. capacity | UH | **V** | constraint (22): φ_full F + φ_empty G ≤ κ X; κ = "Capacity of a vehicle (m³)", φ = "capacity occupation of a unit fully-loaded / empty RTI in a vehicle (m³)" (Table A.1); κ = 30 m³, φ_full = 0.06, φ_empty = 0.04 (Table 1 prints "cm3", a typo) |
| Transport cost | X | **X** ✓ | fixed vehicle cost + fuel per km (terms 2–3) |
| Inventory capacity | blank | **blank** ✓ | no storage limit; (12)/(16) only bound shipments by available stock |
| RTIs | S | **S\|NF** | one crate type; empties occupy less volume (0.04 vs 0.06 m³) but no folding is modelled or mentioned |
| Inventory costs | X | **X** ✓ | holding of full and empty RTIs at vendor and customers (term 1) |
| Safety stocks | blank | **X** | "the safety stock amount to meet the service level between replenishments is explicitly calculated" (§1.2); constraint (15) with z_α; safety stocks reported in Table 4 |
| Framework | MILP | **MILP** ✓ (+ R&F heuristic) | §2, §3 |

Corrected row: **SM | O | MR | V | X | – | S\|NF | X | X | MILP**

Note for the gap argument: this is a volumetric capacity with *different unit volumes for full and empty RTIs* — the same single-number treatment our V-RTISC uses and our 3D model argues against; cite it in the intro sentence on volume-based capacities.

## 4. Recommendation
(a) Keep the table row (with corrections) and the sentence (fix level, add safety stock + R&F). Contrast that matters: distribution-side CIRP with routing and a volumetric capacity in m³ per RTI state; ours is a two-node procurement loop with FTL and 3D stack placement.
Gap: does not narrow ours. Its period-based Relax-and-Fix is a precedent alongside Galiullina2025 for our relax-and-fix construction.

**Extends Soysal2016?** Yes in substance: §1.2 cites Soysal [42] (= Soysal 2016, TRD, "Closed-loop Inventory Routing Problem for returnable transport items") as having introduced the CIRP with fuel, demand uncertainty and multiple products, and §2 states the flow constraints (17)–(27) were derived from the models of Soysal [42] and Soysal et al. [25]. New here: purchase/production of RTIs, filling decisions, cleaning/handling costs, explicit per-replenishment safety stocks, single crate type, R&F heuristic. So "Building on Soysal2016, …" is justified.

## 5. Bib check
references.bib entry matches the front matter: Soysal, Koç, Çimen, İbiş; "Managing returnable transport items in a vendor managed inventory system"; Socio-Economic Planning Sciences 86 (2023) 101504; doi 10.1016/j.seps.2022.101504. Only style issue: the key is uppercase/non-descriptive (SOYSAL2023101504) and the entry carries a long `abstract` and `keywords` field (harmless with biblatex unless printed). No change required.
