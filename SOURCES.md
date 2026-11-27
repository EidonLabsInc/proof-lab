# Sources and credit

This lab's first rung is a reproduction. This file records exactly what came from where, so no reader has to guess.

## The result and the code

- **Paper:** Ibrahim Mian and Shayaan Siddique, kernel checked exclusion for Erdős Problem #7 to lcm 10,000, arXiv:2607.25628 (July 2026).
- **Upstream code:** [github.com/ibrahimmian36/centurion](https://github.com/ibrahimmian36/centurion), commit `76ed2325`, license Apache 2.0. All credit for the method, the certificates, and the original formalization belongs to its authors.
- **Problem statement:** Erdős Problem #7 as formalized in [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures) (`StrictCoveringSystem ℤ`). Register entry: [erdosproblems.com/7](https://www.erdosproblems.com/7).

## What our lab did

1. Built the upstream development from source at the commit above, on its pinned toolchain (Lean 4.30.0). Build log: [`verification/centurion_build.log`](verification/centurion_build.log).
2. Ran our axiom gate over the published manifest: 63 theorems, each closing over exactly the three standard axioms (`propext`, `Classical.choice`, `Quot.sound`), no `sorryAx`. Gate log: [`verification/centurion_axiom_gate.log`](verification/centurion_axiom_gate.log).
3. Ported the work to our current toolchain: the unmodified sources compile under Lean 4.36.0 with Mathlib v4.36.0, and the gate passes there too. Logs: [`verification/proof_lab_port_build.log`](verification/proof_lab_port_build.log) and [`verification/proof_lab_port_axiom_gate.log`](verification/proof_lab_port_axiom_gate.log). One difference is recorded without a claimed cause: a whole library audit counts 166 theorems on the 4.36 toolchain against 171 on 4.30, with the published manifest identical.
4. Extension work (new certificates, band extensions, and any construction search) is ours, is developed in this lab, and will be published in this repository with its own gate logs as each rung verifies.

## Verification standard

A result counts in this lab only when the Lean kernel checks it and `#print axioms` for its theorems closes over exactly the three standard axioms with no `sorryAx`. Anything computed outside Lean is labeled as machine computation and is never stated as a proof.

[Eidon Labs Inc](https://eidonlabsinc.com)
