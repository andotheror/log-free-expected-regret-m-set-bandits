# Log-Free Expected Regret for $m$-Set Bandits

## Abstract

In an adversarial $m$-set bandit, a learner chooses $m$ of $d$ items and observes only their aggregate loss. The action set has size $\binom dm$, and the sharpest efficient guarantee under action-normalized losses is $\widetilde O(\sqrt{d\min\\{m,d-m\\}T})$. Its leading term contains $\log\binom dm$, inherited from action-level entropy. We remove this factor for expected regret. Our polynomial-time algorithm runs FTRL directly on the hypersimplex using the complement-symmetric Tsallis potential $-4\sum_i\sqrt{q_i(1-q_i)}$. It samples the unique maximum-entropy $m$-set law with the chosen marginals and uses a centered covariance estimator. A recent effective-resistance inequality for weighted fixed-size sampling controls both the estimator's local energy and its largest dual step. These two controls yield a new fixed-rank Tsallis stability lemma. Against fixed loss sequences, the resulting regret bound is

$$\mathbb E R_T\le 48\sqrt{d\min\\\\\\{m,d-m\\\\\\}T}.$$

The same rate holds for expected pseudo-regret against adaptive non-anticipating adversaries. For $m\le d/2$ and $T\ge dm^{3/2}$, this matches the known lower bound up to a universal constant. The result is log-free, complement-symmetric, and efficient without enumerating the action set. It also identifies why the high-probability problem remains harder: rare sets have unbounded pointwise local energy even though their expected electrical energy is optimal.

## Contributions

- A polynomial-time algorithm with expected regret at most $48\sqrt{dsT}$ for every $d,m,T$ under action-normalized losses.
- A data-dependent stability theorem controlled by the electrical width $\sum_i\sqrt{q_{t,i}(1-q_{t,i})}$, with worst-case width at most $\sqrt{ds}$.
- Constant-factor minimax optimality for $m\le d/2$ in the established long-horizon regime.
- A sharp explanation of the expectation versus tail distinction. The expected electrical energy is bounded, while exhaustive finite examples show that pointwise local energy can diverge near the boundary.

## Keywords

log-free, expected, regret, bandits, adversarial, bandit, learner, chooses, items

## Files

- `main_2026-08-13.pdf`, the paper as first published, with its OpenTimestamps proof `main_2026-08-13.pdf.ots`.
- source: `iclr2027_conference.bst`, `iclr2027_conference.sty`, `main_2026-08-13.tex`, `references.bib`.
- also: `main_2026-08-13.bbl`.
