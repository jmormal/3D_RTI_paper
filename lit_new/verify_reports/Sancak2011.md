# Sancak2011 (Sancak2011Multi-itemPolicy) verification

## 1. Sentences (sec_litreview.tex line 19)
"\textcite{Sancak2011Multi-itemPolicy} present a \ac{MILP} model to optimise procurement transport decisions in a SS \ac{SC} configuration using LTL and FTL transport methods."

- "MILP model" -- PARTLY. Paper says "solving Mixed Integer Programming (MIP) models" (p.595), and there are two models (MILS-DT and the MILS baseline). But eq. (14) makes every variable a "nonnegative integer", so strictly it is an ILP. Keeping MILP follows the paper's own wording. Optional fix: "\ac{MILP} model" -> "\ac{MILP} models".
- "procurement transport decisions in a SS SC" -- VERIFIED. "sources multiple items from a single supplier" (abstract); it optimises ordering and inbound shipment decisions.
- "using LTL and FTL transport methods" -- INACCURATE. There is only one mode: a truck is paid per shipment, "fixed cost per truck" (p.595), so it is FTL. "LTL" in the paper means a partly loaded truck that still pays "the full truck cost" (p.597). The contribution is delaying these partial loads, using safety stock to cover them. Minimal fix: "using LTL and FTL transport methods" -> "using FTL transport" (or "...FTL transport, delaying less-than-full truckloads").

## 2. Table 1 row
- Article: OK
- Supply chain SS: OK (one supplier to one manufacturer)
- Level O: OK (weekly ordering/shipment, 12- or 52-week horizon, MRP-driven)
- Multi-period X: OK (n=1..N)
- Mode FTL|LTL -> FTL (cost c per truck shipment; there is no LTL tariff)
- Transport capacity V -> UH. Capacity is a pallet count: r_i = "maximum number of pallets of item i that can fit into one truck", with trucks >= sum t_in/r_i (eqs. 12-13). The paper avoids 3D packing on purpose: "three dimensional packing problem needs to be solved. Instead..." (p.597). This matches the Diaz-Madronero2014 row (UH).
- Transport cost X: OK
- Inventory capacity blank: OK (no warehouse limit)
- RTIs blank: OK (each item has its own pallet type, but pallets are not treated as returnable)
- RTI flow blank: OK
- Inventory costs X: OK (h_i, eq. 1)
- Safety stocks X: OK (s_i parameter, constraint (5) b_in + y_in >= s_i; constraint (18) in MILS)
- Framework MILP -> ILP (all integer, eq. 14; the table uses ILP for Zhang17012024 and Hokama2026). Optionally add SIM: Monte Carlo scenarios estimate Type I/II service levels (Sec. 4.2), as in Park2015 "AM|SIM". If the author prefers the paper's own term, keeping MILP is defensible.
- Not in Table 2 (correct, since there is no C&P model).

## 3. Key points
- The review leaves out the paper's main idea: a delayed transportation policy that holds partial loads at the supplier and covers them with safety stock (FTL utilisation versus stock-out risk). The paper also bases truck capacity on pallet counts per item type, and explicitly does not solve 3D packing (p.597). Both points are useful for motivating the 3D-loading contribution.
