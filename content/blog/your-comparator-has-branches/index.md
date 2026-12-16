---
title: "Your Comparator Has Branches"
date: 2026-12-16
draft: false
series: ["branchless-quicksort-in-go"]
---

This is the second post in my
[series on branchless quicksort in Go](/series/branchless-quicksort-in-go/).

Before we hop in, here is a quick recap. Christof Kaser's
[blqsort](https://tiki.li/blog/blqsort) is a quicksort whose partition loop
never branches on the comparison with the pivot. It writes each element to both
places it could go and uses only the result of the comparison to decide which
write index advances. Go's own sorts, `slices.Sort` and `slices.SortFunc`, use
Orson Peters' [pattern-defeating quicksort](https://arxiv.org/abs/2106.05123)
(pdqsort), which does branch on that comparison. In the [first
post](/blog/branchless-quicksort-in-go/), we saw that my Go port of blqsort is
2.4-3.7x faster than `slices.Sort` on large random integer and float inputs,
but that Go's pdqsort can be faster on structured inputs, such as periodic,
interleaved or partly sorted data.

In this post, I look at sorting more than numbers. `slices.SortFunc` sorts
anything you can write a comparator for, even structs. And when I sorted
structs by passing blqsort a comparator, performance tanked.

Unless otherwise noted, the timings are medians of 5 runs sorting 1M records
on the same two machines as in the first post: a Linux laptop with an Intel
Core Ultra X7 358H and a MacBook Pro with an Apple M1 Pro, both running Go
1.26.10.

## The Surprise

The usual way to sort structs in Go is `slices.SortFunc` with a comparator
built from `cmp.Compare`. So I gave blqsort the same API and the same
comparator:

```go
type rec struct {
	id, value int32
}

func cmpRec(a, b rec) int { return cmp.Compare(a.id, b.id) }

slices.SortFunc(recs, cmpRec)
blqsort.SortFunc(recs, cmpRec)
```

On 1M of these 8-byte records with random keys, blqsort was **33% slower** than
`slices.SortFunc` on the Intel machine (122 ms vs 92 ms) and 14% slower on the
M1 Pro (120 ms vs 105 ms). How does an algorithm that beats `slices.Sort` by
2.6x on plain integers end up 33% slower on a pair of `int32`s?

## My First Guess Was Wrong

My first guess was the function call. Go's register ABI has no callee-saved
registers, so every value the caller still needs after a call generally has
to be saved to the stack (or recomputed) around it. blqsort's partition loop
keeps more state around than pdqsort's (two write indices, a buffer, the
pivot), so I figured it was paying more for each call.

It turns out that was mostly wrong. When I worked it out, the call itself cost
about the same per comparison in both sorts, roughly 1.2-1.6 ns.[^callcost] So
the call is expensive, but it's expensive for both of them, and it doesn't
explain the gap.

## The Branch Is Coming from Inside the House

The problem was inside the comparator. For integers, `cmp.Compare` boils down
to

```go
if x < y {
	return -1
}
if x > y {
	return +1
}
return 0
```

which compiles to two branches on the data. On random keys, with a pivot near
the median, the first one is a coin flip, which is exactly the kind of branch
blqsort was built to avoid. I had carefully removed the comparison branch from
the partition loop, and then I called a function that put it right back!

So why doesn't pdqsort suffer too? My guess is that it was already paying for
that coin flip in its own loop. pdqsort branches on
`cmp(a, pivot) < 0`, which tells it exactly the same thing as the `x < y`
branch inside `cmp.Compare`. Modern branch predictors can use the outcome of
one branch to predict a later one, so the second of the pair is probably
cheap. Either way, pdqsort pays for one unpredictable branch per comparison
no matter what the comparator does. For blqsort, that branch is a brand-new
cost.

To check this, I wrote a comparator that doesn't branch. Go has no way to
convert a `bool` to an `int`, but this little helper compiles to a
conditional set instruction instead of a branch:

```go
func b2i(b bool) int {
	var i int
	if b {
		i = 1
	}
	return i
}

func cmpRecBL(a, b rec) int { return b2i(a.id > b.id) - b2i(a.id < b.id) }
```

Yes, the branch-free version has an `if` in it. What matters is what the
compiler does with it. Here is what Go 1.26.10 generates on amd64 for
`cmpRec`, with `cmp.Compare` inlined:

```text
        CMPL    AX, CX
        JGE     notless     // branch 1
        MOVQ    $-1, AX
        JMP     done
notless:
        JLE     equal       // branch 2
        MOVL    $1, AX
        JMP     done
equal:
        XORL    AX, AX
done:
        RET
```

