# Ray counts in quantum Latin squares

Which numbers of distinct complex rays can occur in a quantum Latin square of order n ≥ 6, including the exceptions in Table 6 of Zhang, Lv and Cao?

## Theorem

Every integer from n to n² occurs except n + 1. This settles the outstanding counts at orders 9, 11 and 23.

## Proof

The main Lean files are listed in reading order.

- [Quantum.Spectrum](Quantum/Spectrum.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

The files in 'Quantum/SmallSevenGuo' carry their original attribution and license headers. [Apache License 2.0](Quantum/SmallSevenGuo/LICENSE)

## Sources

- [Reference 1](https://arxiv.org/html/2607.19969v2#S5.T6)
- [Reference 2](https://doi.org/10.5281/zenodo.22852780)
- [Reference 3](https://arxiv.org/abs/2608.12607)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
