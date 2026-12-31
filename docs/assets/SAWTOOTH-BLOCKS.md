# 把完整周期上的锯齿估计用于远短于周期的整数段

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [周期偏差](RESIDUE-SAWTOOTH.md) · [余数鞅](RESIDUE-TAILS.md) · [真实三角和的局部近似](TRIANGLE-LOCAL-MODEL.md)

**用途。** 只看小素因子时，周期可能短于样本段。为提高精度加入更多素数后，周期可能超过整个研究范围。本篇把锯齿和按约数截断，对固定阶矩中真正同时出现的模数取最小公倍数。这样仍能在指定余数类内估计一整段平移的最大误差。以下为纸面推导，未作 Lean 核验。

## 1. 一条带条件的最大值估计

记 $P(v)=\prod_{p\le v}p$。对平方自由数 $Q$，按[余数鞅篇](RESIDUE-TAILS.md)独立地以概率 $a_p=1/(p-1)^2$ 选入每个 $p\mid Q$，所选素数的乘积记为 $D_Q$。设 $[t]_d$ 为最小非负余数，定义

$$
\xi_d(t)=\frac{d-1}2-[t]_d,\qquad b_Q(t)=\mathbb E_D\,\xi_{D_Q}(t).
$$

这是有限权重的记法，$t$ 的分布另外指定。写

$$
g_Q(t)=\prod_{p\mid Q}\left(1+\frac{p\mathbf1_{p\mid t}-1}{(p-1)^2}\right).
$$

有 $b_Q(t)-b_Q(t-1)=g_Q(t)-1$，周期平均为零，$|b_Q(t)|\le (Q/\varphi(Q)-1)/2$，见[周期偏差篇第 3 节](RESIDUE-SAWTOOTH.md)。

固定 $0<\theta\le1/2$、$A,B>0$，设 $y\asymp(\log X)^\theta$，$y\le Z\le(\log X)^B$，$Q=P(y)$，$Q'=P(Z)$。在任意长度 $H\ge X^{3/4}$ 的实区间内均匀取一个满足 $n\equiv r\bmod W$ 的整数，其中 $W\mid Q$，允许 $W=1$。记此平均为 $\mathbb E_{J,r,W}$。对任意固定实数 $p_0\ge1$，任意至多 $(\log X)^A$ 个整数位移组成的集合 $\mathcal H$，有

$$
\boxed{\quad
\left\|\max_{j\in\mathcal H}|b_{Q'}(n+j)-b_Q(n+j)|\right\|_{L^{p_0}(J,r,W)}
\ll y^{-1/4}.\quad}
\tag{1}
$$

常数可依赖以上固定参数和 $y$ 的比较常数，与 $J,r,W,\mathcal H$ 无关。位移集合可以在给定余数后选取。它要在抽取类内的整数前固定。

## 2. 在全周期中先固定小素数

先让 $n$ 在模 $Q'$ 的类中均匀分布，仍条件于 $n\equiv r\bmod W$。再给定 $n\bmod Q$，逐个从小到大揭示 $y<p\le Z$ 上的余数。任意固定位移 $j$ 不改变未揭示分量的均匀性。由[余数鞅篇式 (1)、(3)、(4)](RESIDUE-TAILS.md)，条件均值从 $b_Q(n+j)$ 出发，每一步的绝对变化至多 $C\log(2p)/p$。平方上界之和为 $O(\log^2 y/y)$。所以对固定正整数 $m$，

$$
\mathbb E_{\rm per}\left|b_{Q'}(n+j)-b_Q(n+j)\right|^{2m}
\ll_m (\log y/\sqrt y)^{2m}.
\tag{2}
$$

这里 $\mathbb E_{\rm per}$ 保留模 $W$ 的条件。式 (2) 由该篇指数尾界对 $2m t^{2m-1}\,dt$ 积分得到。界对模 $Q$ 的每个起始类一致，可以撤销这层附加条件。

## 3. 截断真正参与矩的约数

令 $U=X^{1/(8m)}$。对 $Q''=Q,Q'$ 都把 $b_{Q''}$ 截成

$$
b_{Q'',U}(t)=\sum_{\substack{d\mid Q''\\d\le U}}\mathbb P(D_{Q''}=d)\xi_d(t).
$$

取 $\delta=1/\log Z$。由 $\lvert\xi_d\rvert\le d/2$，

$$
\begin{aligned}
2\|b_{Q''}-b_{Q'',U}\|_\infty
&\le U^{-\delta}\mathbb E D_{Q''}^{1+\delta}\\
&= U^{-\delta}\prod_{p\mid Q''}
 \left(1+\frac{p^{1+\delta}-1}{(p-1)^2}\right)
\ll U^{-\delta}\log^C(2Z).
\end{aligned}
\tag{3}
$$

因为 $p^\delta\le e$，末步只用 $\sum_{p\le Z}1/p\le\log\log Z+O(1)$，可由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)取对数得到。右侧比任意给定的 $(\log X)^{-M}$ 都小。截断前后两份函数的绝对值均为 $O(\log(2Z))$，故固定阶矩受截断的影响也小到这一程度。

展开截断差的 $2m$ 次方。每个乘积项含 $2m$ 个约数 $d_i\le U$，在 $n=r+Wt$ 上作为 $t$ 的函数，其周期整除 $Q'/W$，并且不超过

$$
\operatorname{lcm}(d_1,\ldots,d_{2m})\le U^{2m}=X^{1/4}.
$$

具体地，记 $l=\operatorname{lcm}(d_1,\ldots,d_{2m})$，可用周期 $l/(l,W)$。全周期平均正是第 2 节的条件平均。$J$ 内该类有 $H/W+O(1)$ 个连续的 $t$，故单项的平均误差至多为其一致上界乘 $O(X^{1/4}W/H)$。

各项一致上界乘相应系数绝对值后求和，最多为

$$
\left(\tfrac12\mathbb E D_Q+\tfrac12\mathbb E D_{Q'}\right)^{2m}
\ll_m\log^{2m}(2Z).
$$

这里 $\mathbb E D_{Q''}=Q''/\varphi(Q'')$。因 $W\le P(y)=X^{o(1)}$，总端点误差为 $O(X^{-1/2+o(1)})$。配合 (3)，(2) 在 $J$ 中的指定类内仍然成立。

## 4. 一次控制许多位移

先对最大值取 $2m$ 次方，再以所有位移的 $2m$ 次方之和控制。只要 $2m\ge p_0$，就有

$$
\left\|\max_{j\in\mathcal H}|b_{Q'}(n+j)-b_Q(n+j)|\right\|_{p_0}
\ll_m (\log X)^{A/(2m)}\frac{\log y}{\sqrt y}.
$$

取固定 $m>4A/\theta$ 且 $2m\ge p_0$ 即得 (1)。特别地，对 $|j|\le K$ 的所有位移，只要 $K$ 为对数的固定次幂，锯齿作差就给出

$$
\left\|\max_{0\le k\le K}
\left|\sum_{j=1}^{k}\big(g_{Q'}(n+j)-g_Q(n+j)\big)\right|\right\|_{p_0}
\ll y^{-1/4}.
$$

负向区间同理。这一步只付出两个端点的误差。若逐个 $j$ 取绝对值再求和，就会多出窗长的代价。

**边界。** $Q'$ 本身可以非常大。论证只比较固定阶矩，既没有断言 $J$ 中的整数在模 $Q'$ 下均匀分布，也没有对任意大的位移集合给出无代价的上确界。
