# Achamrah2022 — Achamrah, Riane, Sahin, Limbourg (2022), Sustainability 14(10):5805

## 1. Summary
"Virtual pooling" of empty RTIs in a two-level closed-loop chain: several suppliers deliver products on RTIs to a set of common customers; suppliers that share customers may pick up each other's empties at the customers (IRPPDS), compared with a dedicated mode (DM, each supplier collects only his own) and a physical pooling/shared mode (SM, a pooler with centres, modelled as a multi-period clustering problem). Deterministic, multi-period (days), multi-supplier, multi-customer, multi-RTI IRP with pickup and delivery (§3.1). MILP solved by CPLEX 12.9 on small instances; large instances by an artificial-immune-system algorithm whose antibodies are routes, tuned by deep Q-learning, with a fixed-route MILP (FMILP) for quantities (§4). Main result: IRPPDS cuts total cost by ~40% vs DM (SM ~17%) on CPLEX-solved instances (§6.1, Table 5). Generic randomly generated instances — no industry case (no automotive mention anywhere in the text).

## 2. Current citation
Not cited in any .tex; no entry in references.bib / method.bib.

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | MM | "multi-supplier, multi-customer (M-M) inventory routing problem" (§1, l.321) |
| Decision level | O | daily periods, routes and quantities per period (§3.1) |
| Transport mode | MR | routes start at a supplier and visit several customers, simultaneous pickup and delivery; "multiple suppliers' routes are allowed" (§3.1) |
| Transport capacity | UH | "capacity in terms of the number of RTIs without distinction between empty and loaded RTIs (foldable RTIs are not considered)"; "loaded and empty RTIs occupy the same volume" (§3.1); arc-flow capacity constraint (12) |
| Transport cost | X | variable cost per weight unit per km, with loaded/empty RTI weights w_rL, w_rE (notation table) — weight enters cost, not capacity |
| Inventory capacity | X | max holding capacity for loaded and empty RTIs at suppliers and customers, constraints (8)–(11) |
| RTIs | M\|NF | "RTIs are of various types" (abstract); foldable explicitly excluded (§3.1) |
| Inventory costs | X | holding of loaded and empty RTIs (objective) |
| Safety stocks | blank | no safety stock; "no shortages, backlogs, or overstocking" allowed (§3.1, l.384) |
| Framework | MILP (CPLEX) + AIS–DRL metaheuristic | §4, §6 |

Extra: purchasing of new RTIs, maintenance/screening and sharing costs in the objective.

## 4. Recommendation
(b) sentence only, possibly (a) if the table is meant to cover all closed-loop RTI IRPs. It sits naturally next to Iassinovskaia2017 / Soysal2016 / Yavrucu2025 (same IRP-with-RTI line; Limbourg co-authors Iassinovskaia2017; Sahin co-authors Lakhmi2022 and Boulaouinat2026). Contrast that matters: distribution IRP with many suppliers and customers, RTI-count capacity with empties counted like full ones and folding explicitly excluded — whereas we model a single supplier–plant FTL link where folded and erected RTIs occupy different space and truck admissibility is a 3D stacking condition. Its explicit "foldable RTIs are not considered" is useful evidence for our gap claim (foldable RTIs are a recognised but unmodelled feature). Does not narrow our gap: no geometry, no FTL, no B&P (no column generation at all).

## 5. BibTeX (front matter checked: authors, title, Sustainability 2022, 14, 5805, doi 10.3390/su14105805)
```bibtex
@article{Achamrah2022ImmuneDRLRTI,
  author  = {Achamrah, Fatima Ezzahra and Riane, Fouad and Sahin, Evren and Limbourg, Sabine},
  title   = {An Artificial-Immune-System-Based Algorithm Enhanced with Deep Reinforcement Learning for Solving Returnable Transport Item Problems},
  journal = {Sustainability},
  year    = {2022},
  volume  = {14},
  number  = {10},
  pages   = {5805},
  doi     = {10.3390/su14105805}
}
```
(Issue number 10 corresponds to May 2022 publication; verify on MDPI if strict.)
