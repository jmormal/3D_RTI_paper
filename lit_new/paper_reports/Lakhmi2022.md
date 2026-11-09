# Lakhmi, Sahin & Dallery (2022) — Modelling the RTI short-term planning problem (Sustainability 14:16796)

## 1. Summary
Reverse flow only: empty RTIs returned from customers (automotive plants) to suppliers in a pooled network of an automotive manufacturer (French, case data: 1400 suppliers, 20 customers, 20 RTI types; polyboxes and stillages, "collapsible (foldable) and non-collapsible", "standard semi-trailer trucks", p.7). "Short-term" planning = 4–8 weeks setting of transportation routes/return frequencies on steady-state *average* flows (Fig.1, §3.4), so it is closer to tactical than to period-by-period operational planning. Two-step approach: Customer–Supplier Flow MILP (min Σ C_jk·M_jk, eq. 9–13), then a greedy heuristic (Customer–Supplier Frequency model) that raises return frequencies until the RTI fleet-size constraint VarNeed_r ≤ VarStock_r holds (eq. 7, 14–19). Pool RTIs: −20% trucks (1046→840) and −30% distance per truck vs. company rules of thumb (Table 2; NB the abstract states the two percentages the other way round: "30% in the number of trucks and 20% in the distance"). Joint pool+dedicated planning: −9% transport cost.

## 2. Current citation
Not cited in sec_litreview.tex; no entry in references.bib/method.bib.

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | MM (reverse: many customers → many suppliers) | "multiple suppliers … to multiple customers" (abstract); 1400 sup., 20 cust. (§4) |
| Decision level | T (they call it short-term, 4–8 weeks, average flows) | Fig.1, §1 |
| Transport mode | FTL-type direct trucks customer→supplier ("full truck hypothesis", integer frequencies) | §3.4.3 |
| Transport capacity | UH (per-type max count of empty RTIs per truck, Cap_r; foldability folded into Cap_r) | M_jk ≥ Σ_r X_jkr / Cap_r (eq. 12); Cap_r definition p.10 |
| Transport cost | X (cost per truck per link) | eq. 9 |
| Inventory capacity | blank (only an RTI fleet-size cap Y_r ≤ Stock_r) | eq. 2/4 |
| RTIs | M\|F+NF (20 types, foldable and non-foldable) | p.7, p.10 |
| Inventory costs | blank (objective is transport cost only) | eq. 9 |
| Safety stocks | partial: SS_r safety inventory of RTIs as a *parameter* (fraction of total requirement), not a decision | p.11, eq. 1/5 |
| Framework | MILP + greedy heuristic (two-step) | abstract, §3.4 |

## 4. Recommendation
(a) Table row + one sentence in the RTI paragraph (automotive, foldable RTI types, truck counts — closest automotive industrial RTI-transport case besides Boulaouinat2026; both are from the CentraleSupélec / Sahin group, so they can be cited together).
Key contrast: truck capacity is the linear rule Σ_r X_jkr/Cap_r ≤ M_jk — each RTI type's (folded) per-truck count is assumed to combine additively in mixed loads. That is exactly the aggregate capacity our volumetric comparison shows can over-credit mixed loads; we replace it by 3D stacks. Also: reverse flow only, no product inventory, no forward/backward coupling, average-flow (steady-state) rather than period-indexed planning.
Gap: it DOES model foldable RTIs and truck counts for empties (narrows a "foldable RTIs" novelty claim, as does Chen2025 TITS), but no geometry, no 3D/2D loading, no B&P.

## 5. BibTeX
```
@article{Lakhmi2022RTIShortTermPlanning,
  author  = {Lakhmi, Najoua and Sahin, Evren and Dallery, Yves},
  title   = {Modelling the Returnable Transport Items ({RTI}) Short-Term Planning Problem},
  journal = {Sustainability},
  year    = {2022},
  volume  = {14},
  number  = {24},
  pages   = {16796},
  doi     = {10.3390/su142416796}
}
```
