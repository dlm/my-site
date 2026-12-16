Branch-miss counts for "Your Comparator Has Branches"
=====================================================

Hardware counters for the four comparator benchmarks in the post: 1M 8-byte
records (rec{id, value int32}, random ids) sorted by id with slices.SortFunc
or blqsort.SortFunc, using cmp.Compare or a branch-free comparator. The
timings in the post are from records.txt in the data published with the
first post; this directory adds the counts, from the same Intel machine.

They were produced by BLQ_ONLY=perf ./run-benchmarks.sh from
github.com/dlm/blqsort-experiments at commit f676a3f82407, measuring
blqsort v0.1.1 (the benchmark code is unchanged since feb312b4aaad, the
commit behind the first post's data). They are also committed there, under
results/v0.1.1/zbornak-x86_64/:

  https://github.com/dlm/blqsort-experiments/tree/a2f7c47/results/v0.1.1

  zbornak-x86_64/
    env-perf.txt   date, CPU, OS, Go and perf versions, blqsort version,
                   experiments commit, pinning, power state, commands
    perf.csv       one row per perf stat run: user-space instructions,
                   branches and branch misses at 5 and 25 sorts, 5 times each
    perf.txt       per element: (count at 25 sorts - count at 5 sorts)
                   / 20 sorts / 1M elements, median of 5
    compares.txt   comparator calls per element (TestCountCompares)

Subtracting the 5-sort run from the 25-sort run cancels the setup (data
generation). The copy of the input before each sort is still counted, but
it adds very few branches.

To rerun: clone github.com/dlm/blqsort-experiments on Linux, plug in, and
run BLQ_ONLY=perf ./run-benchmarks.sh from its root (with Nix:
nix develop --command env BLQ_ONLY=perf ./run-benchmarks.sh). It takes a
few minutes and needs no root (user-space events only).
