# Referee report (phase review): Abstract, Introduction, Literature Review, Problem, Model

Manuscript: *An optimisation approach for supply chain procurement transport operational planning with 3D full-truckload constraints and returnable transport items* (target: Applied Mathematical Modelling).
Scope (as narrowed by the author): `sec_abstract.tex`, `sec_intro.tex`, `sec_litreview.tex` (incl. Research Gaps & Methodology, Tables 1–2, Fig. 1), `sec_problem.tex`, `sec_model.tex` (+ `tab_nomenclature.tex`). Later sections were not read or judged.
Method: I read the five sections. I compiled the manuscript in a scratch copy and read the rendered text. I extracted all 35 PDFs in `papers/` (text in `scratchpad/review_txt/`) and checked every claim against them. For papers without a PDF I used Crossref, OpenAlex and RePEc abstracts (`scratchpad/abstracts.json`). I spot-checked `lit_new/paper_reports/*.md` and `lit_new/REVIEW-litreview.md` against the PDFs. They are reliable on the papers they cover. Since that audit, though, the text has been regrouped, and that regrouping introduced new problems (§0.1). No repo file was edited.

---

## 0. Verdicts for this phase

| Section | Verdict | Why (one line) |
|---|---|---|
| Abstract | **Revise before continuing (light)** | One sentence contradicts the model ("replicated once per loading configuration" vs. the model's "no catalogue of loading configurations"). One sentence is ungrammatical, and "RTIss" renders. Two sentences to fix. |
| Introduction | **Approve with minor changes** | Two red Spanish TODOs. Parenthetical citations are used as nouns six times. "SCs)s" renders. Contribution (iv) does not acknowledge its precedents (Hokama 2026, Grunewald 2018). |
| Literature Review (incl. gaps, tables, figure) | **Revise before continuing** | A corrupted line has truncated text in the PDF (§0.1). The gap claim's lead sentence is contradicted by the next sentence. The closest prior stream (Renault/ROADEF 2022 truck loading with inventory, solved by column generation over loaded trucks) is missing. There are several table/text mismatches, and most sentences still cover one paper each. |
| Problem description | **Approve** | Clear and consistent with the model and with the lit review's "stability by construction". Two optional precision edits. |
| Model | **Approve with minor changes** | The section title says "3D-SCPTOP" while the abstract, intro and lit review say 3D-RTISC. Otherwise consistent with what the lit review and tables claim about the model. |
| **Overall** | **Revise before continuing** | Only the lit review blocks. The fixes are mostly cuts, one restored line, and four or five citations to add. |

### 0.1 Blocking defect found during the check (fix first)

`sec_litreview.tex` line 37 (the exact-methods paragraph of §2.2) ends with the literal string
`...the discretised formulation performs the best for inst ... (very long line, trimmed to 1000 chars)`.
That string is **in the file and in the compiled PDF** (page 4 of the current build). An earlier tool read a truncated line and wrote it back. The same corruption is in `lit_new/sec_litreview_before_grouping.tex`.

The lost text is the end of the Silva sentence plus the sentences on **Kurpel2020**, **Alonso2020** and **GimenezPalacios2026** (and a Spanish Pending draft on HadjSalem2026). All three are rows of Table 2 but are no longer discussed in the text. The full text survives in `git show HEAD:sec_litreview.tex`, line 37.

The same line also renders "formulation s" (from `formulation {s}`).

---

## 1. Grades (Literature Review section)

| Criterion | Grade | Score /10 | Justification |
|---|---|---|---|
| Coverage / completeness | C | 5 | The RTI side is broad (24 table rows). Missing: (a) the Renault/ROADEF-EURO 2022 automotive truck-loading-with-inventory stream (Schulte & Wetzel 2025, EJOR; Willemsen & van Rossum 2025), the closest work to both the model and the method; (b) column generation over single-container loadings (Zhu et al. 2012; Elhedhli et al. 2019); (c) single-vendor/single-buyer RTI models with FTL and product+RTI stocks (Hariga et al. 2016, PDF already in `papers/rti`); (d) integrated lot-sizing and cutting stock (Melega et al. 2018), the structural analogue of an inventory-coupled DW over packing columns. Four table rows have no text (Meyer2018; Kurpel2020, Alonso2020 and GimenezPalacios2026 through the corruption). |
| Accuracy of what is said | B− | 7 | Every sentence checked against a PDF is right in substance. Errors: Alonso2022 is cited as a heuristic but is an exact ILP + decomposition. Park2015's "to reduce empty transport costs" (the paper has no cost model). The Baller2022 row omits the paper's "reverse flow of empty load carriers". DM2017 is coded V/T but uses linear metres and daily periods. Soysal2023 is coded NF although its empties occupy 0.04 vs 0.06 m³. The Grunewald specifics cannot be checked from the abstract. Chen1995 gets a priority claim ("the first ..."). |
| Synthesis vs paper-by-paper | C− | 4 | About 31 of the ~36 sentences that carry citations describe one paper each. Only three sentences synthesise ("In all of them…", "in these models, vehicle capacity is…", the heuristics group). Parenthetical citations are used as nouns five times in §2 ("identified in (…)", "developed in (…)", "constraints in (…)", "as seen in (…)", "as in (…)") and six times in the intro. The advisor's complaint is not yet resolved. |
| Critical positioning of the gap | C | 5 | The combined claim (multi-period + 3D truck loading + closed-loop RTIs) is defensible. But the paragraph opens with "the key distinction … is the incorporation of 3D loading constraints", which the next sentence refutes by naming Grunewald and Xu. The paragraph omits Alonso2020 (multi-day truck loading with early shipment) and the Renault stream. The second paragraph's "Firstly, the loading problem takes into account different time periods" contradicts Table 2, which marks three prior works multi-period. The methodological novelty (DW with loaded-truck columns and exact MILP pricing) is not positioned at all, although the abstract and contributions (ii)–(iii) rest on it. |
| Structure / flow | C | 5 | "Three knowledge bodies" (procurement transport, container loading, RTI) vs. two subsections (procurement+RTI, container loading) vs. Fig. 1's three inputs (procurement transport, 3D container loading, modelling & resolution approach): three different taxonomies. The §2.2 paragraph is truncated. The RL "trend" sentence is irrelevant to the paper. Hokama's placement (the volumetric-vs-packing result) is good. |
| Length / balance for AMM | B | 7 | About 1,450 words of prose plus two tables and a figure, appropriate for a 6–8k-word paper. The generic C&P content (RL, online packing review, 2L-CVRP heuristics) could give way to the missing close works at no net length. Fig. 1 carries little information for its full page. |
| Consistency of the two tables | C | 5 | Details in §2.3. Legend codes are missing (MILP, MINLP, ILP, FMOILP) and one is stale (TO, BRKGA). Ordering is inconsistent (T\|O vs O\|T, FTL\|LTL vs LTL\|FTL). The F/NF rule is applied inconsistently (Park nesting = F, Soysal smaller empties = NF, three rows without F/NF). "UH Unit Holding" is undefined. The Baller and DM2017 rows contain errors. Captions sit below the tables (Elsevier puts them above). |
| Research Gaps & Methodology subsection | C− | 4 | Novelty claim not precise (lead sentence overclaims). The closest works are not handled. One paragraph contradicts its own table. The input-minimisation/output-maximisation argument is weak. The figure uses undefined labels, attaches "MILP" to the wrong node and contains "With respect (…)". |
| **Overall (Lit Review)** | **C** | **5** | The PDF-verified substance is solid. Structure, positioning and the corrupted line need one revision pass. |

---

## 2. Accuracy audit

Legend: **V** = verified against the PDF (section/table/equation given); **Va** = verified against the publisher abstract (OpenAlex/RePEc/Crossref); **I** = inaccurate or misleading; **P** = partially verified; **U** = unverifiable (no PDF or abstract available to me).

### 2.1 Sentences in §2.1 (procurement transport, inventory and RTI)

| # | Text (abridged) | Status | Evidence / note |
|---|---|---|---|
| 1 | Fleischmann et al. (2015) distinguish procurement transport vs distribution | U | Book chapter, no PDF; consistent with chapter title. Bib DOI `10.1007/978-3-642-55309-7` is the book's DOI, shared with `Stadtler2015SupplyPlanning`; use the chapter DOI. |
| 2 | Mosca et al. (2019): SS/MS/SM/MM configurations | P (Va) | Abstract: models "for various supply chain configurations"; exact labels U. |
| 3 | Transport methods (milk run, LTL, FTL) "identified in (Díaz-Madroñero 2014)" | U | Paywalled. The same three modes are in DM2017's abstract (V, p. 527). Citation used as a noun. |
| 4 | Schöneberg et al. (2010): delivery profiles at a fixed rate | U | Title consistent ("delivery profiles … area forwarding based inbound logistics"). |
| 5 | Sancak & Salman (2011): MILP, SS, LTL and FTL | Va (P) | Abstract (RePEc): single supplier, multiple items, multiple periods, per-truck charges, **postponing LTL shipments using safety stock**. That postponement is the paper's point and the sentence drops it. "MILP" U. |
| 6–7 | DM2014: FMOILP, operational, automotive, SS, FTL; minimises trucks and inventory under transport-capacity uncertainty | U | Paywalled (AMM 38:5705–5725). Consistent with title and with the model's use of DM2014's coverage-tail rule. Worth saying that DM2014 is in the target journal and is the model this paper extends (Fig. 1 says so; the text does not). |
| 8 | Integrated procurement transport and production: Hein (2016); DM2017 with FTL, LTL, milk-run; Chitsaz (2019) as an assembly routing problem | V / Va | Hein: abstract (supply vehicle routing + production). DM2017: abstract p. 527, "different shipping modes (such as full-truckload, less-than-truckload and milk-run)". Chitsaz: abstract "assembly routing problem (ARP) … routing of vehicles collecting materials from suppliers". |
| 9 | Baller et al. (2022): automotive, 570 sources → 1, FTL/LTL/CES | Va, **incomplete → row I** | Abstract: "570 suppliers and 3927 SKUs", CES ✓. It also lists constraints on "**truck utilization** … and the **reverse flow of empty load carriers**". Those are an RTI return flow and a minimum-fill (FTL-floor-like) constraint, both relevant here. Table 1 leaves its RTI and RTI-flow cells blank. |
| 10 | Hashemi-Amiri et al. (2023): integrated approach for a perishable food SC | U | Vague. The title is about supplier selection, scheduling and routing with distributionally robust chance constraints. A candidate for dropping (§6). |
| 11 | "In all of them, transport capacity is a volume, a weight or a number of units" | P | True for the cited set, with one caveat: DM2017 measures capacity in **linear metres** (V, constraint (5): "load size (in linear meters)"). Define V broadly in the legend. |
| 12 | Grunewald et al. (2018): shift orders of a single source between days to fill the trucks of an automotive inbound link; heuristic | Va | Abstract (RePEc): "shifting the load to fill the inflexible capacity of prior transports … multi-period version of the container loading problem … wall building … heuristic rolling horizon … real inbound case from the automotive industry". |
| 12b | "… considering detailed loading constraints such as stackable load carriers, bearing load and payload" | U | Not in the abstract. Check the full text before submission. |
| 12c | "ordering based on a volume or a pallet-count capacity leads to more inventory and less efficient transports" | P/U | Abstract: compared "to period-by-period planning and two benchmarks with **aggregated capacity models** … cost savings are possible". "Volume or pallet-count" and "more inventory" are U. This is also a precedent for contribution (iv). |
| 13 | Moreno et al. (2025): TRP framework incl. returnable packaging and 3D loading | U | No abstract on Crossref (LNDECT 239:610–616). Same group. |
| 14 | "RTIs are procured to the supplier, who loads the items and sends them to customer" | wording | "procured to" is wrong; the intro says the plant *supplies* empties. Article missing ("to the customer"). |
| 15 | Zhang et al. (2015): dedicated vs shared via CMCs; analytical model of pipeline inventory, safety stock, empty transport | V | Abstract p. 234 ("In dedicated mode, every parts supplier uses his own packaging; while in shared mode, packages can be shared"); CMC p. 234; §4.1.1 pipeline, §4.1.2 safety inventory, §4.2 transport. Renders "RTIss" (`\acp{RTI}s`). |
| 16 | Park & Kim (2015): fleet sizing, SM, "empty RTIs nest to reduce empty transport costs" | **I (partly)** | SM ✓ (one component plant → n assembly plants). Nesting ✓ (Table 1, factor F "Nesting ratio … 1~2"). But the paper has **no cost model**: nesting enters the fleet-size formula (eq. 4) through shipment size. Cut "to reduce empty transport costs". |
| 17 | Na et al. (2019): how many RTIs a SS SC [needs], one-time packaging when none available | Va | Abstract: "a single supplier adopts returnable packages … to a single recipient. If a returnable package is not available, then an expendable package will be used". The verb is missing ("needs"). Simulation ✓. |
| 18 | Lakhmi et al. (2022): return of empties plants→suppliers, MILP, capacity = number of RTIs of each type | V | Abstract; §3: "the capacity of trucks for loaded and empty RTIs can be different if the RTIs are collapsible (foldable)". MILP + greedy ✓. |
| 19 | Guzmán et al. (2026): MILP + DRL for production and reusable/disposable containers at a 2nd-tier automotive supplier | V | Abstract; Table 2 (Shipmax, StorFmax, Ctransp). |
| 20–21 | Soysal et al. (2023): operational multi-period closed-loop VMI, agro-food, SM, empties returned for cleaning | V | Abstract ("fruit and vegetable distribution network"); Table A.1; "Plastic crates can be used again after cleaning". "Operational" is the authors' (our) label; the paper never uses it. Omits its relax-and-fix heuristic, which is a precedent for the paper's own construction. |
| 22 | Guo et al. (2024): two-tier CMC network; empties hub → suppliers → customers → regional CMCs | V (incomplete) | §3 (pp. 4–5) matches nearly verbatim. Omits the paper's actual contribution (a data-driven penalty scheme for late returns, MINLP). "model **a** two-tier". |
| 23 | Zhang et al. (2024): perishable-food IRP, ILP, multiple RTI types, SM, delivery of filled RTIs, pickup of empties, purchase of new RTIs | V | Abstract ("integer linear programme"); §3 ("capacity of v in terms of filled/ empty RTIs"); notation p_kt "Quantity of new RTI type k purchased". Omits its core feature, RTI *selection*. Bib author field ends with a dangling "and". |
| 24 | Londoño (2023), Yavrucu (2025) collect empties; Chen (2025) RTIs shared between manufacturers; capacity = number of RTIs or volume | V | Londoño §3: "capacity defined in RTI units … (the RTIs are not collapsible)". Yavrucu Table 2: ϕ = 600 pcs, empty and full alike. Chen §III: "ratio of volume between an empty RTI and a full RTI … since the empty RTI can be folded". **Chen 2025 is a multi-period closed-loop model with foldable RTIs** and the sentence hides that. |
| 25 | Xu et al. (2024): cyclic pickup-and-delivery, full boxes collected, empties delivered, greedy 3D check, no inventory, empties same space | V | Problem formulation; assumption 3; Table 7 ("Can be folded: no" for all five types). Not mentioned: Table 7 also gives **per-type stacking-layer limits**, the closest analogue to this paper's per-stack crush limit. |
| 26 | Boulaouinat et al. (2026): empty packaging plants→suppliers, automotive, FTL vs LTL, single-period MILP, trucks from volume | V | Abstract (Stellantis); §3 "At the beginning of each planning period"; eqs. (12)–(13), n ≥ volume/capacity. |
| 27 | Zhang et al. (2026): multi-period milk-run, pickup/delivery, RTIs, stochastic demand, BPC; columns = routes coupled through inventory; capacity = weight | V | Abstract; §1 ("the pricing subproblem cannot directly generate columns…"); Table 2 (C_v, WM_n, WR_n); eq. (2g). |

### 2.2 Sentences in §2.2 (container loading)

| # | Text (abridged) | Status | Evidence / note |
|---|---|---|---|
| 28 | Wäscher et al. (2007): five criteria | V (standard) | Matches the typology. |
| 29 | SLOPP/MILOPP (output) and SSSCSP/SBSBPP/MBSBPP (input) | V | Correct Wäscher names. MILOPP appears only in "This paper" and is never used for a cited paper. |
| 30 | "The first mathematical programming model in a scientific journal … (Chen et al. 1995)" | **I (overclaim)** | U as a priority claim. Write "One of the first". Citation used as a noun. |
| 31 | Junqueira et al. (2012, COR): binary encoding; "static and dynamic stability" | U | The title says "cargo stability and **load bearing**". The sentence drops load bearing, which is the feature closest to this paper's crush limit. |
| 32 | "the same authors integrate multidrop constraints in (…)" | V (title) | Citation used as a noun. |
| 33 | Bortfeldt & Wäscher (2013) identify constraints | V (title) | — |
| 34 | Paquay et al. (2016): MILP, MBSBPP, rotation, load bearing, weight distribution, stability, fragility | Va | Abstract lists stability, fragility, weight distribution, rotation and MBSBPP. "container load bearing" is not in the abstract (U). |
| 35 | Mahvash et al. (2018): CG for SBSBPP; columns = single-bin loading configurations | Va | Abstract. It is a CG-based **heuristic** (heuristic pricing); say so, because it is the closest packing precedent for the paper's columns. |
| 36 | Silva et al. (2019): discretised vs continuous … "for inst ... (very long line, trimmed to 1000 chars)" | **I (corrupted)** | See §0.1; renders "formulation s". |
| — | [Kurpel 2020, Alonso 2020, Giménez-Palacios 2026] | **missing** | Text lost; they are in Table 2. Restore from HEAD. Alonso2020 (V, 4OR §2): "delivery date within a planning horizon, usually 1 week … can be received earlier, if that helps to fill up a truck"; objective "minimize the total number of trucks"; layer-homogeneous pallets. Giménez-Palacios (V): abstract; §2 calls their problem "two-dimensional pallet placement with one-dimensional layer stacking", which is exactly this paper's stack representation; §8 future work: "point-to-point transportation … multi-period planning and inventory-related costs". That is a published statement of this paper's gap. |
| 37 | Junqueira et al. (2013): MILP for 3L-CVRP with loading, cargo, multidrop | Va | Abstract (vertical stability, multidrop, load bearing). |
| 38 | "requires using heuristics and metaheuristics … as seen in (Wei 2015; Domínguez 2016; Alonso 2022)" | **I for Alonso2022** | Alonso et al. (2022) abstract: "an integer linear model … a more efficient decomposition procedure … a constraint is added to the relaxed problem to cut off the infeasible integer solution". That is an exact decomposition, not a heuristic. Wei (VNS) and Domínguez (biased randomisation) ✓ by title. |
| 39 | Ali et al. (2022) classify offline packing approaches | V (title) | Peripheral (§6). |
| 40 | RL for C&P (Que 2023; Zhao 2022) | V (titles) | Irrelevant to the paper (§6). |
| 41 | Hokama et al. (2026): define the 2L-IRP; 88 of 201 optimal plans without packing cannot be packed | V | §4.5: "only 56.22% of the instances (113 out of 201 instances) … have a feasible packing solution". Precision: their packing-free IRP still keeps **area and weight** capacities (their constraints (7)). Saying so makes the analogy with the volumetric relaxation exact. |

### 2.3 Research Gaps & Methodology sentences

| # | Text | Status | Note |
|---|---|---|---|
| 42 | "The key distinction … is the incorporation of 3D loading constraints … to model transport capacity" | **I (overclaim)** | Refuted by sentence 43 (Grunewald, Xu) and by Table 2 (Alonso2020, Giménez-Palacios, Xu). |
| 43 | "no previous work plans procurement transport over multiple periods with 3D truck loading and closed-loop RTI management: Grunewald and Hokama … Xu … remaining models … (Table 1)" | P | True as a combination. Incomplete: Alonso2020 (multi-day truck loading) and the Renault/ROADEF 2022 stream (§3) are not named. Baller2022 has a reverse flow of empty load carriers (aggregate capacity only). |
| 44 | "Firstly, the loading problem takes into account different time periods." | **I** | Contradicts Table 2: Grunewald, Alonso2020 and Hokama are marked multi-period. |
| 45 | "the number of containers of each type … is yet to be defined, as it depends on the inventory levels" | V | Consistent with §3 and the model (the earlier error about the container *type* has been fixed). |
| 46 | "we simultaneously solve an input minimisation and output maximisation problem … output maximization comes from the FTL and the transport costs" | weak | The FTL floor is a minimum-fill constraint, not an output-maximisation objective. In Wäscher's terms the item set is itself a decision. |

### 2.4 Table 1 (ComProTra) cell audit

| Row | Status | Issues |
|---|---|---|
| Schöneberg 2010 | U | — |
| Sancak 2011 | Va | Multi-period X ✓, SS ✓, safety stock X ✓ (abstract: postponement "by drawing on safety stock"); FTL/LTL ✓. Write `FTL\|LTL` for consistency. |
| DM2014 | U | UH unverified. |
| Zhang 2015 | V | MM, T, AM, X cost, safety X ✓. RTIs "M" has no F/NF (paper: "collapse" mentioned, not modelled → M\|NF or define). |
| Park 2015 | V | M\|F stands only if F is defined to include *nesting* (Table 1 factor F); see legend fix. |
| Hein 2016 | Va (partial) | — |
| **DM2017** | **I** | Decision level T → **O** (daily periods, 10-day horizon run weekly, case-study §). Capacity V is really **linear metres** (constraint (5)); define V as "aggregate space (volume or loading metres)". Inventory capacity X ✓ ("capacitated warehouses"), safety X ✓. |
| Grunewald 2018 | P | SS, O, multi-period, FTL, H ✓ by abstract. "3D\|W", "inventory costs X" plausible, U. |
| Meyer 2018 | Va (partial) | T\|O ✓ (abstract: "tactical planning and the operational controlling"). **Not discussed in the text**: add a clause or drop the row. |
| Chitsaz 2019 | Va | `O\|T` → `T\|O` (ordering). "V" doubtful for an ARP (vehicle capacity in units) — U. |
| Na 2019 | Va | SS, SIM ✓. |
| **Baller 2022** | **I** | RTI and RTI-flow cells blank, but the abstract lists "the reverse flow of empty load carriers" → RTI flow ≥ E (likely F\|E). Inventory costs blank is suspicious for a model "reducing the as-is total cost" with storage constraints — U, check the PDF. |
| Lakhmi 2022 | V | ✓ |
| Hashemi-Amiri 2023 | U | — |
| **Soysal 2023** | V / **inconsistent** | V ✓ (30 m³; 0.06 full vs 0.04 empty). Under the F rule applied to Park (nesting → F), smaller empties should be S\|F; or code by "foldable" strictly and then Park becomes NF. Pick one rule. Cell "S {\|NF}" renders "S \|NF". |
| Guo 2024 | V | MM, O, UH (10 trucks × 336 RTIs), inventory capacity X, MINLP ✓. |
| Zhang 2024 | V | ✓ |
| Xu 2024 | V | ✓ (MS, MR, 3D\|W, M\|NF, F\|E, GTS). |
| Yavrucu 2025 | V | ✓ |
| Chen 2025 | V | ✓ (S\|F, UH with volume ratio). |
| Guzmán 2026 | V | "S" without F/NF → S\|NF. |
| Boulaouinat 2026 | V | "M" without F/NF → M\|NF (folding not modelled). |
| Zhang 2026 | V | ✓ |
| Hokama 2026 | V | ✓ |
| This paper | V vs model | SS, O, multi-period, FTL, 3D\|W, cost X, no inventory capacity, M\|F, F\|E, inventory costs X, safety X ✓ against `sec_model.tex`. "3D" is stack-based: 2D floor placement of stacks of whole layers (eqs. nonov-x1…cont-y, height). |

Legend problems: "TO" is defined but unused (write T\|O). MILP, MINLP, ILP and FMOILP are not defined. "UH Unit Holding" is opaque; use "UH (number of units/RTIs per vehicle)". Formatting is inconsistent ("O Operational" vs "T (tactical)"). The F/NF rule is undefined (see Soysal/Park).

### 2.5 Table 2 (ComCP) cell audit

| Row | Status | Issues |
|---|---|---|
| Chen 1995 | U | — |
| Junqueira 2012 | U | Weight X is presumably load bearing; the legend does not say what "Weight" means (payload vs load bearing vs axle). |
| Paquay 2016 | Va | ✓ |
| Mahvash 2018 | Va | ✓ (rotation, CG). |
| Grunewald 2018 | P | Multi-period ✓, H ✓; Weight X U. |
| Kurpel 2020 | U | Row present, text lost. |
| Alonso 2020 | V | SSSCSP (min trucks), GRASP, weight (axles), load balance (centre of gravity), stability, multi-period ✓. Orientation blank ✓. Row present, text lost. |
| Xu 2024 | V | ✓ (90° rotation, weight, support area). |
| Giménez-Palacios 2026 | V | SLOPP (single truck, max volume), ILP, axle weight, stability ✓. Orientation X: boxes may rotate on pallets, pallets have fixed orientation; OK. Row present, text lost. |
| Hokama 2026 | V | ✓ |
| This paper | V vs model | Orientation (two floor orientations) ✓, Weight (payload + per-stack crush) ✓, Stability (by construction) ✓, multi-period ✓, no axle balance ✓. |

Legend: "BRKGA" is defined but no row uses it (Gonçalves 2013 was cut). Consider a "Load bearing / stacking limit" column: it is this paper's distinctive constraint, and Junqueira 2012, Paquay 2016 and Xu 2024 (stacking layers) have it.

---

## 3. Gap claim stress test (hostile referee)

**Claim as written (§2.3):** "no previous work plans procurement transport over multiple periods with 3D truck loading and closed-loop RTI management". The lead sentence says the key distinction is 3D loading itself.

**Verdict:** the *combination* claim survives. It survives only because of (a) the closed loop with folded empties and RTI inventories at both nodes and (b) the exact decomposition with certified bounds. The lead sentence and the "first … time periods" sentence do not survive.

| Closest work | What it already does | Handled in text? | Threat |
|---|---|---|---|
| **Renault / ROADEF-EURO 2022 truck loading**: Schulte & Wetzel (2025, EJOR 322(1):105–120); Willemsen & van Rossum (2025, TRISTAN XII, CG heuristic); challenge subject Nguyen, Khatouf & Serrano (2022) | Automotive inbound supplier→plant. Items packed into **stacks**, stacks loaded into trucks with fixed arrival dates. Objective: **trucks + plant inventory from early arrivals**. Practical loading constraints (weight, axles, stacking). Willemsen & van Rossum: "In a master problem, we select a set of **loaded trucks** … In the pricing problems … truck loadings are constructed" (heuristic labelling pricing, assignment-model lower bound). | **No** | **High.** It is the same physical problem minus RTIs and return flow, and the same decomposition idea (columns = loaded trucks) solved heuristically. A C&P or automotive referee will know it. What survives: closed-loop folded empties coupled through RTI stocks, multi-period inventory balances with lead time and coverage stock, exact MILP pricing with B&P and certified bounds. |
| Grunewald et al. (2018) | SS, multi-item, multi-period, automotive inbound, detailed loading, inventory–transport trade-off; compared against aggregated-capacity benchmarks | Yes (named) | Medium. Also a precedent for contribution (iv) (aggregated capacity vs detailed loading); not acknowledged there. |
| Alonso, Alvarez-Valdes & Parreño (2020) | Multi-day point-to-point truck loading; products may ship early to fill trucks; minimise trucks; layer-homogeneous pallets; axle weights | **No** (text lost; Table 2 only) | Medium. Add to the "loading over several periods without closed-loop RTI" list. |
| Giménez-Palacios et al. (2026) | Mixed-dimensional loading (2D placement + 1D homogeneous-layer stacking), exactly this paper's representation; future work names multi-period point-to-point with inventory costs | No (text lost) | Low; it *supports* the gap. Use it. |
| Hokama et al. (2026) | Multi-period IRP with 2D loading; 88/201 packing-free optimal plans unpackable | Yes | Medium for contribution (iv). The text handles it well ("closest result"). Note that their packing-free model keeps area and weight caps, which is exactly a volumetric relaxation. |
| Xu et al. (2024) | 3D loading of full and empty returnable boxes, automotive inbound, stacking-layer limits per type | Yes | Low–medium (single period, no inventory, non-foldable, heuristic). |
| Zhang, Wang & Zhou (2026) | Multi-period inbound milk-run with RTIs, inventory; **branch-price-and-cut with columns coupled through inventory**; weight capacity | Yes (as an RTI paper) | Medium for the *method* claim: B&P with inventory-coupled columns exists. The difference is that the columns are routes, not 3D layouts. The text should draw this contrast in §2.3. |
| Baller et al. (2022) | Automotive inbound MILP with **reverse flow of empty load carriers**, truck utilisation constraints, storage places | Partly (row and sentence omit both features) | Low–medium: weakens "closed-loop RTI" exclusivity in automotive inbound, but capacity is aggregate. |
| Hariga, Glock & Kim (2016); Glock & Kim (2016) | **SS**, **FTL only**, truck capacity k RTIs, cost per truck regardless of fill, product + RTI inventories, RTI safety stock | **No** (PDFs in `papers/rti`) | Low for novelty, high for credibility: an RTI referee will ask why the canonical SS+FTL+RTI model is absent. |
| Lakhmi et al. (2022); Chen et al. (2025) | Foldable RTIs with different truck capacity full vs empty; Chen is multi-period closed loop | Lakhmi yes; Chen's folding hidden | Low, provided foldability is not presented as new (it is not, explicitly). Do not imply it. |
| Mahvash et al. (2018); Zhu, Huang & Lim (2012); Elhedhli, Gzara & Yildiz (2019) | Column generation where a column is one container/bin loading | Mahvash only | Medium for the method claim. "Column = complete truck layout" is classical in multiple-container loading. The novelty is exact MILP pricing of a stack layout inside an inventory-coupled multi-period master. |
| Melega, de Araujo & Jans (2018) review of integrated lot-sizing and cutting stock | Multi-period lot sizing coupled with cutting patterns as columns: structurally the same DW (patterns per period, linked by inventory) | **No** | Medium, from an OR/C&P referee. One sentence and one citation neutralise it. |
| Côté, Guastaroba & Speranza (2017) | Measures what is lost when routing ignores loading | No | Low; precedent for the "is a volumetric capacity adequate?" question. |

**Overclaims to remove or qualify**

1. §2.3 "The key distinction … is the incorporation of 3D loading constraints". Make it the combination.
2. §2.3 "Firstly, the loading problem takes into account different time periods". Cut it.
3. §2.2 "The first mathematical programming model in a scientific journal" (Chen 1995) → "One of the first".
4. Intro contribution (iv): "We show that the VRTISC … yields plans … that cannot be loaded". Fine as this paper's demonstration, but add "as Hokama et al. (2026) found for 2D inventory routing", or similar, so it does not read as first-ever.
5. "3D": the model places stacks on the floor in 2D and counts whole layers vertically (Giménez-Palacios call this "mixed-dimensional"). Keep the intro's qualifier "stack-based" in §2.3 and in Table 1's legend ("3D: stack-based 3D loading"), otherwise a C&P referee will contest "3D" vs Hokama's "2D".

---

## 4. Internal consistency (in-scope sections only)

1. **Model name.** Abstract, intro and lit review (both tables, Fig. 1) use `\ac{RTISC}` = "3D-RTISC"; `sec_model.tex` line 1 is titled "The 3D-SCPTOP formulation". The intro roadmap says "Section 4 describes the 3D-RTISC MILP formulation". Pick one. The commented (`%`) abstract also uses "3d-scptop".
2. **Abstract vs model.** The abstract says "the loading subproblem … is replicated once per loading configuration". The model says "there is no catalogue of loading configurations" and that rows are replicated per truck (g,k,t). Fix the abstract ("replicated once per truck and period").
3. **"Three knowledge bodies"** (procurement transport & inventory, container loading, RTI) ≠ subsections (2.1 procurement + RTI, 2.2 container loading) ≠ Fig. 1 inputs (Procurement Transport, 3D Container Loading, Modelling & Resolution Approach).
4. **RTI supply direction.** Intro: "the manufacturing plant supplies empty RTIs to its supplier". Lit review: "RTIs are procured to the supplier". Align with the intro.
5. **Capacity wording.** Intro: capacity "based mainly on freight volume or the total number of loaded product units". Lit review: "a volume, a weight or a number of units" (Zhang 2026 is weight). Add "weight" in the intro, or cite Table 1.
6. **Stability.** The lit review's "vertical stability ensured by construction (Section 3)" matches `sec_problem.tex` ("makes the stacks self-supporting, so no vertical-stability constraint is needed") ✓.
7. **Cost.** `sec_problem.tex`: "the cost is the number of dispatches plus the inventory held". The model charges holding cost on full (erected) RTIs only (`ic_{gn} I_{gnt}`); folded stock `Ie` is free. Light fix: "plus the product inventory held".
8. **"Full".** The problem says "a trailer may be dispatched only if it is full". The model requires a fraction α (0.55 in the example) of volume *or* payload. Consistent once the model is read, but a reader of §3 alone is misled. Consider "only if it is full (in the sense of Section 4)".
9. **Table 1 "This paper" row and Table 2 row** are consistent with the model (checked cell by cell in §2.4–2.5).
10. **Fig. 1** introduces "Volumetric Check", "Size Ladder" and "36-Instance Benchmark", none of which is defined in any in-scope section. "MILP" hangs off 3D-RTISC-BP instead of 3D-RTISC. "With respect (Díaz-Madroñero …)" lacks "to". The tikz style name `MetaHeuristic` for "Column Generation" is a leftover (invisible, harmless).
11. **Red TODOs in the intro** (Spanish): "Comentar diferencias entre BP y CF para el 3d" and "Añadir algo vs company procedures". These are placeholders for content from later sections; they must be filled or removed before submission.
12. **Rendering defects in scope:** "RTIss" (abstract and §2.1: `\acp{RTI}s`); "Supply Chains (SCs)s" (intro: `\acp{SC}s`); "performance(Díaz-Madroñero" (missing space, intro); "formulation s" and the truncation marker (§2.2); "S |NF" (Table 1); `Zhang17012024` bib author field ends in "and". biblatex prints disambiguating initials ("C. S. Chen, S. M. Lee", "Q. Zhang", "Y. Zhang", "K. Zhang"); consider `uniquename=false, uniquelist=false`.
13. **Elsevier layout:** table captions are placed below Tables 1–2. Elsevier/CAS puts captions above. `tablenotes` is used outside `threeparttable`; it compiles, but wrapping each table in `threeparttable` is the intended use.

---

## 5. Prioritised fixes (minimal edits to the author's words)

### Must-fix (before continuing)

1. **Restore line 37 of `sec_litreview.tex`** (§0.1). Take the tail from `git show HEAD:sec_litreview.tex` (line 37), starting at "…the discretised formulation performs the best for instances with similar sized boxes, but it encounters memory limitations for large instances. \autocite{Kurpel2020TheProblems} introduce exact approaches…" through the Alonso2020 sentence. Change `\autocite{Kurpel…}` / `\autocite{Alonso…}` to `\textcite`. Replace the Spanish Giménez-Palacios draft with a translation of its own words:
   `\textcite{GimenezPalacios2026IntegratedPalletTruckLoading} integrate the selection of pallets of several sizes and the loading of the truck with axle weight and stability through an ILP tested on 300 instances derived from real data.`
   Drop the HadjSalem2026 draft (no PDF, no row). Also fix `formulation {s}` → `formulations`. Repair `lit_new/sec_litreview_before_grouping.tex` too, or delete it.
2. **Gap paragraph, lead sentence (line 48).** Cut and lightly edit, keeping the author's words:
   "The key distinction of the \ac{RTISC} model compared to the existing literature is the incorporation of 3D loading constraints, with vertical stability ensured by construction (Section~\ref{sec:problem}), ~~to model transport capacity with a view to reducing the likelihood of infeasible outcomes~~ **into multi-period procurement transport with closed-loop \ac{RTI} management.**"
   Then, in the next sentence, extend the existing list: "\textcite{Grunewald…}**, \textcite{Alonso2020AConstraints}, \textcite{SchulteWetzel2025}** and \textcite{Hokama…} consider loading constraints over several periods without closed-loop \ac{RTI} management, …".
3. **Add the Renault/ROADEF 2022 stream** (Schulte & Wetzel 2025; optionally Willemsen & van Rossum 2025) to §2.2. Suggested one sentence, placed after Hokama:
   "For Renault's inbound network, items are packed into stacks and loaded into trucks with fixed arrival dates so as to minimise trucks and the plant inventory of early arrivals \autocite{SchulteWetzel2025}, also by column generation over loaded trucks with heuristic pricing \autocite{WillemsenVanRossum2025}."
   Without it the method claim is exposed.
4. **Cut the contradiction in §2.3, para 2 (line 107–108):** delete "Firstly, the loading problem takes into account different time periods. Therefore," and start "Firstly, the number of containers of each type (small items or boxes in the $C\&P$ literature) loaded in each truck is yet to be defined, as it depends on the inventory levels of each product." Also "packaging literature" → "$C\&P$ literature".
5. **Fix factual errors.**
   (a) Line 41: remove `Alonso2022TheRevision` from the heuristics list ("as seen in \autocite{Wei2015AConstraints,Dominguez2016UsingFleet}"). If kept elsewhere, describe it as an integer model solved by decomposition.
   (b) Line 23 (Park): cut "to reduce empty transport costs" → "where empty \acp{RTI} nest."
   (c) Table 1, Baller row: fill RTI flow (at least E; F\|E if the PDF confirms). Append to the Baller sentence ", including the reverse flow of empty load carriers".
   (d) Table 1, DM2017 row: decision level O (or T\|O); define V in the legend as "aggregate space (volume or loading metres)".
   (e) Line 36: "The first mathematical programming model" → "One of the first mathematical programming models".
6. **Abstract:** "…is replicated once per loading configuration…" → "…is replicated once per truck and period…". Repair the broken sentence by cutting: "We reformulate it by Dantzig-Wolfe decomposition, with the truck configuration as the column~~ generated taking into account the~~**: every** geometric, stacking, ~~weight~~ crush limit, maximum payload and full-truckload constraint lives inside one pricing problem." Fix `\acp{RTI}s` → `\acp{RTI}`.
7. **One model name** across abstract, intro, lit review, Tables 1–2, Fig. 1 and the `sec_model.tex` title.

### Should-fix

8. **Synthesis (advisor's point), by reordering and cutting rather than rewriting.**
   §2.1 RTI paragraph: reorder into three adjacent groups, each closed by the author's existing synthesis clause.
   - (i) Strategic/analytical automotive (Zhang 2015, Park 2015, Na 2019). Join with semicolons into one sentence.
   - (ii) Empty returns in automotive (Lakhmi 2022, Boulaouinat 2026), adjacent. Each already ends with its capacity rule.
   - (iii) Closed-loop IRPs (Soysal 2023, Zhang 2024, Londoño, Yavrucu, Chen), then "in these models, vehicle capacity is a number of \acp{RTI} or a volume".
   - (iv) Inbound milk-run with RTIs (Xu 2024, Zhang 2026), introduced by the existing "In contrast,".
   Guo 2024 and Guzmán 2026 can be cut (see §6).
   §2.1 first paragraph: Hein, DM2017 and Chitsaz are already one sentence; join Schöneberg and Sancak with a semicolon.
9. **Citations used as nouns** → `\textcite`: §2.1 line 14 ("identified in \autocite{DM2014}" → "identified by \textcite{DM2014}"); line 36 ("developed in \autocite{Chen1995}" → "developed by \textcite{Chen1995}"); line 37 ("in \autocite{Junqueira2012MIP…}" → "in \textcite{…}" or "\textcite{} integrate"). Lines 41–42 ("as seen in (…)", "as in (…)") are acceptable as `\parencite` at sentence end: "…for real-world instances \autocite{…}". Intro lines 7, 9, 17, 38, 40, 41 likewise.
10. **"Three knowledge bodies" (line 6):** "Therefore, ~~three~~ **two** knowledge bodies have been reviewed: procurement transport, inventory **and \ac{RTI} management**, and container loading problems ~~and \ac{RTI} literature~~." Align Fig. 1's side nodes to the same two (or three, if a decomposition paragraph is added; see item 12).
11. **Table legends:** add MILP, MINLP, ILP, FMOILP; remove TO and BRKGA; "UH (number of units or \acp{RTI} per vehicle)"; define F as "empty \ac{RTI} takes less truck space (foldable or nestable)" and recode Soysal 2023 → S\|F, or code nesting separately; complete F/NF for Zhang 2015, Guzmán (S\|NF), Boulaouinat (M\|NF); `O|T` → `T|O` (Chitsaz); `LTL|FTL` → `FTL|LTL` (Sancak); remove the space in `S {|NF}`. Move captions above the tables.
12. **Position the method** (contributions (ii)–(iii) depend on it). Add one or two sentences to §2.3, reusing cited works: CG with single-container columns (Mahvash 2018, + Zhu et al. 2012), B&P with inventory-coupled route columns (Zhang 2026), CG over loaded trucks with heuristic pricing (Willemsen & van Rossum 2025), and lot-sizing–cutting-stock with pattern columns (Melega et al. 2018). The difference to state: here the column is a stack layout priced exactly by a MILP inside a multi-period inventory-coupled master.
13. **Meyer 2018:** add a clause in §2.1 (e.g., to the Hein/DM2017/Chitsaz sentence: "…and by \textcite{Meyer2018TransportIndustry}, selecting among point-to-point, area forwarding and milk-run concepts") or drop the row.
14. **Add Hariga et al. (2016)** to §2.1 with a Table 1 row (SS \| T \| – \| FTL \| UH \| X \| – \| S\|NF \| F\|E \| X \| – \| MINLP; RTI safety stock in Glock & Kim 2016). The PDF is already in `papers/rti`.
15. **Small wording fixes:** line 22 "\acp{RTI} are procured to the supplier, who loads the items and sends them to customer" → "the plant supplies empty \acp{RTI} to the supplier, who loads the items and sends them to the plant". Na: "…how many \acp{RTI} a SS \ac{SC} **needs**, using one-time packaging…". Guo: "model **a** two-tier…". Hokama: "…of the same problem without packing constraints **(but with area and weight capacities)** cannot be packed…".
16. **Fig. 1:** "With respect \autocite{…}" → "With respect to \textcite{…}". Attach "MILP" to the 3D-RTISC node. Either define "Volumetric Check / Size Ladder / 36-Instance Benchmark" or replace them with generic labels. Better still, drop the figure (it repeats the roadmap paragraph of the intro) and save a page.
17. **Grunewald sentence:** check "stackable load carriers, bearing load and payload" and "volume or a pallet-count capacity … more inventory" against the full text. Until then, cut to "…considering detailed loading restrictions, with a heuristic; benchmarks with aggregated capacity models perform worse."
18. **Intro:** fill or remove the two red TODOs; "supply chain performance(…" missing space; `\acp{SC}s` → `\acp{SC}`; add "or weight" to the capacity sentence (line 21).

### Nice-to-have

19. In the Chen 2025 clause, mention folding: "…shared between manufacturers, whose empties fold \autocite{Chen2025…}".
20. In the Xu 2024 sentence, mention the per-type stacking-layer limits (the analogue of the crush limit).
21. Make DM2014 explicit in §2.3 as the AMM model this paper extends (Fig. 1 already implies it).
22. biblatex `uniquename=false, uniquelist=false` to avoid "C. S. Chen, S. M. Lee, and Shen".
23. Fix the `Fleischmann2015` DOI (book DOI, shared with Stadtler2015), the `Zhang17012024` dangling "and", the `Boulaouinat2026` `note` (it will print). Delete the unused duplicate `Grunewald2018Multi-itemCapacities` (same DOI as `Grunewald2018SingleSourceOrdering`).
24. Problem section: "plus the inventory held" → "plus the product inventory held".
25. Optionally add a "load bearing / stack limit" column to Table 2.

---

## 6. Literature to add / to drop

### Add (full bibliographic data; DOIs checked on Crossref unless marked)

| Priority | Reference | Why |
|---|---|---|
| Must | Schulte, J., Wetzel, D. (2025). Two-phase matheuristic for assignment and truck loading problems. *European Journal of Operational Research* 322(1):105–120. doi:10.1016/j.ejor.2024.10.020 (via RePEc) | Renault inbound truck loading (ROADEF/EURO 2022 scientific prize). Closest modelling work: truck assignment + loading, trucks + inventory cost. |
| Must (or the challenge document) | Willemsen, R., van Rossum, B. (2025). A column generation heuristic for the three-dimensional truck loading problem. TRISTAN XII extended abstract, Okinawa. https://tristan2025.org/proceedings/paper141/ | Column generation where columns are loaded trucks, inventory cost for early arrival. Closest methodological precedent (heuristic pricing). Conference: cite with the challenge subject below if a journal version is not out. |
| Should | Nguyen, A., Khatouf, M., Serrano, C. (2022). Challenge EURO/ROADEF 2022: Truck loading. Official challenge subject document v1.6. https://www.euro-online.org/media_site/reports/challenge_ROADEF_2022_Version_1.6.pdf (as cited by Giménez-Palacios 2026) | Defines the problem (stacks, trucks, plant inventory). |
| Must | Hariga, M., Glock, C.H., Kim, T. (2016). Integrated product and container inventory model for a single-vendor single-buyer supply chain with owned and rented returnable transport items. *International Journal of Production Research* 54(7):1964–1979. doi:10.1080/00207543.2015.1071896 | SS + FTL-only + truck capacity in RTIs + product and RTI stocks. The canonical model of this paper's setting without loading. PDF in `papers/rti/Hariga2016.pdf`. |
| Should | Glock, C.H., Kim, T. (2016). Safety measures in the joint economic lot size model with returnable transport items. *International Journal of Production Economics* 181:24–33. doi:10.1016/j.ijpe.2015.06.016 | RTI safety stock in SS chains; supports the coverage stock on RTIs. PDF available. |
| Should | Zhu, W., Huang, W., Lim, A. (2012). A prototype column generation strategy for the multiple container loading problem. *European Journal of Operational Research* 223(1):27–39. doi:10.1016/j.ejor.2012.05.039 | CG with single-container loadings as columns; positions the DW column. |
| Should | Melega, G.M., de Araujo, S.A., Jans, R. (2018). Classification and literature review of integrated lot-sizing and cutting stock problems. *European Journal of Operational Research* 271(1):1–19. doi:10.1016/j.ejor.2018.01.002 | Multi-period inventory coupled with packing/cutting patterns: the structural analogue of the master problem. |
| Should | Chi, J., He, S. (2023). Pickup capacitated vehicle routing problem with three-dimensional loading constraints: Model and algorithms. *Transportation Research Part E* 176:103208. doi:10.1016/j.tre.2023.103208 | B&P with 3D-feasible columns (feasibility check, single period). |
| Should | Côté, J.-F., Guastaroba, G., Speranza, M.G. (2017). The value of integrating loading and routing. *European Journal of Operational Research* 257(1):89–105. doi:10.1016/j.ejor.2016.06.072 | Precedent for "is an aggregate capacity adequate?". |
| Nice | Elhedhli, S., Gzara, F., Yildiz, B. (2019). Three-dimensional bin packing and mixed-case palletization. *INFORMS Journal on Optimization* 1(4):323–352. doi:10.1287/ijoo.2019.0013 | CG for 3D-BPP with practical constraints. |
| Nice | Pollaris, H., Braekers, K., Caris, A., Janssens, G.K., Limbourg, S. (2015). Vehicle routing problems with loading constraints: state-of-the-art and future directions. *OR Spectrum* 37(2):297–330. doi:10.1007/s00291-014-0386-3 (from memory; verify) — or Iori, M., Martello, S. (2010). Routing problems with loading constraints. *TOP* 18(1):4–27. doi:10.1007/s11750-010-0144-x | One review citation can replace the 2L-CVRP heuristic list. |
| Nice | Iassinovskaia, G., Limbourg, S., Riane, F. (2017). The inventory-routing problem of returnable transport items with time windows and simultaneous pickup and delivery in closed-loop supply chains. *IJPE* 183:570–582. doi:10.1016/j.ijpe.2016.06.024; Soysal, M. (2016). Closed-loop inventory routing problem for returnable transport items. *Transportation Research Part D* 48:31–45. doi:10.1016/j.trd.2016.07.001 | Founding closed-loop RTI IRPs (PDFs available); can join the Londoño/Yavrucu group citation at no length cost. |
| Nice | Kim, T., Schoenherr, T., Zanoni, S. (2024). A deposit-refund system for managing the economical circulation of returnable transport items. *Applied Mathematical Modelling* 134:392–416. doi:10.1016/j.apm.2024.05.038 | RTI paper in the target journal (PDF available); half a clause. |

### Candidates to drop or condense (to pay for the additions)

- **Que 2023, Zhao 2022** (RL for packing) and **Ali 2022** (online packing review): not related to the contribution. Cut the "Another noteworthy trend…" sentence (≈30 words).
- **Wei 2015, Domínguez 2016** (2L-CVRP heuristics): replace with one review (Pollaris 2015 or Iori & Martello 2010). Alonso 2022 then goes too (miscited anyway).
- **Guo 2024** (RTI rental-platform penalty scheme, no truck planning) and **Na 2019** (simulation of packaging purchase): marginal. Keep the rows if desired; cut the sentences or merge them into one clause.
- **Hashemi-Amiri 2023**: the sentence says nothing specific. Keep it in the intro (where it supports the capacity claim) and the table; cut the §2.1 sentence.
- **Schöneberg 2010**: one clause at most.
- Keep **Guzmán 2026** (automotive, same research centre) only if it earns its sentence; it has no truck capacity.

Net effect: roughly −120 words from cuts, +150 from the Renault, Hariga and method-positioning sentences. Length stays about the same.

---

## Appendix: what could not be verified

No PDF and no informative abstract: Fleischmann 2015, Díaz-Madroñero 2014, Schöneberg 2010, Hashemi-Amiri 2023, Moreno 2025, Chen 1995, Junqueira 2012 (both), Bortfeldt 2013, Silva 2019, Kurpel 2020, Wei 2015, Domínguez 2016, Ali 2022, Que 2023, Zhao 2022, Wäscher 2007. These were judged on titles and general knowledge only, marked U above.

Grunewald 2018 was checked against its abstract only: the specific loading constraints and the "volume or pallet-count" claim are U.

Sources used beyond `papers/`: RePEc abstracts (Grunewald 2018, Baller 2022, Sancak 2011, Hein 2016, Meyer 2018, Schulte & Wetzel 2025); OpenAlex abstracts (Chitsaz 2019, Na 2019, Mosca 2019, Paquay 2016, Mahvash 2018, Junqueira 2013, Alonso 2022); TRISTAN 2025 extended abstract 141 (Willemsen & van Rossum, `scratchpad/tristan141.pdf`); EUR seminar page; Crossref metadata for all added references.
