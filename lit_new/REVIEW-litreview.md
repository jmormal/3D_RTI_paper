# Literature review audit (sec_litreview.tex), 2026-11-09

Scope: every PDF in `papers/` (27) was read in full by one agent per paper; per-paper reports with quotes,
page/section evidence and BibTeX are in `lit_new/paper_reports/<Paper>.md`. The rest of the manuscript
(intro, problem, model, experiments, appendix) was cross-checked against the review. No .tex/.bib was edited.

Legend: **[E]** factual error, **[O]** overclaim, **[I]** internal inconsistency, **[A]** addition, **[B]** bib.

---

## 1. Factual errors and overclaims in the current text

| # | Where | Problem | Evidence / fix |
|---|---|---|---|
| 1 | Hokama2026 draft ("ignorar el empaquetado vuelve infactibles más del 83%") | **[E]** Not supported by the paper's own §4.5. 113 of 201 optimal IRP plans (56%) are packable; over all 480 instances only 23.5% yield a packable plan. 83.94% is the share of instances where *their* 2L-IRP method found a solution (the abstract appears to conflate the two). | Drop the 83% figure; state that their packing-free IRP (which still keeps area and weight caps) often yields unpackable plans: the closest published analogue to our volumetric-vs-3D result. |
| 2 | Boulaouinat2026 draft ("capacidad tarifaria") | **[E]** Capacity is **volumetric** (n ≥ V/C in m³, eq. 12–13); only the *cost* is tariff-based. Also: single period, empty return flow only, no inventory decisions. | Row cell → V. It is a real-world instance of the volumetric capacity we argue against, which is worth saying. |
| 3 | Zhang2026 draft ("capacidad por cantidad o volumen") | **[E]** Capacity is by **weight** (full and empty RTI weights vs vehicle limit). The BPC is not proven optimal (0–1.25% above Gurobi). Columns = route + pickup/delivery quantities, coupled through inventory (as ours). | Row cell → W; RTIs M\|NF; safety stocks blank (min. service level instead). |
| 4 | Xu2026 draft ("GNN guía el pricing y pricing exacto para cotas válidas") | **[O]** 3D loading is **not inside pricing**: routes are checked post hoc (heuristic, then CP with 0.1 s limit). The "exact pricing" drops 3D constraints, so it gives only a lower bound; the authors call the method a matheuristic. | Rewrite; and use it to sharpen our claim: our pricing optimises the 3D layout of the load itself. |
| 5 | Chen2025DistributionFreeFoodCLSC paragraph | **[E]** (a) Not two-stage: a single non-linear CCP. (b) SAA and distribution-free are two *alternative* linearisations (distribution-free adopted), not combined. (c) The LR separates product side (location/production/inventory) from RTI flows, not "facility-location and flow decisions". Omits uncertain production capacity. **Style:** "It's", plain "RTIs" (not `\acp`), US spelling, ~4× longer than neighbours. | Shorten to one sentence; no table row (strategic network design, MM, single NF RTI, no truck capacity). |
| 6 | GimenezPalacios2026 draft ("ILP probado en 300 instancias reales") | **[O]** Instances are *derived from* a food distributor's data, not real shipments. | ComCP row: SLOPP \| EM \| X \| X \| X \| X \| (blank). Future work names our setting (several trucks, multi-period, inventory costs): useful in Research Gaps. Their homogeneous layers at fixed floor positions resemble our stacks; one clause to distinguish. |
| 7 | Research Gaps, para after Table 1: "the specific container … are yet to be defined, as the choice of container depends on the inventory levels" | **[E][I]** Contradicts §Problem: "Every product travels in exactly one type of RTI". The container *type* is fixed; what is undecided is *how many of each* go in each truck, per period. | Rephrase (the set/quantity of boxes per truck is a decision, not the box type). |
| 8 | Research Gaps: "The key distinction … is the incorporation of 3D loading constraints" | **[O]** Needs narrowing after the new papers: Hokama2026 (multi-period inventory + 2D loading), Xu2026 (B&P with 3D-feasible routes), Lakhmi2022 and Chen2025 (foldable RTIs), Mahmoudi2020 (SS/single sender–recipient is the *common* setting in RTI models), Glock & Kim 2016 (safety stocks of products **and** RTIs). | What survives: exact 3D truck-load layouts as columns, coupled over time by product and RTI inventory, in operational closed-loop procurement with foldable multi-type RTIs. |
| 9 | Table ComCP, "Time-Dependent" column | **[O]** Implicitly only Alonso2020 and us. Hokama2026 is time-dependent (multi-period 2D loading). Alonso2020's time dependence is **unverified** (no PDF; its 4OR title is about multi-container loading with practical constraints, and GimenezPalacios, same group, does not describe it as multi-period). | Get Alonso2020 PDF and check; add Hokama to ComCP if kept. |
| 10 | GUO2024104339 sentence/row | **[O]** Unverifiable (no PDF). Old table said MINLP, current says MILP; the old sentence's "neural network for demand forecasting" matches Guo2023 (same group) and may be borrowed from it; FTL/UH cells doubtful (sibling papers Guo2023/2026 have no vehicles, or a fixed 336-RTI truck). | Get the GUO2024 PDF before submission. |

