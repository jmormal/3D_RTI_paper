# Alonso2020: Alonso, Alvarez-Valdes & Parreño (2020), 4OR 18(1):49–72

## 1. Summary
A multi-container loading problem for a large European distribution company (instances from ORTEC) that ships big quantities point to point between its central and regional logistics centres, with no routing. Boxes are first built into pallets of three kinds: stock pallets (one product), case pallets (one product per layer, layers predefined by the company) and rest pallets (strongly heterogeneous, built in preprocessing by a 3D bin-packing algorithm). Pallets are then placed on a fixed two-row grid of floor positions in one truck type. Constraints:
- total weight and front/rear axle limits (law of levers);
- centre of gravity between the axles;
- dynamic stability: no gaps between pallets lengthwise, both rows filled per column, pallet height at least half the truck height, with one exception of each allowed per truck;
- delivery dates over a horizon of about one week (§3.3, §5).

The primary objective is the number of trucks; the secondary one is the load of the last truck. The method is a GRASP with four improvement moves (refill, layer exchange, levelling, ejection chains) and a statistical filter. It was tested on 111 real instances and compared with the integer linear model of Alonso et al. (2017, Omega 66:106–117). GRASP is equal or better in all but 5 of 444 comparisons, and the IP finds no feasible solution 16 times (Table 6).

## 2. Verdict on our sentence
Our text: "tackle a practical container-loading problem with time-sensitive constraints, addressing dynamic stability constraints while stacking products on pallets and loading them onto trucks during different time periods."
- **"time-sensitive constraints" / "different time periods": accurate but vague.** The time element is delivery dates over a planning horizon (about one working week). Products "cannot be delivered after their delivery dates, although they can be delivered before" (§3.3).
  - Early delivery is used only to top up the last, partly full truck of a day with products for the next day. Each pallet holds products of one day only, and the day order is kept across trucks (§5).
  - The days are solved sequentially (Algorithm 3), not as a joint multi-period optimisation.
  - There is no inventory or holding cost. Time enters only through the deadlines.
- **"dynamic stability": correct** (§3.2, Fig. 3). Static stability is guaranteed by how pallets are built.
- **"stacking products on pallets and loading them onto trucks": correct.** Pallet building and placement are decided jointly in the GRASP, not in two phases (end of §3).
- **Missing key facts:**
  - axle-weight and centre-of-gravity constraints;
  - the number of trucks is the objective;
  - GRASP beats the IP of Alonso et al. (2017).
- A suggested factual rewording, if wanted: "tackle a multi-container loading problem in which products are packed into pallets and pallets into trucks, under axle-weight, centre-of-gravity and dynamic stability constraints, with delivery dates over a weekly horizon that allow products to be shipped early to fill a truck."

## 3. Classification for table:ComCP (current row: SSSCSP | GRASP | X | X | X | X | X)
| Cell | Verdict | Evidence |
|---|---|---|
| Problem type: SSSCSP | **Correct.** The authors classify pallet-then-truck problems as Single Stock Size Cutting Stock Problems (§2, p. 52). One truck type, minimise the number of trucks for all demand (input minimisation), weakly heterogeneous items (layers/pallets of few products). | "the two problems can be classified as Single Stock Size Cutting Stock Problems" (§2) |
| Resolution: GRASP | Correct | §4 |
| Orientation: X | **Doubtful; should be blank.** There is one pallet type on a fixed grid of floor positions (Fig. 2). Layer compositions are fixed beforehand by the company, and no rotation of pallets or layers is modelled anywhere (no mention of rotation or orientation in the text). Only the rest pallets come from a 3D bin-packing algorithm (Parreño et al. 2010) in preprocessing, outside the problem. | §3, Fig. 2 |
| Weight: X | Correct: truck weight limit Q | §3.1 |
| Load balance: X | Correct: front/rear axle limits Q1/Q2 and centre of gravity between the axles | §3.1, §4.1 step 2, move 4.3.3 "levelling" |
| Stability: X | Correct: dynamic stability (longitudinal/lateral, height rules); static stability by construction | §3.2 |
| Time-dependent: X | **Correct, but limited to delivery dates.** There are delivery deadlines over a weekly horizon, early shipment is allowed and days are solved sequentially. There is no inventory or holding cost. | §3.3, §5, Alg. 3 |

table:ComProTra is not applicable: it is a pure C&P paper with no inventory or transport-cost model. The truck count is the transport proxy.

## 4. Recommendation
**(a) Keep the table row and the sentence**, with Orientation emptied and the sentence sharpened as above. Note: its Time-Dependent X means delivery deadlines and sequential days. Ours means inventory-coupled periods, where loads are chosen jointly over the horizon with holding costs and RTI returns. One clause in Research Gaps could state that difference.

**Most important contrast:** Alonso et al. place layered pallets on fixed floor positions, which is close to our stacks of homogeneous layers in slots. Each pallet is a stack of whole layers, one product per layer for case pallets, with heights limited by the truck. This resembles our "stacks of whole homogeneous layers" (sec_problem). The differences:
- Their floor grid is fixed and there is a single pallet footprint. Ours chooses slot positions and orientations by a MILP inside pricing.
- Their periods are deadlines without inventory.
- They have no return flow and no foldable RTIs.
- They use a heuristic with no bounds.

It does not narrow our gap beyond what the row already shows. It does support the claim that a layered stack representation is standard in industrial truck loading.

**Related paper:** the IP compared in §6 (Table 6) is Alonso, Alvarez-Valdes, Iori, Parreño & Tamarit (2017), *Mathematical models for multicontainer loading problems*, Omega 66:106–117. It is not the 2019 C&IE paper "Mathematical models for Multi Container Loading Problems with practical constraints" (C&IE 127:722–733). That C&IE paper is **not cited** in Alonso2020, which received its revised version in Nov 2018. If one exact-model reference from this group is wanted for the review, Omega 2017 is the one Alonso2020 itself uses as its IP benchmark. The C&IE 2019 paper would need its own check.

## 5. Bib check
references.bib entry `Alonso2020AConstraints`:
- title, authors (Alonso, Alvarez-Valdes, Parreño), journal 4OR, vol. 18, no. 1, pp. 49–72, year 2020 and doi 10.1007/s10288-018-0397-z all **match** the front matter ("4OR (2020) 18:49–72"; received 22 May 2018, published online 1 January 2019).
- `month = {3}` cannot be confirmed from the PDF; it is harmless.
- No changes needed.
