# 偶数个不同整数凑定和的精确抗删除次数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[43　定长和值与多组分配](../INDEX.md#t43)

[同专题](../MATH-ASSET-ATLAS.md#group-1)　·　[数学资产库](../MATH-ASSETS.md)

设 $k=2h\ge2,\ n\ge k$，从 $1,\ldots,n$ 中凑出定长和值 $s$。令 $T=k(k+1)/2$。若 $T\le s\le k(n+1)-T$，最大可承受的任意删除次数为

$$
b=\left\lfloor\min(s-T,k(n+1)-T-s)/k\right\rfloor .
$$

**证明。** 任删 $e$ 项，删最小或最大的一段给出必要界 $T+ke\le s\le k(n+1)-T-ke$。这两界能同时成立时 $n\ge k+2e$。若 $n=k+2e$，只剩中心目标，原有 $h+e$ 对对称数，至少保留 $h$ 对。否则只需看长 $k+2e+1$ 的滑动窗口。平移为 $[-h-e,h+e]$ 后，和为 $-1,0,1$ 的异数对各有 $h+e$ 对，各保留至少 $h$ 对。[匹配插值](MATCHING-INTERPOLATION.md)给出 $[-h,h]$ 全部目标。窗口右移一格，目标平移 $k$，相邻段恰在端点重合，首尾正是必要界。

破坏一个指定和值要删 $b+1$ 项。不同目标可以重选表示。奇数项不能直接照搬，例如 $n=5,k=3$ 删去 3 后中心和值 9 不可达。

**推导线索**　[RESEARCH-THRESHOLD](../RESEARCH-THRESHOLD.md) §3。
