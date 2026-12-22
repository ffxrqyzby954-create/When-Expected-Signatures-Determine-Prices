# When Expected Signatures Determine Prices

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 22, 2026

[Read the paper](When_Expected_Signatures_Determine_Prices.pdf) · [LaTeX source](When_Expected_Signatures_Determine_Prices.tex)

Can two markets match every signature price and every payoff observed at any fixed number k of dates, yet disagree on a bounded claim at k+1 dates? The answer depends on the growth of terminal moments.

This paper studies [D10 of the earlier MathFinLib survey](https://github.com/formal-applied-math/mathfinlib/blob/main/docs/open-problems.md) for scalar continuous martingales with the ordinary time-augmented Stratonovich signature.

- **Theorem 1.1** gives a necessary and sufficient condition for identification over a class with a log-convex moment bound.
- **Corollary 1.2** gives the respective exponential-power thresholds of 1 for real-valued prices and 1/2 for positive prices.
- **Sections 3–5** construct the nonidentifiable pairs with smooth finite-dimensional densities and strictly positive variance rates. The law can be ambiguous even with every signature level at every horizon and all joint laws at k dates. The counterexample depends on k.

The argument for sufficiency uses the moment principle developed by [Hager and Pelizzari](https://arxiv.org/abs/2607.29534). The converse keeps both the martingale property and the quoted joint laws. The theorem concerns a class of models and does not test uniqueness for an individual calibration or a normalized signature.

## Build

Run `latexmk -pdf When_Expected_Signatures_Determine_Prices.tex` with a standard LaTeX distribution. The bibliography is embedded.
