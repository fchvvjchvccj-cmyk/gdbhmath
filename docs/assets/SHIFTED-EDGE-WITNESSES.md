# 一个合数有多个小因子，怎样合并证据而不重复用边

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[24　自适应补查与代价分离](../INDEX.md#t24)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [带同余条件的度数](SHIFTED-PRIME-DEGREES.md) · [两目标交替链](SIGNED-FACTOR-CHAINS.md)

目的在于同时做到两件事。每条边确实只出现在一个目标里。每个相邻层上的边质量又要接近两端指定的素数分布，不能让有很多合数证据的整数占用过多流量。以下为纸面推导，未作 Lean 核验。

## 1. 想得到的边表

沿用[度数篇](SHIFTED-PRIME-DEGREES.md)的 $X,L,I,J,\rho_Y,Z_I,Z_J,\pi_I,\pi_J$。取不同的偶数 $Y,Y'\in[X,2X]$，要求整个区间盒满足

$$
Y/2\le ab\le Y-XL^{-B},\qquad Y'-ab\ge XL^{-B}.
$$

固定 $B,P,R,\varepsilon>0$ 及度数篇的底数尺度下限指数 $c>0$。除去 $O(XL^{-R})$ 个 $Y$ 后，对所有满足条件的 $Y'$ 和区间盒，可在 $a,b,Y-ab$ 是素数且 $Y'-ab$ 是合数的边上放非负质量 $F(a,b)$，使

$$
\boxed{\begin{aligned}
\sum_a\left|\sum_b F(a,b)-\pi_I(a)\right|
+\sum_b\left|\sum_a F(a,b)-\pi_J(b)\right|&\ll L^{-P},\\
\max_{a,b}F(a,b)&\ll
\frac{L^{3+\varepsilon}}{\rho_Y\,{\rm len}(I)\,{\rm len}(J)} .
\end{aligned}}
\tag{1}
$$

若有一个有界的奇素数 $\ell_0\nmid YY'(Y-Y')$，指数 $3+\varepsilon$ 可直接改成 3，常数允许依赖这个固定上限。该特例只须用前篇 $k=\ell_0,r=Y'$，把满足条件的边权除以 $\delta(\ell_0)$ 归一化。例外集合可与下面的一般情形统一。

## 2. 给所有目标共用一个小素数区间

令

$$
\mathcal P=\{\ell\in[L^2,L^4]\cap\mathbb P:\ell\nmid YY'(Y-Y')\},
\quad m(q)=\sum_{\ell\in\mathcal P}\mathbf1_{\ell\mid Y'-q},
\quad \sigma=\sum_{\ell\in\mathcal P}\frac1{\ell-2}.
$$

由[素数定理](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=9)及部分求和，未删去素因子时的倒数和趋于 $\log 2$。被删素数至多 $O(L/\log L)$ 个，因为 $0<|YY'(Y-Y')|\ll X^3$。故 $\sigma=\log 2+o(1)$ 一致成立。若 $m(q)>0$，则 $Y'-q$ 有一个严格小于它的素因子，确为合数。

先定义基础质量与未截断的质量，

$$
F_0(a,b)=\frac{\log a\log b\, w(Y-ab)}{\rho_Y Z_I Z_J},
\qquad
F_1(a,b)=F_0(a,b)\,m(ab)/\sigma ,
$$

其中 $a,b$ 只在相应区间的素数上取值。对每个 $\ell$ 用[度数篇式 (1)](SHIFTED-PRIME-DEGREES.md)，再逐项相加。各自边际的主项恰好是 $\pi_I,\pi_J$ 乘 $1/(\ell-2)$，除以 $\sigma$ 后合成指定质量。预留超过 4 个对数幂的误差，即得 $F_1$ 的两端总绝对误差均为 $O(L^{-P})$。

## 3. 为什么截断只丢很少的总量

对每个预设的正整数 $j$，有

$$
\sum_{a,b}F_0(a,b)\,m(ab)^j\ll_j1 .
\tag{2}
$$

展开幂，某个有序 $j$ 元组的不同素数之积记为 $k$，则 $k\le L^{4j}$，全部整除条件合为 $ab\equiv Y'\bmod k$。按前篇统一估计，总质量为 $\delta(k)+O(L^{-T})$。选 $T>4j+1$ 足以求和。按哪些位置取同一个素数分组，若有 $r$ 个不同素数，主项之和至多为 $\sigma^r$ 乘只依赖 $j$ 的分组数。这证明 (2)。在使用度数篇时，模数与区间的对数指数上限可一起放宽到 $\max(B,4j)$。

取

$$
F(a,b)=F_0(a,b)\min\{m(ab),L^\varepsilon\}/\sigma .
$$

从 $F_1$ 中截掉的总质量至多为

$$
\sigma^{-1}L^{-\varepsilon(j-1)}
\sum_{a,b}F_0(a,b)m(ab)^j.
$$

先取固定的 $j>1+(P+1)/\varepsilon$，再确定度数估计的精度和例外集。两个边际所受影响各为 $O(L^{-P})$。又 $F_0\ll L^3/(\rho_Y\,{\rm len}(I){\rm len}(J))$，故 (1) 得证。

这里的 $\varepsilon$ 需事先固定，不能令它随 $X$ 变化，也没有从固定阶矩推出对所有目标都能无损取 $\varepsilon=0$。

## 4. 怎样避免重复

每对素数 $a,b$ 的最终表里只有一条加权边，小素数只是说明它可用的证据。若不合并，给每种证据都放一条容量为 1 的弧，整数流就可能把同一乘积重复使用。这里在完成合并后才放一条单位容量弧。在[交替链构造](SIGNED-FACTOR-CHAINS.md)中，各层素数区间两两不交，唯一分解保证同一无序乘积也不会出现在不同层对。

这个处理保留的是边际的总绝对误差，未必得到逐个顶点的相对误差。下一步可以用[分层流的割估计](LAYERED-FLOW-LOSS.md)直接接起来，无需删掉所有偏差较大的顶点。
