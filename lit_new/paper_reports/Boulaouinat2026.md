# Boulaouinat et al. (2026) — Empty Packaging Pooling (EP3), APMS / IFIP AICT 809

## 1. Summary
Stellantis case. **Single-period**, operational allocation of standardised **empty** returnable packaging from multiple plants to multiple suppliers (pooling: any box of type k can serve any supplier needing k). For each plant–supplier lane the model picks direct FTL (fixed tariff per truck, per plant–region pair) or groupage: FTL plant→hub, then LTL hub→supplier billed by weight tranches with minimum invoice and maximum cap; a penalty discourages multi-sourcing of a supplier. MILP with an exact linearisation of the LTL tariff (tranche binaries + min/max clamp binaries); two-stage matheuristic (Assigner with a linear LTL proxy rate, then exact per-hub Evaluator, Theorem 1), also used as a CPLEX warm start. Five industrial instances (up to >800 suppliers, >20 plants, >20 hubs, >20 packaging types); on the largest, cold-start MILP gap 79 %, matheuristic + warm start gap 30 % at a third of the indexed cost (Table 2).

Extra points asked:
- **Truck capacity**: volumetric only. Trucks are counted as `n_pr ≥ V_pr / C` and `n_ph ≥ V_ph / C` (C8–C9, eq. 12–13), `V = Σ v_k q_psk` [m³], C = truck capacity [m³]. Weight (w_k, kg) enters only the LTL **cost**, not a capacity. No folding/nesting/stacking factor, no geometry, no payload.
- **"FTL" is a tariff, not a fill requirement**: nothing forces a truck to be full; n is just the ceiling of volume/C.
- **Network**: |P| plants 6–>20, |S| suppliers 20–>800, |H| hubs 12–>20, supplier regions R; each groupage lane uses at most one hub.
- **RTI types**: |K| = 4–>20 standardised packaging types, inventory S_pk per plant given (data, not a decision); demand D_sk per supplier.
- No time index, no inventory variables, no holding cost, no forward (full) flow, no lead times. Fill-rate target α (C4) only.

## 2. Verdict on our draft (sec_litreview.tex:22)
> "asignan el embalaje retornable vacío de las plantas a los proveedores (caso Stellantis) eligiendo entre FTL directo y grupaje LTL con tarifas por tramos; MILP con linealización exacta de la tarifa y una matheurística en dos fases. La capacidad del camión es tarifaria, sin carga 3D."

- First two clauses: **accurate** (Abstract; §3.3–3.4; §4.3; §5.3).
- **Error**: "La capacidad del camión es tarifaria" is wrong. Capacity is **volumetric** (eq. 12–13, "C m³ Truck capacity", Table 1); it is the **cost** that is tariff-based (route tariff per truck, LTL by weight tranche, §3.4).
- **Missing key facts** worth one clause: single-period (§3 "periodic planning problem… At the beginning of each planning period, the available inventory… are known"), reverse (empty) flow only, multi-plant/multi-supplier through consolidation hubs, multiple packaging types, no inventory decisions.
- Our ES summaries also call it "a nivel operativo, igual que el nuestro" (lit_new/scopus_results.md) — operational yes, but static single-period, so not "igual".

## 3. Classification for table:ComProTra
| Column | Value | Evidence |
|---|---|---|
| SC config | **MM** (plants → suppliers, via cross-dock hubs) | §3.1, Fig. 1 |
| Decision level | **O** (single period, rerun each period) | §3, §6 "updated at each planning period" |
| Transport mode | **FTL\|LTL** (direct FTL; FTL to hub + LTL groupage) | §3.3 |
| Transport capacity | **V** | eq. 12–13 |
| Transport cost | **X** | eq. 1–2 |
| Inventory capacity restriction | blank (plant stock is an availability bound S_pk, eq. 4, not a storage capacity) | eq. 4 |
| RTIs | **M** (|K| up to >20); foldability not modelled → leave NF/F off or "M" only | Table 1, Table 2 |
| Inventory costs | blank | eq. 1 (transport + penalty only) |
| Safety stocks | blank | — |
| Modelling framework | **MILP** (+ two-stage matheuristic) | §4, §5 |

Draft row to fix: `MM | O | FTL|LTL | ? → V | X | ? → (blank) | ? → M | | | MILP` (inventory-cost blank is already right).

## 4. Recommendation
**(a) keep as a table row + one sentence** in the RTI paragraph (it is the most industrially similar: automotive, RTI flow plant→supplier, FTL decision). Caveat for the table: it has no inventory or time dimension, which the row makes visible (blank inventory columns).
Most important contrast: EP3 covers only the empty return leg in a single period with a volume-based truck count and tariff-based costs; we couple both legs over a multi-period horizon with inventories, and admissibility of a truck load is a 3D packing condition, not `n ≥ V/C`. It is also a direct example of the volumetric capacity our paper critiques — useful in the "volumetric vs 3D" argument.
Gap check: **does not narrow our gap** (no geometry, no folding, no B&P, no multi-period).

Suggested English sentence (for the user to adapt): Boulaouinat et al. allocate standardised empty packaging from plants to suppliers in a single period (Stellantis case), choosing between direct FTL and LTL groupage through consolidation hubs with tranche-based tariffs; the number of trucks follows from shipped volume, and the MILP is solved by a two-stage matheuristic.

## 5. Bib check (references.bib:1186)
Front matter: "© IFIP 2027 … G. Pezzotta et al. (Eds.): APMS 2026, IFIP AICT 809, pp. 89–103, 2027. https://doi.org/10.1007/978-3-032-38602-1_7".
- Authors, title, pages, DOI: **match**.
- **year = 2026 vs 2027** on the front matter. The note field explains it, but biblatex prints 2026; the printed volume says 2027. Choose one consistently (front matter → 2027; or keep 2026 as online date and use `date`/`origdate`).
- **Missing**: `volume = {809}`, `editor = {Pezzotta, G. and others}` (full editor list not in the PDF text).
- `booktitle` subtitle and ISBN could not be verified from the PDF text (only "APMS 2026" appears); check against the Springer page.
- The `note` field will print in the bibliography; remove it or move it to a comment.
