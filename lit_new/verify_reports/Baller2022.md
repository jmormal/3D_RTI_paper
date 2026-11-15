# Baller2022 (Baller2022OptimizingApproach) verification

## 1. Sentence (sec_litreview.tex l.21)
"optimize procurement transport in an automotive SC across multiple sources (570) to a single destination, using FTL, LTL, and courier express service as transportation methods, including the reverse flow of empty load carriers."
VERIFIED. Abstract: "German automotive factory with 570 suppliers"; Sec. 4.1: "M = {FTL, CES, LTL}"; abstract: "the reverse flow of empty load carriers" (FTL eqs. 24-25, LTL eqs. 42-45). Optional one-word fix: "courier **and** express service", which is the paper's term. Note: the paper also has LTL milk-runs ("bundling by milk-runs when LTL is applied"). The table already lists MR, so the sentence can stay as it is.

## 2. Table 1 row
- Supply chain MS: OK. 570 suppliers to one factory.
- Level O -> **T** (or T|O). Mode and frequency are "fixed for at least the next few months". Exact daily orders are left to "material and inventory management", which is outside the model. Sens. analysis: "tactical and strategic adjustments to the inbound concept". If you want to keep the O, T|O fits better because the model sets daily quantities over a 10-day horizon.
- Multi-period X: OK. "D = {1,...,10} of 10 working days", with a daily inventory balance (16-17).
- Mode MR|FTL|LTL|CES: OK. The MR is the LTL milk-run per area ("transports ... bundled by a milk-run").
- Transport capacity V|W: OK. FTL volume CapL and weight CapWL (22-23), LTL trucks V and W (28-29), CES weight CapK (26).
- Transport cost X: OK (objective eq. 1).
- Inventory capacity X: OK. Storage areas "Cap_h ... [storage places]" (eq. 18).
- RTIs blank -> **M|NF**. The paper separates "special load carriers (SLCs) and universal load carriers" (small/large), with separate rental and investment costs (C^dR, C^dI) and the f^SLC parameter. The case uses "28 universal load carriers and 419 SLCs". The model has no folding. Empty FTL returns use the same volume as the full load: f^SLC·q·d ≤ CapL·n^ec (eq. 24). (Caveat: carriers are grouped per supplier in MetaSKUs.)
- RTI flow F|E: OK. Empty returns are modelled only for SLCs (f^SLC in 24, 25, 45). They add transport cost and trucks but have no RTI stock balance.
- Inventory costs blank: OK. The objective has only "transportation costs, order costs, and load carrier costs". There is no holding cost.
- Safety stocks X: OK. "a predefined safety stock SS_i is added" (eq. 17).
- Framework MILP: OK (Gurobi 9.1).

Proposed row: `MS & T (or T|O) & X & MR|FTL|LTL|CES & V|W & X & X & M|NF & F|E &  & X & MILP`

## 3. Key omissions / contradictions
No contradiction. The paper supports "capacity is a volume, a weight or a number of units" (V|W only, no loading). Things the RTI discussion could note: only SLC empties flow back, empties are not foldable (they take the full-load volume), and the paper has no RTI inventory or closed-loop stock balance. Load-carrier cost is a rental or investment cost found from circulation days, not a decision on RTI flows.