and for `cmpRecBL`:

```text
        CMPL     CX, AX
        SETLT    CL
        SETGT    DL
        MOVBLZX  CL, AX
        MOVBLZX  DL, CX
        SUBQ     CX, AX
        RET
```

(I replaced the jump offsets with labels.) The `JGE` and `JLE` are the two
data-dependent branches. In `cmpRecBL`, the `if` in `b2i`
is gone: each call became a `SETcc`, which writes the result of the
comparison into a register without jumping anywhere. arm64 looks the same,
with `CSET` in place of `SETcc`.

Here is what swapping in the branch-free comparator did, in milliseconds
(lower is better):

| sort | comparator | Intel | M1 Pro |
|---|---|---:|---:|
| `slices.SortFunc` | `cmp.Compare` | 92 | 105 |
| | branch-free | 92 | 101 |
| `blqsort.SortFunc` | `cmp.Compare` | 122 | 120 |
| | branch-free | **54** | **55** |
{.grouped}

Changing the comparator makes little difference for `slices.SortFunc`, since
pdqsort's own loop still branches on the result. For blqsort, it more than
halves the time, beating `slices.SortFunc` with `cmp.Compare` by 1.7x on
Intel and 1.9x on the M1.

To check this, I counted branch mispredictions
on the Intel machine with `perf`:

| sort | comparator | mispredictions per element |
|---|---|---:|
| `slices.SortFunc` | `cmp.Compare` | 9.4 |
| | branch-free | 9.3 |
| `blqsort.SortFunc` | `cmp.Compare` | 11.0 |
| | branch-free | **2.0** |
{.grouped}

For pdqsort, `cmp.Compare` adds about 52 branches per element but only about
0.1 mispredictions. My guess is that the predictor uses the comparator's
branch to predict pdqsort's own branch right after it, but these counts only
give the total, not which branches missed, and I don't know how to confirm
that. For blqsort, switching to the branch-free comparator removes 9 of its 11
mispredictions per element. Both sorts make about 21 comparisons per element,
so that's about 0.4 mispredictions per comparison, close to a coin flip.

And the branch-free blqsort actually executes slightly more instructions per
element than the one with `cmp.Compare` (1,163 vs 1,152), in less than half
the time. (The counts are [published with this post](data/README.txt), and
the script that produced them is part of blqsort-experiments.)

## What It Did to the API

This changed how I designed the library. A `SortFunc` that is only fast if the
caller writes an unusual comparator is just bad design. Most people will reach
for `cmp.Compare`, because that's what the standard library teaches, and
they'll get a sort that is slower than the one they already had.

So the main entry point for structs is `SortByKey`, which takes a function
that only extracts the key:

```go
blqsort.SortByKey(recs, func(r rec) int32 { return r.id })
```

The comparison stays inside the library, where it's a plain `<` on the keys
and compiles branch-free. `SortLess` with a simple less function works too,
since `a.id < b.id` doesn't branch either:

```go
blqsort.SortLess(recs, func(a, b rec) bool { return a.id < b.id })
```

Both are fast: `SortByKey` took 53 ms on Intel and 57 ms on the M1, and
`SortLess` took 53 ms and 54 ms. That's about the same as `SortFunc` with the
branch-free comparator, without asking anyone to write `b2i`. `SortFunc` is
still there, mirroring `slices.SortFunc`, but its documentation says it's
only fast with a branch-free comparator.

There's one more knob. These are still calls through a function value, and
profile-guided optimization (PGO) can devirtualize and inline a hot one. In a
separate experiment, `SortLess` went from 60 ms to 46 ms with a
profile.[^oneoff]

## Generating the Comparison

If the call costs 1.2-1.6 ns per comparison and the comparison itself is a
handful of instructions, the obvious next step is to get rid of the call.
Generics alone don't do that here: blqsort's generic code calls the `func`
value through a pointer, and PGO needs a profile to rescue it. So blqsort
comes with a code generator, `cmd/blqsortgen`, that writes a sorter
specialized for one type and its keys, with the comparison inlined.

On the 8-byte records, the generated sorter was 3.2x faster than
`slices.SortFunc` on Intel (29 ms vs 92 ms) and 4.4x faster on the M1 (24 ms
vs 105 ms). On 64-byte records (`rec64`, an `int64` key plus padding), it was
2.1x faster on Intel and 1.7x on the M1.

For comparison, I also generated a specialized *pdqsort*: Go's pdqsort with
the same comparison inlined, so I could compare the two algorithms without
either one paying for a function call.

### More Than One Key

