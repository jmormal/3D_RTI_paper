# Hariga2016 — Hariga, Glock & Kim (2016), IJPR 54(7):1964–1979

## 1. Summary
Single vendor → single retailer (two-stage chain) shipping a finished product in RTIs by full truckload; empties are returned
after a **stochastic return time** (exponential in the example), and the vendor may **rent RTIs** from a service provider to avoid
shortages when owned RTIs come back late. Joint economic lot size (JELS) model, continuous-time, cycle-based (no discrete
periods): decisions are lot size Q / cycle time T, number of RTIs per cycle n, number of trucks m. Formulated as a
**mixed-integer non-linear programme** with a convex objective; an exact enumeration procedure over m (and n given m) finds the
optimum. Numerical case: Korean tangerine distribution (Jeju → Busan), shipped "in foldable containers" (§3.2.1) — but folding
is not modelled. Main result: renting pays off when shortage cost and late-return risk are high; the mean RTI return time is critical.

## 2. Cited in sec_litreview.tex?
No (not in references.bib/method.bib/.tex).

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | **SS** | "a single vendor supplying a single retailer" (abstract; §3) |
| Decision level | **T** (lot-sizing / cycle policy, steady state) | JELS cycle model, no time-indexed operational plan |
| Transport mode | **FTL** | Assumption (7): "Full truckload is the only available transportation mode" |
| Transport capacity | **UH** | Assumption (8): truck capacity k RTIs; constraint (10) n ≤ m·k (RTI count); RTI capacity a in kg for product → RTI conversion (9) |
| Transport cost | X | K per truck "whether or not the truck's capacity of k RTIs is fully used" (forward only; no return-shipment cost term) |
| Inventory capacity | – | none |
| RTIs | **S\|NF** (one type; foldable only mentioned in the case narrative, not modelled) | |
| Inventory costs | X | hs, hb (product) and gs, gb (RTI) at both sites |
| Safety stocks | – (protection via renting option and cycle length, plus shortage cost π) | |
| Framework | MINLP (exact enumeration) | §3.3 |

Note: "full truckload" here is only a cost rule (K per truck regardless of fill); there is no full-truck *floor* as in our model.

## 4. Recommendation
**(a) or (b)** — at least a sentence in the RTI paragraph, together with GlockKim2016 and Glock (2017), as the
**JELS stream of product + RTI inventory in a single-vendor single-buyer chain**; optionally a table row
(SS | T | FTL | UH | X | – | S\|NF | X | – | MINLP). It matters because it is the closest *configuration* match in the RTI
literature: SS, FTL, product and RTI inventories at both nodes, truck count as a decision. It narrows any claim that
SS + FTL + product/RTI inventory integration is new (consistent with Mahmoudi2020's remark that most RTI models are single
sender/single recipient).

Contrast with our paper: steady-state cycle model with one RTI type and truck capacity as an RTI count (n ≤ mk), no return
transport/loading of empties, no discrete multi-period plan, no geometry; ours is an operational multi-period plan with several
foldable RTI types, both directions loaded, and 3D stack-based truck feasibility.

Does not narrow the 3D-loading gap.

## 5. Bib
No entry. Proposed (front matter: IJPR 2016, Vol. 54, No. 7, 1964–1979, doi 10.1080/00207543.2015.1071896; online 2015):

```bibtex
@article{Hariga2016ProductContainerInventory,
  title   = {Integrated product and container inventory model for a single-vendor single-buyer supply chain with owned and rented returnable transport items},
  author  = {Hariga, Moncer and Glock, Christoph H. and Kim, Taebok},
  journal = {International Journal of Production Research},
  volume  = {54},
  number  = {7},
  pages   = {1964--1979},
  year    = {2016},
  doi     = {10.1080/00207543.2015.1071896}
}
```