## 2. Corrected / proposed rows for Table ComProTra

Columns: SC | Level | Mode | Transp. cap. | Transp. cost | Inv. cap. | RTIs | Inv. cost | Safety stocks | Framework

**Pending rows: replace the `?` cells**

| Paper | Row | Changes vs current purple row |
|---|---|---|
| Yavrucu2025 | MM \| O \| MR \| UH \| X \| X \| M\|NF \| X \| – \| MILP | SC was MS → **MM** (2–4 suppliers, 15–35 customers); 600 RTIs/vehicle |
| Chen2025 (TITS) | MM \| O \| FTL(direct) \| UH \| X \| X \| S\|F \| X \| – \| MILP | Was S; 3 manufacturers → 12 retailers; empties folded via volume ratio in an RTI-count capacity. Also compared with DE, not only CPLEX/CG; CG is their heuristic benchmark |
| Guzman2026 | SS \| O \| – (per-container shipping cost) \| UH \| X \| X \| **S** \| X \| – (backorders) \| MILP+DRL | Was M; no trucks/FTL; empties return automatically after a fixed delay (not a decision) |
| Boulaouinat2026 | MM \| O \| FTL\|LTL \| **V** \| X \| – \| M (4–20+ types, folding not modelled) \| – \| – \| MILP+matheuristic | single period |
| Zhang2026 | MS \| O \| MR \| **W** \| X \| – \| M\|NF \| X \| – \| stochastic MILP (BPC) | inbound milk-run |
| Hokama2026 | SM \| O \| MR \| **2D\|W** \| X \| X \| – \| X \| – \| ILP (B&C + CP) | distribution IRP, no RTIs; also belongs in ComCP (time-dependent X) |

**New rows recommended** (BibTeX in the per-paper reports)

| Paper | Row | Why |
|---|---|---|
| Soysal2016 | SM \| O \| MR \| UH (500 RTIs, empty = full) \| X \| – \| S\|NF \| X \| – \| MILP (scenario) | Early closed-loop IRP for RTIs (call it "one of the first", not "seminal": earlier CL-IRPs exist); same line as SOYSAL2023; cited by Yavrucu2025, Sarmadi2026 |
| Iassinovskaia2017 | SM \| O \| MR \| UH (Q = 25 RTIs) \| X \| X \| S\|NF \| X \| – \| MILP | Core RTI-IRP; its §3 notes a 30-ft truck takes 22 pallets, more if stacked: supports our motivation |
| Lakhmi2022 | MM \| T \| FTL \| UH (Σ X/Cap_r ≤ M, folding as per-type counts) \| X \| – \| M\|F \| – \| (param) \| MILP+heuristic | Automotive, empties plant→suppliers, foldable multi-type RTIs. **The exact aggregate capacity our volumetric-vs-3D result criticises.** Weakens any "foldable is new" claim |
| Achamrah2022 (optional) | MM \| O \| MR \| UH \| X \| X \| M\|NF \| X \| – \| MILP + AIS-DRL | States foldable RTIs are not considered |

