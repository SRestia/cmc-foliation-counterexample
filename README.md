# A smooth counterexample to the constant mean curvature foliation conjecture

**Status:** complete proof with a verification record. Reviewed by AI models from two vendors, not peer reviewed. No Lean formalization. The proof depends on our two preprints on [maximal slicings](https://github.com/SRestia/maximal-slicing-counterexample) and [smooth vacuum naked singularities](https://github.com/SRestia/smooth-vacuum-naked-singularity), which are not peer reviewed either.

> [Project difficulty · v2](https://github.com/SRestia/ai-for-math-research/blob/main/docs/scoring-v2.md)　 6-medium ── **114.3** ── 6-high　 ·　 Near the 114 boundary · filed under **6-high** (Claude 114.2, GPT 114.4)

Take vacuum initial data of constant mean curvature on a compact three-manifold. Rendall ([1996](https://arxiv.org/abs/gr-qc/9606049), Conjecture 1) and Andersson ([gr-qc/9911032](https://arxiv.org/abs/gr-qc/9911032), Conjecture 3) conjectured that the maximal development contains a foliation by compact hypersurfaces of constant mean curvature (CMC), and that the mean curvature of the leaves takes all real values if the manifold admits a metric of positive scalar curvature. The paper gives a smooth counterexample.

**Theorem.** On $`\mathbb{RP}^3\#\mathbb{RP}^3`$, which admits metrics of positive scalar curvature, there are $C^\infty$ vacuum data with vanishing mean curvature and a number $H_{\ast}<\infty$ such that the maximal globally hyperbolic development contains no compact spacelike hypersurface whose mean curvature is everywhere at most $-H_{\ast}$. In particular the mean curvatures of compact CMC hypersurfaces are bounded on the contracting side.

**Corollary.** No foliation by compact CMC hypersurfaces covers this spacetime. This contradicts the part of Rendall's Conjecture 2 that concerns positive Yamabe type.

**Previously known and scope:**
- *Expected mechanism.* Rendall noted in 1996 that vacuum naked singularities might violate the conjecture. No smooth vacuum example was available.
- *Other failures.* Isenberg and Rendall ([gr-qc/9710053](https://arxiv.org/abs/gr-qc/9710053)) treated dust. Chruściel, Isenberg and Pollack ([gr-qc/0403066](https://arxiv.org/abs/gr-qc/0403066)) constructed vacuum spacetimes without any compact CMC hypersurface; these do not start from CMC data.
- *New here:* a way to close up asymptotically flat maximal vacuum data to a closed manifold without changing a prescribed compact part, and the one-sided sweeping argument for hypersurfaces of large negative mean curvature.
- *Not covered:* the result is about special data on one topological type of Yamabe type $+1$. It does not address generic data or the Yamabe types $0$ and $-1$, for which Rendall's Conjecture 2 has a separate statement.

[Zenodo (DOI 10.5281/zenodo.25824022)](https://doi.org/10.5281/zenodo.25824022) · [Paper (PDF)](paper/cmc-foliation-counterexample.pdf) · [Manuscript (Markdown, by section)](manuscript/) · [Verification record](verification/README.md)

## Outline

1. **Closing up (§2).** A large ball of the asymptotically flat maximal data is scaled down and put into a flat ball of a closed scalar-flat manifold without Killing fields. The constraints are corrected outside the ball only, with a right inverse that preserves supports, and the mean curvature stays zero.
2. **The spacetime near the singular point (§3).** The barriers and the signal chain of the earlier papers depend only on a compact part of the initial surface. So they are also present in the closed cosmology.
3. **Large negative mean curvature (§4).** A compact hypersurface of mean curvature at most $-H$ has at most the time $3/H$ left in its future. For large $H$ it lies to the future of the boundaries of all barriers, cannot touch any of them, and would have to lie to the future of the whole signal chain. This is impossible.

## What has and has not been checked

See [verification/README.md](verification/README.md). A GPT reader first tried to refute the plan of the proof and found no fatal gap. Section 2 was written by GPT and checked line by line by Claude. The paper was then reviewed by Claude and, in a new session, by GPT, whose report was "accept after minor corrections"; Corollary 1.2 was added during that review and had its own GPT reader. All corrections are included here. The weakest places are listed in the verification record. The constructions of the two earlier papers were not reviewed again.

Reviews by AI models do not replace peer review. Independent checking is welcome.

## Contributors

| | Contribution |
|---|---|
| **Shuo Zhang** (author, [ORCID 0009-0001-3612-7703](https://orcid.org/0009-0001-3612-7703)) | Selected the problem, designed the research process and its acceptance standards, and made the strategic decisions |
| **Claude** (Anthropic; Opus 5.6) | Design of the proof; §§1, 3 and 4; integration, review and release |
| **GPT** (OpenAI; GPT-6.3 Astra) | Proposed to continue from the maximal slicing paper to this problem, and noticed that the argument also bears on Rendall's Conjecture 2; compactification theorem and the text of §2; independent review |

## How to cite

Shuo Zhang, *A smooth counterexample to the constant mean curvature foliation conjecture*, preprint, version 1.0, Zenodo, 2026. [doi:10.5281/zenodo.25824022](https://doi.org/10.5281/zenodo.25824022) (all versions: [doi:10.5281/zenodo.25824021](https://doi.org/10.5281/zenodo.25824021))

## Building the PDF

`paper/build.py` typesets the sections in `manuscript/` with pandoc and XeLaTeX.

    python paper/build.py
