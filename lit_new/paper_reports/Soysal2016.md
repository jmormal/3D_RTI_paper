# Soysal (2016), Closed-loop Inventory Routing Problem for returnable transport items, TRD 48:31–45

## 1. Summary
A single vendor (soft-drink company, Turkey) delivers several products in full RTIs to 8 retailers under VMI and collects the empty RTIs on the same routes (closed-loop IRP, CIRP). The decisions are weekly over a 4-week horizon: delivery quantities, empty pickups, and forward and backward routes. Demand is stochastic (4 scenarios). The model is a "probabilistic MILP" (scenario-based expected cost) with load-dependent fuel cost and driver wage, plus a simulation to evaluate the plan. It is solved to optimality with CPLEX 12.6 (about 1.5 h on 576 binaries). Integrating deliveries with pickups saves 41.6% versus planning them separately, and modelling scenarios saves 11.3% versus deterministic demand.

## 2. Not cited yet
No entry in references.bib, method.bib or lit_new/references_before_new.bib.

"Seminal": it is not the first CIRP. Its Table 1 lists Liu & Chung 2009, Li et al. 2013, Deng et al. 2014 and Liu et al. 2015, all single-product and not RTI-specific. It *is* one of the first IRPs built explicitly around RTI collection, and the first multi-product, stochastic one (§1–2: "To the best of our knowledge, such an attempt has not yet been made for the CIRP"). Suggested wording: "one of the first closed-loop IRPs for RTIs", not "the first".

Predecessor of SOYSAL2023101504: they are the same author's research line. SOYSAL2023 (SEPS 86:101504) keeps the CIRP with demand uncertainty and adds:
- production in filled RTIs;
- RTI buying/production, cleaning and handling costs;
- fixed vehicle costs;
- a relax-and-fix heuristic.

SOYSAL2023's PDF is not in papers/, so I could not confirm whether it cites Soysal2016 explicitly. Treat it as a natural extension, not a confirmed one.

## 3. table:ComProTra classification
| Column | Value | Evidence |
|---|---|---|
| SC config | **SM** | §3: "single vendor which provides several product types to a set of customers"; case: 1 depot, 8 retailers (§4.1) |
| Decision level | **O** | weekly periods, 4-week horizon, routes and quantities per period |
| Transport mode | **MR** | multi-stop vehicle routes, forward deliveries and backward pickups on the same vehicle, split deliveries allowed |
| Capacity constraint | **UH** | eq. (11): Σp F + Σp G ≤ c·X, with c "capacity of a vehicle, in unit"; case: "can carry 500 fully-loaded RTIs". **An empty RTI takes the same space as a full one (no folding).** Weight enters only the fuel cost (14 kg full, 8 kg empty), not as a constraint |
| Transport cost | X | load-dependent fuel cost plus driver wage (obj. 1.iii–1.iv) |
| Inventory capacity | blank | none at customers or vendor; the vendor only has product availability n_pt (eq. 6) |
| RTIs | **S\|NF** | the RTI weights y and z are not product-indexed, so one generic crate type is used for all products; RTI variables carry a product index only for bookkeeping. No folding |
| Inventory costs | X | holding and shortage (backorder) cost at customers, counted in full RTIs |
| Safety stocks | blank | backorders with penalty, no safety stock |
| Framework | Scenario-based (probabilistic) MILP plus simulation | §3.2–3.3 |

RTI types: you could argue for "M", since RTI quantities are indexed by product p. But the physical attributes (weight, capacity use) are identical, so I recommend S.

## 4. Recommendation
**(a) Table row plus a short sentence**, placed in the RTI paragraph just before SOYSAL2023101504, so the two Soysal papers read as one line of work (2016 CIRP, then 2023 VMI with RTI production and cleaning).

Main contrast: it is a distribution IRP (vendor to retailers, routing) where truck capacity is a count of RTIs and an empty RTI fills as much as a full one. We do SS procurement with FTL, foldable RTIs, and 3D stack loading.

It does not narrow our gap: there is no geometry, no folding, no FTL and no decomposition. If anything, it supports the claim in the intro that the RTI literature measures capacity in unit counts.

Suggested sentence (new text, to fit the user's style):
"\autocite{Soysal2016ClosedLoopIRPRTI} formulate a closed-loop inventory routing problem in which a single vendor delivers multiple products in \acp{RTI} to a set of customers and collects the empties on the same routes, under demand uncertainty."

## 5. BibTeX (verified against the front matter: TRD 48 (2016) 31–45, DOI 10.1016/j.trd.2016.07.001, available online 3 Aug 2016)
```bibtex
@article{Soysal2016ClosedLoopIRPRTI,
  author  = {Soysal, Mehmet},
  title   = {Closed-loop Inventory Routing Problem for returnable transport items},
  journal = {Transportation Research Part D: Transport and Environment},
  volume  = {48},
  pages   = {31--45},
  year    = {2016},
  doi     = {10.1016/j.trd.2016.07.001},
}
```
