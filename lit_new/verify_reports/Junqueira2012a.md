# Junqueira2012a — Junqueira, Morabito & Yamashita (2012), C&OR 39:74–85 (key Junqueira2012Three-dimensionalConstraints)

## 1. Sentences (sec_litreview.tex l.39)
"propose an alternative MILP formulation using binary encoding for box position, with loading and cargo constraints to ensure the static and dynamic stability of the cargo" -> PARTLY.
- MILP / binary position encoding: VERIFIED. Abstract: "we present mixed integer linear programming models"; p.76: a_ixyz = 1 "if a box of type i is placed with its front-left-bottom corner at (x,y,z)" (0-1 ILP).
- Static and dynamic stability: VERIFIED as formulated. Sec. 3.1: vertical "also called static stability"; horizontal "also known as dynamic stability" (constraints 9-13). Caveat: only vertical stability (11) and load bearing (14) are tested in Sec. 4; horizontal/dynamic stability is never run.
- Omission: the paper's second main feature, load bearing strength and fragility (Sec. 3.2, constraint 14, in the title), is not mentioned; "loading ... constraints" is vague.
- Minimal fix: change "loading" -> "load-bearing": "...with load-bearing and cargo constraints to ensure the static and dynamic stability of the cargo".
- "the same authors integrate multidrop constraints in Junqueira2012MIP-based..." not checked here (other paper); this paper only lists multi-drop as a practical issue it does not model (p.75).

## 2. Table 2 row (l.133): SLOPP | EM | _ | X | _ | X | _
- Problem type SLOPP: OK. p.74: "3D-R-IIPP/SLOPP/SKP, according to the typology presented in [50]"; single container, maximise value (KLP).
- Resolution EM: OK. GAMS 22.7 + CPLEX 11.0, optimality gaps reported (Sec. 4).
- Orientation: blank -> X. Base model fixes orientation but p.75 says it "can be easily relaxed"; in tests "m=1 (in this case, the boxes can rotate around all axes)", with six orientation variables per box (p.80).
- Weight: X -> OK (load bearing). Constraint (14) uses box weight P_j over area l_j w_j vs admissible pressure s_i; fragility via s_i = 0. Container weight limit is only proposed as an extension ("linear knapsack constraint", p.75), not modelled.
- Load balance: blank -> OK. Weight distribution / centre of gravity only listed as a practical issue from the literature (p.75).
- Stability: X -> OK. Vertical (9-11) and horizontal (12-13), support fraction alpha_i, beta_i, gamma_i.
- Multi-period: blank -> OK. Single container, single shipment.

## 3. Key points
Contradictions: none. Omission that matters for this thesis: load bearing / fragility (pressure-based, weight-driven) is the paper's main contribution beyond stability, and it is missing from the sentence; also the models only solve moderate sizes (memory overflow above L=W=H=30 for small-box groups, p.80) and container weight limit and axle/weight distribution are not modelled, which limits direct use for full-truck loading.
