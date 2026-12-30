# A noncovering theorem for twelve arithmetic progressions modulo 443

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../../docs/README.md) · [论文说明与文献核查](../../docs/contents/papers.md)

Le Cao. Supplement to the English manuscript revised on 16 December 2026.

## Quick check

The output should be

```text
directions 30 disjoint 3752 orbits 938 stable roots 707
position sets 833975341
span 39 windows 728 point 409 branches 29 minimum margin 104
sample union 397
```

This reconstructs the pair counts, the position counts, one worked example and the lower bound on the union. It does not establish the main theorem.

## Focused reproduction of the second level of Check B

To reconstruct the second-level cases without first running the full search, use

This uses the same C program and compiler options as the full run. It visits shards 0 through 31 for each of the spans 39, 41 and 42. All the second-level inputs found by the full search occur in these 96 shards. The script writes to a separate, new focus directory and runs the independent integer check there. It does not establish that other shards require no branching. That conclusion depends on the full run.

## Full reproduction

Use Bash, GCC with OpenMP, glibc and standard GNU tools. Run in the unpacked directory. Keep assertions enabled. All four compiled programs use unsigned 64-bit bitsets and the LP64 data model.

The default is eight OpenMP threads. Set OMP_NUM_THREADS explicitly to change it. Allow several CPU-hours for the two largest searches and sufficient space for more than 230,000 small files. Check C allocates about 80 MiB per worker. Limit the number of workers on a machine with little RAM. Use local storage with reliable atomic rename and space for the results. The script reports the compiler, system, number of threads, elapsed seconds and exit status in run/timing.txt. The complete run must exit successfully and print the final confirmation.

The first invocation refuses an existing run directory. To continue only your own interrupted run on the same machine with unchanged sources, use the following command. It rechecks the input manifest, builds the programs again, reruns A and reuses completed B, C and D records. Temporary partial files do not count. For an independent fresh reproduction use a new empty directory.

## Reading and rechecking the results

| Step | Evidence | Expected result |
|---|---|---|
| A | run/wide.txt | 707 base pairs. For all three targets the last test has zero survivors, as in Table 2. |
| B | run/slide/ | 833,975,341 position sets. Of these 751,447,919 enter the weight test, with zero unresolved sets after branching. |
| C | run/triple/ | 938 graphs per order, 13,071,627 vertices per order and no clique of size seven. |
| D | run/grouped/ | 8,691,026 possible first rows, with zero unresolved root cases. The counts by level agree with Table 5. |

To audit the generated records again, run

In a B record, the first line gives the span, order, shard index, leaf count, count passing the union test, weight-test count, exclusion count and an effort statistic. The next line contains the actual fixed prefix, possibly empty. Every subsequent line gives a set that reached level two. The bit at position x in the hexadecimal mask means x belongs to S. The field result=0 denotes failure of the first level to separate that set. The final exclusion count includes second-level decisions. The effort statistic counts a second-level decision as 1801, regardless of its number of branches.

The final lines for these three commands are "verified 39 2 58", "verified 41 6 196" and "verified 42 29 799". These checks cover 37 position sets and 1,053 branches. For the independent enumeration the smallest strict margins in these spans are 104, 11 and 1, respectively. The trace files come from the current run. For the focused reproduction replace run/traces by focus/traces.

The audit checks the aggregate counts for A, reconstructs the vertex and first-row counts for C and D, and checks the call counts between levels. An audit of existing records does not repeat every weight iteration, graph edge or search node. The proof depends on running the four search programs. Historical comparisons and Lean files are outside the scope of this package.
