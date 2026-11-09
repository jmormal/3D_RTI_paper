# Hokama et al. (2026), C&IE 211:111606 — key `Hokama2026InventoryRouting2DLoading`

## 1. Summary
Introduces the 2L-IRP: one supplier delivers orders (sets of 2D rectangular items, e.g. pallets or furniture boxes) to n customers over H periods, with a limited homogeneous fleet. It decides when to serve each order (an order may be delivered early, never late, never split), the routes, and a feasible 2D packing per vehicle and period. Items are not stacked, can rotate 90°, and must respect LIFO/multidrop unloading. Objective: routing cost plus customer inventory cost from early deliveries. ILP solved by branch-and-cut: subtours and infeasible route–delivery sets are added lazily (cut (11)), and packing is checked by hash, lifting, a BRKGA-type heuristic and an exact CP model (§3). 480 instances adapted from the IRP benchmark, 5–20 customers, 3/6 periods. Main results: about 70% lower cost than the 2L-CVRP (no inventory), and loading-blind IRP plans are often unpackable (§4.4–4.5).

## 2. Verdict on our ES sentence (sec_litreview.tex:33)
"definen el IRP con carga 2D y lo resuelven con branch-and-cut y programación por restricciones; ignorar el empaquetado vuelve infactibles más del 83% de las soluciones, lo más cercano a nuestra comparación volumétrica frente a 3D."
- "IRP con carga 2D, branch-and-cut + CP" is accurate. CP is the exact packing-feasibility check inside the separation routine, not a separate solver.
- **The ">83%" figure should not be quoted.** It appears in the abstract and conclusion ("disregarding packing decisions may make over 83% of the solutions infeasible"), but the body of §4.5 does not support it:
  - "only 56.22% of the instances (113 out of 201 instances) where the optimal solution is obtained for the BC-IRP have a feasible packing solution", so 43.8% of the optimal IRP plans are unpackable.
  - Over all 480 instances, "the BC-IRP only found a feasible solution for the BC-2L-IRP∗ in 23.54% of the instances (113 out of 480)".
  - "the method obtained feasible solutions for **83.94%** of the instances (403 out of 480)". This is the *2L-IRP* method's success rate, so the abstract's 83% looks like a mix-up with this number.
  - Safe wording: "only 113 of the 201 optimal IRP plans (56%) admit a feasible packing".
- **Important omission that strengthens our analogy.** Their "IRP that ignores packing" is not capacity-free. "the IRP was solved by incorporating constraints (7), which ensure that the items assigned to each route respect the vehicle's area capacity", plus the weight row (8). Their benchmark is therefore an **aggregate area + weight capacity**, the 2D counterpart of our volumetric + payload V-RTISC. They also report that without the area row "no feasible solution can be found for the 2L-IRP". This is indeed the closest published analogue to our volumetric-vs-3D experiment, and the sentence should say why.
- Missing facts worth one clause: no stacking (height ignored), 90° rotation, multidrop/unloading constraints, and delivery anticipation as the inventory lever.

## 3. Classification
**table:ComProTra** (current row: SM | O | MR | 2D | X | ? | – | X | ? | ILP)

| Column | Value | Evidence |
|---|---|---|
| SC config | **SM** | one supplier (vertex 0), customers V_c |
| Decision level | **O** | per-period routes, delivery timing, packing |
| Transport mode | **MR** (multi-stop routes, VRP) | §2.1; one route per vehicle per period |
| Transport capacity | **2D\|W** (not just 2D) | area row (7), weight Q row (8), packing cut (11) |
| Transport cost | X | travel cost c_e in (1) |
| Inventory capacity | **X** | constraint (2): U_jp per customer and item |
| RTIs | – (none) | |
| Inventory costs | X | h_jp at customers only; supplier stock assumed sufficient |
| Safety stocks | **blank** | demand met without delay, no safety/coverage stock |
| Framework | **ILP** (branch-and-cut + CP) | §2.2, §3 |

**table:ComCP** (if added)
- Problem type: the loading part is a 2D orthogonal packing *feasibility* problem with unloading constraints (2OPPUL, §1.1.2). Wäscher's typology has no decision-problem type; nearest is an input-minimisation 2D problem over a limited fleet. Label it "2L-IRP (2OPP)" rather than force a Wäscher acronym.
- Resolution: EM (BC + CP).
- Orientation: **X** (90° rotation; the paper's own novelty claim).
- Weight: **X** (vehicle capacity Q; no load bearing because there is no stacking).
- Load balance: blank (left as future work in §5: "stability and balance requirements").
- Stability: blank / not applicable (2D, no stacking).
- **Time-dependent: X** (multi-period, orders anticipated across periods under inventory limits).

## 4. Recommendation
**(a) Table row + sentence, in both tables, or at least table:ComProTra with a corrected row and an honest mention in the C&P text.**
- It is a multi-period inventory–transport model with geometric loading, so it belongs in table:ComProTra next to the procurement models. Note in the text that it is distribution (SM), not procurement.
- If it goes into table:ComCP it gets **Time-dependent = X**. That ends the current implicit claim that only Alonso2020 (and us) are time-dependent, and the gap statement must change accordingly. Leaving it out of ComCP while it is visibly time-dependent would look selective to a referee.
- The sentence belongs in the 3L/2L-CVRP paragraph (integration trend). Hokama can also be referenced in the Research Gaps paragraph as the closest evidence that aggregate (area/volume) capacity yields unloadable plans.
- Gap narrowing, to acknowledge explicitly:
  - multi-period inventory + geometric loading + an exact method already exists, but in 2D (no stacking), distribution IRP, branch-and-cut (not B&P with load columns), with no RTIs, no return flow and no FTL.
  - Our distinctive elements remain 3D stacks with crush/payload, a closed RTI loop with foldable empties, SS procurement FTL, and loading patterns as DW columns.
  - Our sentence "The key distinction ... is the incorporation of 3D loading constraints" should be scoped to procurement transport / RTI planning.
- Most important contrast: Hokama checks loading as a lazy feasibility cut on a route assignment. We price the loaded truck itself as a column, and the packing check covers 2D area only, not 3D stacks.

## 5. Bib check
references.bib:1209 matches the front matter: title, authors (Hokama, Ferreira, Munari, Morabito, Miyazawa), C&IE vol. 211, article 111606, year 2026, DOI 10.1016/j.cie.2025.111606. No change needed. Online 15 Oct 2025, but the issue year is 2026, so `year = 2026` is correct.
