# DiazMadronero2017: Díaz-Madroñero, Mula & Peidro (2017), APM 52:527–543 (key `Diaz-Madronero2017ADecisions`)

## 1. Summary
"MRP IV": a multi-period MILP that combines MRP production planning (BOM explosion, a capacitated assembly line, backorders) with procurement transport from several suppliers to one plant. Each supplier has a pre-assigned shipping mode: FTL, routes/LTL (open routes on a time-expanded network) or milk-run (closed VRP routes). The case is an automotive seat manufacturer with 3 representative end products, daily periods, a 10-day DCI horizon and a 6-week (30-period) segment. It is solved by a rolling-horizon heuristic (MPL + Gurobi) and compared with the company's sequential, manual/spreadsheet planning. The integrated plan fills trucks better and cuts transport unit cost by 22.14%.

## 2. Our sentence (sec_litreview.tex)
"present a novel MILP model that integrates procurement, production and transport planning decisions within manufacturing systems, by employing various shipping modes such as FTL, LTL, and milk-run". **Accurate.** Two facts are missing but optional: the shipping mode is pre-assigned per supplier (§3 assumptions), and the case study uses only FTL and LTL ("there is no group of suppliers in the vicinity … to establish milk-run routes", §4). The intro's use ("joint decisions will improve supply chain performance") is supported by the comparison with the sequential approach.

## 3. Table:ComProTra row: current "MS | T | FTL|LTL|MR | V | X | X | | X | X | MILP"
| Cell | Verdict | Evidence |
|---|---|---|
| SC config MS | ✔ | many suppliers → one manufacturing plant |
| Decision level T | ✔ (keep) | the authors call these "tactical problems" (§4.2); mid-term, run weekly; daily buckets could also argue T\|O |
| Mode FTL\|LTL\|MR | ✔ (model); case uses FTL\|LTL only | sets TF, TR, TM |
| Transport capacity V | **imprecise** | Eqs. (5)–(6): `SRF = sz_i·QRF ≤ TRCAP·Y`, where load size and truck capacity are in **linear metres** (loading metres), and eq. (17) is the same for routes. It is a 1-D, per-unit space coefficient, not a volume. Keep V only if the legend defines V as "aggregate space/volume"; otherwise use a separate code (e.g. LM). Either way it is the aggregate per-unit capacity that the intro criticises, so it supports the intro claim. |
| Transport cost X | ✔ | distance, stop, loading/unloading and fixed vehicle costs |
| Inventory capacity X | ✔ | eq. (30) `INVTC ≤ WCAP` (plant warehouse) |
| RTIs blank | ✔ | none |
| Inventory costs X | ✔ | `ci_it` holding (plus backorder `cbo_it`) |
| Safety stocks X | ✔ | eq. (31) `INVTC_it ≥ SS_i` |
| Framework MILP | ✔ | MINLP product linearised (Williams), so MILP; solved by rolling horizon |

Note: the intro cites only Hashemi-Amiri2023 and Diaz-Madronero2014 for the capacity claim. DM2017 (linear metres) is a third, from the same group, and fits "freight volume or the total number of loaded product units" if loading metres count as freight volume.

## 4. Recommendation
(a) Keep the row and the sentence. If precision is wanted, change only the capacity cell (or the legend). No gap narrowing: there is no geometry, no RTIs and no closed loop. The most useful contrast for us: its truck capacity is a 1-D loading-metre sum over per-unit sizes. Our pricing replaces exactly that with stack placement.

## 5. Bib check
`references.bib` entry: title, authors, APM, vol. 52, pp. 527–543, 2017, DOI 10.1016/j.apm.2017.08.009 all match the front matter. ✔ (The `month = {12}` and `publisher = {Elsevier Inc.}` fields are harmless.)
