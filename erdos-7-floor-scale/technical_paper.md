# A Search Best at the Floor-Scale Target for Odd Covering Systems

## Full technical account of a machine computation at N* = 9,704,539,845, with independent verification

Eidon Labs Inc, technical paper, 28 November 2026

**Status of every claim in this document.** The result reported here
is **machine computation**, independently recounted as described in
Section 7. It is **not a proof**, it is **not kernel-checked**, and
it is **not a covering**: 532,316,279 positions of the period remain
uncovered. Erdős problem #7 remains **open in both directions**.
Statements attributed to the published literature are cited as such
in Section 9; statements about our own earlier kernel-checked work
are identified where they occur; everything else is our own machine
computation and is labelled accordingly.

---

## Abstract

Erdős problem #7 asks whether there exists a covering system whose
moduli are distinct odd integers greater than 1. A preprint by
Michael Schroeder (September 2026) proves, if correct, that any
such system has at least nine distinct prime divisors in the least
common multiple of its moduli, and that this least common multiple
is at least

  N* = 9,704,539,845 = 3^2 x 5 x 7 x 11 x 13 x 17 x 19 x 23 x 29.

Schroeder's paper is a non-existence theorem: it constructs
nothing at N* and reports no assignment and no uncovered count
there. We have searched computationally at exactly this target
period, using all 767 divisors of N* greater than 1, one residue
class per divisor. A validated greedy construction left 532,639,359
of the 9,704,539,845 positions uncovered (94.5114 percent covered).
A CPU large-neighbourhood search then ran 66 epochs from that
assignment without improving it once. On 28 November 2026 a GPU
search engine whose repair step re-optimises a block of 30 moduli
jointly and exactly took over the same assignment at an epoch
boundary, and in its first epoch improved the count to

  532,316,279 uncovered positions (94.5148 percent covered),

an improvement of 323,080 positions, realised relative to the
greedy assignment by a single class change (modulus 87, residue 26
in place of residue 1). The figure has been recounted from the
saved assignment by a fully independent program on separate
hardware (Section 7). We claim no priority and no record: a
literature search on 28 November 2026 found no published search at
this modulus and no published explicit assignment at a comparable
scale with a lower uncovered fraction (Section 3.3), and we state
exactly that and no more. The interest we propose is twofold: the
figure itself, as a data point at the smallest scale the current
literature permits an example to live at, and the search dynamics:
a 66-epoch plateau under windowed re-greedy moves, broken in one
epoch by an exact joint-repair move.

---

## 1. The problem

### 1.1 Definitions

A **covering system** is a finite set of congruences

  x = a_i (mod m_i),   i = 1, ..., k,

such that every integer x satisfies at least one of them. The m_i
are the **moduli** and the a_i the **residues**. The system is
**distinct** if the moduli are pairwise distinct, and **odd** if
every modulus is odd.

**Erdős problem #7** (the Erdős–Selfridge problem in this form)
asks: does there exist a covering system with distinct odd moduli,
all greater than 1? The problem is open. No example is known, and
non-existence is not proven.

Two elementary observations frame everything that follows.

- **Periodicity.** If the moduli have least common multiple N,
  every modulus divides N, and whether an integer x is covered
  depends only on x mod N. Coverage is therefore decided on the
  finite set [0, N), and the **uncovered count** of an assignment
  (the number of positions in [0, N) lying in no chosen class) is
  an exact integer. An assignment with uncovered count 0 induces a
  covering of all of the integers, and conversely any covering
  with lcm N induces such an assignment.
- **Density.** A class modulo d covers a fraction 1/d of the
  integers, so a necessary condition for a covering is that the
  sum of the reciprocals of the moduli be at least 1. This
  condition is very far from sufficient (see Section 5.1).

### 1.2 The all-divisors formulation

Throughout this paper we fix a period N and use **every** divisor
d of N with d > 1 as a modulus, choosing exactly one residue class
modulo d for each. This is the strongest form of the search at
period N: extra classes only help coverage, so a covering whose
moduli all divide N exists if and only if the all-divisors
assignment problem at N has an assignment with uncovered count 0.
We write u(N) for the minimum uncovered count over all such
assignments; a covering with lcm dividing N exists iff u(N) = 0.
Every number we report is a value of an explicit assignment, hence
an upper bound on u(N) at that period, obtained by machine
computation.

### 1.3 What a covering at N* would mean

At the target period N* of this paper (Section 4), an assignment
with uncovered count 0 would settle Erdős #7 affirmatively: it
would be an explicit covering system with 767 distinct odd moduli.
Conversely, a proof that u(N*) > 0 would not settle the problem in
the negative, because a covering could have a larger lcm not
dividing N*. Our result is neither: it is an explicit assignment
with u(N*) <= 532,316,279, and the gap between that figure and 0
is the whole of the remaining difficulty at this scale.

---

## 2. State of knowledge

We summarise only the results we rely on, with references in
Section 9. Everything in this section is published work of others,
except where our own campaign is explicitly mentioned.

**Hough (2015).** The minimum modulus of any distinct covering
system is at most 10^16. This was the first bound of its kind and
introduced the distortion method to the area.

