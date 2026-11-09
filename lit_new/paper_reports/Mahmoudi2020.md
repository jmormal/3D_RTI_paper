# Mahmoudi & Parviziomran (2020) — Reusable packaging in supply chains: a review

## 1. Summary
Systematic review (Scopus + forward/backward snowball, 2857 → 86 papers) of reusable packaging (primary, secondary, tertiary/RTIs). Three streams: (1) environmental/economic feasibility (31%), (2) logistics system design — depot/transfer/switch pool systems (4%), (3) operations management — inventory control, routing, RFID, repair/purchase, performance measurement (65%). Ends with a research agenda (Sect. 6). No model of its own; review only. Not industry-specific (automotive appears via Twede & Clarke 2004, Mollenkopf et al., Zhang et al. 2015).

## 2. Citation status
Not cited anywhere in the repo; not in references.bib / method.bib. (Glock 2017, IJPE 183B, the RTI decision-support review it positions itself against, is also absent from both bibs — see §4.)

## 3. Classification
Review paper → no row in table:ComProTra or table:ComCP.

## 4. Recommendation: (b) sentence only — yes, usable as umbrella citation
Best placed as the opening citation of the RTI paragraph (sec_litreview.tex, before "Some models further integrate…"), or in the intro next to the RTI definition ("returnable containers or RTIs, which are used as tertiary packaging"). It explicitly defines RTIs as reusable *tertiary* packaging (Sect. 1.1: "'returnable packaging materials' and 'returnable transport items' are the terms used for reusable primary and tertiary packaging, respectively"), and lists "collapsible plastic boxes" among RTIs — supports our wording. Strongly suggest citing **Glock (2017)** alongside it: the RTI-specific review and the standard umbrella reference for RTI decision models.

Gap-relevant statements (quotable, Sect. 6 unless noted):
- Coordination / safety stock of both product and RTIs — supports our coverage stocks at both nodes: "considering the safety stock of a finished product along with that of reusables into an inventory management model would help us to protect the system against stockouts".
- Coordination of production, delivery and return cycles not addressed: "coordination of a supplier's production cycle with a third-party's delivery schedule and recipients' returning cycles has not been addressed in the existing decision support systems, while in practice, such coordination is a must."
- Container size/space matters (Sect. 5, on Glock & Kim 2014): "the inventory cost of a container is independent of its capacity/size, while in practice, larger containers require more storage space" and "the supplier has limited options to choose from (e.g., the restrictions imposed by the transport service provider)" — loosely supports modelling container dimensions explicitly.
- Sect. 3 intro: "More vehicles, added weight, reverse logistics costs… are the tolls of using reusable packaging" — supports the transport-cost motivation for empties.

What it does NOT say: no mention of container/truck loading, bin packing, foldability as a modelling feature, or volumetric vs geometric capacity. It cannot be cited as identifying our 3D-loading gap; at most "the review does not address how RTIs are loaded".

Caution — one point cuts against a novelty claim: Sect. 6(1) "the majority of literature have considered a supply chain with a single sender and a single recipient". So our SS configuration is not itself novel in the RTI literature (those are mostly lot-sizing/EOQ models without transport capacity); don't present SS as a contribution.

Does not narrow the gap.

## 5. Bib
No entry exists. Correct entry (front matter: IJPE 228 (2020) 107730; doi 10.1016/j.ijpe.2020.107730):

```bibtex
@article{Mahmoudi2020ReusablePackagingReview,
  author  = {Mahmoudi, Monirehalsadat and Parviziomran, Irandokht},
  title   = {Reusable packaging in supply chains: A review of environmental and economic impacts, logistics system designs, and operations management},
  journal = {International Journal of Production Economics},
  year    = {2020},
  volume  = {228},
  pages   = {107730},
  doi     = {10.1016/j.ijpe.2020.107730}
}
```
Suggested companion (verify pages from publisher before adding): Glock, C.H. (2017). Decision support models for managing returnable transport items in supply chains: A systematic literature review. IJPE 183(Part B), 561–569, doi:10.1016/j.ijpe.2016.02.015.
