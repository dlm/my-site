---
title: "Benchmarks That Remember"
date: 2026-11-25
draft: true
series: ["branchless-quicksort-in-go"]
---

**Draft outline: facts, numbers and story beats to turn into prose.** Post 4
of the blqsort series (the list is at
`/series/branchless-quicksort-in-go/`). Numbers are medians from the runs in
`../branchless-quicksort-in-go/data/` (`crossover.txt`, `threshold.txt`,
`stdlib.txt`); `[^oneoff]` marks separate, earlier runs not in
`run-benchmarks.sh` (same footnote as post 1).

## Possible Opening

- On random data blqsort is about 2.5-3.6x faster than `slices.Sort` (int64
  1M: 2.59x Intel, 3.60x M1 Pro). On Go's own sort benchmarks it's roughly
  a wash or worse (SortInt1K 0.82x Intel / 1.00x M1; SortInt1K_Mod8 0.87x on
  both; full table in post 3). Which one is telling the truth? Post 3
  answers half (structure); this post answers the other half (repetition).

## The Suspicion

- The careful runs first said blqsort is about *even* with `slices.Sort` at
  1K random ints (0.95x Intel, 1.08x M1), with the gain appearing somewhere
  before 100K. Suspicion: every small benchmark sorts the same input
  thousands of times, and branch predictors with long histories can learn
  it.

## Same vs Fresh

- `BenchmarkCrossover` sorts batches of ~1M elements in total, each sort on
  either a copy of one random input ("same") or a different random input
  ("fresh"). Speedup of blqsort over `slices.Sort` (exact sizes):

| elements | Intel, same | Intel, fresh | M1 Pro, same | M1 Pro, fresh |
|---|---|---|---|---|
| 100 | 1.34x | **1.40x** | 1.00x | **2.80x** |
| 300 | 1.20x | **1.65x** | 1.13x | **3.09x** |
| 1,000 | 1.07x | **1.86x** | 1.12x | **3.28x** |
| 3,000 | 2.63x | **2.00x** | 2.45x | **3.42x** |
| 10,000 | 2.85x | **2.16x** | 3.62x | **3.50x** |
| 30,000 | 2.39x | **2.29x** | 3.59x | **3.55x** |
| 100,000 | 2.44x | **2.41x** | 3.65x | **3.61x** |

- On a repeated 1,000-element input, `slices.Sort` is 4.5x (Intel) / 3.6x
  (M1) faster than on fresh ones: that is the misprediction cost, memorized
  away. blqsort gains less (2.6x / 1.2x): it never branches on comparisons,
  but loop counts, recursion and network sizes depend on the data.
- With fresh inputs there is no crossover, just a ramp: blqsort wins from 100
  elements up. Memorization fades between ~3K and ~10K elements on both
  CPUs; above that both methods agree, so the large-size results stand.
- Odd stretch on Intel: at 3K-10K repetition helps blqsort *more* than
  `slices.Sort`, inflating the "same" column there.

## Ruling Out the Threshold

- Is blqsort's own switch at 1,025 elements (small path below, large
  partition above) part of the story? `BenchmarkThreshold` (fresh inputs,
  sizes clustered around it): going from 1,025 to 1,026 elements costs
  blqsort ~3% per element on Intel (1.573 -> 1.625 ns per n log2 n) and
  nothing on M1 (1.018 -> 1.019); the speedup ramps smoothly across it
  (Intel 1.73x at 500 -> 1.99x at 3,000; M1 3.22x -> 3.42x). The threshold
  is well placed and explains nothing.

## It Cuts Both Ways

- Second case, from the `slices.Sort` NaN work (go-nan-float-sort): on
  floats, `slices.Sort` checks for NaN in every comparison; the change
  ("fused") hands NaN-free partitions to a plain-`<` copy. It removes
  instructions, not mispredictions, which is the opposite of blqsort.
- Same experiment as above (`BenchmarkDistinct`[^nanfloat]: rotate through
  k=1 or k=64 random float64 inputs, one per sort). Speedup of fused over
  `slices.Sort`:

| elements | Intel, same | Intel, fresh | M1 Pro, same | M1 Pro, fresh |
|---|---|---|---|---|
| 16 | 1.02x | **1.09x** | 1.03x | **1.08x** |
| 1,000 | 1.32x | **1.12x** | 1.28-1.61x* | **1.07x** |
| 100,000 | 1.13x | **1.16x** | 1.08x | **1.08x** |

  \* bimodal, see below.
- At 1K, repetition makes `slices.Sort` on floats 4.3x (Intel) / 3.5x (M1)
  faster, about the same as for int64 above.
- At 1K, memorization *inflates* this gain, where it *hid* blqsort's. With
  a memorized input there are hardly any mispredictions left, so time is
  mostly instruction count, and fused removes instructions; with fresh
  inputs most of the ~40 µs is misprediction recovery, which fused doesn't
  touch. A memorized benchmark measures instruction count; a fresh one
  measures mispredictions. So repetition flatters changes that cut
  instructions and hides changes that cut mispredictions.