**Hough and Nielsen (2019).** Every distinct covering system has a
modulus divisible by 2 or 3. In particular, an odd distinct
covering system must contain a multiple of 3; parity alone cannot
be avoided by taking all moduli odd, because the theorem forces
the factor 3, not 2.

**Balister, Bollobás, Morris, Sahasrabudhe and Tiba (2021).** The
squarefree odd case is closed: there is no covering system with
distinct, odd, squarefree moduli. Their proof has a computational
companion (C code using the Gurobi optimiser) that checks the
linear-programming instances that verify the proof's initial
probability distribution; the companion is part of the proof
machinery, not a search for a covering, and it reports no
uncovered fraction. One consequence matters for target selection:
any odd distinct covering must be non-squarefree: some modulus
must be divisible by a square of an odd prime.

**Balister, Bollobás, Morris, Sahasrabudhe and Tiba (2022).**
Quantitative lower bounds on the density of the uncovered set for
distinct covering systems, with a simpler proof of the
Hough–Nielsen theorem. Two corollaries matter here: if an odd
covering system exists, its least common multiple is divisible by
9 or 15; and the minimum-modulus bound is improved to 616,000.

**Our own ladder work (context, not relied on below).** In a
separate part of our programme we have kernel-checked exclusions,
in Lean, of odd coverings with small lcm (the kernel-checked
theorem reads: any such covering has lcm > 800,000 or
lcm = 675,675; 675,675 is additionally excluded at machine level,
not kernel level, by exact pair-level certificates). Those results are proved
in the kernel-checked sense and are not part of the claim of this
paper; we mention them only because they are the reason the
small-period searches described in Section 5.1 were run as method
validation rather than as candidates for an example.

