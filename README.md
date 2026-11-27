<p align="center">
  <img src="banner.jpg" alt="Eidon Labs. AI, Robotics, Advanced Innovation." width="100%">
</p>

# Eidon Labs Proof Lab

**Formal verification at [Eidon Labs Inc](https://eidonlabsinc.com). The model proposes. The proof checker decides.**

![Lean](https://img.shields.io/badge/Lean-4.36.0-2ea86f)
![Mathlib](https://img.shields.io/badge/Mathlib-v4.36.0-2ea86f)
![Axiom gate](https://img.shields.io/badge/axiom%20gate-PASS-b34a12)
![Status](https://img.shields.io/badge/status-rung%201%20verified-2ea86f)

This repository is the public home of our proof lab's first hunt: **Erdős Problem #7**, the Erdős Selfridge odd covering problem.

## The result at a glance

| | |
|---|---|
| Verified bound | Any odd, distinct covering system has **lcm > 10,000** |
| Theorems gated | 63, each closing over exactly the three standard axioms |
| Axioms | `propext`, `Classical.choice`, `Quot.sound`. No `sorryAx`, no shortcuts |
| Toolchains | Upstream pin (Lean 4.30.0) and ours (Lean 4.36.0, Mathlib v4.36.0), gate passed on both |
| Nature of the result | Independent reproduction of the published frontier. Not a solution |

## The problem

Does there exist a covering system of the integers whose moduli are all odd, all distinct, and all greater than 1? Erdős and Selfridge asked it decades ago. Nobody knows the answer in either direction, and the problem still carries the $25 prize Erdős attached to it. The official statement lives in the [Formal Conjectures](https://github.com/google-deepmind/formal-conjectures) collection; the register entry is at [erdosproblems.com/7](https://www.erdosproblems.com/7).

## First rung checked

The honest way to enter a field is to reproduce what the field already knows, on your own machines, under your own gate. In July 2026, Ibrahim Mian and Shayaan Siddique published a kernel checked exclusion ([arXiv:2607.25628](https://arxiv.org/abs/2607.25628)): every one of the 23 odd abundant candidates at or below 10,000 carries a finite certificate that refutes it. Their code is public at [ibrahimmian36/centurion](https://github.com/ibrahimmian36/centurion).

On November 26, 2026, our lab built their development from source and ran the gate we run on everything. The full build completed (8,481 jobs). The axiom audit passed on all 63 published theorems, including the transport theorem that carries the result to the problem's official Formal Conjectures statement. The unmodified sources also compile on our current toolchain, where the extension work will live, and the gate passes there too.

Full write-up: [First rung checked: our target is Erdős #7](https://eidonlabsinc.com/blog-erdos-7-first-rung.html).

## Receipts

Every claim above is backed by a log kept in this repository:

- [`verification/centurion_build.log`](verification/centurion_build.log): the upstream build from source
- [`verification/centurion_axiom_gate.log`](verification/centurion_axiom_gate.log): the axiom gate on the published manifest
- [`verification/proof_lab_port_build.log`](verification/proof_lab_port_build.log): the build on our Lean 4.36.0 toolchain
- [`verification/proof_lab_port_axiom_gate.log`](verification/proof_lab_port_axiom_gate.log): the gate on our toolchain

Our verification standard: a result counts only when the Lean kernel checks it and `#print axioms` closes over exactly the three standard axioms with no `sorryAx`. Anything computed outside Lean is labeled machine computation and is never stated as a proof.

## The road ahead

| Rung | Work | State |
|---|---|---|
| 1 | Reproduce the published exclusion to lcm 10,000, gate it on two toolchains | **Verified, November 26, 2026** |
| 2 | Extend the exclusion band toward 20,000; first run at the three stragglers | In progress |
| 3 | Sharper certificates for 10395, 12285, and 17325, where the published method provably stalls | Surveyed |
| 4 | A construction search in the other direction, in case a covering system exists | Surveyed |

Each verified rung will be published here as it lands, with its gate logs.

## Sources and credit

See [SOURCES.md](SOURCES.md) for the upstream code, its Apache 2.0 license, the exact commits and toolchains, and what is ours versus what is reproduced. All credit for the method and the original formalization belongs to Mian and Siddique.

## About Eidon Labs

Eidon Labs Inc is an Illinois company building AI companions and formal verification tooling. Our main build is Vesper, an AI companion for Xbox. This proof lab is another project, pursued in the open, one checked rung at a time.

**[eidonlabsinc.com](https://eidonlabsinc.com)**
