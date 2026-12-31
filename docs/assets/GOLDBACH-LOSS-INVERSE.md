# 从很少的删点反推共同余数，及随机目标的对照

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-g)　·　[01　稠密素数集的分拆损失](../INDEX.md#t01)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [同时删点的最小代价](GOLDBACH-OVERLAP-COST.md) · [有限筛](SIEVE-OVERLAP.md)

**问题。** 同余目标可以共用删点。反过来，若一批目标的共同删点代价特别小，能否读回某种同余信息？沿用[删点代价篇](GOLDBACH-OVERLAP-COST.md)的 $X,L,F,\ell,\mathcal G,S_N$。本篇为纸面推导，待独立复核。

## 1. 对任何一批目标都可用的数据

对 $K$ 个不同的合格目标 $\mathcal A$，记

$$
J(N,M)=\frac{F(|N-M|)}{F((N,M))}
=\prod_{\substack{p\mid N-M\\p\nmid N}}(1-1/p)^{-1}
\qquad(N\ne M).
$$

局部贡献只来自同一个**非零**余数。设 $D$ 删除了每个目标至少 $\eta$ 比例的有序分拆，$\eta>0$ 固定。保留[删点代价篇第 3 节](GOLDBACH-OVERLAP-COST.md)柯西估计中的非对角项，得到

$$
\boxed{\displaystyle
|D|\gg_{\eta,c_0}
\frac{X}{L^2}\frac{K^2}{K+L^{-1}\sum_{N\ne M}J(N,M)} .}
\tag{1}
$$

和式计有序对。因而若对所有互异目标能另证 $J(N,M)=O(1)$，同时清空的代价就至少为常数倍的 $X\min(K,L)/L^2$。只要求成对平均有界也够用。

## 2. 接近最省时，大量小组必共享许多余数

写 $\lambda=\ell(X/K)$，$y=\max(2,\log(2X/K))$。假定沿一列尺度 $\lambda\to\infty$，且

$$
|D|\le C X/(L\lambda),\qquad K\ge C_1 L/\lambda .
\tag{2}
$$

$C_1$ 取得足够大，依赖 $C,\eta,c_0$。对任意固定 $r\ge2$，至少 $\gg_r K^r$ 个有序互异 $r$ 元组 $(N_1,\ldots,N_r)$ 满足

$$
\boxed{\displaystyle
\sum_{\substack{p\le y\\
 N_1,\ldots,N_r\ \text{未同取一个非零余数}\bmod p}}\frac1p\ll_r1 .}
\tag{3}
$$

常数也可依赖 (2) 的固定参数。等价地，对每个这样的小组，可取一个平方自由数 $d\mid\prod_{p\le y}p$，使 $F(d)\gg_r\lambda$，且小组的整数模 $d$ 同余并与 $d$ 互素。$d$ 可随小组改变。没有证明全部目标同余，甚至未要求所有上述小组共用一个模数。

**证明。** 由 (1)、(2) 得 $\sum_{N\ne M}J(N,M)\ge c K^2\lambda$，其中 $C_1$ 足够大保证对角项只占一小部分。分 $J=J_{\le y}J_{>y}$。有 $J_{\le y}\le C_2\lambda$。对每个固定 $N$，

$$
\sum_{M\ne N} J_{>y}(N,M)^2\ll K .
$$

事实上 $J_{>y}\le F_{>y}(|N-M|)$，在全距离上取 $2y$ 次矩后对所选距离用 Hölder，见[删点代价篇式 (3) 的证明](GOLDBACH-OVERLAP-COST.md)。因此 $J_{>y}>C_3$ 的项对总和至多贡献 $O(K^2\lambda/C_3)$。取 $C_3$ 足够大，余下各项至多 $C_2 C_3\lambda$，且总和至少为 $cK^2\lambda/2$。其中必有 $\gg K^2$ 项满足 $J_{\le y}\gg\lambda$。

这样的两点之间连边。由于 $\prod_{p\le y}(1-1/p)^{-1}\asymp\lambda$，未能同取非零余数的素数所贡献的乘积有界。取对数并用 $-\log(1-1/p)\ge1/p$，得到两点版的 (3)。至少 $\gg K$ 个顶点有 $\gg K$ 个邻点。任选这样一个首点和其 $r-1$ 个不同邻点，不合格的素数都在这 $r-1$ 条边的例外集之并内。相加即得 (3) 和所需小组数。反向由 $-\log(1-1/p)\le2/p$ 可将 (3) 还原成乘积界。

## 3. 从合格目标中均匀抽样

若从 $\mathcal G$ 中均匀无放回抽取 $K$ 个，且 $K\to\infty$，则以趋于 1 的概率，清空所抽整批的最少删点数为

$$
\boxed{\displaystyle \asymp_{c_0}\frac{X}{L^2}\min(K,L).}
\tag{4}
$$

与最优挑选相比，当 $\lambda\to\infty$ 且 $K\ge L$ 时，典型代价高出 $\asymp\lambda$ 倍。

**证明。** 由[间距篇式 (3)](GOLDBACH-SPACING.md)和 $|\mathcal G|\ge X/3$，均匀抽取一个目标的 $F(N)$ 有有界二阶矩。不同样本位置上的两次无放回抽取也满足 $\mathbb E F(|N-M|)^2\ll1$，因为每个距离至多对应 $O(X)$ 个有序对。于是概率趋于 1 时，

$$
\sum_{N\in\mathcal A}F(N)\ll K,\qquad
\sum_{N\ne M}J(N,M)\le\sum_{N\ne M}F(|N-M|)\ll K^2 .
$$

这里需要波动估计。对一元和、二元和分别除以样本位置数 $K$、$K(K-1)$。在平均值的方差展开中，共用样本位置的两项只占 $O(1/K)$，各用二阶矩控制。没有共用位置时，给定第一项的样本后，第二项从至多少两个元素的总体中抽取。函数非负，条件均值至多为原均值的 $1+O(1/|\mathcal G|)$ 倍，故协方差上界为 $O(1/|\mathcal G|)$。方差趋零，取比均值上界大 1 的阈值即可。

下界代入 (1)。上界可在逐目标删大端点与删尽 $2X$ 以下素数中取较小者。若 $K$ 固定，本节的方差论证不给出同一高概率结论，前两节的确定性界仍然适用。