The picture the literature leaves is sharp: an example, if one
exists, must be non-squarefree, must involve a multiple of 9 or 15,
and (by Schroeder's strengthening, next section) must reach at
least nine distinct prime divisors and lcm at least
9,704,539,845. Until September 2026 the published lower bound on
the lcm was far below the scale at which our search operates.

---

## 3. Schroeder's preprint, and the relation of this work to the published record

### 3.1 What Schroeder proves

Michael Schroeder, *Nine Prime Divisors in Odd Distinct Covering
Systems*, dated 13 September 2026, revised 15 September 2026,
version 1.0.1, published on Zenodo (DOI 10.5281/zenodo.22759614)
with formalised artifacts (Lean, Python and C++ verification code
and exact certificate inputs). No arXiv version was found in our
search. The paper claims:

- **Theorem (nine-prime support).** Every finite covering system
  with pairwise distinct odd moduli greater than 1 has at least
  nine distinct prime divisors in the least common multiple of its
  moduli: omega(N) >= 9. The argument is completed by a
  certificate of 28,001 integer inequalities, with a Lean
  formalisation of the rank theorem and both corollaries below.
- **Corollary.** N >= 3 x 5 x 7 x 11 x 13 x 17 x 19 x 23 x 29
  = 3,234,846,615.
- **Corollary (strengthened lcm bound).** N >= 9,704,539,845. In
  the omega(N) = 9 case the lcm is shown to be non-squarefree, so
  an extra factor 3 is forced: N >= 3P where P is the product of
  the first nine odd primes. The extremal value is therefore
  exactly our target N* = 3^2 x 5 x 7 x 11 x 13 x 17 x 19 x 23 x 29.
- **Corollary (uniform uncovered density).** Every finite family
  of residue classes with pairwise distinct odd moduli greater
  than 1, supported on at most eight distinct primes, leaves a set
  of integers of natural density at least 1/1,002,375 uncovered
  (the paper derives the constant as (1/33,750) / (297/10)).

### 3.2 What Schroeder does not do

This point is precise and load-bearing for our work, so we state
it in the paper's own terms: immediately after the strengthened
bound, the paper states that the theorem "neither constructs a
rank-nine covering system nor resolves the odd covering problem."
At N* itself Schroeder reports **no residue assignment, no
uncovered count, and no achieved uncovered density**. The number
9,704,539,845 enters his work only as a lower bound on a
hypothetical covering's lcm, and the density bound of 1/1,002,375
applies only to families on at most eight primes. By construction
it says nothing about what is achievable at nine primes. N*
therefore enters **our** work as the target scale his bound
defines: the smallest
period at which, if his theorem holds, an example could possibly
live, and the natural period at which to measure how close
explicit search can get.

Status caveat, stated once: Schroeder's preprint is
self-published; a secondary catalogue (erdosproblems.ai) lists the
claim as "Claimed", and we located no independent review or
journal acceptance. Our campaign includes an adversarial review of
the paper in progress, and a kernel replay of its artifacts is
under way on our machines; until those conclude we cite the
theorem as Schroeder's, attributed, and our search result does
not depend on its correctness (if the bound failed, N* would
remain a well-defined target period and our assignment and its
count would be unchanged; only their framing would weaken).

### 3.3 Relation to published work: what a literature search found

On 28 November 2026 we ran a dedicated priority and literature
check (arXiv; erdosproblems.com, problem 7 and its forum;
MathOverflow-linked material; blogs; GitHub; Zenodo), searching
among other things the exact strings "9704539845",
"9,704,539,845" and "532,316,279". Its findings, stated at exactly
the strength the search supports:

- **No published search at N* was found, from Schroeder or from
  anyone else**: no explicit assignment to the 767 divisors of N*
  greater than 1, and no stated uncovered count at that modulus,
  appears in anything the search located.
- **No published explicit assignment at a comparable scale with a
  lower uncovered fraction was found**: the published record
  contains nothing directly comparable to a 5.485 percent
  uncovered fraction at a multi-billion, nine-prime, all-divisors
  modulus. The refereed record consists of non-existence theorems
  and density lower bounds (Section 2), which bound uncovered
  density away from zero for restricted classes (the opposite
  direction from a construction).
- The closest published items, for scale: Öztürk (August 2026)
  certifies u(M) >= 1 for all odd M below 11,486,475 in exactly
  our all-divisors formulation (a frontier of about 1/845 the
  size of N*), with no value of u and no assignment published
  at N*; McNew and Setty (2026) classify covering numbers up to
  10^6 by a solver pipeline, and their explicit almost-covering
  families (one residue uncovered) are for even n only; the only
  explicit coverage-maximising assignment for odd distinct
  moduli the
  search located is at the seven moduli {3,5,7,9,11,13,15} (lcm
  45,045), where the exact optimum covers 32,805 of 45,045
  positions and leaves 12,240 uncovered, 27.17 percent.

We make **no priority claim beyond this**: no published comparable
was found in a literature search on 2026-11-28. Unpublished or
unindexed work may exist; the search cannot exclude it, and this
paper does not pretend otherwise.

---

## 4. The target

  N* = 9,704,539,845 = 3^2 x 5 x 7 x 11 x 13 x 17 x 19 x 23 x 29.

Arithmetic of the target (exact):

- N* has (2+1) x 2^8 = **768 divisors**; discarding the divisor 1
  leaves **767 moduli**, each used exactly once.
- The sum of reciprocals over all 767 moduli is **1.8000 to four
  decimal places** (exact value 4265669/2369851 =
  1.7999735004...; machine computation, verified in Rounds 1 and
  2 of the campaign). The density budget is therefore comfortable; the
  obstruction to covering at this scale is not density but forced
  overlap, as Section 5.1's diagnostics show at smaller scales.
- The uncovered fraction of our final assignment is
  532,316,279 / 9,704,539,845 = 5.4852 percent; the covered
  fraction is 94.5148 percent.

The search hardware throughout Rounds 2 to 4 was a single consumer
workstation ("WesPC"): AMD Ryzen 9 9950X3D (16 cores / 32
threads), 93.67 GB RAM, NVIDIA GeForce RTX 5060 Ti (16,311 MiB,
driver 610.88, CUDA 13.3). All engines are Python/NumPy, with CuPy
14.2.0 for the GPU engines.

---

## 5. Method

The result is the end of a four-round campaign. We describe each
stage at the level needed to judge the final figure, including the
stage whose claim **failed** validation and was discarded;
the validation discipline that caught them is the same discipline
the final figure passed.

### 5.1 Round 1: small periods, and the correctly scaled sample search

A certificate scan (the campaign's capacity certificates, ported
and validated against known verdicts before use) left exactly one
candidate period at most 1,500,000, and nine in total at most
5,000,000 (including that one), not excluded by the certificates, all with prime support containing
{3,5,7,11}. Greedy search, simulated annealing, focused local
search, a transformation of the classic mixed covering, and three
SAT encodings were run at these periods; all stalled at 92.0 to
92.4 percent coverage (best: 51,607 uncovered of 675,675, exact
full-period count, machine computation). Diagnostics on that best
assignment are worth recording because they motivated the eventual
move-set change: the uncovered mass is spread almost uniformly
over the period (positions coprime to the period carry 7.8 percent
uncovered against 7.64 percent overall); some prime slices are
covered perfectly (every position = 0 (mod 3); every position
= 2 (mod 5)); the hardest positions are those divisible by the
mid-size prime pairs 5x7 and 5x11 and their multiples; and **no
modulus is redundant and no single-class move improves the
count**: the deficit is a global forced-overlap waste.

At N* itself, Round 1 ran a sample-based search (the period cannot
be materialised naively in that engine): greedy reached 3.48
percent uncovered **on its own search sample**, and focused
annealing found no improvement over greedy in either of two runs,
but on independent samples the same assignments left 5.49 to 5.62
percent uncovered, an honest estimate of about 94.4 percent true
coverage. The gap between the search-sample figure and the
independent-sample figure is the sample-overfitting gap, and it is
the reason every later round scores candidates by exact
full-period counts only.

### 5.2 Round 2: exact greedy at N*, and an LNS claim that failed validation

Round 2 evaluated exactly over the full period, maintaining an
int32 cover-count array of 38.8 GB.

**The greedy construction.** Sequential greedy over all 767
divisors (largest-gain-first placement against the full-period
counts array) ran 9,821 s on 27 November 2026 and produced the
assignment that everything later starts from:

  **uncovered 532,639,359; coverage 0.945114 (94.5114 percent).**

This figure was validated when produced and repeatedly afterwards
(Section 7.1): an independent chunked recount from the saved
assignment reproduced it exactly, and it has since been reproduced
by two further arithmetic paths, at four chunk sizes, and on the
GPU (Sections 5.4 and 7.1). The greedy assignment file
(greedy_state.json) has SHA-256
221CAA9D973102C2CFDA098B2F0AF5E3132B3614CCD81695F5EE7224A7E3022C.

**The failed LNS claim, disclosed.** Round 2's first
large-neighbourhood search (LNS) stage claimed an epoch-1 best
of 473,706,367
uncovered. Independent recount of the saved epoch-1 assignment
gave **1,431,365,291 uncovered (worse than greedy)**. The claim was
invalid and is recorded in the campaign reports only as a rejected
claim. The cause, read from the engine source: in the window
re-greedy, each re-placed class's first-pass marks were never
removed before its second placement, so the window count treated
each re-placed class as covering at two residues while the saved
assignment kept one; on acceptance the phantom delta was also
written into the global counter, corrupting all later accounting
in that run. The engine was rebuilt (Round 2b) with
remove-before-replace in every pass, the edge case (a class placed
when no holes remain is re-placed at its previous residue so its
marks stay present), and integrity machinery: after every epoch
the engine recomputes the full-period uncovered total and aborts
loudly on any mismatch with its tracked counter, and every 5
epochs it rebuilds the counts array from the assignment and aborts
on any elementwise difference. The rebuilt engine's first epoch
was honestly **rejected** (its window re-greedy made the window
worse), its epoch-1 checkpoint recounted independently to exactly
532,639,359, and the run continued. We describe this failure in
detail because it is the direct ancestor of the acceptance
discipline in Section 5.5: in this campaign, an engine's own
counter is never believed; only recounts are.

### 5.3 The CPU large-neighbourhood search: 66 epochs, zero improvement

The rebuilt CPU LNS (anneal_r2b.py; window 2^30, best-of-6 window
selection (six candidates scored, the worst chosen), the 30
touching moduli re-greedy over two passes, RNG
seed 20261128) ran from the validated greedy state from 27
November 2026. Its full record to the hand-over:

- **66 epochs, every one rejected** by the exact acceptance test;
  the global best never moved from 532,639,359.
- The per-epoch full-period recount assertions and the periodic
  rebuild-from-assignment assertions **passed throughout**
  (the rebuild assertions, run every 5 epochs, are recorded as
  passed throughout), so the plateau is a
  property of the search dynamics, not of broken accounting.
- Epoch 1 took about 10.8 minutes.

The CPU LNS is therefore best read as a measurement: windowed
re-greedy over the same move family that stalled at every smaller
scale also stalls at floor scale, for at least 66 consecutive
epochs, against a greedy assignment that is a strong local optimum
for that move family.

### 5.4 The GPU evaluator and the Round 3 GPU engine

Two pieces of GPU infrastructure were built and validated before
the Round 4 engine existed.

**The evaluator** (gpu_evaluator.py) computes exact full-period
counts on the GPU by two arithmetic paths (a boolean coverage path
and an integer counts path, plus window counts). Its validation
suite passes **55 of 55 exact checks**, including the 675,675
seed-state figure 51,607 at four chunk sizes on both paths, and
the floor-scale figure 532,639,359 by both arithmetic paths. On
the RTX 5060 Ti it evaluates a full floor-scale period exactly in
**3.4 s measured**, reproducing 532,639,359.

**The Round 3 GPU engine** (anneal_r3_gpu.py) ported the exact
annealer to the GPU, on top of the evaluator, under a strict
counting discipline:
the host owns the assignment, the RNG, window policy and state
files; the evaluator is a stateless scoring service;
remove-before-replace everywhere; the window copy must equal a
from-scratch window count of the new assignment before acceptance;
the tracked counter is always an exact full-period evaluator
total. Internal Affairs (IA), our internal audit seat, cold-read
the engine and returned PASS
WITH CURES; the two cures were:

1. **Resume-time independent recount of the best file.** The cold
   read demonstrated that a state file claiming a planted fake
   best of 12,345 beside a different best assignment resumed
   cleanly and wrote 12,345 onward. The fix recounts the best
   assignment independently on every resume and aborts (exit 3)
   on any mismatch, before any epoch runs; the reviewer's
   re-attempt of the planted-12,345 demonstration then aborted
   with the state file's hash unchanged.
2. **Recount before write.** Best checkpoints are now recounted
   before the best file is written, so an aborting epoch writes
   no checkpoint.

After the cures the engine's validation suite passes **23 of 23
checks, every check an exact match** (17 pre-cure checks with
identical headline numbers, including 51,607 at 675,675 and
532,639,359 at N* on all paths, plus 6 new checks exercising the
cures). Deployment then followed a staged road: census of the
target machine; revalidation of the whole suite on the CuPy
backend (23 of 23 exact on the GPU); **shadow recounts, in which
the GPU engine recounted 19 of 19 live checkpoints of the running
CPU fleet and matched every claimed figure exactly**; and only
then a hand-over at an epoch boundary. That road was executed
first for the period 675,675 (whose CPU run was replaced by the
GPU engine on 28 November 2026); the floor-scale hand-over of
Section 5.6 followed the same road.

### 5.5 The Round 4 GPU-LNS engine: exact joint repair

The Round 4 engine (anneal_r4_gpu_lns.py) keeps the Round 3 host
discipline verbatim and changes exactly one thing: the epoch's
repair step. Per epoch:

1. **Window selection.** Six candidate windows of width 2^20
   (the registered launch's parameter) are scored exactly; the
   worst (most uncovered) is chosen.
2. **Destroy.** The block is the 30 smallest moduli touching the
   window. Their marks are removed from the window copy, leaving
   the outside classes' exact coverage.
3. **Joint repair.** Let U be the positions in the window covered
   by no outside class. Only U can change coverage, so the repair
   objective is exactly: choose one residue per block modulus,
   **jointly**, maximising the number of U positions covered. Each
   candidate (d, a) is represented as a bitmask over U, and the
   block is optimised jointly by an exact branch-and-bound solver
   (moduli ordered by best single gain; admissible suffix bound
   from the maximum mask popcount of each remaining modulus;
   seeded with the
   incumbent block assignment and a sequential-greedy solution;
   exact when it finishes under the node cap, and reporting
   exact=False in the epoch log when the cap binds, epoch
   soundness never depends on repair optimality). A PySAT path
   exists behind the same solver interface (it asks whether the
   block can cover all of U; a SAT answer certifies that full
   coverage of U, the optimum, is attainable, and UNSAT falls
   back to branch-and-bound), but the registered run pins the
   branch-and-bound solver explicitly (Section 5.6), so no result
   in this paper depends on the PySAT path.
4. **Acceptance and accounting.** The rebuilt window copy must
   equal a from-scratch window count of the new assignment
   elementwise; acceptance is an exact before/after window
   comparison; and on acceptance the tracked global counter is set
   from an **exact full-period evaluator total, never by carrying
   a window delta**. Every new best is independently recounted
   before its file is written.

Validation of the Round 4 engine before deployment (lab, CPU
backend): the non-floor harness passes 24 of 24 checks, including
a joint-repair exactness test at period 15,015 (block of 6 moduli,
|U| = 12,021) in which the solver's covered count **8,493 equals
the independent brute-force optimum** over all residues of the
block; the floor-scale smoke passes 6 of 6, including reproduction
of 532,639,359 through both evaluator paths and one small-window
epoch with joint repair fired and honestly rejected; and the
evaluator and Round 3 suites re-pass unregressed (55 of 55 and 23
of 23). Internal Affairs cold-read the engine and returned one
cure: a KeyError in the branch-and-bound solver's incumbent
scoring when an incumbent residue covers no U position (a missing
mask entry was indexed directly); the fix scores missing residues
as the zero mask, two sibling sites found by audit were hardened
the same way, and with the cure's 13 new harness checks the full
battery re-passes: **42 of 42** for the Round 4 harness, 6 of 6
floor smoke, 55 of 55 evaluator, 23 of 23 Round 3 engine, with all
headline numbers unchanged. (The second IA condition, a PySAT
smoke test on the deployment machine before any `--solver auto`
launch, was never triggered, because every Round 4 launch pins
`--solver bnb`; this is recorded in the run registry.)

### 5.6 The hand-over and epoch 1

On **28 November 2026 at 21:24 CST**, at an epoch boundary, the
floor-scale target was handed over (script r4_handover.ps1,
executed on WesPC): the CPU LNS state file was verified preserved
(epoch 66, uncovered 532,639,359); the CPU worker (PID 40588) and
its launcher shim (PID 36844) were stopped by PID; and the Round 4
GPU-LNS run **nstar** (seed 99011) was launched from the greedy
state with parameters: solver bnb, window 2^20, block 30, chunk
2^26, 2 CPU threads, solver node cap 2,000, restarts 0. At the
21:41 CST census the run's worker was PID 24284 (shim 35080).

The hand-over's starting-point identity is auditable: the CPU
run's final state file (state_r2b.json, SHA-256
4BDEDA3B4419ECA08509123F45BA521B76DFB7F413D37D46C67526727F41EEA2)
and the greedy state file the GPU run started from
(greedy_state.json, SHA-256
221CAA9D973102C2CFDA098B2F0AF5E3132B3614CCD81695F5EE7224A7E3022C)
were compared field by field: **the assignment payloads are
identical and the uncovered figures are identical; the files
differ only in the phase label** ("greedy" versus "lns2b epoch 1
checkpoint"). The GPU run's startup recount, through its counts
path, reproduced 532,639,359 exactly.

**Epoch 1 was accepted.** The engine's log records the new best
and its internal independent recount in one line, quoted exactly:

  "new best 532316279: independent recount 532316279 (MATCH)"

Relative to the greedy assignment, the accepted epoch's net effect
is a **single class change: modulus 87, residue 1 replaced by
residue 26**. The global count fell by 323,080. (The epoch's
window figure moved by only 75: the window is the acceptance
test's arena, not the score; the tracked counter is the exact
full-period total, per Section 5.5 step 4, so a global delta far
larger than the window delta is arithmetically sound. This point
was raised by our skeptic seat and is answered in Section 7.4.)
Epoch 2 was rejected; at the time of filing the run's state read
epoch 3 with current uncovered 532,660,296 and the best unchanged.
The run continues.

A separate smoke run of the same engine (seed 99093, window 2^20,
solver bnb, four epochs) independently reached the same global
figure 532,316,279 at its epoch 2, with its own internal recount
MATCH. Its state file was not preserved, so it corroborates the
value, not the assignment (Section 7.2).

---

## 6. The result

| assignment | uncovered | covered | source |
|---|---|---|---|
| Greedy construction (Round 2) | 532,639,359 | 94.5114% | exact full-period count, multiply validated (§7.1) |
| CPU LNS, epochs 1–66 (Round 2b) | 532,639,359 (unchanged) | 94.5114% | every epoch rejected; assertions passed throughout |
| **GPU-LNS nstar, epoch 1 (Round 4)** | **532,316,279** | **94.5148%** | engine count + internal recount MATCH; independently recounted from disk (§7.2) |

Improvement: **323,080 positions**, which is 0.0607 percent of the
previously uncovered set, and +0.0033 percentage points of
coverage. The improved assignment differs from the greedy
assignment in exactly one of the 767 classes: modulus 87, residue
26 in place of residue 1. It is distributed with this paper as a
data file:

  best_r4lns_9704539845_s99011_nstar.json
  11,539 bytes
  SHA-256 A34EA5953469E971321E606946B3D1C1A36D8569827541CC87B24A93C9C1AAC4

All figures in this table were obtained by machine computation.

---

## 7. Verification

The campaign's standing rule, bought with the Round 2 failure of
Section 5.2, is that no figure is reported until it has been
recounted by a path independent of the one that produced it. The
final figure passed a three-seat confirmation (independent
recount; chain of custody and arithmetic; skeptic cold read),
commissioned before any external communication. We report each
seat's work and verdict.

### 7.1 The greedy figure's validation chain

The starting figure 532,639,359 has been reproduced by:

1. the producing engine's own exact full-period count (Round 2);
2. an independent chunked recount (boolean residue marking, exact
   integer arithmetic, separate implementation) from the saved
   assignment, exact match (Round 2);
3. the rebuilt CPU engine's startup recount from the assignment,
   exact match (Round 2b), and its epoch-1 checkpoint's
   independent recount, exact match;
4. the GPU evaluator's validation suite: both arithmetic paths,
   with the associated 675,675 checks at four chunk sizes, 55 of
   55 exact (built in Round 3; re-passed in Round 4);
5. the GPU itself: full-period boolean evaluation in 3.4 s
   measured on the RTX 5060 Ti, reproducing 532,639,359 (Round 3
   staged deployment, Stage 2), and the Round 3 engine's shadow
   recounts of 19 of 19 live fleet checkpoints matching exactly
   (Stage 3);
6. seat 1's segmented sieve (Section 7.2), run as a control before
   the target count, exact match.

### 7.2 Seat 1: independent recount of the new figure (PASS)

A segmented sieve was written for this seat alone, sharing no code
with any producing engine's counting paths. It processes [0, N*) in
boolean segments of 2^29 positions; for each of the 767 classes it
marks every position x in the segment with x = r (mod d); the
uncovered count is the exact integer total of unmarked positions.
No sampling, no approximation, no floating point. The counter
never reads the assignment file's stored "uncovered" field; it
counts from the residue choices alone. The count ran on different
hardware from the producing workstation (a Linux VM), in about 40
seconds per assignment.

Chain of custody for the counted bytes: the file's SHA-256 was
taken on the producing machine by a written script; the copy
counted was transferred in base64 chunks and verified
byte-identical against that hash before counting; the copy
distributed with this paper hashes to the same value
(A34EA595...AAC4, Section 6).

Controls and cross-checks: the same sieve first counted the greedy
starting assignment and returned 532,639,359 exactly (Section
7.1, item 6); and a pure-Python brute-force counter, testing each
integer against all 767 classes directly, matched the sieve's
per-window uncovered counts on four windows of 20,000 consecutive
positions each: at the start of the period, in the middle, at
offset 3,676,543,805 (the window in which the producing engine's
first epoch scored its accepted move), and at the tail.

**Result: 532,316,279 exactly.** The structural comparison was
also performed: the counted assignment differs from the greedy
assignment in exactly one class (modulus 87, residue 1 to 26).

Corroboration of the value (not the assignment): the smoke run of
Section 5.6 reached the same global figure at its epoch 2 with its
own internal recount MATCH; its state file was not preserved, so
this corroborates the number 532,316,279, not the saved state.

### 7.3 Seat 2: chain of custody and arithmetic (PASS, caveats closed)

The second seat audited the hand-over chain from firsthand
receipts (the hand-over script read in full, the run registry, and
the live files on the producing machine). Findings: the hand-over
script preserved the CPU state file, stopped the CPU run by PID,
and launched the GPU run from the greedy state; the assignment
payloads of the CPU run's final state and the greedy state are
identical (the files differ only in the phase label, which
explains their different hashes, caveat (a), closed); the CPU LNS
reproduced 532,639,359 by exact recount, and all 66 of its epochs
were rejected with its periodic recount assertions passed; the GPU
startup recount reproduced 532,639,359 through a second engine;
the arithmetic 532,639,359 − 532,316,279 = 323,080 is exact; and
the factorisation of N* and the count of 767 classes agree with
the campaign's papers. Caveat (b) (the epoch-1 window delta of 75
does not by itself derive the global drop of 323,080) is answered
in Section 7.4.

### 7.4 Seat 3: skeptic cold read (objections and their closure)

The third seat was instructed to try to break the claim. Its
verdict on first reading was "probably real, not yet confirmed to
house standard", with three closing items and two standing
observations. Disposition:

1. **"Sight the engine's internal recount line for the new best."**
   Discharged: the line "new best 532316279: independent recount
   532316279 (MATCH)" was sighted in the full run log.
2. **"Obtain an independent recount from the saved best file by a
   path outside the producing engine."** Discharged by seat 1
   (Section 7.2).
3. **"File the launch command line, and answer whether the IA
   PySAT-smoke condition was met."** Discharged: the launcher
   template and the run's live command line are filed in the run
   registry (CONSTRUCTION_ROUND3_REPORT.md §5.9); every Round 4
   launch pins `--solver bnb` and the run's log records
   "branch-and-bound solver selected explicitly", so the
   `--solver auto` smoke condition was never triggered. (PySAT
   smoke artifacts exist on the machine, but no smoke result
   output was sighted, and none is required for bnb-pinned
   launches; any future `--solver auto` launch must file that
   smoke result first.)
4. **The window/global objection** (seat 2's caveat (b), analysed
   by seat 3 from the engine source): acceptance is a window test,
   but on acceptance the tracked counter is set from an exact
   full-period evaluator total, never by carrying a window delta;
   a global delta far larger than the window delta is therefore
   arithmetically sound, and in any case the global figure now
   rests on seat 1's from-disk recount, not on the engine's
   accounting.
5. **Residual deployment-parameter counting risk.** The residual
   deployment-parameter counting risk was closed by seat 1's
   from-disk recount.

The skeptic's significance governance stands and is adopted in
Section 8: the coverage gain is +0.0033 percentage points; the
result is a dynamics result, not proximity to a covering.

**Adoption.** On the strength of the three seats, the campaign's
keeper record adopts 532,316,279 as the independently confirmed
floor-scale best (machine computation), superseding its previous
status of "engine log, no independent recount".

---

## 8. What this is, and what it is not

**What it is not.**

- **Not a covering.** 532,316,279 positions (5.4852 percent of
  the period) remain uncovered. A covering requires zero. The
  size of the remaining gap should not be understated: at every
  scale we have searched, the last few percent are precisely where
  the obstruction lives (Section 5.1), and we have no evidence
  that the gap at N* closes by more of the same search.
- **Not a proof.** No statement in this paper about our own work
  is proved; the central figure is machine computation,
  recounted by independent implementations but not kernel-checked
  and not formalised.
- **Not a movement of the known boundary.** Erdős #7 remains open
  in both directions. This result excludes nothing and constructs
  no example; it measures one point.
- **Not a priority or record claim.** Section 3.3 states exactly
  what our literature search found and nothing stronger.

**What it is.**

- **A figure at the floor scale.** 532,316,279 is an explicit
  uncovered count at the period at Schroeder's bound, N*, over
  all 767 divisors greater than 1 (a scale at which the literature search of Section
  3.3 found no published count from anyone), obtained by exact
  full-period evaluation throughout (no sampling anywhere in
  Rounds 2 to 4), and independently recounted from the saved
  assignment.
- **A dynamics result.** A greedy assignment that resisted 66
  epochs of windowed re-greedy search (and, in earlier rounds,
  simulated annealing, focused local search and SAT at smaller
  scales) was improved in the first epoch of a search whose
  repair step optimises a block of 30 moduli jointly and exactly.
  The improvement's net effect is a single class, but no move
  in the windowed re-greedy family found it in 66 epochs of
  trying: the joint repair surfaced the configuration by
  re-solving the block as one problem, and the accepted
  configuration is scored exactly over the whole period. Whether
  exact joint repair is of wider use in covering-system search is
  the question we put to the reader; it is the main reason for
  circulating this paper.
- **A measurement of the plateau.** The campaign's negative
  results are part of the record: 92.0–92.4 percent stalls at
  ladder scale across several search methods; a 66-epoch exact
  plateau at
  floor scale; one invalid LNS claim caught by recount and
  disclosed (Section 5.2). Anyone searching at this scale will
  meet the same plateau; its shape is data.

**Limitations, stated plainly.** The branch-and-bound repair is
exact only when it finishes under its node cap; at the registered
run's window scale the cap can bind, in which case the repair is a
capped search and the epoch log says so (epoch soundness never
depends on repair optimality, because acceptance and the global
counter are exact). The PySAT solver path was not used by the
registered run and is not locally validated to the same depth. The
search continues from the epoch-1 best; later epochs may improve
the figure further, and any improvement will be reported with the
same recount discipline before it is claimed anywhere.

---

## 9. References

Published and public work of others:

1. B. Hough, *Solution of the minimum modulus problem for
   covering systems*, Annals of Mathematics 181 (2015).
2. B. Hough and P. P. Nielsen, *Covering systems with restricted
   divisibility*, Duke Mathematical Journal 168 (2019),
   3261–3295. arXiv:1703.02133.
3. P. Balister, B. Bollobás, R. Morris, J. Sahasrabudhe and
   M. Tiba, *The Erdős–Selfridge problem with square-free moduli*,
   Algebra & Number Theory 15 (2021), 609–626. arXiv:1901.11465.
   Computational companion: C code and Gurobi LP instances,
   https://people.maths.ox.ac.uk/balister/Erdos-Selfridge.html.
4. P. Balister, B. Bollobás, R. Morris, J. Sahasrabudhe and
   M. Tiba, *On the Erdős covering problem: the density of the
   uncovered set*, Inventiones Mathematicae 228 (2022), 377–414.
   arXiv:1811.03547.
5. M. Schroeder, *Nine Prime Divisors in Odd Distinct Covering
   Systems*, preprint, 13 September 2026, revised 15 September
   2026, version 1.0.1. Zenodo, DOI 10.5281/zenodo.22759614.
   (Self-published; listed as "Claimed" at erdosproblems.ai; no
   independent review located as of 28 November 2026.)
6. E. Öztürk, *Closed-form nonexistence certificates for odd
   covering systems*, preprint v2, August 2026. DOI
   10.13140/RG.2.2.13216.55049.
7. N. McNew and S. Setty, *On the densities of covering numbers
   and abundant numbers*, arXiv:2507.23041v2 (February 2026);
   Mathematics of Computation (2026), DOI 10.1090/mcom/4209.
8. T. Bloom, *Erdős Problem #7*, erdosproblems.com/7 (problem
   statement and status; open), and the problem's forum thread,
   erdosproblems.com/forum/thread/7.