- At 16 it goes the other way (memorization hides fused's gain: 1.02x vs
  1.09x on Intel). Now explained: at 16, k=64 isn't fresh. 64 inputs of 16
  elements are only ~29K branches per cycle, and the predictor learns all
  of them (see "Watching it learn"). So both columns at 16 are memorized;
  the truly fresh number needs ~1K+ inputs (misses per sort: ~0 at k=64,
  18 at k=1,024, 22.5 at 16,384, 22.7 at 65,536). With truly fresh inputs
  a 16-element sort takes ~4x longer (std 57 -> 229 ns, fused 51 -> 232
  ns, single runs, not benchstat) and fused's gain at 16 roughly vanishes:
  ~22 mispredictions swamp the ~6 ns it saves.
- At 100K, k doesn't matter: nothing is memorized, matching the 3K-10K
  fade above.
- How it showed up: not as a suspicious speedup, but as noise. On M1 only,
  `slices.Sort` at random n=1K was bimodal in every run: a steady 12.0 µs
  floor, with about half the samples at 13-28 µs and clustered in time.
  The same benchmark run alone, and with different background load, did
  the same; fused, right next to it, stayed within 1%. With fresh inputs
  the noise disappears (42.6-43.0 µs). Reading: Intel holds a memorized
  input steadily; the M1 keeps losing it and relearning. Whether the
  hardware or the macOS scheduler loses it is open (no `taskset` on macOS
  to pin and check).

## Watching It Learn

- Averages show memorization; a learning curve proves it. The direct
  evidence first: `perf stat` on `BenchmarkDistinct` at n=1K (zbornak,
  pinned to a P-core, per sort): same ~70K branches either way, but 4.5
  misses with one repeated input against 4,500 with 64 rotating ones, and
  9.0 vs 38.4 µs. ~29 µs over ~4,500 extra misses is ~20 cycles each, about
  a misprediction's cost: the misses account for the whole difference.
- Then the curve: a program reads the hardware counters around every
  single sort[^curve], with three predictions written down first:
  1. Same input, sorted 2,000 times: misses fall from ~4,500 toward 0.
  2. Control, a new input every sort: flat at ~4,500.
  3. Reset, a new input B after (1) bottoms out: jumps back to ~4,500,
     then falls again. This is the one that rules out warm caches or
     "warmed-up code": only input-specific learning predicts the jump.
- All three held, in all six runs (`slices.Sort`, n=1K float64s, misses
  per sort):

| sort # | same input A | control | then input B |
|---|---|---|---|
| 1 | 4,870-5,030 | 4,790-4,920 | 4,650-4,770 |
| 10 | 3-880 | 4,570-4,710 | 1,230-2,920 |
| 100 | 1-430 | ~4,600 | 730-2,360 |
| 1,000 | 0-16 | 4,460-4,550 | 380-720 |
| 1,990 | 0-8 | 4,460-4,540 | 250-510 |

- Every run falls, but how fast varies a lot run to run (sort 10 anywhere
  from 3 to 880 misses).
- The n=16 case, rotating 64 inputs as `BenchmarkFloat64` does: average
  misses per sort by pass through the 64 go 24.5 -> ~12 -> ~7 -> ... ->
  3.1-3.8 by pass 10 and ~3.2 by pass 200, the same in every run. That's
  why k=64 isn't fresh at 16.

### Open Questions (Notes, Not for the Go Issue)

- Input B is always learned much more slowly than A (still 250-510 misses
  after 2,000 sorts, where A is at 0-8). Guess: the predictor's tables
  still hold A's patterns and B has to displace them first. Untested; a
  test would be A, then B, then A again, or B on a predictor cleared by
  running unrelated branchy code first.
- n=16 settles at ~3 misses per sort here, but ~0 (0.003) under `perf
  stat` on the benchmark. The difference: this program makes two system
  calls around every sort to read the counters. Guess: kernel entry
  clears some branch history (a Spectre mitigation on recent Intel), so
  each sort's first few branches mispredict. At n=1K, A still reaches 0
  in some runs, so it isn't a hard floor there. Untested.

## Other Benchmarking Lessons

- A hybrid CPU (performance + efficiency cores) gave up to 30% run-to-run
  noise until pinned to one core (`taskset`)[^oneoff].
- A laptop on battery ran every benchmark about 22% slower (ratios moved up
  to about 3%); `run-benchmarks.sh` now records the power state and refuses
  to run on battery.

## Takeaways (Candidates)

- Microbenchmarks of small sorts (including Go's own `sort` benchmarks)
  measure a memorized input, which flatters branchy code.
- Benchmarks encode assumptions: Go's sort benchmarks would have shown no
  gain, because their inputs are structured and, at 1K, repeated (so the
  branch predictor memorizes them).
- Repetition doesn't bias in one direction: it hid blqsort's gain and
  inflated the NaN change's. A memorized benchmark measures instruction
  count; a fresh one measures mispredictions.
- On M1, bimodal samples at small n are a sign the benchmark is measuring a
  memorized input.

[^oneoff]: This number comes from a one-off experiment I ran while working on
    the port, not from the benchmark suite in blqsort-experiments, so it
    isn't in the data published with the first post.
[^nanfloat]: From `BenchmarkDistinct` in go-nan-float-sort (Go 1.26.10, AC
    power, median of 10). Not committed there yet, and its results are in
    the gitignored `results/`; publish both before this goes out.
[^curve]: `experiments/predictor-curve` in go-nan-float-sort (Go 1.26.10,
    zbornak, `taskset -c 2`, `perf_event_open` user-space counters; six
    runs in `output-zbornak.txt`). Copy it into blqsort-experiments with
    the rest of the series' code before this goes out.
