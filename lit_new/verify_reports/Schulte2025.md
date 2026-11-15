# Schulte2025 (Schulte2025TwoPhaseTruckLoading) verification

## 1. Sentences

**(a) l.45, "For Renault's inbound network (ROADEF/EURO challenge 2022), items are packed into stacks and assigned to trucks so as to minimise truck and plant inventory costs, with a two-phase matheuristic"**: VERIFIED.
- Inbound flow: "movement of 260,000 items from 1500 suppliers to 40 production plants" (p.105).
- Stacks: "Renault creates stacks of items, using internal stackability codes" (Sec. 2.1, p.106). Phase 1 assigns items to trucks and Phase 2 packs them (Alg. 1).
- Costs: Obj. (1) is fixed truck cost + extra-truck cost + inventory cost. "Early deliveries incur inventory costs for each day early" at the plant (Sec. 2.1).
- Method: "two-phase matheuristic for assignment and truck loading (2P-MATL)".

**(b) l.50, Research Gaps: "...consider loading constraints over several periods without closed-loop RTI management"**: VERIFIED, with one caveat.
- Horizon: "fleet of 5000 trucks over a 7-week horizon" (p.105). Each item has a "latest arrival day", each truck a fixed arrival day, and early arrival is charged per day.
- No RTIs appear anywhere (no returnable containers and no empty flows).
- Caveat: "several periods" means earliness per day. There is no inventory balance and no storage capacity. Item quantities are fixed and the truck routes are given. The wording is still accurate, so no change is needed.

## 2. Table 2 row (MBSBPP | MH | X | X | X | X | X)
- Problem type MBSBPP: OK. "can be classified as a multiple bin size bin packing problem" (Sec. 3, p.106).
- Procedure MH: OK. The paper calls it a matheuristic (MILPs + greedy heuristics).
- Orientation X: OK. Items can be "lengthwise (lw), widthwise (ww) or free" (Fig. 2). Orientation variable ω_io; non-rotatable boxes have it fixed (Eq. 38).
- Weight X: OK. Truck weight limit (41), "weight on the bottom box" (65), stack density (67).
- Load balance X: OK. Axle weights and centre of gravity per stop (Eqs. 53-57).
- Stability X: OK. Horizontal support (46-52). Stacked boxes "share identical origin and extremity for length and width" (68-71), so support is full.
- Multi-period X: OK, with the caveat in 1(b): items are assigned to trucks arriving on different days across a 7-week horizon.

## 3. Table 1 row: yes, add one
Reasons: it is operational procurement (inbound) transport, and l.50 cites it among models listed "(Table~\ref{table:ComProTra} ...)".

Proposed row:
`\tabcite{Schulte2025TwoPhaseTruckLoading} & MM & O & X & MR & 3D|W & X &  &  &  & X &  & MILP|H \\`
- **MM**: 1500 suppliers to 40 plants.
- **O**: item-to-truck assignment and packing plans.
- **X** (multi-period): 7-week horizon, with latest arrival days.
- **MR**: each truck has "a fixed route covering a set of suppliers and ending at one production plant" (Sec. 2.1), with multi-drop ordering by supplier.
- **3D|W**: 3D packing with weight and axle limits.
- **X** (transport cost): fixed truck cost c^T plus extra-truck cost c^TP.
- Inventory capacity blank: no storage limits.
- RTIs and RTI flow blank: items carry a "nested height" (stacking parameter), but there is no RTI management.
- **X** (inventory costs): per-day earliness cost c^I.
- Safety stocks blank.
- **MILP|H**: the Table 1 vocabulary, matching Grunewald's H. "MH" also works if allowed.

## 4. Key omission / contradiction
No contradiction. Schulte & Wetzel is the closest prior work: multi-day procurement transport with full 3D truck loading (support, axle weights, multi-drop). The gap sentence therefore rests only on closed-loop RTI management, plus the fact that their plant inventory is just an earliness cost with no stock balance, capacity or safety stock. Routes and quantities are also given.
