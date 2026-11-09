# Iassinovskaia, Limbourg & Riane (2017), IJPE 183:570–582

## 1. Summary
Closed-loop pickup-and-delivery inventory-routing problem with time windows (PDIRPTW): one producer at a depot delivers products packed in RTIs to a set of customers and, in the same route, collects their empty RTIs for reuse (VMI setting, Sec. 1, 3). Each node holds loaded and empty RTI stocks with initial levels and maximum storage capacity; the producer may also buy new RTIs. Multi-period (4–5 daily periods), homogeneous fleet. MILP (Sec. 4) solved by CPLEX branch-and-cut on small instances (optimal), plus a cluster-first route-second matheuristic (MPCS clustering, then one PDIRPTW per vehicle) for realistic sizes (Sec. 6). Results: larger inventory capacities cut transport cost (Table 4); scenario analysis on truck capacity, holding, transport and RTI cost, tighter time windows (Sec. 6.4).

## 2. Current citation
Not cited anywhere in the repo (no .tex or .bib hit for "Iassinovskaia" or the DOI).

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | **SM** | "a producer, located at a depot, who has to distribute his products packed in RTIs to a set of customers" (abstract) |
| Decision level | **O** | daily periods over a workweek, routes per period (Sec. 5.1) |
| Transport mode | **MR** (multi-stop routes, simultaneous pickup & delivery) | VRPSPD/IRP routes, one route per vehicle per period (Sec. 3–4) |
| Transport capacity | **UH** | "capacity Q in terms of number of RTIs without distinction between empty and loaded RTIs" (Sec. 4); constraint `x_ijt + z_ijt ≤ Q Σ y_ijvt`; Q = 25 RTIs (Sec. 5.1) |
| Transport cost | X | fixed cost per km α + variable cost per tonne-km β (weights wL, wE), plus route-duration penalty ε (obj. (1)) |
| Inventory capacity | X | `0 ≤ I^L_it ≤ C^L_i`, `0 ≤ I^E_it ≤ C^E_i` (constraints (7)–(8)) |
| RTIs | **S \| NF** | one RTI type per instance; "truck capacity and RTIs costs depend on the type of RTI used", handled by scenarios, not jointly (Sec. 3, 6.4); empty and loaded occupy the same capacity, so not foldable |
| Inventory costs | X | h^L, h^E at depot and customers |
| Safety stocks | blank | no stockout allowed, but no safety/coverage stock |
| Framework | MILP (CPLEX B&C) + cluster-first route-second matheuristic | Sec. 4, 6 |

## 4. Recommendation
**(a) Table row + one sentence** in the RTI paragraph of Sec. "Procurement transport, inventory and RTI management", placed before SOYSAL2023101504 (chronological; together with Soysal 2016 it is one of the two founding closed-loop IRP-for-RTI papers).

Key contrast with our paper: truck capacity is a count of RTIs (Q = 25), with empty and loaded RTIs taking the same space. The authors themselves note that a 30-ft truck takes 22 pallets in two rows and "more pallets can be loaded on these trucks when vertical stacking is allowed" (Sec. 3). This is exactly the geometry their unit-count capacity abstracts away and our 3D stacks plus folded empties model. Also distribution (SM, VMI) with milk-run routes, not SS procurement with FTL.

Gap check: does **not** narrow our gap (no geometry, single non-foldable RTI type, no FTL, no decomposition with load columns). The "more pallets with vertical stacking" remark is citable support for our motivation.

Suggested sentence (English): "Iassinovskaia et al. (2017) formulate a closed-loop pickup-and-delivery inventory-routing problem with time windows in which a producer delivers loaded RTIs to its customers and collects the empties in the same route; vehicle capacity is a number of RTIs, loaded and empty alike, and a cluster-first route-second matheuristic solves realistic instances."

## 5. Bib
No entry in references.bib or method.bib. Correct entry (from the paper's front matter):

```bibtex
@article{Iassinovskaia2017IRPRTITimeWindows,
  author  = {Iassinovskaia, Galina and Limbourg, Sabine and Riane, Fouad},
  title   = {The inventory-routing problem of returnable transport items with time windows and simultaneous pickup and delivery in closed-loop supply chains},
  journal = {International Journal of Production Economics},
  year    = {2017},
  volume  = {183},
  pages   = {570--582},
  doi     = {10.1016/j.ijpe.2016.06.024}
}
```
