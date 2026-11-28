# Ray counts in quantum Latin squares

For every order $n \ge 6$, a quantum Latin square can have exactly $c$ distinct complex rays if and only if

$$
n \le c \le n^2 \qquad\text{and}\qquad c \ne n+1.
$$

A quantum Latin square is an $n \times n$ array of unit vectors in $\mathbb C^n$ whose rows and columns are orthonormal bases. Two entries count as the same ray when one is a phase multiple of the other. The Lean theorem `QuantumCertificate.spectrum` uses this projective count. [Definition of the ray count](Quantum/Exact.lean#L99) · [Spectrum theorem](Quantum/Spectrum.lean#L27)

Alexander Stephen Donahue’s *Quantum Latin Design Frontier* also states the full theorem for $n \ge 6$. Its 27 November 2026 release includes constructions for all 19 order-seven counts marked uncertain in Zhang, Lv and Cao’s Table 6. Its Lean development proves construction lemmas and checks the arithmetic coverage of the listed counts. Here the final Lean declaration gives the equivalence directly for squares in complex Euclidean space. [Donahue’s release statement](https://github.com/0thernes/quantum-latin-design-frontier/blob/4c3b6df264f6bd45dd5d6c08aba0eca14299e9f1/README.md#L24) · [Donahue’s Lean statement](https://github.com/0thernes/quantum-latin-design-frontier/blob/c0ba7735c09a2d45aaa3c2dd295a6d294e43159d/lean/Challenge.lean#L128)

GitHub recorded a public push containing this theorem and the 139 mathematical Lean sources in this edition at 06:03:02 UTC on 27 November 2026. All 139 match byte for byte. The standalone package adds a `Result.lean` entry point. GitHub records creation of Donahue’s *Spectrum Frontier* at 13:36:18 UTC and *Design Frontier* at 17:31:24 UTC that day. This establishes the order of publication in the compared GitHub repositories. [Public push history](https://api.github.com/repos/4ndrxxs/formal-combinatorics/events) · [Theorem in the pushed tree](https://github.com/4ndrxxs/formal-combinatorics/blob/228ee6d0b51a7a6a9eadbe1c17143aae5b9fd5ed/Quantum/Spectrum.lean) · [Spectrum Frontier repository record](https://api.github.com/repos/0thernes/quantum-latin-spectrum-frontier) · [Design Frontier repository record](https://api.github.com/repos/0thernes/quantum-latin-design-frontier)

## The three exceptional orders

Zhang, Wang and Ji had already proved the full spectrum for every multiple of four from order 8. Zhang, Lv and Cao proved the same characterization for all $n \ge 8$ outside orders 9, 11 and 23. Their Table 6 records which counts they could attain at these three orders. The theorem here includes the following cases. [Zhang, Wang and Ji](https://arxiv.org/abs/2507.05642) · [Zhang, Lv and Cao, Theorem 1.2 and Table 6](https://arxiv.org/html/2607.19969v2#S5.T6)

| Order | Full spectrum | What the proof supplies |
| ---: | --- | --- |
| 9 | 9 and 11–81 (72 counts) | All 13 values listed as uncertain, namely 34, 60–62, 65–71, 73 and 74. [Order-nine theorem](Quantum/NineClassification.lean#L11) |
| 11 | 11 and 13–121 (110 counts) | An exact witness for each count, including 119. Table 6 places 105, 111 and 112 in both columns. [Order-eleven theorem](Quantum/OrderElevenSpectrum.lean#L22) |
| 23 | 23 and 25–529 (506 counts) | In particular, 528 rays in 529 cells, the sole uncertain count in that row of Table 6. [General induction](Quantum/SpectrumInduction.lean#L10) |

Donahue’s separate *Quantum Latin Spectrum Frontier* lists 87 cases, comprising 13 at order 9, 73 at order 11 and the Lean certificate for 528 at order 23. The *Design Frontier* release counts 68 targets at order 11. The *Spectrum Frontier* verifier uses symbolic arithmetic for the order-9 and order-11 recipes. For some order-11 ray comparisons it uses a numerical nonzero test on a matrix minor. [Case ledger](https://github.com/0thernes/quantum-latin-spectrum-frontier/blob/728c1536f96c1f4a8404b71abd89a6778602f297/data/spectrum_closure_ledger.json) · [Verification scope](https://github.com/0thernes/quantum-latin-spectrum-frontier/blob/728c1536f96c1f4a8404b71abd89a6778602f297/LIMITATIONS.md#L5) · [Ray comparison in the verifier](https://github.com/0thernes/quantum-latin-spectrum-frontier/blob/728c1536f96c1f4a8404b71abd89a6778602f297/python/verify_spectrum_exact_symbolic.py#L479)

Yongxian Zhang’s separate archive gives the full spectra at 9 and 23, together with exact order-11 witnesses for 66, 106, 113, 115 and 119. Its order-11 classification covers a specified construction family. The GitHub release was published at 17:27 UTC on 27 November 2026. [Proofs and checkers at the tagged revision](https://github.com/mxym/math/blob/2bf8f167b02bdd4f263eda700a32f832236ec8bc/README.md) · [Zenodo record](https://doi.org/10.5281/zenodo.24597972)

## Proof

The first row supplies $n$ rays and the whole array has only $n^2$ cells. If there were just one extra ray, a row containing it would share $n-1$ rays with the first row. Their orthogonal complement is one-dimensional and forces the last ray of each row to coincide. [Ray-count bounds](Quantum/Bounds.lean#L102)

For orders 6 through 11 the proof gives exact witnesses. At order nine, ten of the 13 entries above come from coordinatewise products of rows of complex Hadamard matrices. The other three use $\mathbb C^9=\mathbb C^5\oplus\mathbb C^4$. For 34, for example, the two summands contribute 25 and 9 rays. Some Hadamard matrices come from the classification of Lampio, Östergård and Szöllősi. [Hadamard witnesses](Quantum/OrderNine.lean#L41) · [The 34-ray square](Quantum/OrderNineGluing.lean#L28) · [Butson matrix dataset](https://doi.org/10.5281/zenodo.2585766)

For $n=2m \ge 12$, four order-$m$ squares occupy two orthogonal $m$-dimensional subspaces. Rotating one square away from another keeps their sets of rays disjoint when the construction needs their counts to add. For $n=2m+1 \ge 13$, two order-$(m+1)$ squares share a coordinate basis. A punctured order-$(m+1)$ square supplies a basis of the other summand along every row and column with the diagonal removed. These two constructions give the induction step. [Even orders](Quantum/EvenSpectrum.lean#L48) · [Odd orders](Quantum/OddInduction.lean#L71) · [Punctured-square construction](Quantum/UniversalPuncture.lean#L139)

## Earlier proofs and source attribution

At order six, Xu constructed five of the six counts listed as uncertain in Table 6. Das and Kumar supplied 29 and completed the order-six spectrum. The witness for 29 here has integer projective representatives and a rational reflection symmetry. [Xu’s constructions](https://arxiv.org/abs/2607.11800v3) · [Das and Kumar, Corollary 4.1](https://arxiv.org/html/2608.12607#S4.Thmtheorem1) · [The integer witness](Quantum/SmallSixRational29.lean#L160)

Yuankai Guo established the order-seven spectrum and published Lean certificates for 24–42 and 45. This proof uses his certificates for 24–40 and 42 from revision `e576b6a`. The adapted sources retain his attribution. Their changes update the import paths and Lean’s elaboration heartbeat limit. [Guo’s archived paper and certificates](https://doi.org/10.5281/zenodo.22852780) · [Pinned upstream source](https://github.com/Theophilus1030/QLS7/tree/e576b6acd562601fe22890d0a399f0f563e4dbd4) · [Order-seven proof](Quantum/SmallSeven.lean#L48) · [Apache License 2.0](Quantum/SmallSevenGuo/LICENSE)

## English manuscript

The manuscript gives the proof for all orders at least six. Donahue also announced the full spectrum in November 2026. Zhang's archive gives additional exact constructions. [Donahue's dated release](https://github.com/0thernes/quantum-latin-design-frontier/tree/4c3b6df264f6bd45dd5d6c08aba0eca14299e9f1) · [Zhang's archive](https://doi.org/10.5281/zenodo.24597972)

[Read the manuscript (PDF)](paper/main.pdf) · [LaTeX source](paper/spectra.tex)

## Verify in Lean

With Lean installed through Elan, run the following commands from the repository root. The project pins Lean and mathlib to `v4.36.0`. The build imports the theorem and prints its axiom dependencies. The last command rechecks the module that declares it. [Toolchain](lean-toolchain) · [Dependency lock](lake-manifest.json) · [Build entry point](Result.lean)

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Quantum.Spectrum
~~~

The same proof is preserved in the author’s earlier research archive. [Archived theorem source](https://github.com/4ndrxxs/formal-combinatorics/blob/1024b8d59eca29300691c87cb92c1c1fa51940c6/Quantum/Spectrum.lean#L27)
