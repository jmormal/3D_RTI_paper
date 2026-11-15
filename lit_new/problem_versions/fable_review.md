# Review of "Problem description": current vs previous

Files: `lit_new/problem_versions/current_sec_problem.tex` (290 words, identical to the repo's `sec_problem.tex`) and `previous_sec_problem.tex` (625 words). Checked against `sec_model.tex`, `tab_nomenclature.tex`, `sec_master.tex`, `sec_intro.tex`, `sec_abstract.tex`.

## Verdict: keep the current version, merging four plain-language fragments from the previous one.

## 1. Consistency with the model (decisive)

The previous version contradicts `sec_model.tex` in three places a referee who reads both will catch:

- **FTL defined as volume only.** "trucks must reach a minimum volume utilisation measured on the RTI volumes effectively loaded", plus "minimum truck volume utilisation" in the data and constraint lists. The model (Section "Full truckload on every dispatched truck") argues at length that a volume-only floor "is not a conservative simplification but an infeasible one" and requires a fraction alpha of *either* volume or payload, with theta selecting which binds. The problem description would state the very definition the model refutes. The current version ("a trailer may be dispatched only if it is full") leaves "full" undefined but says nothing false.
- **Loading configurations as a decision.** "A set of loading configurations (LCs) ... The number of trucks used per day and the LC they employ." The model opens with "there is no catalogue of loading configurations"; each dispatched truck designs its own layout. LCs are an artefact of the Dantzig-Wolfe reformulation, not of the problem. Also "per day" vs. the model's periods.
- **Whose inventory is costed.** "minimise the transportation and inventory holding costs of a manufacturing site": the model charges `ic_{gn} I_{gnt}` at both nodes (g in {s,p}). The current version ("the product inventory held") is correct and also implies, consistently with the model, that folded empties are not costed. The two-bullet "In order to" list also reads as bi-objective; the model is a weighted sum with eta = 1.

The previous version also omits the **lead time** entirely (lt >= 1, pipeline arrivals, one-sided action on the balances), which governs the whole inventory block and is reused in `sec_branching`; its "Initial data" list therefore promises completeness and misses lt, SC, cK, ic, initial folded inventory and pipeline arrivals. Coverage is stated "on future demand" only, whereas the model enforces it at both nodes and on both full and folded stock.

The current version is consistent everywhere I checked: lead time "available at neither end in between" matches the one-sided balances; "each node ... its own activity" matches `ss_{gnt}` built from the node's own series; "identical trailers, every dispatch costs the same" matches single cK, pK, qK, rK; the closed-loop sentence matches the `Ie` balances.

Where the previous version is *more* precise, and the current is thin or ambiguous:

- "stacks of whole homogeneous layers" can be read as homogeneous *stacks*; the model allows different RTI types across layers of one slot (`L_{gihktr}` summed over r in R(h)). The previous version states this exactly.
- The current never names rotation (LX/LY), the per-stack crush cap `W^max`, the truck payload `pK^w`, the truck height, or the fleet size K. "what each carries" does not say the arrangement is decided.
- Folding: the current says "two different volumes"; the previous says height changes, footprint does not (`r_{gr}` vs `a_r`), which is the fact the stack model relies on.

## 2. Clarity and style

The current is prose, as AMM expects, and a reader who has not seen the model can follow it. The previous mixes prose with four bullet lists written in model notation (`(p_h,q_h)`, `H`, `R(h)`, `n_{hr}`) and model vocabulary ("slot", "period-exact", "deterministic") before the nomenclature exists, and duplicates Table `tab:sb-Nomenclature`. Its first sentence states the objective before saying what the system is. The current's second paragraph is the only place in either version that says what is special: the containers couple the two flows ("a shortage on the return leg propagates into the delivery leg one lead time later") and admissibility "is a three-dimensional packing condition rather than a capacity inequality". The previous has no equivalent.

## 3. Length

The whole paper is about 18,100 words by `detex` (body about 15,700 excluding appendices), already more than double the 6,000-8,000 target. The previous version adds 335 words, almost all repeated in `sec_model` and the nomenclature. 290 words is the right size for this section.

## 4. Recommendation: merge (current as base)

Insert, verbatim, from the previous version; connectors only:

1. In paragraph 2, after "Loading is represented through **stacks** of whole homogeneous layers ... so no vertical-stability constraint is needed.", add: "**each layer of a stack is homogeneous** (all RTIs in a layer share a single type), while different layers of the same stack may carry different compatible RTI types." This removes the homogeneous-stack misreading.
2. Immediately after it: "**folding affects RTI height**, and hence the number of layers that fit in a stack, but not the stack footprint."
3. Then the loading constraints in words (no notation): "**Stacks must not overlap** and must be contained within the truck's floor; the truck's total weight is bounded"; "**Stacks may be rotated** by 90 degrees on the truck floor."; "**The total stack height is bounded** by the truck height and the weight borne by the bottom of each stack is bounded by a crush-limit cap." These three sentences fill the current version's only real completeness gap.

Do **not** carry over: any "minimum volume utilisation" phrase (three occurrences), the LC bullets and "per day", "period-exact ... deterministic" (model-level detail, already explained in `sec_model`), "of a manufacturing site", the "Initial data / To determine / Subject to / In order to" lists.

Two items to the author's judgement, not covered by either version: (a) "full" remains undefined in the problem description while the paper's main argument is about what "full" means; the author's own sentence in `sec_model`, "A dispatched truck must be full, and it can be full in two ways: it may run out of space or of payload", would serve here if a one-clause definition is wanted, otherwise a forward reference. (b) "what each carries" could gain "and how it is arranged" so the layout is explicitly a decision; and "enough stock" could say it applies to erected and folded containers alike. Also, if the previous were ever reinstated, it lacks `\label{sec:problem}`, which the introduction references.