**Sentence only (no row):** Schoepf2026 (crate pooler, reverse flow only, direct trips, batch-count capacity; VMI −22% cost, −61% variance), GarciaArca2026 (simulation; supports intro: transport cost "conditioned by the filling rate"), Chen2025_b, Londono2023 ("RTIs are not collapsible", one vehicle), Zhang2015 (automotive context, dedicated vs shared, collapse mentioned), Park2015 (nesting ratio: a truck carries ≤2× empties vs fulls; the earliest single-number recognition that empties take different space), Galiullina2025 (relax-and-fix precedent on RTI flows; cite near our construction too), Guo2023 (with GUO2024), Mahmoudi2020 (umbrella review to open the RTI paragraph).

**Skip (or half a clause):** Hu2026, Sarmadi2026, Guo2026, Kim2024, Li2022 (no vehicle capacity, no gap impact).

**Clautiaux2025:** not for the lit review tables; cite in `sec_decomp` (with DantzigWolfe1960/Barnhart1998/Desaulniers2005) and `sec_branching` (with Vanderbeck2000). Pre-empt two referee points it raises: §3.6 "solving the pricing subproblem with a commercial MILP solver is unlikely to yield competitive results, even compared to a compact formulation" (answer: compact 3D model finds no incumbent beyond five periods), and §3.5 diving as the method of choice for primal solutions (position relax-and-fix against diving / restricted-master MIP).

## 3. Internal inconsistencies (existing text, not paper-specific)