Sorting by several keys brought the branches back one more time. The natural
way to write a two-key comparison in Go is

```go
a.id < b.id || a.id == b.id && a.value < b.value
```

but `||` and `&&` short-circuit, and the Go compiler emitted branches for
this expression. My first version of the generator produced exactly that
expression, and the generated blqsort lost to a specialized pdqsort on two
keys: 96 ms vs 68 ms on Intel and 99 ms vs 82 ms on the M1. (For this
benchmark I generated about 16 records per `id`, so the second key actually
matters.)

The fix is to do the logic on 0/1 integers, with `|` and `&`, which don't
short-circuit:

```go
b2i(a.id < b.id) | (b2i(a.id == b.id) & b2i(a.value < b.value)) != 0
```

That's what `blqsortgen` generates now for more than one key, and it brought
blqsort down to 39 ms on Intel and 33 ms on the M1, more than 2x faster than
the branchy version. Interestingly, the same rewrite makes pdqsort *slower*
(78 ms and 84 ms). My guess is that pdqsort branches on the result anyway, so
it gains nothing from the rewrite, and now it always evaluates both keys
instead of usually stopping after the first.

### Bigger Records

Back to that drop from 3.2x to 2.1x on bigger records. It bothered me, so I
ran it at more sizes, with the specialized pdqsort alongside. Here are the
times for 1M records, in milliseconds (lower is better):

| record size | | `slices.SortFunc` | specialized pdqsort | specialized blqsort |
|---|---|---:|---:|---:|
| 8 bytes | Intel | 92 | 59 | **29** |
| | M1 Pro | 105 | 70 | **24** |
| 16 bytes | Intel | 114 | 61 | **37** |
| | M1 Pro | 133 | 70 | **25** |
| 32 bytes | Intel | 182 | **69** | 74 |
| | M1 Pro | 197 | **75** | 82 |
| 64 bytes | Intel | 213 | **76** | 103 |
| | M1 Pro | 239 | **79** | 140 |
{.grouped}

At 8 and 16 bytes, blqsort wins easily. From 32 bytes up, the specialized
pdqsort beats it on both machines, and at 64 bytes it's not close (76 ms vs
103 ms on Intel, 79 ms vs 140 ms on the M1). The reason is the trick that
makes blqsort branchless in the first place: it writes every element to both
possible destinations, so it copies a lot more than pdqsort, which only swaps
the elements that are on the wrong side. With 8-byte records, the copies are
cheap and the mispredictions it avoids are expensive. With 64-byte records,
the copying wins.

Even at 64 bytes, the generated blqsort still beats `slices.SortFunc` by
1.7-2.1x, so `blqsortgen` is worth using for bigger records too. But given the
same chance to inline the comparison, pdqsort wins from 32 bytes up:
specializing helps both sorts, and blqsort's algorithm only pays off on small
records.

## Wrapping Up

So the lesson here is that in branchless code, an unpredictable,
data-dependent branch anywhere in the hot loop brings the mispredictions back,
even when it's hiding inside a function you call. That includes the
comparator, and it includes innocent-looking things like `||`.

Going into this project, I expected Go's bounds checks or its generics to be
what cost me the speedup. They cost a little, but what actually did it was the
perfectly ordinary comparator I'd written for `slices.SortFunc`. I'd made the
partition loop branchless and then handed control of its most important branch
to the caller. That's why blqsort has `SortByKey`, which keeps the comparison
inside the library where it stays branch-free, and `blqsortgen`, which writes
it out for you.

If you want to give it a try, the library is at
[github.com/dlm/blqsort](https://github.com/dlm/blqsort), and the benchmarks
behind this post are at
[github.com/dlm/blqsort-experiments](https://github.com/dlm/blqsort-experiments).
The raw timings are the `records.txt` files in the
[data published with the first post](/blog/branchless-quicksort-in-go/data/README.txt),
and the branch-miss counts are [published with this post](data/README.txt).

Next up in the [series](/series/branchless-quicksort-in-go/): where branchless
loses, the structured inputs where pdqsort comes out ahead.

[^callcost]: I worked this out from the benchmarks rather than measuring it
    directly: for each sort, the time calling a branch-free comparator through
    a function value, minus the time of a specialized version with the
    comparison inlined, divided by the number of comparisons (about 21 per
    element). With the v0.1.1 data that's 1.6 ns for pdqsort and 1.2 ns for
    blqsort on Intel, and 1.5 ns for both on the M1.

[^oneoff]: This number comes from a one-off experiment I ran while working on
    the port, not from the benchmark suite in blqsort-experiments, so it
    isn't in the data published with the first post.
