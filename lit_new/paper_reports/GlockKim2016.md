# GlockKim2016: Glock & Kim (2016), Safety measures in the JELS model with RTIs, IJPE 181:24–33

## 1. Summary
Single vendor → single retailer (buyer) joint economic lot size (JELS) model, continuous time, cyclic. Products are shipped in RTIs; RTI return times are stochastic (exponential), so late returns can block the next downstream shipment. Four analytical cost models are compared: no safety measure (benchmark), RTI safety return time, RTI safety stock S at the vendor, and both combined. Expected-total-cost functions are minimised numerically (LINDO); a numerical experiment with regression analysis is used. Main result: RTI safety stock (alone or combined with safety return time) dominates; under high uncertainty the system approaches a two-bin rule (safety stock = one full shipment of RTIs).

## 2. Citation status
Not cited in sec_litreview.tex; no entry in references.bib or method.bib (grep "Glock" = 0 hits).

**Correction to an earlier claim (Kim2024 report):** the paper does **not** model safety stocks of both products and RTIs. Safety measures are **RTI-only** (§5: "the safety measures considered in this paper were only related to RTIs"); product shortages at the retailer are fully backordered (§2, assumption 1). A finished-product safety stock is explicitly listed as future research (§5).

## 3. Classification (table:ComProTra)
| Column | Value | Evidence |
|---|---|---|
| SC config | SS | keywords "Single vendor", "Single buyer"; §2 |
| Decision level | T (lot-sizing / cycle policy; no periods) | JELS, cycle time T, Q = DT |
| Transport mode | FTL-like direct shipments (vehicle count) | m_r = ⌈n/β⌉ vehicles per shipment |
| Transport capacity | **UH**: β = "transport capacity of a single vehicle in units of RTIs"; α = units of product per RTI | notation table |
| Transport cost | X: K = "shipment cost per vehicle" | notation table |
| Inventory capacity | – | none |
| RTIs | S (one RTI type), NF (folding/empty volume not mentioned) | no "fold/collaps" in text |
| Inventory costs | X (product at vendor/retailer, RTIs at vendor/retailer) | h_s, h_b, g_s, g_b |
| Safety stocks | X, **RTI safety stock only** (plus safety return time) | Models 3–4 |
| Framework | Analytical stochastic JELS (nonlinear integer, numerically optimised) | §3–4 |

## 4. Recommendation
**(b) sentence only** (could be a row, but most cells are model-type mismatches: continuous-time JELS, not a period MILP). Place it in the RTI paragraph next to Hariga2016 (same authors, SS product + container inventory) as the JELS stream on RTIs in a single vendor–single buyer chain.

Effect on our gap:
- **Narrows "SS + RTIs":** SS with RTIs is an established JELS setting (Glock & Kim 2014/2015/2016, Hariga et al. 2016). We should not present SS with RTIs as new.
- **Narrows "safety stocks of RTIs":** an RTI safety stock (and a two-bin interpretation) already exists. It does **not** cover coverage stocks of *both* products and RTIs in a multi-period operational plan; the paper itself names product safety stock as future work, which supports our coverage stocks at both nodes.
- **Does not narrow the 3D/loading gap:** vehicle capacity is a single RTI count β, identical whatever the RTI type and with no empty/full distinction; useful as another example of the unit-count capacity we argue against.

Contrast sentence: Glock & Kim (2016) protect a single vendor–single buyer chain against late RTI returns with RTI safety stocks and safety return times, but in a continuous-time lot-sizing model where a truck holds a fixed number of RTIs; we plan period by period with coverage stocks of products and RTIs and with 3D truck loads.

## 5. BibTeX (no existing entry)
```bibtex
@article{GlockKim2016SafetyJELSRTI,
  author  = {Glock, Christoph H. and Kim, Taebok},
  title   = {Safety measures in the joint economic lot size model with returnable transport items},
  journal = {International Journal of Production Economics},
  volume  = {181},
  pages   = {24--33},
  year    = {2016},
  doi     = {10.1016/j.ijpe.2015.06.016}
}
```
(Front matter: IJPE 181 (2016) 24–33; received 9 Sep 2014, available online 23 Jun 2015; DOI matches Crossref.)
