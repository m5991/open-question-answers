# Answers to open questions, found by AI agents (December 2026)

Each line gives one or more questions from the literature, the answer, and the repository with the written proof.
**AI agents found and wrote all of this. No mathematician has reviewed it yet.** Most proofs are also
checked by the Lean 4 proof assistant; each repository says exactly what is checked and what is not.
Corrections and references to earlier work are welcome: please open an issue.

## V. Gutev, *Extension of hyperspace selections* (arXiv:2310.19085)

| Question | Answer | Repository |
|---|---|---|
| 2, 11 | No, in ZFC (uses a theorem of Shelah) | [weak-selections-zfc-counterexample](https://github.com/m5991/weak-selections-zfc-counterexample) |
| 2 | No under MA + not CH, with a first countable space | [weak-selections-cantor-tree](https://github.com/m5991/weak-selections-cantor-tree) |
| 3, 5, 6 | No, even for a separable complete metric space | [weak-selections-closed-discrete-sets](https://github.com/m5991/weak-selections-closed-discrete-sets) |
| 4 | No, for every infinite cardinal | [weak-selections-tau-cwh-counterexample](https://github.com/m5991/weak-selections-tau-cwh-counterexample) |
| 7 | No | [weak-selections-counting-argument](https://github.com/m5991/weak-selections-counting-argument) |
| 7 | No, also for normal spaces | [weak-selections-normal-space](https://github.com/m5991/weak-selections-normal-space) |
| 8, 9, 10, 19 | 8 and 9: no; 10 and 19: non-discrete examples exist | [weak-selections-subspace-examples](https://github.com/m5991/weak-selections-subspace-examples) |
| 20–23 | 21 and 23: yes; 22: yes for continuous monotone selections; 20: a characterization for metrizable spaces | [closed-set-selection-extension](https://github.com/m5991/closed-set-selection-extension) |
| 26–33 | The property in these questions holds only for compact spaces, so 26: no | [gutev-compact-to-closed-26-33](https://github.com/m5991/gutev-compact-to-closed-26-33) |
| 36–42 | All answers are positive | [gutev-selection-extension-36-42](https://github.com/m5991/gutev-selection-extension-36-42) |
| 48 | No for metrizable spaces, with a complete metric space (not zero-dimensional) | [metrizable-not-weakly-orderable](https://github.com/m5991/metrizable-not-weakly-orderable) |
| 48 | No also for zero-dimensional metrizable spaces | [zero-dimensional-not-weakly-orderable](https://github.com/m5991/zero-dimensional-not-weakly-orderable) |
| 50 | Yes; it is enough to look at prime numbers | [selections-all-finite-sets](https://github.com/m5991/selections-all-finite-sets) |
| 53, 54 | Every prime is needed: the sizes without a selection can be exactly the sums of any given set of primes | [selections-every-prime](https://github.com/m5991/selections-every-prime) |

## V. Gutev and T. Nogura, *Selection problems for hyperspaces* (Open Problems in Topology II)

| Question | Answer | Repository |
|---|---|---|
| Problem 391 | Yes for regular spaces, including metrizable ones; the general case is not answered | [gutev-nogura-391-regular](https://github.com/m5991/gutev-nogura-391-regular) |
| 14 | Yes | [homogeneous-selection-not-orderable](https://github.com/m5991/homogeneous-selection-not-orderable) |
| 15 | Yes | [closed-set-selection-positive-dimension](https://github.com/m5991/closed-set-selection-positive-dimension) |
| 15 | There is no such space if the selection must be monotone | [monotone-selections-dimension-zero](https://github.com/m5991/monotone-selections-dimension-zero) |
| 15 | Three classical spaces are not examples | [no-weak-selection-roy-ostaszewski-kulesza](https://github.com/m5991/no-weak-selection-roy-ostaszewski-kulesza) |

## Topological groups

Sipacheva 2008 is O. V. Sipacheva, *Nonequality of dimensions for metric groups* (arXiv:math/0606146).

| Question | Answer | Repository |
|---|---|---|
| Sipacheva 2008, Problem 1 | No | [graev-metric-not-zero-dimensional](https://github.com/m5991/graev-metric-not-zero-dimensional) |
| Sipacheva 2008, Problem 4, for free groups | No; with a criterion | [graev-free-group-criterion](https://github.com/m5991/graev-free-group-criterion) |
| Sipacheva 2008, Problem 3; also Kozlov, Reznichenko, Sipacheva, Question 1.6 (Open Problems in Topology II) | No | [complete-space-in-zero-dimensional-group](https://github.com/m5991/complete-space-in-zero-dimensional-group) |

## Geometry

| Problem | Result | Repository |
|---|---|---|
| Packing regular tetrahedra | Density less than 1 − 9.13385·10⁻⁵. Not the strongest claim: an open pull request by someone else claims a better bound | [tetrahedron-packing-upper-bound](https://github.com/m5991/tetrahedron-packing-upper-bound) |
| Folded ribbon knots | Every knotted ribbon is longer than 1.795 times its width (hand proof). The bound √3 = 1.732… already follows from published papers | [folded-ribbonlength-lower-bound](https://github.com/m5991/folded-ribbonlength-lower-bound) |
