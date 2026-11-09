# Schoepf2026 — Schoepf, Strauss & Fleischmann (2026), TR-E 205:104439

## 1. Summary
The paper takes the perspective of a pooler of reusable grocery crates, an intermediary that owns the crates and rents them out. It models the pooler's **reverse logistics only**: collecting empty crates from retailer warehouses back to its depots, moving crates between depots, and producing new crates. Grocery producers and the forward flow are outside the model ("not visible to the pooler", Sec. 3).

Two setups are compared:
- **Non-VMI:** retailers request a pickup when their stock reaches a threshold.
- **VMI:** the pooler sees retailer inventories and chooses when and how much to collect, keeping each retailer below a capacity threshold *m*.

Both setups are written as a "variant of the production routing problem" (abstract) in the form of a scenario-based **two-stage stochastic MILP with recourse**:
- First stage: production, flows and vehicles.
- Second stage: extra inventory and backlog.

The model is solved with **weighted SAA** plus **relaxation-based bounds**, i.e. LP rounding that restricts the integer vehicle variables (Sec. 4).

Experiments use 3 depots, 6 warehouses, 5 periods and 300 samples, solved with Gurobi 10, plus larger networks in Appendix B.4. With VMI, cost is 22% lower and the standard deviation of total cost is 61% lower (Table 6). Production of new crates falls by 35%. Hybrid networks give 19–24% savings, depending on which nodes adopt VMI.

## 2. Verdict on our draft sentence
Our draft: "estudian el VMI en la logística inversa de RTIs como un production routing problem estocástico en dos etapas (SAA)."

It is **accurate but thin**. Abstract: "We focus on a variant of the production routing problem … A stochastic two-stage program … solved using sample average approximation and relaxation-based bounds."

Missing facts that matter for the contrast with our paper:
- The decision maker is a **pooler** (third-party RTI owner), not a plant–supplier pair. The forward flow and products are **not modelled**; demand is expressed directly in RTIs (Sec. 3).
- There is **a single RTI type**, modelled as batches of 100 crates. Flows are **continuous**: "individual integer units hold minimal significance" (Sec. 3). Folding is not mentioned anywhere.
- Despite the "routing" label, there are **no multi-stop routes**. Trips are direct, open, single-stop runs by a 3PL with an unlimited fleet: "Multi-stops between retailer warehouses are not considered" (Sec. 3).
- Truck capacity is a **unit count**: `x_jit / v ≤ y_jit` with *y* integer (eq. 4.4). The cost is distance plus a fixed cost per vehicle.
- Main finding: VMI gives about 22% lower operational cost and much lower cost variance. A gradual (hybrid) VMI rollout pays off when the right nodes are chosen.
- "SAA" should be "weighted SAA with LP-rounding (relaxation-based) bounds". The method is benchmarked against a deterministic model and Benders decomposition (App. B).

## 3. Classification (table:ComProTra)

| Column | Value | Evidence |
|---|---|---|
| SC config | **MM** | 6 retailer warehouses → 3 pooler depots, plus depot↔depot transshipment (Sec. 3, 5.1) |
| Decision level | **O** | 5-period horizon ("a working week"); "focused on the operational cost" (5.4.2). Node selection for hybrid VMI is a strategic insight, not a decision variable. |
| Transport mode | **direct (FTL-like) shipments by 3PL** | no multi-stop, open routes, unlimited fleet (Sec. 3). Not milk-run in practice, despite the PRP label. |
| Transport capacity | **UH** | `x/v ≤ y`; *v* = vehicle capacity in container batches (eq. 4.4, notation) |
| Transport cost | **X** | cost per km plus order cost per vehicle (Sec. 3, eq. 4.1) |
| Inventory capacity | **X** (VMI model) | retailer threshold `u_wt ∈ [0, m]` (eq. 4.12–4.13); none at depots |
| RTIs | **S** (F/NF not modelled) | one crate type, batches of 100 |
| Inventory costs | **X** | holding cost plus backlog penalty (eq. 4.1, 4.7) |
| Safety stocks | **blank** | none modelled. Safety stock is only suggested as a mitigation (lines on p. 13, 5.4.1). |
| Framework | **two-stage SP (stochastic MILP)** | solved with weighted SAA and LP-rounding bounds |

## 4. Recommendation
**(b) sentence only**, in the RTI paragraph next to SOYSAL2023: Schoepf et al. take the same pooler setting and cite Soysal et al. (2023) as closest to their work. An optional table row could be justified, but the problem is not procurement transport: it has no products, no supplier–plant pair and no forward flow, so most of the table's columns would be stretched.

Most useful contrast: the paper optimises only the reverse flow of a single RTI type, with continuous batch flows and capacity counted in batches per vehicle. Our model couples the forward and return legs through the containers themselves, with several foldable RTI types and 3D truck loads.

**Gap:** not narrowed. There is no loading geometry, no foldable RTIs and no decomposition with load columns.

## 5. Bib check
The `references.bib` entry matches the paper's front matter: title, three authors, TR-E, vol. 205, article 104439, 2026, DOI 10.1016/j.tre.2025.104439. Online 11 Oct 2025, issue year 2026. No change needed.
