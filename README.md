# Adding one eigenvalue and the order of arrival

Zenodo: [doi:10.5281/zenodo.25242462](https://doi.org/10.5281/zenodo.25242462) (all versions).

Yitzchak Shmalo · 15 December 2026

[Read the paper](paper/Adding_One_Eigenvalue.pdf) · [LaTeX source](paper/Adding_One_Eigenvalue.tex) · [Full proofs](https://doi.org/10.5281/zenodo.25190755)

This is a short account of two results from [*Growing random spectra one point at a time and the order of the eigenvalues*](https://github.com/yspennstate/growing-random-spectra-one-point-at-a-time). The first gives a sampling rule for the next point. The second rules out stationarity for the order in which points arrive on the circle.

## Abstract

Can we add one eigenvalue to a random spectrum and keep all the old ones? Lyons asked for an explicit coupling of an n × n matrix from the Gaussian unitary ensemble with an (n + 1) × (n + 1) one under which every eigenvalue of the first is an eigenvalue of the second, or, in a weaker form, for such a coupling of the two eigenvalue sets. He asked the same for the circular unitary ensemble. For both ensembles and at every size we give the conditional law of the new eigenvalue and an exact rule for sampling it, and we lift the rule to the matrices. The rule is a rejection sampler whose acceptance probability is the limit of an explicit iteration. It uses n + 1 proposals on average at size n, and its acceptance test terminates almost surely for the standard Gaussian, circle and disk measures. For the circular unitary ensemble the order of arrival can never be stationary.

## Proofs in the full paper

The sections in the table refer to the [49-page edition](https://zenodo.org/records/25190755/files/Growing_Spectra.pdf).

| In the short paper | In the 49-page edition |
| --- | --- |
| Theorem 3.1, the insertion rule | [Theorem C.1, p. 42](https://zenodo.org/records/25190755/files/Growing_Spectra.pdf#page=42) |
| §§4.1–4.3, the determinant estimate and descent | [§§C.1–C.2, p. 43](https://zenodo.org/records/25190755/files/Growing_Spectra.pdf#page=43) |
| §4.4, convergence and uniqueness of the score up to a constant | [§C.3, p. 44](https://zenodo.org/records/25190755/files/Growing_Spectra.pdf#page=44) |
| §4.5, the error bound and the stopping rule | [§§C.4–C.5, pp. 45–46](https://zenodo.org/records/25190755/files/Growing_Spectra.pdf#page=45) |
| Theorem 5.1, consecutive circular windows | §9, which also gives a quantitative finite-window result |
| Corollary 5.2, the fixed-weight obstruction | [Corollary 9.5, p. 27](https://zenodo.org/records/25190755/files/Growing_Spectra.pdf#page=27) |

## Reading the sampling rule

The conditional expected number of proposals is H(X) for a given spectrum X. Averaging over X gives n + 1. Evaluating the acceptance test involves further integrations. Their expected computational cost is unknown.

The coupling keeps the old spectrum inside the new spectrum. It places no requirement on the old matrix being a principal submatrix.

## Background

[Russell Lyons, §3.8](https://arxiv.org/abs/1406.2707) asks for natural couplings. Stochastic domination gives existence. The iteration in the paper specifies a conditional law for the added point.

For the theory of determinantal point processes see [Hough, Krishnapur, Peres and Virág](https://doi.org/10.1214/154957806000000078). For the reference on proportional fitting in [6] see [Rüschendorf, *Annals of Statistics* 23, 1160–1174](https://doi.org/10.1214/aos/1176324703).

## Building the paper

Run `latexmk -pdf -halt-on-error Adding_One_Eigenvalue.tex` in the `paper` directory with a TeX installation that includes TikZ, AMS classes and the packages listed in the source.
