# Zhang, Wang & Zhou (2026) — Zhang2026BranchPriceCutMilkRun

## 1. Summary
SMVSPCI: a multi-period milk-run problem on the **inbound side, from the customer's point of view** ("The problem considers a single customer and multiple suppliers", §1). The customer's homogeneous fleet collects products in RTIs from suppliers and drops off empty RTIs, which makes the flows bidirectional. Demand is stochastic and given as scenarios, with a minimum service level (MSL). RTIs can be lost (return rate RR_n), bought or disposed of.
- **Model:** a "probabilistic mixed-integer linear programming model" (§3.2), i.e. a scenario-based stochastic MILP over route variables Z_rt.
- **Method:** branch-price-and-cut with column combination, column refinement, pseudo-dominance and cuts. The code is Python with Gurobi.
- **Experiments:** 270 instances with 5–40 suppliers, 3–7 scenarios and 2–4 periods (§5.1). The method solves medium instances quickly.

## 2. Verdict on our current sentence (ES draft)
"…gestión de RTIs y demanda estocástica, resuelto con branch-price-and-cut; las columnas son rutas, no patrones de carga, y la capacidad es por cantidad o volumen."
- **Wrong: capacity is by WEIGHT, not quantity or volume.** The pricing problem (eqs. 2f–2h) tracks the load weight along the route: CL_0 = Σ D_n·WR_n, CL_k = CL_{k−1} + Σ(P_n·WM_n + D_n·WR_n)X_kn, and CL_k ≤ C_v. Table 2 defines WM_n as the "Weight of a fully loaded RTI" and WR_n as the "Weight of an empty RTI". Table 3 sets C_v = 3000, WM ∈ [11,15] and WR ∈ [5,10]. Volume never appears in the model.
- **Imprecise: a column is a route together with quantities, not just a route.** §4.2 defines a column as "a feasible route ρ = (ν, π, δ)", where π and δ are the pickup and delivery quantities at each stop. Column combination (§4.4) merges columns that share a route but carry different quantities.
- **"Branch-price-and-cut" is correct, but do not imply the method is exact.** Pseudo-dominance "may risk missing the true optimal solution" (§4.6.3). In Table 4 the BPC incumbent lies 0–1.25% above Gurobi's proven optimum on the small instances; this is the outer gap, OG. (The one negative OG is an instance where Gurobi timed out.)
- **Missing: the customer-side coupling, which is the point closest to ours.** "Since inventory-related constraints exist only in the master problem, the reduced cost of a column … can only be accurately determined after jointly optimizing it with other existing columns" (§1). Like our trucks, their columns are coupled through inventory. They also price with a MIP instead of labelling (eqs. 2a–2l), because the bidirectional load is not monotone (§4.2).

## 3. Classification for table:ComProTra (corrections in bold)
| Column | Value | Evidence |
|---|---|---|
| SC config | MS | multiple suppliers → one customer (§3.1) |
| Decision level | O | per-period vehicle scheduling; horizon of 2–4 periods |
| Transport mode | MR | milk-run with simultaneous pickup and delivery |
| Transport capacity | **W** (not V) | eqs. 2f–2h; weights of full and empty RTIs |
| Transport cost | X | fixed cost per vehicle CVF plus distance cost CVV·TD (2a) |
| Inventory capacity | **blank** | no storage limit in (1a)–(1o) |
| RTIs | **M\|NF** | "Each product type requires a specific RTI" (§3.1); one RTI type per supplier/product; empties differ in weight but are not folded |
| Inventory costs | X | product holding CH_n and RTI holding CHR_n, both at the customer (1a) |
| Safety stocks | **blank** | no safety stock; the service level is enforced through the shortage cap IS ≤ (1−MSL)DM (1e) and a shortage penalty |
| Framework | **stochastic (scenario-based) MILP**; method BPC | §3.2 |

## 4. Recommendation
**(a) Keep the table row and the sentence. Also cite it in a methods paragraph on B&P/CG, if one is added.** It is the closest methodological precedent: inbound transport run by the customer, RTIs, multi-period inventory, and B&P whose columns are coupled through inventory and priced with a MIP.

**Contrast that matters most:** their column is a route whose admissibility is a single weight inequality. Ours is a truck load whose admissibility is a 3D stack-placement problem with payload and crush limits. They have no FTL requirement, no foldable RTIs, and a heuristic B&P that is not proven optimal.

**Possible narrowing of our gap (the parent should check):** their review (§2) cites **Xu, W., Li, B., Cui, W., Li, R., Du, X., Xing, L. (2024). A greedy tabu dual heuristic algorithm for the cyclic pickup and delivery problem with 3D loading constraints. Sci. Rep. 14, 31762, doi:10.1038/s41598-024-82534-0.** It is a milk-run/cyclic pickup-and-delivery problem with 3D loading, i.e. inbound-style transport with 3D constraints. It is probably single-period and without inventory or RTIs, so it likely belongs in the 3L-VRP paragraph. It does not appear in references.bib.

## 5. Bib check
The references.bib entry matches the front matter: authors Kaiyuan Zhang, Shijin Wang, Binghai Zhou; the title; Computers & Operations Research 188 (2026) 107361; doi 10.1016/j.cor.2025.107361. No change is needed. Optional: the article was available online on 11 Dec 2025.
