# HashemiAmiri2023 (Hashemi-Amiri2023IntegratedApproach)

## 1. Sentences
- sec_litreview.tex l.21: "\textcite{Hashemi-Amiri2023IntegratedApproach} propose an integrated approach to optimize a perishable food supply chain." VERIFIED. Abstract p.1: "three-echelon perishable food supply chain (PFSC) network"; integrated supplier selection, production scheduling, vehicle routing.
- l.21 follow-up "In all of them, transport capacity is a volume, a weight or a number of units": VERIFIED for this paper. Eq. (4), p.8: sum of retailer demands D_jn on vehicle k <= Cap_k (chance constraint); case p.13: "load capacities of 15, 10, 10, 10, and 4 tons".
- sec_intro.tex l.20: "capacity constraints ... in procurement transport planning are based mainly on freight volume or the total number of loaded product units": PARTLY. The capacity is the total loaded product quantity (fits "number of loaded product units"), but it sits on the outbound distribution leg (manufacturer to retailers), not on procurement. The supplier-to-plant leg is only a cost TC_q*Y_q*TI_q (Eq. 1) with no vehicle capacity; procurement routing is listed as future work (p.16: "routing problem for procurement of raw materials at the first echelon"). Minimal option: keep as is (it is a unit-count capacity), or drop this citation.

## 2. Table 1 row (current: MS & T & & MR & V & X & & & & & & CCP)
- Supply chain: MS -> MS acceptable for the procurement leg (5 suppliers to 1 plant), but the capacitated, routed leg is SM (1 plant to 27 retailers); whole network is MM. Suggest MM, or keep MS.
- Level: T -> O. Planning horizon "is one day" (p.12-13); production start/end times in minutes, routes, time windows.
- Multi-period: blank OK (single day; multi-period listed as future work, p.16).
- Mode: MR -> OK only if VRP routes count as milk runs; they are outbound delivery routes (HCVRPTW), not supplier pickups.
- Transport capacity: V -> W (or UH). No volume anywhere; Eq. (4) sums product quantities against Cap_k, given in tons (p.13).
- Transport cost: X OK (fixed FC_k, variable VC_k, raw-material TC_q; Eq. 1).
- Inventory capacity: blank OK.
- RTIs / RTI flow: blank OK.
- Inventory costs: blank -> X (weak). Eq. (1) has "inventory cost when products are delivered ... before the time windows" (I_in, p.8); it is an earliness cost, not stock holding over time. Blank if only holding costs count.
- Safety stocks: blank OK (chance constraint Eq. 3 on production vs demand, no stock level).
- Framework: CCP -> OK; more precise "CCP|MILP" (DRCC reformulated "as a mixed-integer linear program", solved with Gurobi, WGP; abstract, p.13).

## 3. Key omission
The paper's transport model is outbound distribution; procurement transport has no capacity, no routing, no loading and no packaging/RTIs, so it is a weak example of procurement-transport capacity modelling (relevant to the sec_intro claim).
