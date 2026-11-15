# Verification: Dominguez2016UsingFleet (Dominguez et al. 2016, Ann Oper Res 236:383-404)

## 1. Sentences
- L43: "The combination of these two NP-hard problems requires using heuristics and metaheuristics for real-world instances \autocite{Wei2015AConstraints,Dominguez2016UsingFleet}" -- VERIFIED.
  Evidence (Sect. 2, p.387): "the 2L-CVRP is NP-complete and also difficult to solve in practice"; exact methods reach only ~35 customers/114 items, "these limits are not reasonable for real-life practice, several heuristics and metaheuristics have also been proposed". The paper itself proposes a multi-start biased-randomized heuristic (MS-BR). Note: the combination here is 2D loading + routing (the sentence before mentions both 3L-CVRP and 2L-CVRP, so this fits).

## 2. Table row (Table 2, table:ComCP, line 138)
- Article: OK
- Problem type: 2L-CVRP -> OK (the paper calls its variant 2L-HFVRP, the heterogeneous-fleet 2L-CVRP; "2L-CVRP" is fine, or "2L-HFVRP" if you want more detail).
- Resolution procedure: H -> OK (MS-BR: biased-randomized Clarke-Wright savings + biased-randomized Best-Fit / Touching Perimeter packing, Sect. 4).
- Orientation: blank -> X. 90-degree rotation is modelled and tested (2L-UR / 2|UR|L scenario; Sect. 3: "items being loaded into the vehicles can be rotated (2L-UR) or not"). Both oriented and non-oriented cases are solved; the paper claims to be the first on the non-oriented 2L-HFVRP.
- Weight: blank -> X. Vehicle weight capacity: constraint (c) "its capacity is larger or equal than the sum of weights that it carries" (Sect. 3); vehicle types have "capacity -- in terms of maximum loading weight". Items carry weights (demand includes "weight-load capacity, length, and width"), but there is no per-item weight limit or load bearing. So: vehicle weight capacity only.
- Load balance: blank -> OK (no axle/CoG/weight distribution).
- Stability: blank -> OK (2D floor packing; items "cannot be piled up", no support constraints).
- Multi-period: blank -> OK (single-period routing; "periodically deliver" in the intro describes the company only, not the model).

Proposed row: `\tabcite{Dominguez2016UsingFleet} & 2L-CVRP & H & X & X &  &  &  \\`

## 3. Other notes
No contradictions. Relevant features the review omits: heterogeneous fleet with per-type fixed and variable costs (and unlimited vehicles per type), and packing feasibility is checked inside the savings route merge instead of in a separate two-stage scheme. This matters for a paper on truck-type choice with 3D loading. Loading is 2D, unrestricted (no LIFO/sequence), outbound distribution, no RTIs.
