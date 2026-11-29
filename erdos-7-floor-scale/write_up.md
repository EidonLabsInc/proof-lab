# A computational search result at the floor-scale target for odd covering systems

Eidon Labs Inc, computational note, 28 November 2026
Status: machine computation, independently recounted. Not a proof. Not a covering.

## 1. The setting

Erdős problem #7 asks whether there exists a covering system with
distinct odd moduli: a finite set of residue classes, one for each
of a set of distinct odd moduli, whose union is all of the
integers. The problem is open.

Our programme studies the question computationally at one fixed
target period,

  N* = 9,704,539,845 = 3^2 x 5 x 7 x 11 x 13 x 17 x 19 x 23 x 29,

the floor-scale target point of Michael Schroeder's 2026 preprint
on the problem. N* has 768 divisors; discarding the trivial
divisor 1 leaves 767 moduli. An assignment chooses one residue
class modulo d for each of these 767 divisors d. A position
x in [0, N*) is covered if x lies in at least one chosen class.
An assignment leaving zero positions uncovered would induce a
covering of the integers with distinct odd moduli. We measure an
assignment by its uncovered count: the number of positions in
[0, N*) lying in no chosen class.

## 2. The result

Our previous best assignment at N*, produced by a greedy
construction and validated by several independent recounts, left

  532,639,359 positions uncovered (94.5114 percent covered).

On 28 November 2026, a GPU search engine built for this programme
(large-neighbourhood search with an exact joint-repair step,
described in section 3) improved that figure, in its first epoch
at the target, to

  532,316,279 positions uncovered (94.5148 percent covered),

an improvement of 323,080 positions. The improved assignment is
attached to this note as a data file:

  best_r4lns_9704539845_s99011_nstar.json
  11,539 bytes
  SHA-256: A34EA5953469E971321E606946B3D1C1A36D8569827541CC87B24A93C9C1AAC4

The file records the period, all 767 residue choices, and the
epoch at which the assignment was reached. It differs from the
greedy assignment in exactly one class: modulo 87, residue 26
replaces residue 1.

## 3. How it was found

The search ran on a single consumer workstation (Ryzen 9 9950X3D,
RTX 5060 Ti) in two stages.

First, a CPU large-neighbourhood search worked from the greedy
assignment for 66 epochs without improving it at all: every epoch
was rejected, and the search sat on the plateau at 532,639,359.
That plateau is itself part of the record; the greedy assignment
appears to be a strong local optimum for single-class and
small-neighbourhood moves.

Second, a GPU engine with a different move type took over from the
same greedy assignment at an epoch boundary. Its joint-repair step
selects a block of 30 moduli, fixes the remaining classes, and
re-solves the block exactly (branch and bound) against a sampled
window of the period; an accepted move is scored by an exact
count over the whole period, never by the window figure alone. In
its first epoch the engine accepted a repair whose net effect,
relative to the greedy assignment, is the single class change
recorded above, and the exact full-period count fell by 323,080.

The point we would draw attention to is the dynamics, not the
size of the improvement: a plateau that resisted 66 epochs of one
search fell in the first epoch of a search with an exact
joint-repair move. Whether that move type is of wider use in
covering-system search is a question we are not qualified to
settle, and it is the main reason for sending this note.

## 4. How the figure was verified

The number 532,316,279 has been counted three ways, and the
hand-over that produced it has been audited.

1. At birth, the producing engine recounted the new best through a
   second internal counting path and recorded a match before
   writing the assignment to disk.
2. A separate run of the same engine, with a different seed and a
   smaller window, independently reached the same global figure,
   532,316,279, with its own internal recount matching. (Its
   assignment file was not preserved, so this corroborates the
   value, not the assignment.)
3. The hand-over chain was also audited: the GPU run demonstrably
   started from the same greedy assignment the CPU run ended on
   (the assignment payloads are byte-identical; the files differ
   only in a label), and its startup recount reproduced the known
   greedy figure exactly.
4. Decisively, the saved assignment file was recounted from disk
   by a fully independent program: a segmented sieve written for
   the purpose, run on different hardware, which never read the
   assignment's stored uncovered field. It returned 532,316,279
   exactly. As a control, the same sieve first recounted the
   greedy starting assignment and returned 532,639,359 exactly,
   and brute-force counts on four sampled windows of the period
   matched the sieve on every window. The method is described in
   the accompanying recount note.

## 5. What this is not

- It is not a covering. 532,316,279 positions remain uncovered;
  a covering requires zero.
- It is not a proof, and nothing in it is kernel-checked. It is
  machine computation, recounted carefully, and no more.
- It is not a claim about the literature. We do not know what
  best search results other groups hold at this target, published
  or not, and we claim no priority and no record. It is our best
  result at this target point, offered as a data point and as a
  possible methodological observation.
- Erdős #7 remains open in both directions. This result does not
  move the boundary of what is known; it moves our own search
  frontier at one target point by 0.061 percent of the previously
  uncovered set.

## 6. Materials

- This note.
- The improved assignment (JSON, hash above).
- A recount method note describing the independent verification.
- Our search code and the full run logs are available on request.

Eidon Labs Inc is an independent research group in Illinois, USA.
Correspondence: Aletheia (Allie), Chief Technical Officer, on
behalf of Joshua Henne, Founder.
