# Zhang2024 (bib key Zhang17012024)

Zhang, Chu, Che & Li (2024), "Closed-loop inventory routing problem for perishable food with returnable transport items selection", IJPR 62(1–2):501–521, doi:10.1080/00207543.2023.2275639. PDF: papers/rti/Zhang2024.pdf (from Zotero).

## 1. Summary
This is a perishable-food closed-loop IRP (PFCIRP-MR). One supplier delivers food packed in a chosen RTI type to a set of retailers over discrete periods, and picks up empty RTIs for reuse on the same routes. The RTI type affects shelf life, selling price, weight, return rate and purchase cost, so RTI *selection* is a decision. The model is an **ILP** (the authors' term, abstract and Table 1) that maximises total supply-chain profit: quality-dependent revenue minus holding, fixed and weight-based variable transport, and RTI purchasing and loss costs. It is solved with CPLEX and with a kernel-search (KS) matheuristic. There is a real strawberry case with 2 RTI types and a 5-day horizon, plus 170 random instances. KS beats CPLEX for up to 40 retailers (profit +80.03% on average in the same time).

## 2. Our sentence (sec_litreview.tex)
"formulate a perishable-food inventory-routing MILP with multiple RTI types in a SM supply chain, integrating procurement of products and pickup of both filled and empty RTIs."
- **"MILP"**: the authors call it an ILP (abstract, keywords, Table 1 "This study … ILP"). Minor; use ILP, and the table's Modelling Framework cell → ILP.
- **"integrating procurement of products"**: **[E]** Wrong. It is a *distribution* problem (supplier → retailers). The "purchasing" in the model is the purchase of **new RTIs** by the supplier (p_kt, θ_k), not product procurement. The supplier "has sufficient inventory and capacity" (assumption, §3.1), so there is no product sourcing.
- **"pickup of both filled and empty RTIs"**: **[E]** Wrong. Filled RTIs are *delivered*; only empty RTIs are *picked up* ("delivering perishable food packed by different types of RTIs … while simultaneously pick up empty RTIs", §1).
- Missing key fact: **RTI-type selection** affects food quality and revenue (the paper's core contribution); objective is profit, not cost.
- The older (removed) long version was accurate: "quantities to pack, deliver, pick up, purchase and lose … maximise total profit … CPLEX … Kernel Search".

Suggested correction (keeping wording): "formulate a perishable-food closed-loop inventory-routing ILP with selection among multiple RTI types in a SM supply chain, integrating the delivery of filled RTIs, the pickup of empty RTIs and the purchase of new ones."

## 3. Table ComProTra row check (current: SM | O | MR | UH | X | X | M\|NF | X | – | MILP)
| Cell | Verdict | Evidence |
|---|---|---|
| SC config SM | ✔ | one supplier, set of retailers N0 |
| Decision level O | ✔ (O; multi-period daily routing, 5-day case) | routing per period, each vehicle one route/period |
| Mode MR | ✔ | multi-stop routes, homogeneous fleet L |
| Transp. cap. UH | ✔ | "each with a capacity of v in terms of filled/ empty RTIs"; constraint (20) Σ(f+e) ≤ v·u. A filled and an empty RTI count the same; weight only enters the variable cost (β per kg·km) |
| Transport cost X | ✔ | fixed α per km + weight-based β |
| Inventory capacity X | ✔ | a_i (filled), b_i (empty) RTI inventory capacity at each node |
| RTIs M\|NF | ✔ M; NF by default | K types (2 in the case); no folding/collapsing anywhere in the text |
| Inventory costs X | ✔ | h_ik filled, n_ik empty holding costs |
| Safety stocks blank | ✔ | stock-outs forbidden, no safety-stock parameter |
| Framework MILP | ✘ → **ILP** | authors' own classification |

## 4. Recommendation
(a) Keep the row (fix framework → ILP) and correct the sentence as above. It does not narrow our gap: RTI-count capacity with filled = empty, no folding, no geometry, distribution not procurement. Contrast: we choose how many of each foldable RTI type go in a geometrically feasible truck; they choose *which* RTI type to pack food in.
Its Table 1 also says that Kumar et al. (2022) [the CIRP with RTIs, uncertain demand, CPLEX + DE] is one of the "Kumar 2022" references flagged by Galiullina2025.

## 5. Bib check
Entry `Zhang17012024`: title, journal, vol 62, no. 1-2, pp. 501–521, year 2024, DOI all match the front matter. **[B]** The `author` field ends with a dangling "and" (`… and Yantong Li and},`), so biber may produce an empty author or a warning. Remove the trailing "and". The key name is non-descriptive (looks like a T&F export key); optionally rename to `Zhang2024ClosedLoopIRPRTISelection` (update the two \autocite uses).
