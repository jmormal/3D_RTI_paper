# Kurpel2020 (Kurpel2020TheProblems) verification

## 1. Sentences (sec_litreview.tex l.39)
"\textcite{Kurpel2020TheProblems} introduce exact approaches to solve input minimisation and output maximisation problems for container-loading problems, considering practical constraints, such as orientation, separation of boxes and vertical stability."
- VERIFIED. Intro p.87: "we present exact approaches to solve problems dealing with multiple containers, both for input minimization and output maximization". Constraints: "orientation of the boxes, their stability, and the separation of boxes" (p.88); stability is vertical only, "formulations presented in this work deal only with the vertical stability case" (Sec 3.3.2, p.91), via a minimum base-support fraction alpha. Optional, not required: "for multiple-container-loading problems" would be more precise (the paper's point is multi-container), but the current wording is correct.

## 2. Table 2 row (l.142): `SLOPP|SBSBPP & EM & X & & & X &`
- Problem type: SLOPP|SBSBPP -> SLOPP|SSSCSP|MSSCSP|MILOPP|MHLOPP (if you want only legend codes: SLOPP|SSSCSP|MILOPP). Evidence: experiments cover single-container instances of Junqueira et al. (SLOPP, Sec 5.1), then SSSCSP and MSSCSP (Sec 5.3.1/5.3.2) and MILOPP and MHLOPP (Sec 5.4.1/5.4.2). SBSBPP (strongly heterogeneous) is never addressed; the paper says its formulation is "better suited to solve the MSSCSP and ... the SSSCSP" (p.90).
- Resolution: EM -> OK (0-1 ILP solved with Gurobi 8.1, 3600 s limit). Optional EM|H, since the upper bounds for input minimisation come from the G&R and GRMod heuristics plus set partitioning (Sec 4).
- Orientation: X -> OK (up to six orthogonal orientations, Fig. 2, Sec 3).
- Weight: blank -> OK. Weight limit and load bearing are only listed as literature requirements (p.88); not modelled.
- Load balance: blank -> OK (weight distribution not modelled).
- Stability: X -> OK (vertical stability, constraints (19)-(21), support coefficient alpha).
- Multi-period: blank -> OK.

## 3. Omissions / contradictions
No contradiction. Note: no weight, axle-load or load-bearing constraints and no dynamic stability (the paper says alpha "does not guarantee the stability of the load" under acceleration, p.92). It also models box separation (conflicting box types, constraints (16)-(18)), which no table column records. These gaps matter for truck loading with RTIs.
