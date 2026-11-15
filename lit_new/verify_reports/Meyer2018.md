# Meyer2018 (Meyer & Amberg 2018, TRE 113:147-169) - bib key Meyer2018TransportIndustry

## 1. Sentences
- (l.21) "\textcite{Meyer2018TransportIndustry} select transport concepts, including supplier milk runs, for an automotive inbound network." -> VERIFIED. Title "Transport concept selection considering supplier milk runs"; abstract: "decision support ... mixed inbound network"; Bosch Homburg case (Sec. 5.2). The model jointly selects concept (P2P/AF/MR), frequency and MR tours (Sec. 2.3, 4.1). No change needed.
- (l.21) "In all of them, transport capacity is a volume, a weight or a number of units" -> VERIFIED for Meyer: C_k "in the same unit as the pickup volume" (Table 3); case-study capacity in tons (20 t/12 t/1.95 t, Sec. 5.2).

## 2. Table 1 row
Current: MS | T|O | X | MR|FTL | V | X | X | | | X | | MILP
- Supply chain: MS -> OK (about 250 suppliers to one Bosch plant, Sec. 5.2).
- Level: T|O -> T. The model is tactical ("tactical transport concept selection", Sec. 7; decisions "for the upcoming weeks or months", Sec. 2.2). "Operational controlling" covers only a KPI and quick test (Sec. 6), not the model.
- Multi-period: X -> OK (periods t in T, a 5-day week; delivery patterns, Sec. 4.1).
- Mode: MR|FTL -> FTL|LTL|MR. AF services are "offered for LTL orders" (Sec. 2.1.3) and are one of the three concepts in the model (x_s, eq. 2).
- Transport capacity: V -> W (or V|W). Capacity C_k is generic, but the case study uses weight: "maximal load divided by the weight capacity" (Sec. 5.4).
- Transport cost: X -> OK (objective 1).
- Inventory capacity: X -> blank (weak). The only limit is "a potential inventory limit" used to filter patterns in preprocessing (Sec. 4). It is not a constraint in TC-MRS and is not used in the case study.
- RTIs: blank -> OK (not mentioned).
- RTI flow: blank -> OK ("reverse flows of parts to suppliers" listed only as future work, Sec. 7).
- Inventory costs: X -> OK (c^H_sp in objective 1; held constant in the case study, Sec. 5.3).
- Safety stocks: blank -> OK (mentioned only qualitatively, Sec. 2.1.1).
- Framework: MILP -> OK (keyword "Mixed integer linear programming"; set covering plus a priori DP tour generation, Gurobi, Sec. 4.4, 5.5).

## 3. Key omission
The model is tactical and aggregates each supplier into a single pickup weight per visit. It has no RTIs or empty-return flow (open tours assume the LSP finds return freight, Sec. 5.5) and no loading geometry. The case study shows only 56% average weight utilisation, which supports the review's point that capacity is treated as one scalar.
