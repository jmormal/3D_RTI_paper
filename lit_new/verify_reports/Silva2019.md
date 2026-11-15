# Silva2019 (Silva2019ExactProblems): verification

## 1. Sentences (sec_litreview.tex l.39)
"\textcite{Silva2019ExactProblems} study SLOPP models with 3D constraints and compare the discretised and the continuous formulations with subsequent modifications; the discretised formulation performs the best for instances with similar sized boxes, but it encounters memory limitations for large instances."

- "study SLOPP models with 3D constraints": PARTLY. They study the SLOPP **and the SKP** (abstract: "Single Large Object Placement Problem and the Single Knapsack Problem"). "3D constraints" overstates it: only the primary constraints plus rotation are kept, and "Possible additional constraints ... are not included" (p.13, Sec. 2.1). Minimal fix: "study SLOPP and SKP models with rotations" (or cut "with 3D constraints").
- "compare the discretised and the continuous formulations with subsequent modifications": VERIFIED in substance. Conclusion (p.25-26): "only exist two approaches: the discretized one ... Junqueira ... and the continous ... Chen ... further modified". They compare six MIP adaptations plus Martello's branch and bound (p.24), so "formulations" is fine.
- "discretised formulation performs the best for instances with similar sized boxes": VERIFIED (p.25: "boxes with similar dimensions, the discretized formulation ... had the best results").
- "memory limitations for large instances": PARTLY. True for LN/BR ("insufficient memory for all 15 instances", p.19), but memory also fails on small heterogeneous instances: TSAIRW with 6-7 boxes (p.22), and generated sets above 5 boxes because of the 6 rotations (p.20). Minimal fix: "for large or heterogeneous instances".

## 2. Table 2 row (l.141)
- Article: OK
- Problem type SLOPP|SKP: OK (Table 6 / abstract)
- Resolution EM: OK (six MIP formulations plus a combinatorial branch and bound)
- Orientation: blank -> **X**. Rotation constraints are modelled (Eqs. 14-19, "the only additional constraints considered are the rotation constraints", p.13), and Sec. 4.2.3 tests 0/2/4/6 rotations.
- Weight: blank OK. Weight and load bearing are only mentioned as left out of the adapted models.
- Load balance: blank OK. Same reason.
- Stability: blank OK. Same reason.
- Multi-period: blank OK.

## 3. Other points
The study covers a single container, output maximisation, and geometric constraints only (no weight, axle or stability), which is far from multi-truck procurement with RTIs. Its useful finding for the paper is that exact 3D MIPs cannot prove optimality for tight instances with more than 12 boxes in 6 h (p.25) and cannot solve challenging instances with under 20 boxes (p.13). This supports using heuristics or approximations for the truck-loading side.
