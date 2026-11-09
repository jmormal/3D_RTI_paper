# Yavrucu et al. (2025), Transportation Letters 17(3):470–490 — key `Yavrucu2025ModelingClosedLoopIRP`

## 1. Summary
A closed-loop inventory routing problem (closed IRP) run by a logistics company. Vehicles leave its depot, pick up full RTIs at several suppliers, deliver them to several customers, collect empties from customers (up to θ = 80% of earlier deliveries) and return them to the suppliers for cleaning (p. 475, "Problem definition"). Each supplier makes one product, and each product has its own RTI type: "RTIs, which are unique for each product type" (p. 475).

The paper compares four horizontal-collaboration scenarios: supplier collaboration, customer collaboration (transshipments between customers), full collaboration and no collaboration. It does so under static and dynamic demand, where demand changes after mid-horizon and the model is re-solved.

The model is a MILP solved with CPLEX. For larger instances (15–35 customers, 2–4 suppliers) the authors add a MIP-based rolling-horizon (fix-and-optimize) approach and a hybrid VND–WSA heuristic. Results: supplier collaboration mainly cuts routing cost, customer collaboration mainly cuts inventory cost, and the heuristics beat the MILP within the time limit on large instances (Abstract; pp. 480–486).

## 2. Our draft sentence (\Pending, ES)
"formulan un IRP de lazo cerrado multiproveedor, multiproducto y multiperiodo con recogida y limpieza de RTIs y escenarios de colaboración horizontal; MILP con horizonte rodante y una heurística híbrida para instancias grandes."
- **Accurate.** It matches the abstract: "multiple suppliers, products, and periods … RTI collection and cleaning … rolling horizon approach and a hybrid heuristic algorithm".
- **Missing facts worth adding:**
  - the network is many suppliers → many customers, routed from a third-party logistics depot;
  - vehicle capacity is a count of RTIs, full and empty alike ("ϕ Total (empty and full) RTI carrying capacity of a vehicle (pcs)" = 600; Table 2/3);
  - dynamic demand is the paper's second stated contribution.
- It is a distribution setting (supplier → customers), not procurement to a plant. That is the contrast to draw.

## 3. Classification for table:ComProTra (proposed values for the purple row)
| Column | Value | Evidence |
|---|---|---|
| SC config | **MM** (current row says MS: wrong) | "the logistics company serves a number of suppliers and a number of customers" (p. 471); base case has 2 suppliers and several customers; large instances have 2–4 suppliers and 15–35 customers |
| Decision level | **O** | 4 one-week periods, vehicle routes per period, timing constraints (30)–(32) |
| Transport mode | **MR** (multi-stop pickup-and-delivery routes) | Fig. 1; constraints (8)–(21) |
| Transport capacity | **UH** | constraint (17), "prevent vehicles from being overloaded"; ϕ = 600 RTIs (empty + full), with no volume or weight |
| Transport cost | X | fuel cost e_ij per arc, objective term (1) |
| Inventory capacity | **X** | "Each customer i has an inventory capacity of μ_ip" (p. 475); constraint (23) |
| RTIs | **M\|NF** | one RTI type per product (2 in the base case); empty and full RTIs take the same capacity, and folding is never mentioned |
| Inventory costs | X | h_ip per full RTI held at customers, objective term (2) |
| Safety stocks | **blank** | no minimum or safety stock; demand must simply be met each period, with outsourcing from a subcontractor at Ω (5 €/RTI) as backup |
| Framework | MILP (solved by rolling horizon F&O and VND–WSA) | Table 1, row "This study" |

## 4. Recommendation
**(a) Table row plus sentence** in the RTI paragraph, next to SOYSAL2023/Zhang17012024. It belongs to the same Soysal-group closed-IRP line.

Most useful contrast: capacity is a count of RTIs per vehicle (600, with empty = full), so RTI geometry, folding and loading are ignored. It is also a multi-supplier, multi-customer distribution IRP rather than SS procurement FTL.

It does not narrow our gap: no 2D/3D loading, no foldable RTIs, no B&P.

Is it a direct extension of Soysal2016? Not stated. Soysal is a co-author, and the paper cites Soysal (2016) for the closed-IRP definition (p. 470) and as row 6 of its Table 1 (a probabilistic MILP, PMILP, for RTIs). In practice it extends that line with multiple suppliers and products, collaboration scenarios and dynamic demand. Write "building on Soysal (2016)" only if the user wants that link; the paper does not call itself an extension.

## 5. Bib check
references.bib: title, the five authors (Yavrucu, Soysal, Sel, Çimen, Hamzadayı), Transportation Letters 17(3), 470–490, 2025, doi 10.1080/19427867.2024.2360812. **All match** the front matter (published online 12 Jun 2024; the year 2025 is correct for the issue).
