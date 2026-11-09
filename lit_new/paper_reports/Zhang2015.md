# Zhang, Segerstedt, Tsao & Liu (2015), IJPE 168:234–244. Not cited yet.

## 1. Summary
The paper uses a closed-form analytical cost model (continuous time, steady state, no optimisation model) to compare two ways of managing returnable packaging in automotive parts logistics:
- **Dedicated mode:** each supplier owns its own packaging (switch pool).
- **Shared mode:** the assembler owns the packaging and suppliers share it through container management centres (CMCs). The motivating example is SGM in China; Scania and Volvo are also mentioned.

The network has two assembly factories, each with many nearby suppliers (§3). The cost is pipeline inventory (Little's law, eq. 1–5), plus a safety inventory of packages that hedges stochastic return failures (truncated-normal loss ratio, service level β, eq. 6–10), plus a linear transport cost for empties (eq. 12).

**Main result:** shared mode has lower transport, pipeline and safety-stock cost. The saving falls with the number of package categories K and rises with the demand gap between areas, the failure ratio and short-distance time savings (§6–8).

## 2. Current citation
None. It is not in references.bib and not cited in any .tex file.

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | MM (many suppliers → 2 assembly factories; extensible to n) | §3, Fig. 1 |
| Decision level | T / strategic (choosing the packaging mode; steady-state averages, no periods) | §1, §3 |
| Transport mode | MR / direct / via DC (described, not modelled) | §3: "milk-run or/and through distribution center or by direct delivery" |
| Transport capacity | none. Transport cost is ct × distance × package flow (per unit), with no vehicles | eq. 12 |
| Transport cost | X (empties only; the forward flow is "the same for both modes" and omitted) | §4.2 |
| Inventory capacity | blank | — |
| RTIs | M (K package categories). Foldable is mentioned only in passing: "packages are collected, sorted, collapse, and returned" (§3), not modelled | §3, §5 |
| Inventory costs | X (holding plus linear depreciation of packages) | §4 |
| Safety stocks | X (safety inventory of packages, eq. 10; the strongest feature) | §4.1.2 |
| Modelling framework | Analytical / closed-form stochastic cost model (no MILP) | §4–6 |

## 4. Recommendation
**(b) One sentence only**, not a table row. It has no transport capacity, no periods and no decision model, so most cells would be blank or stretched.

**Where:** at the opening of the RTI paragraph, as automotive context: in automotive parts logistics the assembler (shared mode) or the supplier (dedicated mode) owns the RTIs, and empty RTIs are collapsed and returned on the trucks that collect the parts. This supports the intro's claim that "the manufacturing plant supplies empty RTIs to its supplier" and that the plant makes the transport decisions in automotive. It also backs our safety/coverage stock on RTIs.

**Contrast with our paper:** it is an aggregate cost comparison without vehicles or loading. Our paper plans per-period truck loads of erected and folded RTIs under 3D loading. It does not narrow our gap: folding is mentioned only as an operational step, with no volume effect modelled.

## 5. Bib check (no entry exists)
```bibtex
@article{Zhang2015ReturnablePackagingAutomotive,
  author  = {Zhang, Qinhong and Segerstedt, Anders and Tsao, Yu-Chung and Liu, Biyu},
  title   = {Returnable packaging management in automotive parts logistics: Dedicated mode and shared mode},
  journal = {International Journal of Production Economics},
  volume  = {168},
  pages   = {234--244},
  year    = {2015},
  doi     = {10.1016/j.ijpe.2015.07.002}
}
```
