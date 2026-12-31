# 不同项数的下标和怎样拼成连续整数段

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-c)　·　[45　禁子集和、倒数和与证书](../INDEX.md#t45)

[同专题](../MATH-ASSET-ATLAS.md#group-3)　·　[数学资产库](../MATH-ASSETS.md)

种子集的子集和覆盖 $[0,w]$，另有与之不交的数 $qi+1$。若下标和 $m$ 可分别用 $k,\ldots,k+t$ 个不同下标实现，则整个

$$
[qm+k,qm+k+t+w]
$$

都可达。每种项数给一个宽 $w$ 的整数段，其起点连续。不同表示可以独立选种子。

设 $w+t=q-1+s$，$s\ge0$。同一个 $k$ 对相邻的 $m$ 不会留洞。若从 $m$ 切到 $m+1$ 时起始项数增加 $\delta\ge0$，两段间恰留 $\max(0,\delta-s)$ 个未由它们覆盖的整数。若在同一个 $m$ 切换，条件放宽到 $\delta\le q+s$。两条结论都是以新区间左端减去旧右端再减一。

例如 $q=39,w=31,t=7$ 时无余量，项数从 3 换至 4 恰需[共同下标和](SHARED-DELETIONS.md)才能直接拼接。若总和为 $S$，已贯通的 $[H,U]$ 满足 $2U+1\ge S$ 且 $H\le S/2$，再取补集即可覆盖 $[H,S-H]$。

**推导线索**　[RESEARCH-ROBUST](../RESEARCH-ROBUST.md) §1.1。
