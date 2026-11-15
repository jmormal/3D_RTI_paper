# DiazMadronero2014 (Diaz-Madronero2014AChain)

## 1. Sentences
- litreview l.16 "transport methods identified by ...: milk run, LTL, FTL": VERIFIED. Sec. 3: "load form or full truck load, partial load or less than load ... or milk-round" (the authors credit Hernandez et al. [57] for the explanation).
- litreview l.19 "FMOILP ... operational procurement transport planning in an automotive SC, which involves a single source and a single destination while utilising FTL": PARTLY. The SC has three levels (assembler, first-tier, second-tier; Sec. 3, Fig. 1). Only the second-tier to first-tier truck leg is modelled: "supplied by a unique full truck load second-tier supplier" (Sec. 6.1). Minimal fix: "which involves" -> "whose transport leg involves".
- Tikz_methodology "benchmark built on": VERIFIED, consistent with sec_appendix_scptop.tex ("fuzzy parameters are dropped ... rather than a maximum container count").
- (outside scope) sec_intro l.17 (algorithms beat manual planning): VERIFIED (Secs. 1 and 7: manual is "myopic", FMOILP gives lower stock and higher occupation).
- (outside scope) sec_intro l.20 "freight volume or total number of loaded product units": PARTLY. Capacity is counted in containers, not product units: "vehicle capacities ... expressed in terms of numbers of containers" (Sec. 3). Fix: "product units" -> "product units or containers".
- (outside scope) sec_model l.128 "wraps the window ... following Diaz-Madronero": INACCURATE. Constraint (9) uses D_{i,t+1} with no wrap rule. Table 7 just provides demand for t=8 in a 7-day horizon. Fix: cut "following \autocite{Diaz-Madronero2014AChain}".

## 2. Table 1 row
- Article: OK
- SC SS: OK (one second-tier supplier to one first-tier supplier)
- Level O: OK ("operational", 7-day horizon)
- Multi-period X: OK (t = 1..7 days)
- Mode FTL: OK ("based on the full truck load material pick method"; minimum occupation m = 86 containers)
- Capacity UH: OK. Eq. (6) C_kt = sum_i Q_ikt/u_i and Eq. (7) C_kt <= M~ Y_kt, where M~ is the fuzzy maximum number of containers (84-90). There is no volume or weight constraint.
- Transport cost X: QUESTIONABLE. No truck cost appears; the objective is the number of trucks z1, and the paper says truck costs "were not available have not been estimated" (Sec. 3). Keep X only if a truck-count proxy counts; otherwise leave blank.
- Inventory capacity blank: OK (no storage limit)
- RTIs blank: OK. Units are packed u_i per container, but the containers are never returnable and no empties are modelled.
- RTI flow blank: OK
- Inventory costs X: QUESTIONABLE, same reasoning. z2 counts inventory units, and holding costs are not managed. Keep X only as a proxy.
- Safety stock X: OK. Constraint (9) is I_it >= g~ D_{i,t+1}, with g~ = (0.3, 0.4, 0.5).
- Framework FMOILP: OK (defuzzified, then solved as a MILP)

## 3. Key points
- Capacity is the number of containers per truck. M~ is fuzzy because "total occupied truck capacity does not exactly match the arithmetical sum" of what each product occupies (Sec. 4). This directly motivates 3D loading and is worth citing.
- Containers are packaging only, with no RTI return loop.
- The full network is assembler, first-tier and second-tier, and only one single-source single-destination leg is optimised.
- There are product groups, order lot sizes K_jkt * l_j, and at most K trucks per period.
