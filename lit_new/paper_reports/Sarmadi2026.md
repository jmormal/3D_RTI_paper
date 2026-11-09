# Sarmadi2026 — Sarmadi, Amiri-Aref & Dong (2026), Ann. Oper. Res., doi:10.1007/s10479-026-07035-x

## 1. Summary
An RTI service provider (agency) designs a closed-loop RTI distribution network: one import/export point (Wilmington seaport), 5 candidate RTI depots, and 30 manufacturers in North Carolina, with a hypothetical case and a 12-month horizon. The model is a two-stage stochastic programme. Stage 1 is strategic: depot opening, allocation of depots, I/E points and manufacturers, with multi-sourcing. Stage 2 is operational and per scenario: multimodal (road/rail) flows of loaded and empty RTIs, direct or indirect shipping, a periodic (R,S) order-up-to policy for empties at depots, leasing, lateral transshipment and backorders. It is solved with a robust mean-risk SAA counterpart (Mulvey-type model and solution robustness) in CPLEX 12.8 on 64 instances, with optimality gap <1%, plus EVPI/VSS analysis. The main finding is that robustness cuts flow variability and depot over-capacity at a higher expected cost, and risk-averse decision makers open more depots.

## 2. Already cited?
No. Not in any .tex or .bib in the repo (grep for "Sarmadi" and the DOI: no hits).

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | MM | 1 I/E point (scalable set N1), several depots, 30 manufacturers; flows both ways (§3.1, §5.1) |
| Decision level | T (strategic + operational; "TO" at best, but the design stage dominates) | "first stage focuses on the strategic design… second-stage model addresses several operational decisions" (§3.1) |
| Transport mode | Multimodal road/rail, direct or via depot; no FTL/LTL/MR distinction | "M = {1, 2} contains road and rail" (§5.1) |
| Transport capacity | **none** | Transport is a linear per-RTI cost oc_cam = t_am·β_m; no vehicle or arc capacity row (constraints 3.25–3.41; capacity parameters are only storage Cap_n) |
| Transport cost | X | per RTI, per mode, by condition (loaded/empty) |
| Inventory capacity | X | (3.34), (3.38), (3.39) storage caps at every node |
| RTIs | S \| NF | no RTI-type index; condition set C = {loaded, empty} only; folding never mentioned |
| Inventory costs | X | h_n holding of empty RTIs, leasing costs (3.24b–c) |
| Safety stocks | blank (an order-up-to level S_jt(R) is a parameter, but there is no explicit safety stock) | (3.31) |
| Framework | Two-stage SP (MILP per scenario), robust mean-risk SAA | §3.2–4.1 |

## 4. Recommendation
**(c) skip, or (b) at most one clause** in the RTI paragraph, grouped with Chen2025_b (Chen2025DistributionFreeFoodCLSC) as strategic RTI network-design work under uncertainty. No table row: it is strategic network design run by an RTI agency, not procurement transport, and it has no vehicle capacity at all.
Main contrast with us: RTIs are moved as a continuous flow priced per unit and per mode, with no truck, no capacity and no RTI geometry. We decide individual full-truck dispatches whose admissibility is a 3D packing condition.
It does not narrow our gap: no loading of any kind, a single RTI type, no foldability, no B&P. Side note: it cites Soysal (2016) as a fixed-network RTI IRP, which supports citing Soysal2016 in our RTI paragraph.

## 5. BibTeX (not in references.bib)
Online-first; no volume or pages assigned yet. Received 30 Nov 2024, accepted 5 Jan 2026. Scopus gives online 29 Jan 2026. It is scheduled for a special issue honouring J. Mulvey.
```bibtex
@article{Sarmadi2026MultimodalRTINetworkDesign,
  author  = {Sarmadi, Kamran and Amiri-Aref, Mehdi and Dong, Jing-Xin},
  title   = {Multimodal distribution network design problem for returnable transport items with uncertainty},
  journal = {Annals of Operations Research},
  year    = {2026},
  doi     = {10.1007/s10479-026-07035-x}
}
```
