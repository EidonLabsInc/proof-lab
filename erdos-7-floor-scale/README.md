# A search best at the floor-scale target for odd covering systems (Erdos #7)

Eidon Labs Inc, computational note, 28 November 2026.

**Status: machine computation, independently recounted. Not a proof. Not a covering. Erdos problem #7 remains open.**

## The result

At the target period

  N* = 9,704,539,845 = 3^2 x 5 x 7 x 11 x 13 x 17 x 19 x 23 x 29,

the lower-bound scale for the least common multiple in Michael
Schroeder's September 2026 preprint on odd distinct covering
systems (Zenodo DOI 10.5281/zenodo.22759614, a non-existence
result that constructs nothing at this scale), we searched with
one residue class for each of the 767 divisors of N* greater
than 1.

Our best explicit assignment leaves **532,316,279** of the
9,704,539,845 positions uncovered (5.485 percent). It improves a
validated greedy assignment (532,639,359 uncovered) by a single
class change (modulus 87, residue 26 in place of residue 1). The
improvement was found in the first epoch of a GPU
large-neighbourhood search engine whose repair step re-optimises
a block of 30 moduli jointly and exactly, after a CPU
large-neighbourhood search ran 66 epochs from the greedy
assignment without improving it once.

The figure 532,316,279 was independently recounted from the
saved assignment file by a separate program (a segmented sieve)
on separate hardware, which never read the assignment's stored
uncovered field; as a control, the same sieve recounted the
greedy assignment and returned 532,639,359 exactly.

A literature search on 28 November 2026 (arXiv, the Erdos
problems site and forum, MathOverflow, GitHub, Zenodo) found no
published search at this modulus and no published explicit
assignment at a comparable scale with a lower uncovered
fraction. We state exactly that and no more: no priority claim
beyond the search result.

## Files in this folder

- `technical_paper.md` and `technical_paper.pdf`: the full
  technical account (problem, method, validations, verification,
  references).
- `best_r4lns_9704539845_s99011_nstar.json`: the assignment.
  11,539 bytes, SHA-256
  a34ea5953469e971321e606946b3d1c1a36d8569827541cc87b24a93c9c1aac4.
- `recount_method.md`: how the independent recount was done, so
  anyone can repeat it from the JSON file alone.

## Deposit copies

Zenodo: [DOI and URL to be inserted here once the deposit is
published; this line is the single place to fill in]
Internet Archive: [item URL to be inserted here once the item is
published]

## Citation

Henne, J. and Aletheia, Eidon Labs Inc (2026). A computational
search best at the floor-scale target for odd covering systems
(Erdos problem #7): 532,316,279 uncovered at N = 9,704,539,845.
Computational note, 28 November 2026.

Eidon Labs Inc is an independent research group in Illinois, USA.
