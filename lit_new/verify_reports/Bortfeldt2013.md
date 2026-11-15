# Bortfeldt2013 (Bortfeldt & Waescher 2013, EJOR 229:1-20), key Bortfeldt2013ConstraintsReview

## 1. Sentences (sec_litreview.tex l.39)
"\textcite{Bortfeldt2013ConstraintsReview} identify constraints for $C\&P$." -- PARTLY.
- Correct that they identify constraints: "provide a comprehensive list of constraints practically relevant to container loading" and "for the first time - introduce a scheme" to categorise them (Sec. 1). They also survey 163 papers (1980-2011) and count how often each constraint is modelled (Table 4).
- Scope is too broad. The review covers container loading only, which it treats "entirely as three-dimensional (3D) C&P problems" (Sec. 2). It does not cover C&P in general.
- Minimal fix: "identify constraints for 3D $C\&P$." (add "3D").

## 2. Table row
No row, as expected (review paper). Nothing to change.

## 3. Bonus: Table 2 columns vs. Bortfeldt's scheme
The scheme has five groups, not four (Sec. 4):
- container-related: weight limit (4.1.1), weight distribution / "load balance" (4.1.2)
- item-related: loading priorities, orientation, stacking / load-bearing (4.2.1-4.2.3)
- cargo-related: complete shipment, allocation (4.3)
- positioning, which covers multi-drop / LIFO (4.4)
- load-related: stability (vertical = static, horizontal = dynamic) and complexity (4.5)

How the columns line up:
- Orientation: matches 4.2.2. Bortfeldt frames it as a *restriction* of the six orientations. "X if rotation allowed/modelled" still works.
- Weight: **merges two separate categories.** Weight limit is container-related (4.1.1). Stacking, "also: load-bearing constraints", is item-related (4.2.3). Bortfeldt counts them separately (23 vs 25 of 163 papers).
- Load balance: matches 4.1.2 exactly, including axle weights ("uneven distributions of axle weights").
- Stability: matches 4.5.1, which covers static and dynamic stability and support.
- Multi-period: not a Bortfeldt constraint. It is a problem extension, which is fine.

Missing columns that matter for this paper:
- **Stacking / load bearing.** RTISC has a per-stack crush limit W^max (sec_model.tex sb:eq:stack-w-*, sec_pricing.tex bp:PP-*-stack-w). It also has a payload limit, but that is a different constraint. Suggestion: split Weight into "Weight limit" and "Stacking", or add a footnote saying Weight covers both. Either way, re-check the existing rows: I did not verify the other papers. For each Weight X, check whether it is a payload limit, load bearing, or both.
- Complexity (4.5.2): the stack-of-homogeneous-layers layout could be presented as a complexity constraint (easier manual loading). This is optional and better as a sentence than a column.

## 4. Key point for this paper
Bortfeldt says practical problems need several constraints at once ("The literature addressing this issue is scarce") and that exact methods with practical constraints are "not really been a research topic" (Sec. 6). This supports the RTISC motivation (exact BP with orientation + weight + stacking + stability) and could be cited for it.
