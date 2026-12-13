# Mahdiar Riemann Research

**Author and repository owner:** Mahdiar Mehregan-Jam  
**AI research collaborator:** OpenAI ChatGPT (Sol 5.6 research sessions)  
**Project release date:** 12 December 2026  
**Scientific status:** an audited analytical and computational research record — **not an independent claim of a completed proof or disproof of the Riemann Hypothesis**

> The repository is under final publication staging. No partial upload, floating-point minimum, finite computation, equivalent criterion, or auxiliary lemma should be cited as a proof of RH.

## Research scope

This project records a long-running parallel human–AI investigation of the zeros of the Riemann zeta function. It began with plots of the scalar field `|ζ(s)|` and large CPU/GPU searches, then moved toward Li coefficients and `log ξ`, Weil/Toeplitz positivity, Herglotz and Cayley transforms, Hermite–Fock compression, Nuttall determinant asymptotics, and certificate-oriented zero isolation.

The project distinguishes four levels of evidence:

1. a numerical candidate;
2. a replayable finite certificate;
3. an analytic theorem with closed quantifiers; and
4. a uniform statement covering every index and every zero height.

The work produced bounded identities, finite theorems, software invariants, obstruction results, corrections, and reproducibility programs. It recovered known zeta zeros numerically. It did **not** certify a zero away from the critical line and did **not** independently prove or disprove RH.

## Contribution record

This was parallel collaboration, not a one-way prompt-and-answer process. Both contributors proposed ideas, attempted intermediate proofs, searched for counterexamples, audited arguments, and withdrew or repaired claims when errors were found.

The internal project attribution is:

- the **Li-coefficient line**, including its main strategy and the bounded/common-cutoff derivations developed in the archive, is attributed to **Mahdiar Mehregan-Jam**;
- the **Herglotz/Cayley/Toeplitz line** is attributed to **ChatGPT (Sol 5.6)**; and
- later auxiliary lemmas, counterexamples, computational programs, obstruction results, and audits arose through the continuing collaboration of both.

Here “proof” and “disproof” refer to explicitly stated auxiliary lemmas, finite statements, model claims, or intermediate conjectures unless RH itself is named. No independent human mathematician, university supervisor, or journal referee had completed a line-by-line review at the release date.

## Main audited mathematical items

For a nontrivial-zero candidate `ρ = β + iγ`, the exact identity

```math
\left|1-\frac1\rho\right|^2-1
=\frac{1-2\beta}{|\rho|^2}
```

shows that `|1-1/ρ| ≤ 1` is equivalent to `β ≥ 1/2`. It becomes evidence about RH only after `ρ` has independently been certified as a zero.

With one common height cutoff `T`, the finite Li second difference satisfies

```math
E_n(T)=\lambda_{n+2}(T)-2\lambda_{n+1}(T)+\lambda_n(T)
=-\sum_{|\operatorname{Im}\rho|\le T}
\frac{(1-1/\rho)^n}{\rho^2}.
```

The `1/ρ²` weight gives absolute summability in the relevant zero sum. The resulting boundedness statement is an equivalent criterion; the project did not establish the required uniform bound for every `n`.

The certificate-oriented code separates floating-point discovery from exact-rational checker cores. A small computed `|ζ(ρ)|` is never treated as a zero certificate. A valid off-line counterexample would require rigorous ball/interval enclosures, a certified region wholly off the critical line, an argument-principle or Rouché zero count, pole/trivial-zero exclusion, and an independently replayable transcript.

## Package map

The audited university package contains:

- a 79-page English monograph in PDF, Word, Markdown, and LaTeX;
- an audited bibliography and citation metadata;
- 42 indexed research notes and a claims register;
- Python certificate checkers and regression tests;
- exploratory CPU/GPU zeta programs;
- a recovered Python research application;
- a C++/CUDA computation studio;
- Nuttall finite-model certificates;
- historical packages, figures, data, and provenance records;
- SHA-256 manifests, a publication seal, rights notices, and signing guidance.

Final local validation before publication reported:

- **516 files checked** by the repository verifier;
- **13 regression tests passed**;
- optional Arb tests skipped because `python-flint` was not installed in the build environment;
- publication seal: `MMJ-2E3FEB2A0BC875A7AB0D1B0A477AADA4F27B904C552792DD67706A70156746EF`;
- comprehensive ZIP SHA-256: `de331513328dccc6d438ef9af8e4792d9cc44f1dc3dc03e7c881181d6945729e`.

## External 2026 context

The active attempt to obtain a first independent proof or disproof was archived after the November 2026 formally verified RH announcement. That external proof is not reproduced here and is not attributed to this project. Human explanation and institutional evaluation were still developing at the release date.

Primary records:

- [Lean FRO and Mathlib Initiative — Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
- [Andrew V. Sutherland, MIT — verification files](https://math.mit.edu/~drew/grh/)
- [Clay Mathematics Institute — Millennium Prize Problems Update, 4 December 2026](https://www.claymath.org/news/millennium-prize-problems-update/)

## Ownership and citation

Copyright © 2026 **Mahdiar Mehregan-Jam**. All rights reserved.  
Contact: [mahdiarmehregan@gmail.com](mailto:mahdiarmehregan@gmail.com)

Public availability permits inspection, linking, and fair scholarly citation subject to applicable law. It does not place the work in the public domain or grant permission to republish, redistribute, sublicense, sell, or present the project under another author’s name. Third-party works retain their original rights and licenses.

Canonical repository: <https://github.com/mahdiarmehreganjam/Mahdiar-Riemann-Research>
