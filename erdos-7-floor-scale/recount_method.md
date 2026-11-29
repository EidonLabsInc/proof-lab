# Independent recount of the floor-scale best assignment

Method note, Eidon Labs Inc, 28 November 2026

## Object counted

File: best_r4lns_9704539845_s99011_nstar.json
Size: 11,539 bytes
SHA-256: A34EA5953469E971321E606946B3D1C1A36D8569827541CC87B24A93C9C1AAC4

The file's header records period 9,704,539,845, 767 classes, and
epoch 1, and names the producing engine. The hash was taken on the
machine that produced the file (WesPC) by a script run from a
file, not as an inline command. The copy counted for this note was
transferred in base64 chunks and verified byte-identical against
that hash before counting. The copy in this packet hashes to the
same value.

## Counter

A segmented sieve written independently for this recount, sharing
no code with the producing engine's counting paths:

- The interval [0, 9,704,539,845) is processed in boolean segments
  of 2^29 positions.
- For each of the 767 classes (modulus d, chosen residue r), the
  sieve marks every position x in the segment with x = r (mod d).
- The uncovered count is the exact integer total of unmarked
  positions over all segments. No sampling, no approximation, no
  floating point.

The counter never reads the assignment file's stored "uncovered"
field; it counts from the residue choices alone. The count ran on
a different machine from the producing workstation (a Linux VM),
in about 40 seconds per assignment.

## Control

Before the target count was trusted, the same sieve counted the
search's starting assignment (greedy_state.json, SHA-256:
221CAA9D973102C2CFDA098B2F0AF5E3132B3614CCD81695F5EE7224A7E3022C)
and returned 532,639,359, exactly the figure previously validated
for that assignment by several other counting paths. The counter
is therefore validated end to end on a known answer at the same
period and class count.

## Cross-check

A pure Python brute-force counter (testing each integer against
all 767 classes directly) was run on four windows of 20,000
consecutive positions each: at the start of the period, in the
middle, at offset 3,676,543,805 (the window in which the producing
engine's first epoch scored its accepted move), and at the tail.
It matched the sieve's per-window uncovered counts on all four
windows.

## Result

- Greedy starting assignment: 532,639,359 uncovered (control,
  matches the previously validated figure).
- Improved assignment: 532,316,279 uncovered, exactly the figure
  claimed by the producing run.
- Difference: 323,080.
- Structural comparison: the improved assignment differs from the
  greedy assignment in exactly one of the 767 classes, modulus
  87, residue 26 in place of residue 1.

## Chain of custody

The producing run's log records its start from the greedy
assignment file, a startup recount reproducing 532,639,359, the
accepted first epoch, and an internal recount of the new best
through a second counting path, with a matching result, before
the best file was written. An audit of the hand-over from the
preceding CPU run confirmed the two runs' assignment payloads
are identical apart from a label field. The recount above is
independent of all of
that: it trusts only the saved file and its hash.
