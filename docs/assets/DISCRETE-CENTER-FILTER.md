# 消掉前几层邻点后，怎样用正矩夹住中心质量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[53　随机删点、筛权读数与独立校验](../INDEX.md#t53)

[同专题](../MATH-ASSET-ATLAS.md#group-11)　·　[数学资产库](../MATH-ASSETS.md)

设 $x_j=1/(1+j^2)$，$j$ 遍历整数。非负有限质量 $r_j$ 给出矩 $M_k=\sum_jr_jx_j^k$。定义

$$
P_m(x)=\prod_{h=1}^m\frac{x-x_h}{1-x_h}=\sum_{k=0}^m c_k x^k .
$$

则 $S_m=\sum c_kM_k$ 在 $m$ 为奇数时是 $r_0$ 下界，偶数时是上界。它在中心权一，在前 $m$ 层权零，其余支撑上所有因子均负，乘积符号确定。

**尾部与误差。** 对 $|j|>m$，每个因子绝对值至多 $x_h/(1-x_h)=1/h^2$。故 $|S_m-r_0|\le(M_0-r_0)/(m!)^2$。若各矩测量误差至多 $\eta$，传入误差至多

$$
\eta\sum |c_k|=\eta\prod_{h=1}^m(1+2/h^2).
$$

系数交替，代入 $-1$ 即得绝对和。乘积由 $\exp(2\sum_{h\ge1}h^{-2})$ 一致控制。若真实支撑含任意连续中间点，根之间符号改变，下界和上界都须重查。

**推导线索**　[SPECTRAL-MOMENTS](../cross-field/SPECTRAL-MOMENTS.md) §4。
