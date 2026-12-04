# morse-theory

Notes on Morse theory, following Milnor's *Morse Theory*, from the Morse lemma and Morse homology through the index theorem and Bott periodicity.

- **[morse-notes.pdf](morse-notes.pdf)**: the compiled notes (amsart, 99 pages)
- **[morse-notes.tex](morse-notes.tex)**: the main file (preamble, macros, bibliography)
- **[chapters/](chapters/)**: one file per chapter

Each chapter has three numbered sections (two in Chapter 10). Each section gives the definitions and prerequisites it needs, the main statements with proofs or proof sketches, and worked examples.

## Contents

| Chapter | Sections |
|---|---|
| 1. Preliminaries | Smooth manifolds and maps · Vector fields and Riemannian metrics · Homotopy and cell complexes |
| 2. The local theory | The Hessian and the Morse index · The Morse lemma · The geometry of the normal form |
| 3. Gradient flows and sublevel sets | Gradient vector fields and flows · The no critical values theorem · Crossing a critical value |
| 4. Cell structures | Review and worked problems · CW complexes from Morse functions · Examples and the Euler characteristic |
| 5. Homology and the Morse inequalities | Chain complexes and homology · Cellular homology and examples · The Morse inequalities |
| 6. Genericity and the Morse–Smale condition | Sard's theorem and generic height functions · Transversality and Morse functions · Stable and unstable manifolds; the Morse–Smale condition |
| 7. Morse homology | Isolated flow lines and the Morse differential · Broken trajectories and ∂² = 0 · Morse homology and examples |
| 8. Riemannian geometry and path spaces | Covariant differentiation, parallel transport, geodesics · The exponential map and completeness · Path spaces and energy |
| 9. Jacobi fields and the index theorem | First and second variation · Jacobi fields and conjugate points · The Morse index theorem |
| 10. Two applications | The Lefschetz hyperplane theorem · The Bonnet–Myers theorem (and Synge's theorem) |
| 11. Morse theory on path space | Broken-geodesic approximation · Morse inequalities on path space · Cartan–Hadamard |
| 12. Bott periodicity | Homotopy groups, loop spaces, fibrations · Shortest geodesics in SU(2m) · Complex Bott periodicity |

## Building

With [Tectonic](https://tectonic-typesetting.github.io/):

```sh
tectonic morse-notes.tex
```

or with a TeX Live / MacTeX installation:

```sh
latexmk -pdf morse-notes.tex
```

The preamble only uses standard packages (amsart, amsmath, amsthm, mathtools, enumitem, booktabs, array, TikZ, tikz-cd, microtype, hyperref).
