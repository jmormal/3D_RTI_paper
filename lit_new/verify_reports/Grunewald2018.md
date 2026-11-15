# Grunewald2018 verification (Grunewald, Volling, Müller & Spengler 2018, JBE 88:971-1007)

## 1. Sentences
**L21 "In contrast, ... shift orders of a single source between days to fill the trucks of an automotive inbound link, considering detailed loading constraints such as stackable load carriers, bearing load and payload, with a heuristic; ordering based on a volume or a pallet-count capacity leads to more inventory and less efficient transports."** VERIFIED.
- Shifting: "shifting load carriers from the second period" (Sect. 4). Single source to single sink on a direct link, the main leg from a consolidation centre to the OEM plant (Sect. 1, 3.1).
- Loading: stacking needs "compatible interfaces as well as a sufficiently high bearing load"; payload W (Sect. 3.1, constraint 5).
- Heuristic: "heuristic rolling-horizon procedure which relies on a wall building approach" (Sect. 6).
- Benchmarks: "very pronounced increase in inventory which on average exceeds (shifting pallet count) or matches (shifting volume)" (5.3.1.4). Conclusion: "increase the truck utilization, reduce the number of transports and lower the required inventory".
- Nuance: for the volume benchmark, inventory is about the same, not higher. If you want to be strict, change "more inventory" to "more or equal inventory". Otherwise keep the sentence as it is.

**L50 Research Gaps: "consider loading constraints over several periods without closed-loop RTI management"** VERIFIED. The model covers periods t=1..T and the heuristic uses a rolling horizon. Load carriers are never called returnable, and no empty or return flow exists. "Returnable beverage containers" appears only as an example of another industry (Sect. 6).

## 2. Table 1 row
- SS -> OK
- O -> OK. These are daily call-orders.
- Multi-period X -> OK
- FTL -> OK. Each trip has a fixed charge "independent of the truck utilization".
- 3D|W -> OK. The model uses loading metres plus walls (stacking/height) plus payload. The paper calls it a "three-dimensional multi-container loading problem".
- Transport cost X -> OK. It minimises the number of trucks as a stand-in for transport cost.
- Inventory capacity blank -> OK. The paper lists "inclusion of maximum inventory constraints" as future work.
- RTIs blank -> OK. These are standardized VDA load carriers (60 types in the data) and are never called returnable. M is defensible only if you count VDA carriers as RTIs, but F/NF cannot be set because there are no empties.
- RTI flow blank -> OK. No empty return is modelled.
- Inventory costs X -> **blank** (judgement call). The assumption is "Dominant transportation costs, no inventory costs". The objective (1) only minimises trucks. Holding costs appear only in a post-hoc economic analysis (5.3.2). Inventory is tracked (v_it).
- Safety stocks blank -> OK. The "safety capacity" is a truck-capacity margin in the benchmarks, not a stock level.
- H -> OK. Optionally use MILP|H: a MILP (1)-(11) is formulated but never solved.

## 3. Table 2 row
- SSSCSP -> OK. The paper uses this name itself (Sect. 3.3).
- H -> OK. It is wall-building (George & Robinson) inside a rolling-horizon heuristic.
- Orientation blank -> **X**. "vertical orientation is fixed; horizontal rotations of 90° are possible". The lengthwise/crosswise choice is made for each carrier type (4.1).
- Weight X -> OK. It covers the payload and the bearing load of stacked carriers.
- Load balance blank -> OK. "Weight distribution and load-securing constraints are not explicitly considered"; axle load is future work.
- Stability blank -> OK by default, but X is arguable. Stacking needs identical base dimensions, and lower rows' "utilization ... must not be smaller than that of the upper ones" (full support). There is no explicit stability or load-securing model.
- Multi-period X -> OK

## 4. Key point
No contradictions. For the RTISC paper, note that Grunewald has 3D loading over several periods but no RTI returns or empties, no inventory cost in the objective, no safety stock and no storage limit. It also shifts orders only one day ahead (two-period frozen zone).
