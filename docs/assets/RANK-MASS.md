# 倒数和下界怎样倒推出第几个入选下标

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[45　禁子集和、倒数和与证书](../INDEX.md#t45)

[同专题](../MATH-ASSET-ATLAS.md#group-3)　·　[数学资产库](../MATH-ASSETS.md)

设 $E\subseteq\{1,\ldots,n\}$，偏移 $s\ge0$，权重 $W=\sum_{i\in E}1/(i+s)\ge y$。若第 $j$ 个入选位置至少为 $m\ge j$，那么

$$
y\le\sum_{i=1}^{j-1}\frac1{i+s}+\sum_{i=m}^n\frac1{i+s}.
$$

上界在选前 $j-1$ 项再选全部尾段时达到。已知基数 $b$ 时尾段只需取到 $m+b-j$，若该端点超过 $n$ 则秩条件根本不可能。

**免长求和的排除式。** 函数 $1/(x+s)$ 在正半轴凸，单位格中点值至多为格积分。故尾项至多是 $\log((n+s+1/2)/(m+s-1/2))$。若前段精确值为 $P$，就有

$$
m\le(n+s+1/2)\exp(P-y)-s+1/2.
$$

取 $m$ 为第 $j$ 个实际位置便得到整数上界。这个结论先假定第 $j$ 个位置存在。要保证存在，可先检查 $y>P$。

**推导线索**　ErdosP876Ranks.lean 的 `rank_bound`。
