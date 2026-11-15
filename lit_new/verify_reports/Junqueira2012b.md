# Junqueira2012b — Junqueira, Morabito & Yamashita (2012), Ann Oper Res 199:51–75 (key Junqueira2012MIP-basedConstraints)

## 1. Sentences (sec_litreview.tex l.39)
- "...and the same authors integrate multidrop constraints in \textcite{Junqueira2012MIP-basedConstraints}." -> VERIFIED.
  Same three authors as Junqueira2012Three-dimensionalConstraints (bib l.1082). The model is "a direct extension of the 0–1 integer linear programming model recently presented in Junqueira et al. (2012)" (p.55). Abstract: MIP "for the problem of packing rectangular boxes into a container or truck, considering multi-drop constraints". Optional spelling fix: "multidrop" -> "multi-drop" (the paper's term).

## 2. Table 2 row (l.134)
- Problem type: SLOPP -> SLOPP is acceptable (optional: ODP|SLOPP). Base model (1)–(9) minimises container length Ln to pack all boxes, which the paper calls "a strip-packing formulation" (p.56), i.e. an open-dimension problem. When boxes do not fit, (1a) maximises packed volume/value in one container -> SLOPP (few types, many copies each: m=1,5,10,20, 20–1000 boxes).
- Resolution procedure: EM -> EM|MH (or EM|H). Model (1)–(9) solved with GAMS/CPLEX (exact), but the two approaches are MIP-based decompositions: "This is the (greedy heuristic) solution returned by this procedure" (p.61, p.64); "only the solution of Part A of approach 1 ensures an exact solution ... approach 2 are heuristic" (p.69).
- Orientation: blank -> X (weak). Model assumes "their orientation is fixed" (p.54), but says this "can be easily relaxed". For m=1 test instances "the boxes can rotate around all axes", with six orientation variables (p.66). Blank is also defensible, since the main model has no rotation.
- Weight: blank -> OK. Weight limit is only "could be easily adapted" (p.58, Conclusion). It is not modelled.
- Load balance: blank -> OK. Not modelled.
- Stability: X -> OK. Constraints (4): base of box "100% supported" by boxes below or by the floor (p.56). Horizontal stability is only proposed as an extension.
- Multi-period: blank -> OK. Single container, single route, no time periods.

## 3. Omissions / contradictions
No contradiction. Key feature not shown in the table: the route is given and boxes are sequenced by drop-off (LIFO). Loading is by destination: the worker-reach parameter delta_ik, plus the rule that boxes may rest only on same- or later-destination boxes. This matters for milk-run delivery with 3D loading. Unlike the cited CAOR 2012 paper, it drops load bearing and has no weight constraints. Tests are on cubic containers and Christensen & Rousøe (2009) instances, and handle only moderate sizes (sets X, Y, Z capped at 20 positions for the literature instances). It has no RTIs and no return flows.
