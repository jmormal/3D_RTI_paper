# García-Arca, Vazquez-Noguerol, Ponte, Prado-Prado (2026), IJPE 301:110149
Bib key: GarciaArca2026IntegratingReturnableDisposable

## 1. Summary
Hybrid packaging in an automotive closed-loop SC. Returnable packaging items (RPIs) are the main option, and disposable cardboard (NPIs) is the fallback when no RPI is available. The authors first run an exploratory study: interviews at "one of Europe's largest automotive assembly plants", triangulated with site visits and reports (Sec. 3). They then build a system-dynamics-inspired simulation from difference equations (Sec. 4). It has three actors: a Tier-1 Component Supplier (CS), the Automotive Manufacturer (AM) and a Reverse Logistics Provider (RLP). Their stochastic disruption model is a full-factorial design (2^5 = 32 scenarios × 10 replications), and an economic analysis sweeps the initial RPI stock φ = 0..4000 (Sec. 6). Main results: kanban beats order-up-to, the optimal RPI fleet depends on costs, defect rate, disruptions and renewal period, and intermediate renewal periods can beat frequent ones.

## 2. Our draft sentence (\Pending, ES)
"analizan, con un estudio exploratorio y simulación en una planta de ensamblaje de automoción, un sistema híbrido de embalaje retornable y desechable (dimensionado del parque de RTIs, disrupciones, renovación)."
Verdict: **accurate**, with no overclaims. Two small points could sharpen it:
- The model is a simulation (system dynamics, difference equations), not an optimisation. The optimal fleet size φ* is found by grid search over simulation runs (Sec. 6.2: "φ = 0 to φ = 4,000, with increments of 20 units").
- The closed loop has three nodes, CS → AM → RLP → CS, and the empty packaging goes through a third-party reverse logistics provider rather than straight back to the supplier (Sec. 4.1, Fig. 1).

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | SS (one Tier-1 CS → one AM, plus RLP in the loop) | Sec. 4.1, "three main actors" |
| Decision level | T (fleet sizing, renewal period, control policy) | RQ1/RQ2; φ is an initial-stock decision |
| Transport mode | none modelled (only lead times Ts, Tt1, Tt2) | Table 2 |
| Transport capacity | none | there is no vehicle in the model |
| Transport cost | not explicit; folded into the per-use RPI cost κu,r ("encompassing maintenance and transportation") | Sec. 6.1, Eq. 39 |
| Inventory capacity restriction | blank | "sufficient manufacturing capacity and packaging availability" (Sec. 4.1) |
| RTIs | S (one RPI type) + disposable alternative; foldability never mentioned (0 hits for fold/collaps) | "each purchased component is delivered in an individual packaging unit" (Sec. 4.2) |
| Inventory costs | X (RPI inventory IRP at CS, Eq. 41); parts inventory is not costed | Table 10 |
| Safety stocks | X (OUT policy: "safety stock is computed as the product of the safety factor and the forecast", γ = 0.5) | Sec. 4.2, 5.2 |
| Framework | Simulation (system dynamics, difference equations) + DoE | Sec. 4 |

## 4. Recommendation
**(b) Sentence only, no table row.** There are no trucks, no transport capacity and no optimisation model, so nearly every transport column would be blank or "none", and the "Modelling Framework" column would be the only one with "Simulation". It belongs in the RTI paragraph as context for automotive RTI practice, perhaps next to Guzman2026, since both are automotive single-RTI studies without vehicle loading.

Most useful contrast: it sizes the RPI fleet and the disposable fallback under disruption by simulation, but never models how the items travel. Our paper plans the actual FTL shipments of foldable RTIs, with their 3D placement.

**Gap:** it does not narrow the gap. It has no loading, no foldable RTIs and no B&P.

**Motivation material for the intro (usable, with citation):**
- Sec. 2.2: packaging design can eliminate "wasted space in warehouses, **inefficient transportation utilisation**, excessive material usage, product damage, …". This supports the claim that container choice and loading drive transport efficiency.
- Sec. 2.2: transport cost is "conditioned by the **filling rate** or the distance".
- Sec. 3.3: why disposable alternatives are worse: "a lower quantity of parts per packaging (filling rate), less product protection, …, or **greater difficulty in stacking load units** in warehouses".
- Sec. 3.3: practitioners size the RPI stock as "a function of cycle time …, the demand for the component and the filling rate in each RPI", and add a percentage as **safety stock**. This is industrial support for our coverage/safety-stock constraints.
- Sec. 3.3: carmakers mostly reuse "old formats of RPIs available in a catalogue", so the RTI types are given rather than designed. This is consistent with our assumption of one fixed RTI type per product.

## 5. Bib check
references.bib (line 1282) matches the front matter: authors García-Arca, Vazquez-Noguerol, Ponte, Prado-Prado; title exact; IJPE 301 (2026) 110149; doi 10.1016/j.ijpe.2026.110149. The entry is OK. It is open access (CC BY-NC-ND).
