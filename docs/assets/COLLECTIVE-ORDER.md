# 多个元素怎样共同见证一个周期不能再缩短

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[54　跨题复用的代数与极值引理](../INDEX.md#t54)

[同专题](../MATH-ASSET-ATLAS.md#group-12)　·　[数学资产库](../MATH-ASSETS.md)

给一族有限多个群元素 $g_i$，每个都满足 $g_i^M=1$，$M$ 为正整数。它们的最小共同正周期恰为 $M$，当且仅当对每个素数 $\ell\mid M$ 都存在某个 $i$ 满足 $g_i^{M/\ell}\ne1$。

共同周期是各阶的最小公倍数 $L$ 的倍数，且 $L\mid M$。若 $L<M$，选 $M/L$ 的任一素因子 $\ell$，则 $L\mid M/\ell$，与见证冲突。反向若某个素因子没有见证，$M/\ell$ 已经是更短的共同周期。

例如阶 2 与阶 3 的两个元素共同周期为 6，没有一个单独达到 6。甚至群内也未必有阶 6 的元素，三个字母上的对称群 $S_3$ 就是例子，其中置换的阶只能为 1、2 或 3。这里不要求各元素相互交换，也没有把不同元素的乘积当作满阶元素。

**推导线索**　RaceHexOrbit.lean 的 `collective`、[RESEARCH-PRIME-BRIDGES](../RESEARCH-PRIME-BRIDGES.md)。
