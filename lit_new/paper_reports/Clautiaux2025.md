# Clautiaux & Ljubić (2025) — Last fifty years of integer linear programming (EJOR invited review)

## 1. Summary
This is an invited EURO-50th-anniversary review of computational MILP. It has three parts: branch-and-cut (§2), Dantzig–Wolfe reformulation, column generation and branch-(cut-)and-price (§3), and Benders (§4). It is a methods survey with no application of its own. §3 is the part that matters for us: the basics, Lagrangian bounds, stabilisation, branching with identical subproblems, primal heuristics, modern BCP ingredients, DW extensions and arc-flow formulations. The PDF in papers/ is the in-press version ("xxx (xxxx) xxx").

## 2. Not cited yet
It is not cited in any .tex file, and neither references.bib nor method.bib has an entry for it. method.bib has only `Clautiaux2010Survey`, which is a different paper.

## 3. What it says that bears on our B&P (with location in the paper)
- **DW/CG is the standard route for C&P.** §3 intro: "It has been proposed in 1960 (Dantzig & Wolfe, 1960) and has been leveraged to solve a hard combinatorial problem (cutting stock) in 1961 (Gilmore & Gomory, 1961) … Column-generation techniques have obtained state-of-the-art results for routing, parallel scheduling, and cutting and packing problems." This is a recent, citable statement that justifies choosing B&P over truck loads.
- **Identical subproblems are aggregated (§3.2, model (6)).** "When all subproblems have the same objective and constraints, they can be aggregated into one subproblem … removes many equivalent solutions." This is exactly our one pricing problem per direction with identical trucks counted by an integer (sec_decomp.tex:11, sec_master.tex:104–107).
- **Branching with identical subproblems (§3.4).** "There are three ways to overcome this difficulty: (1) disaggregating the subproblems, (2) finding a reformulation …, or (3) branching directly on sums of the master variables." Also: "it is not advisable to branch directly on the master variables λ". Our rule of branching on X and then on the fleet vector, with robust rows and the pricing unchanged (sec_branching.tex:1–14), is option (3) combined with the "add a cut to the master" variant. It can be cited next to Vanderbeck2000; the review also points to Vanderbeck (2011) for the general multi-phase case.
- **Lagrangian bound during CG (§3.2).** "L(π̄) = π̄ᵀb₁ + θ̄ + SP(π̄,θ̄), that is, the optimal value of the restricted master problem plus the value of the pricing subproblem … Recording the best dual bound … allows one to stop". This supports the Lagrangian bound in sec_master.tex:182.
- **Primal heuristics (§3.5).** "restricted master heuristic … is generally not the best option"; "diving heuristic is now considered a method of choice". Our flow-first relax-and-fix construction is neither, so a referee may ask why we chose it over diving. A sentence positioning it against these two would help.
- **Caution, pricing via a commercial solver (§3.6, "Pricing strategies").** "Solving the pricing subproblem with a commercial MILP solver is unlikely to yield competitive results, even compared to a straightforward compact formulation." Our pricing is a MILP solved by Gurobi 13 (sec_appendix_impl.tex:79). Our results contradict this generic warning, since the compact 3D model finds no incumbent beyond five periods. That is worth one sentence in sec_decomp or sec_pricing, and it pre-empts a likely referee objection.
- **Relaxed pricing for bounds and safe dual bounds (§3.6).** "When the goal is to obtain a dual bound …, solving a relaxation of the subproblem is also possible." It also warns that pricing numerical error can give "a non-valid dual bound", referring to Fukasawa & Poirrier (2017). This connects to our certified volumetric bound for the 3D problem and to our certification effort.
- **BCP is most useful when the integrality gap is small (§3.6).** That fits our near-zero volumetric gaps; the larger gaps on the 3D benchmark are where the review's caveat bites.
- **Generic BCP solvers (§2.4/§5).** SCIP/GCG is a "generic branch-cut-and-price solver", alongside VRPSolver. One sentence could explain why we built a custom implementation: the pricing is a 3D-geometry MILP and the master rows are inventory-coupled.

## 4. Recommendation
**(b) Sentence only, no table row.** Where to cite it:
1. **Primary: sec_decomp.tex opening**, next to `DantzigWolfe1960,Barnhart1998BranchAndPrice,Desaulniers2005ColumnGeneration`, as the recent survey of DW/CG practice and its C&P track record.
2. **sec_branching.tex:12**, next to `Vanderbeck2000OnIntegerProgramming`, for branching on aggregate sums with identical subproblems.
3. **The lit review**, only if a "modelling & resolution approach" paragraph is added; Figure fig:tikz1 has that side node, but no subsection exists. Pair it with Mahvash2018, Zhang2026 and Xu2026 to say that B&P/CG over loading patterns or routes exists, while CG over inventory-coupled 3D truck loads does not.

It does not narrow the gap. It is a survey and does not mention 3D vehicle loading. The most useful contrast for our paper is the warning about pricing with a commercial MILP solver, which we should address explicitly.

## 5. Bib check
There is no entry in references.bib or method.bib. The proposed entry below comes from lit_new/zotero_results.md:300. The DOI matches the Zotero record. Volume, issue and pages **cannot be verified from this PDF** because it is the in-press version; check them on the publisher page before adding.

```bibtex
@article{Clautiaux2025LastFiftyYearsILP,
  author  = {Clautiaux, Fran{\c c}ois and Ljubi{\'c}, Ivana},
  title   = {Last fifty years of integer linear programming: A focus on recent practical advances},
  journal = {European Journal of Operational Research},
  year    = {2025},
  volume  = {324},
  number  = {3},
  pages   = {707--731},
  doi     = {10.1016/j.ejor.2024.11.018}
}
```
