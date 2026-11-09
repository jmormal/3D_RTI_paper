# Galiullina, Mutlu & Van Woensel (2025), IJPE 281:109518

## 1. Summary
A pool operator in European horticulture runs empty RTIs (foldable trolleys, Fig. 1) through up to 50 depots. Depot inventory is rebalanced by (i) transshipments: a multi-depot inventory-routing problem with pickups and deliveries, a homogeneous fleet per depot and split deliveries, and (ii) a new lever, assigning users to a depot other than their closest one in exchange for compensation. The model is a deterministic multi-period MILP (6 periods), solved with Gurobi and a *fractional relax-and-fix* heuristic based on time blocks (§4). On the industry case, flexible assignments cut the operator's cost by 14.2% (3.5% if only two thirds of users accept).

## 2. Current citation
Not cited anywhere in the repo or in the bib files.

## 3. table:ComProTra classification (with evidence)
| Column | Value | Evidence |
|---|---|---|
| SC config | MM (depots ↔ depots; collectors and returners at many locations) | §3.1 |
| Decision level | O (period-by-period routes, assignments and quantities; 6 periods) | abstract, §3.1 |
| Transport mode | MR (multi-stop pickup-and-delivery routes) | §3.1, constraints (10)–(18) |
| Capacity | UH: `w_lijt ≤ Q x_lijt`, with Q a number of RTIs | eq. (11), Table 1 |
| Transport cost | X: arc travel cost `c_ij x_lijt` | eq. (1) |
| Inventory capacity | X: depot upper bound `U_i` | eqs. (5), (6), (9) |
| RTIs | S\|NF: "a single type of RTI"; foldable trolleys appear only in the motivating figure, folding is not modelled | §3.1 l.186, Fig. 1 |
| Inventory costs | X: `h_i I_it` | eq. (1) |
| Safety stocks | X: lower bound `L_i` "(representing safety stock requirement)" | §3.3 |
| Framework | MILP plus fractional relax-and-fix heuristic | §3–4 |

## 4. Recommendation
**(b) one sentence only**, in the RTI paragraph next to SOYSAL2023/Schoepf2026. It is a pooling repositioning problem with empties only, no product flow and no procurement, so a table row would be out of scope. If the table is meant to list every RTI IRP, it fits as (a), but the scope argument against a row is stronger.

Two uses:
- **Methodology precedent:** a multi-period RTI inventory model solved by relax-and-fix over time blocks, close to our relax-and-fix construction (sec_branching / relaxfix-flow). It could be cited there as related use of relax-and-fix on RTI inventory flows. Its claim to be "the first to apply the relax-and-fix method to …" (§4, l.406) concerns the repositioning IRP, not ours.
- **Literature map:** its §2.1 lists the RTI IRP-PD line (Soysal 2016; Iassinovskaia 2017; Kumar 2022; Soysal 2023; Zhang 2024), which confirms Kumar et al. (2022) as a further candidate we don't have.

Gap: it does not narrow our gap. It has no geometry, no FTL, the foldability of the trolleys is not modelled, and it uses no decomposition.

## 5. BibTeX (no existing entry)
```bibtex
@article{Galiullina2025RTIRepositioningHorticulture,
  author  = {Galiullina, Albina and Mutlu, Nevin and Van Woensel, Tom},
  title   = {Matching supply and demand in a repositioning problem: A case study in the horticultural industry},
  journal = {International Journal of Production Economics},
  volume  = {281},
  pages   = {109518},
  year    = {2025},
  doi     = {10.1016/j.ijpe.2025.109518}
}
```