1. **Model name**: intro/lit review/abstract use `\ac{RTISC}` (3D-RTISC) / `\ac{VRTISC}`; model, decomp, master, pricing, branching, experiments, conclusions and Appendix A use **3D-SCPTOP / SCPTOP**. Table rows say "This paper (\ac{RTISC})".
2. **Meyer2018TransportIndustry** is a row in Table ComProTra but never discussed in the text.
3. **Chen2025DistributionFreeFoodCLSC** is in the text but has no row (fine: recommend no row, but then trim it).
4. **Table notation**: `TO` (GUO2024) vs `T|O` (Meyer) vs `O|T` (Chitsaz); `LTL|FTL` (Sancak) vs `FTL|LTL`. Legend omits MILP, MINLP, FMOILP, ILP; "UH Unit Holding" is not self-explanatory (suggest "unit-based: number of units/RTIs per vehicle", matching the intro's wording).
5. **Opening sentence** promises three knowledge bodies (procurement transport & inventory, container loading, RTIs); there are two subsections. Figure `fig:tikz1` feeds a third input, "Modelling & Resolution Approach", that has no subsection. **[A]** Add a short paragraph on CG/B&P with loading columns: Mahvash2018, HadjSalem2026, Xu2026, Zhang2026, Chi & He (2023), Clautiaux2025.
6. "Hence, the \ac{RTISC} approach is based on a SS supply chain configuration…" does not follow from the previous sentence.
7. **Figure `fig:tikz1`**: the MILP side node hangs off RTISCBP rather than RTISC (style name `MetaHeuristic` is a leftover); "With respect \autocite{Diaz-Madronero2014AChain}" should say the volumetric benchmark (Appendix A extends DM2014). Experiments have no Díaz-Madroñero comparison as such.
8. **Abstract** promises a case study "in an automotive first-tier supplier against the company"; no such section exists in `sec_experiments.tex` (intro has a red TODO for it).
9. RTI paragraph opener: "RTIs are procured to the supplier, who loads the items and sends them to customer" (grammar; also "procured" is the wrong verb: the plant *supplies* empties, as the intro says).
10. Minor: straight quotes in the Fleischmann sentence ("procurement transport," → ``…''); "(… availability;)" punctuation in the Wäscher list; "The first mathematical programming model in a scientific journal…" for Chen1995 is a strong priority claim; Spanish `\Pending` drafts must be rewritten in English.
11. The intro claim "capacity constraints … based mainly on freight volume or the total number of loaded product units" is now much better supported: almost every RTI row is UH, Boulaouinat is V, Zhang is W. Worth citing two or three of them there.

## 4. Bibliography

- **Boulaouinat2026**: front matter says **2027**, IFIP AICT **vol. 809**, eds. Pezzotta et al.; add `volume`, `editor`; the `note` field will print.
- **Li2022 key clash**: `references.bib:363` `Li2022` is the ALNS container-loading paper; the new CG circular-packaging paper needs `Li2022HeuristicCGCircularPackaging` (rename the old one too).
- Journal names inconsistent: `Computers \& Operations Research` (Zhang2026, GimenezPalacios2026), `Computers \& Industrial Engineering` (Hokama2026) vs `Computers and Operations Research` elsewhere.
- Chen2025DistributionFreeFoodCLSC uses initials only; others use full names.
- HadjSalem2026: no PDF; all its claims and its ComCP row are unverified (`?`). Download from SciTePress (CC BY-NC-ND) or drop the row.
- Clautiaux2025 vol. 324(3) pp. 707–731 and the Londono2023/Li2022 issue numbers: inferred, check on publisher page.
- Other entries for the 12 pending keys match the papers.

## 5. Literature to obtain (found in the papers, not in `papers/`)

- Glock (2017) IJPE 183:561–569, doi:10.1016/j.ijpe.2016.02.015: RTI systematic review; pair with Mahmoudi2020 (exact data from Kim2024's reference list).
- Glock & Kim (2016) IJPE 181:24–33: safety stocks of both finished goods and RTIs (overlaps our coverage stocks).
- Hariga, Glock & Kim (2016) IJPR 54(7):1964–1979: single-vendor single-buyer product + container inventory (SS!).
- Chi & He (2023) TRE 176:103208: B&P whose subproblem handles loading (cited by Xu2026). **Check: may narrow the B&P-with-load-columns claim.**
- Xu et al. (2024) Sci. Rep., doi:10.1038/s41598-024-82534-0: cyclic pickup-and-delivery with 3D loading (cited by Zhang2026).
- Shintani et al. (2010) TRE: foldable containers (cited by Park2015); needed if foldability is presented as a feature.
- Kumar et al. (2022): RTI inventory routing (cited by Galiullina2025).
- PDFs for GUO2024104339 and Alonso2020AConstraints (items 9–10 in §1).
- Suggested search (not yet verified): integrated lot-sizing and cutting-stock literature (e.g. the Melega, de Araujo & Jans review, EJOR 2018), the closest multi-period-planning + packing body outside routing.

---

# Addendum (same day): Zotero PDFs, publisher pages and Scopus

New PDFs copied from Zotero into `papers/`: `rti/Soysal2023.pdf`, `rti/Guo2024.pdf`, `rti/Zhang2024.pdf`,
`rti/GlockKim2016.pdf`, `rti/Hariga2016.pdf`, `procurement_transport/DiazMadronero2017.pdf`
(one agent per paper; reports in `lit_new/paper_reports/`). Abstracts or full HTML of the papers with no PDF were
read on publisher pages; Scopus was queried through the UPV session. Nothing was downloaded.

## A. Corrections to rows/sentences that are ALREADY in the review

| Key | Current | Should be | Evidence |
|---|---|---|---|
| SOYSAL2023101504 | SM \| T \| MR \| UH \| X \| \| S \| X \| \| MILP | SM \| **O** \| MR \| **V** \| X \| – \| S\|NF \| X \| **X** \| MILP | 30 m³ vehicle, full crate 0.06 m³, empty 0.04 m³ (constr. 22): **volumetric**; safety stocks sized from service level (constr. 15); plans routes per period, never called tactical. It explicitly builds on Soysal2016. Sentence omits safety stocks and its relax-and-fix heuristic. |
| GUO2024104339 | MM \| TO \| FTL \| UH \| X \| X \| S\|NF \| X \| \| MILP | MM \| **O** (single period) \| **–** (no shipment mode) \| UH (10 trucks × 336 RTIs) \| X \| X \| S\|NF \| X \| – \| **MINLP** | The neural-network forecast *is* in this paper (§4.1.1), so the old sentence was right on that. The contribution (data-driven late-return penalty) is missing from our sentence. |
| Zhang17012024 | sentence: "integrating procurement of products and pickup of both filled and empty RTIs" | distribution: supplier delivers filled RTIs and picks up **empties only**; the "purchase" decision is buying **new RTIs**, not products | Row cells all correct except framework: **ILP** (authors' term). Bib: author field ends with a dangling "and". |
| Diaz-Madronero2017ADecisions | capacity "V" | linear metres (unit size × qty ≤ TRCAP) | Either define V as "aggregate space (volume or loading metres)" in the legend or add a code. Modes FTL\|LTL\|MR are in the model; the case uses only FTL\|LTL. |
| Alonso2020AConstraints | Time-dependent X, Load balance X | **Confirmed** | Springer full text: delivery dates over a planning horizon ("extension to all days of the planning horizon"), axle-weight limits and centre-of-gravity moves. Bib: Crossref gives 4OR 18(1):49–72, online 2019, so year 2020 is the volume year; OK. |
| HadjSalem2026RowColumnGenerationPacking | all `?` | abstract verified: retail DC→stores, 3-stage packing (boxes→pallets→stacks→trucks, with balancing), MILP + bounds, row generation vs column generation | Still no full text; set Problem type and constraints only from the paper. The CC BY-NC-ND PDF is on SciTePress if you want it in `papers/`. |

Also: Glock & Kim (2016) does **not** model product safety stock (only RTI safety stock and earlier RTI returns; product safety stock is named as future work). This corrects the note in the Kim2024 report.

## B. New literature that narrows the gap: must cite

| Paper | What it does | Why it matters for us |
|---|---|---|
| **Grunewald, Volling, Müller & Spengler (2018)**, *Multi-item single-source ordering with detailed consideration of transportation capacities*, J. Business Economics 88(7–8):971–1007 | Single source, multi-item, multi-period ordering; shift loads to fill fixed transport capacity at the cost of inventory; "a multi-period version of the container loading problem"; wall-building + heuristic rolling horizon; automotive inbound instances | **Closest prior work found.** SS + inbound automotive + multi-period + detailed (3D) loading + inventory/transport trade-off. No RTIs, no return flow, heuristic (no bounds). Our claim must be positioned against it. Not in Zotero. |
| **Xu, Li, Cui, Li, Du & Xing (2024)**, Sci. Rep. 14:31762, doi:10.1038/s41598-024-82534-0 | Automotive-parts cyclic (milk-run) pickup and delivery: picks up returnable boxes full of parts at suppliers, delivers empty boxes; greedy 3D loading check of each route (extreme points, 90° rotation, support area, weight); greedy + tabu | **3D loading of full and empty returnable boxes in automotive inbound** already exists, single-period and heuristic, with no inventory and no folding mentioned. Add to both tables. |
| **Moreno, Mula & Poler (2025)**, *A Conceptual Framework for Transport Requirement Planning*, LNDECT 239:610–616 | TRP framework integrating transport with production/inventory planning: FTL/LTL/MR, returnable packaging flows, detailed 3D loading plans | Same group; the conceptual frame this paper implements. Cite in intro and gap. |
| **Chi & He (2023)**, TRE 176:103208, doi:10.1016/j.tre.2023.103208 | 3L pickup CVRP; B&P with label-correcting route generation calling tree search / greedy loading checks | B&P with 3D-feasible route columns (feasibility check, not layout optimisation; single period). Goes with Xu2026 in the B&P paragraph. |
| Hariga, Glock & Kim (2016), IJPR 54(7):1964–1979 | SS lot sizing, one RTI type, FTL, truck capacity in RTIs, empties returned after random time, RTI rental; MINLP solved exactly | Closest RTI set-up (SS + FTL + product and RTI stock + number of trucks). SS + FTL + RTI is **not** new. Row: SS \| T \| FTL \| UH \| X \| – \| S\|NF \| X \| – \| MINLP |
| Glock & Kim (2016), IJPE 181:24–33 | SS JELS with RTIs; RTI safety stock, earlier returns; truck capacity in RTIs | One sentence with Hariga2016 and Glock (2017). |
| Côté, Guastaroba & Speranza (2017), *The value of integrating loading and routing*, EJOR 257(1):89–105 | Measures what is lost when loading is ignored in routing | Precedent for our "is a volumetric capacity adequate?" section. |
| Tamssaouet, Engebrethsen & Dauzère-Pérès (2023), IJPE 265:109001 | Tactical multi-item dynamic lot sizing with several transport modes, containers and item fragmentation | Procurement-transport row candidate (container capacity aggregate). |
| Irohara & Jingjie (2026), IISE Annual Conf., pp. 1172–1177 | Multi-period container loading: cargo release/deadline, transport timing, profit; MILP + SA | A time-dependent C&P entry for Table ComCP (conference). |

## C. Scopus evidence for the gap statement (UPV session, 2026-11-09)

- `TITLE-ABS-KEY((3D/container loading/loading constraint*/bin packing) AND (returnable OR reusable OR foldable OR collapsible OR "empty container*" OR "empty box*"))` → 18 docs, none on RTI procurement with truck loading (Xu 2024 is not indexed under these words).
- `TITLE-ABS-KEY((3D/container/pallet/truck/2D loading, loading constraint*) AND (inventory routing OR lot sizing OR procurement OR inbound OR multi-period OR replenishment)) AND PUBYEAR > 2012` → 33 docs; relevant: Hokama2026, Irohara2026, Moreno2025, Xu2024, Grunewald2018, Côté2017, Silva et al. 2018 (intercontinental replenishment + container loading, conference), multi-period auto-carrier loading (2018–2023).
- `TITLE-ABS-KEY((branch-and-price OR column generation OR Dantzig-Wolfe) AND (3D/container/pallet/truck loading, loading pattern*, loading constraint*) AND (inventory OR multi-period OR lot sizing OR procurement OR inbound OR returnable))` → **1 doc** (a petrol replenishment problem). Strong support for the decomposition part of the claim.
- Papers citing Grunewald2018 (5): Hariga & As'ad 2026 (RAIRO), Tamssaouet 2023, Kurpel2020 (already cited), two others; none integrates RTIs.

## D. Revised gap statement (for discussion; not written into the .tex)

Not new on its own: SS supplier–plant (Hariga2016, Grunewald2018), FTL with RTIs (Hariga2016, Lakhmi2022), multi-period inbound with detailed loading (Grunewald2018), 3D loading of full and empty returnable boxes (Xu2024), foldable RTIs in planning (Lakhmi2022, Chen2025), B&P with 3D-feasible columns (Chi & He 2023, Xu2026).
What remains: an **exact** decomposition whose columns are **3D truck-load layouts** (pricing optimises the layout), coupled over a multi-period horizon by **product and RTI inventories** in a **closed loop with foldable multi-type RTIs**, plus the **proof that volumetric plans are unloadable** at industrial scale.

---

# Applied in the .tex (2026-11-10), all in blue (`\Revised{}`, defined in Renderer.tex)

- sec_litreview.tex: errors fixed (Boulaouinat, Zhang2026, Xu2026, Hokama2026, Chen2025_b, Research Gaps container sentence,
  SOYSAL2023 "tactical", Zhang17012024 sentence, GimenezPalacios "300 real instances"); purple rows of both tables replaced by
  verified rows; SOYSAL2023/GUO2024/Zhang17012024 cells corrected; one-sentence citations added for Mahmoudi2020, Zhang2015,
  Park2015, Guo2023, Schoepf2026, GarciaArca2026, Londono2023, Galiullina2025 (Chen2025_b shortened).
- sec_decomp.tex: Clautiaux2025 + answer to "pricing with a commercial MILP solver".
- sec_branching.tex: Clautiaux2025 on branching on sums of master variables; diving vs the flow-first construction.
- references.bib (+6 entries), method.bib (+Clautiaux2025LastFiftyYearsILP).
Not applied: new table rows (Soysal2016, Iassinovskaia2017, Lakhmi2022, Achamrah2022), Addendum B papers
(Grunewald2018, Xu2024, Moreno2025, Chi & He 2023, Hariga2016, ...), bib fixes (Boulaouinat year 2027/vol. 809,
Zhang17012024 dangling "and", Li2022 key clash), gap paragraph rewording.
