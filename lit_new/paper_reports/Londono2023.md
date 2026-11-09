# Londono2023 — Londoño, Bravo Bastidas, Miranda González, Escobar (2023), IJIEC 14:837–862

## 1. Summary
A closed-loop inventory routing problem with backhaul (CLIRPB). One supplier (depot) delivers products in RTIs to N customers, then on the same route collects their empty RTIs (backhaul: all deliveries first, then pickups). Deterministic, periodic weekly demand over T = 6 periods (days). It is a mixed-integer linear model built on predefined visit patterns (1, 2, 3 or 6 visits per horizon, after Aksen et al. 2014), coded in AMPL and solved with CPLEX 20.1. Synthetic instances have 10–30 customers and a single vehicle. The main finding is a cost-elasticity analysis: the gap between product and RTI holding costs drives visit frequency, and depot location drives transport cost. Distribution context; no industry case.

## 2. Already cited?
No. It is not in any .tex or .bib file in the repo (grep "londo" finds nothing).

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | **SM** | "a distribution system comprising a supplier and a set of n customers" (§3.1) |
| Decision level | **O** (short-term, periodic) | "within a short-term planning horizon" (abstract); days within a week |
| Transport mode | **MR** (single-vehicle delivery then backhaul route) | §3.1: route visits delivery customers first, then collection customers |
| Transport capacity | **UH** | "fixed and known capacity defined in RTI units for both the delivery and collection processes (the RTIs are not collapsible)" (§3.1); "A full and empty RTI uses the same space inside the vehicle" (assumptions); constraints (31)–(32) |
| Transport cost | X | travel cost c_ij, objective Eq. (1) |
| Inventory capacity | X (customer max C_j) | "could maintain a local inventory of products up to a maximum of C_j" (§3.2); supplier uncapacitated |
| RTIs | **S\|NF** (one generic RTI; not collapsible stated explicitly) | demand "established in RTI units"; "the RTIs are not collapsible" |
| Inventory costs | X (products and RTIs at customers) | h1, h2 holding costs, Eq. (1) |
| Safety stocks | blank | none; demand fully met by pattern coverage (L1, L2) |
| Modelling framework | MILP (pattern-based), exact with CPLEX | §4 |

## 4. Recommendation
**(b) Sentence only**, in the RTI paragraph next to Iassinovskaia2017 and Soysal2016 as a closed-loop IRP with RTI collection. **(a)** is also defensible if the table aims to cover the whole RTI-IRP strand, but it adds little beyond Iassinovskaia2017, which has the same SM/MR/UH/S|NF profile.

Contrast that matters: capacity is a pure count of RTIs, and full and empty RTIs take the same space ("the RTIs are not collapsible"). That is exactly the simplification our foldable-RTI plus 3D loading model removes. It is a single vehicle and a single RTI type, with no geometry. It does **not** narrow our gap. It explicitly assumes non-collapsibility, so it can serve as a citation that the IRP-RTI literature ignores folding. Its future-work list names branch-and-price for large instances (§5), which is a weak supporting hook for our method choice.

## 5. BibTeX (no existing entry)
```bibtex
@article{Londono2023IRPBackhaulRTI,
  author  = {Londo{\~n}o, Julio Cesar and Bravo Bastidas, Juan Jos{\'e} and Miranda Gonz{\'a}lez, Pablo and Escobar, John Willmer},
  title   = {Inventory routing problem with backhaul considering returnable transport items collection},
  journal = {International Journal of Industrial Engineering Computations},
  year    = {2023},
  volume  = {14},
  number  = {4},
  pages   = {837--862},
  doi     = {10.5267/j.ijiec.2023.6.001}
}
```
Note: the issue number (4) is inferred from the page range and the IJIEC 2023 volume layout, so verify it. Everything else is from the front matter.
