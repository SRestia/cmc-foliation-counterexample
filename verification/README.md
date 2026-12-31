# Verification record

Paper: *A smooth counterexample to the constant mean curvature foliation conjecture*, version 1.0, 31 December 2026.

**Status.** The proof is complete at the level of a normal mathematics paper. It has been checked by AI models from two vendors. It has not been peer reviewed, and nothing has been formalised in Lean.

## Dependence on earlier papers

The theorem depends on *A counterexample to the long-time existence of maximal slicings of asymptotically flat vacuum spacetimes* ([repository](https://github.com/SRestia/maximal-slicing-counterexample), [Zenodo](https://doi.org/10.5281/zenodo.25822113)), and through it on *Naked singularities from smooth asymptotically flat vacuum initial data* ([repository](https://github.com/SRestia/smooth-vacuum-naked-singularity), [Zenodo](https://doi.org/10.5281/zenodo.25821021)). Neither is peer reviewed. The present proof is valid only if the constructions taken from them are. The properties of the spacetime and of the barriers are listed in Proposition 3.1. Lemma 3.3 also uses [Z, Lemma G.3], and Lemma 4.1 adapts the proof of [MS, Lemma 4.2]. Section 2 does not depend on the earlier papers.

## How it was checked

1. *Before writing.* GPT was asked to refute the plan. It found no fatal gap. It required, among other things, that the comparison boxes be uniform, that the area comparison be proved for surfaces that are not maximal, and that the small-diamond criterion be applied in the closed spacetime itself. It also wrote out independent proofs of the statements of Sections 3 and 4.
2. *Drafting.* An earlier sketch of the closing-up theorem by GPT was checked by a new GPT session, which confirmed it and wrote it out as Section 2 with a shorter regularity argument. Claude checked Section 2 line by line and wrote Sections 1, 3 and 4.
3. *Review of the complete text.* Claude read the complete text once. A new GPT session then refereed it against the two earlier papers: accept after minor corrections (7 items). They concerned the exact form of the conjecture in the abstract, the description of the singular point, four quotations or formulations in Sections 3 and 4, and the statement of dependence in this record. All are included.
4. *Corollary 1.2.* It was added while the review was running, after GPT had pointed out that the argument bears on Rendall's Conjecture 2. The wording of the conjecture was compared with the original paper. A separate GPT session refereed the corollary: accept after minor corrections (3 items, on disconnected hypersurfaces and on the exact wording of the two conjectures). All are included.

## Where to look first

1. Section 2: the right inverse that preserves supports up to the boundary of the ball, and the nonlinear step with exactly vanishing trace.
2. Proposition 3.1(d) and (e): these are the points at which the analysis of the earlier papers enters.
3. Lemma 4.1 for surfaces of non-positive mean curvature; it is used only for deformations to the future.

## Limits of the checks

- The earlier papers were not checked again here, only the places that are quoted.
- Standard results are quoted without proof: Hawking's estimate, the theorem that compact spacelike hypersurfaces are Cauchy surfaces, elliptic theory on closed manifolds.
- The prior-art search for this problem dates from 30 December 2026 and was made for the open problem, by two groups. It found no solution. Subscription-only and unindexed work may have been missed.
- All reviewers were AI models. Reviewers can miss the same error.
