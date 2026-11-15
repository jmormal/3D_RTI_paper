# Wascher2007 (Wäscher, Haußner & Schumann 2007, EJOR 183:1109–1130) — verification

Bib entry matches the paper (vol 183, pp. 1109–1130, doi 10.1016/j.ejor.2005.12.047).

## 1. Sentences

**sec_litreview.tex:35 ("five criteria")** — VERIFIED. §4 p.1114: "Five criteria will be used ... 'dimensionality', 'kind of assignment', 'assortment of large objects', 'assortment of small items', and 'shape of the small items'". §5.2: output (value) maximisation / input (value) minimisation. The order differs from the paper, which does not matter. "has become the standard" cannot be checked in a 2007 paper, but it holds: Silva2019, Kurpel2020, Alonso2020, Schulte2025 and GimenezPalacios2026 all classify themselves with it.

**sec_litreview.tex:36 (SLOPP/MILOPP output side; SSSCSP/SBSBPP/MBSBPP input side)** — PARTLY. The names and sides are correct (Figs. 10–11, pp. 1119–1120). Two problems:
- SKP (Silva2019 row) is missing from the list. Minimal fix: after "(SLOPP)" add ", the single knapsack problem (SKP)".
- No cited row uses MILOPP; only "This paper" does. The Kurpel fix below makes MILOPP correct.

**sec_intro.tex:38** ("typology ... for a global view of container loading problems, where the different dimensions of the loading problem are described") — PARTLY. The typology covers all cutting and packing problems, and container loading is only its 3D case. Minimal fix: "container loading problems" -> "cutting and packing problems". You could also keep the current wording.

## 2. Table 2 codes against the typology definitions
Definitions: SLOPP/SKP = one large object, weakly/strongly heterogeneous items, output maximisation. MILOPP = identical large objects, weakly heterogeneous items, output maximisation. SSSCSP/SBSBPP = identical large objects, weakly/strongly heterogeneous items, input minimisation. MBSBPP = weakly heterogeneous large objects, strongly heterogeneous items.
- Chen1995 MBSBPP: OK (Silva2019 Table 1 gives "MBSBPP|MSSCSP|RCSP|RBPP").
- Junqueira2012a/b SLOPP: OK (2012a calls itself "3D-R-IIPP/SLOPP/SKP").
- Paquay2016 MBSBPP: OK (Silva2019 Table 1).
- Mahvash2018 SBSBPP: OK (identical bins, classic 3D-BPP instances).
- Grunewald2018 SSSCSP: OK (Kurpel2020 lists it under SSSCSP).
- Silva2019 SLOPP|SKP: OK (p.2: "SLOPP and the SKP").
- **Kurpel2020 SLOPP|SBSBPP -> MILOPP|SSSCSP: INACCURATE.** Kurpel p.88–89: the input-minimisation methods "can solve the MSSCSP ... also ... the SSSCSP", and the output-maximisation methods solve the MHLOPP and the MILOPP. The boxes are weakly heterogeneous, so the paper is not a bin-packing problem, and SLOPP appears only as a reduction. MHLOPP and MSSCSP would also be correct, but the sentence on line 36 would then need them too.
- Alonso2020 SSSCSP: OK (p.4: "classified as Single Stock Size Cutting Stock Problems").
- GimenezPalacios2026 SLOPP: OK (maximises volume loaded "onto a single" truck).
- Schulte2025 and Willemsen2025 MBSBPP: OK (items "weakly to strongly heterogeneous", trucks "weakly heterogeneous").
- This paper SSSCSP & MILOPP: SSSCSP is OK (identical trailers, weakly heterogeneous RTI types, minimises dispatches). MILOPP is defensible only as the fixed-truck or full-truck view.
- ODP is not used anywhere. No issue.

## 3. Key omission or contradiction
None for this paper. It is a typology with no table row. The only contradiction is the wrong Kurpel2020 code above.