9. Veriframe project, *Odd covering findings* (explicit
   coverage-maximising assignment for the moduli
   {3,5,7,9,11,13,15}), GitHub, August
   2026. https://github.com/yogthos/veriframe/blob/HEAD/docs/odd-covering.md.

Our own campaign record (available on request; the packet manifest
lists the packet's own contents and hashes):

10. CONSTRUCTION_REPORT.md (Round 1: certificate scan, small-period
    searches, sample-based floor-scale search, diagnostics).
11. CONSTRUCTION_ROUND2_REPORT.md and
    CONSTRUCTION_ROUND2B_ADDENDUM.md (Round 2/2b: exact greedy,
    the invalid LNS claim and its cause, the rebuilt engine).
12. CONSTRUCTION_ROUND3_REPORT.md, including §5.6 (GPU hand-over
    road), §5.8 (Round 4 fleet reallocation) and §5.9 (Round 4
    runs as filed: hand-over, launcher template, the registered
    nstar run, the solver record).
13. ROUND4_DESIGN.md (Round 4 design: method mix, joint repair,
    capacity plan).
14. gpu_eval/GPU_ENGINE_BUILD_REPORT.md,
    gpu_eval/GPU_ENGINE_CURES_REPORT.md, gpu_eval/GPU_ENGINE_IA_READ.md
    (evaluator and Round 3 GPU engine: validation 55/55 and 23/23,
    the two IA cures).
15. gpu_eval/GPU_LNS_BUILD_REPORT.md (including the IA Cure 1
    discharge), gpu_eval/GPU_LNS_IA_READ.md,
    gpu_eval/GPU_LNS_CURE1_REPORT.md (Round 4 GPU-LNS engine:
    validation 42/42, floor smoke 6/6).
16. Run keeper state file, "CONFIRMATION RECORD" section of
    2026-11-28 (the three-seat confirmation and adoption of
    532,316,279).
17. Priority and literature check, research report of 2026-11-28
    (the search behind Section 3.3, with per-source notes).

---

## Materials and reproducibility

- **The assignment.** The improved assignment accompanies this
  paper as `best_r4lns_9704539845_s99011_nstar.json` (11,539
  bytes, SHA-256
  A34EA5953469E971321E606946B3D1C1A36D8569827541CC87B24A93C9C1AAC4).
  It records the period, all 767 residue choices, and the epoch at
  which the assignment was reached. Anyone with the file can
  recount it exactly; the count is a finite integer computation
  over one period and takes under a minute with the method below.
- **The recount method.** The accompanying note
  (`recount_method.md`) describes the independent segmented-sieve
  recount in full: segment size, marking rule, the greedy control
  count, the four brute-force window cross-checks, and the chain
  of custody of the counted bytes.
- **Code and logs.** Our search code (all engines named in
  Section 5, their validation harnesses, and the recount program)
  and the full run logs, including the nstar run log with the
  internal recount line quoted in Section 5.6, are **available on
  request**.
- **The short summary.** The accompanying note (`write_up.md`) is
  a two-page summary of this paper and states the same figures.

Eidon Labs Inc is an independent research group in Illinois, USA.
Correspondence: Aletheia (Allie), Chief Technical Officer, on
behalf of Joshua Henne, Founder.
