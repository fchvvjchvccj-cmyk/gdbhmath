# 让另一目标必为合数时，每个素因子还有多少伙伴

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-s)　·　[24　自适应补查与代价分离](../INDEX.md#t24)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原平均度数](REFLECTED-PRIME-DEGREES.md) · [双坐标类对分布](RESIDUE-PAIR-DISTRIBUTION.md) · [组合多种合数证据](SHIFTED-EDGE-WITNESSES.md)

**目标。** 对素数 $a,b$ 要求 $Y-ab$ 为素数，同时让另一个大整数 $Y'-ab$ 有指定的小素因子。只知道某个区间里这样的乘积很多，还不能保证跨越许多层的路径能接上。下文估计每个乘数的加权度数，另行处理同余条件依赖这个乘数的问题。以下为纸面推导，未作 Lean 核验。

## 1. 统一估计

取大整数 $X$，$L=\log X$，$Y\in[X,2X]$ 为偶数。固定 $c,B,P,R>0$。取两个实区间 $I\subset[A,2A]$、$J\subset[F,2F]$，$A,F\ge X^c$，长度分别至少 $AL^{-B},FL^{-B}$。要求其中所有实数乘积满足

$$
Y/2\le ab\le Y-XL^{-B}.
$$

令 $w(n)=(\log n)\mathbf1_{n\in\mathbb P}$，对非正整数取零。用 $Z_I=\sum_{a\in I\cap\mathbb P}\log a$，$\pi_I(a)=\log a/Z_I$ 表示素数权的总量和归一化，$J$ 同理。$\rho_Y=\mathfrak S(Y)$ 取[原平均度数篇第 1 节](REFLECTED-PRIME-DEGREES.md)的奇异级数。对平方自由的 $1\le k\le L^B$，要求 $(k,Yr(Y-r))=1$。令

$$
\delta(k)=\prod_{\ell\mid k}\frac1{\ell-2},\qquad
D_{k,r}(a)=\sum_{\substack{b\in J\cap\mathbb P\\ ab\equiv r\bmod k}}
(\log b)\, w(Y-ab).
$$

由于 $Y$ 为偶数，$k$ 为奇数。空积为 1。除去 $O_{c,B,P,R}(XL^{-R})$ 个 $Y$ 后，以下不等式同时适用于所有上述区间、模数及剩余类，

$$
\boxed{\displaystyle
\sum_{a\in I\cap\mathbb P}\pi_I(a)
\left|\frac{D_{k,r}(a)}{\rho_Y Z_J}-\delta(k)\right|
\ll L^{-P}.}
\tag{1}
$$

交换 $I,J$ 也成立。$\delta(k)\ge 1/k$，故增大初始精度也能得到相对误差的版本。取 $r=Y'\bmod k$ 且 $k>1$，若 $Y'-ab>k$，每个留下的整数都只能出现在目标 $Y$ 的一侧。

## 2. 小弧上的依赖如何去掉

先固定 $I,J,k,r$。写 $e(t)=\exp(2\pi it)$，取

$$
S(t)=\sum_{p\in\mathbb P,\ p\le3X}\log p\,e(pt),\qquad
T_a(t)=\sum_{\substack{b\in J\cap\mathbb P\\ ab\equiv r\bmod k}}
\log b\,e(abt).
$$

目标是 $ST_a$ 的第 $Y$ 个系数。取 $Q=L^C$，大弧为分母至多 $Q$ 的既约分数半径 $Q/X$ 的圆周邻域，余下记 $\mathfrak m$。由于 $a$ 为素数且大于 $k$，它指定 $b$ 的一个剩余类。**在展开平方之前**有

$$
\sum_{a\in I\cap\mathbb P}|T_a(t)|^2
\le\sum_{s\bmod k}\ \sum_{n\in[A,2A]\cap\mathbb Z}
\left|\sum_{\substack{b\in J\cap\mathbb P\\b\equiv s\bmod k}}
\log b\,e(nbt)\right|^2 .
$$

现在每个内和的系数与 $n$ 无关。[原平均度数篇第 2 节](REFLECTED-PRIME-DEGREES.md)的几何级数估计可逐类使用。具体说，先按两项的差 $h$ 分组，非对角项的绝对值之和每类至多为常数倍的

$$
L^2 F\sum_{1\le h\le 2F}\min(A,\|ht\|^{-1}).
$$

对 $t\in\mathfrak m$ 取 $Q<d\le\lceil X/Q\rceil$、$|t-u/d|\le d^{-2}$ 的既约逼近。每个长度 $\lfloor d/2\rfloor$ 的差值段内，$ht$ 在圆上至少相隔 $1/(2d)$。求和并加回对角，得

$$
\sum_{a\in I\cap\mathbb P}|T_a(t)|^2
\ll kAF^2L^3(1/A+1/F+1/d+d/(AF)).
$$

因 $AF\asymp X$，增大 $C$ 可节省任意固定对数幂。Bessel 不等式及 $\int|S|^2\ll XL^2$ 给出对任意预设 $T>0$，

$$
\sum_{X\le Y\le2X}\sum_{a\in I\cap\mathbb P}
\left|\int_{\mathfrak m} S(t)T_a(t)e(-Yt)\,dt\right|^2
\ll XAF^2L^{-T}.
\tag{2}
$$

## 3. 大弧保留每个指定素数的代价

令 $t=u/d+\beta$ 为大弧参数，且 $(u,d)=1$。按模 $[d,k]$ 的单位类拆开 $b$，再用 [Siegel–Walfisz 估计，Kumchev 讲义定理 2](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=10)和部分求和。连续积分分别为

$$
I_1(\beta)=\int_0^{3X}e(\beta x)\,dx,\qquad
I_a(\beta)=\int_J e(a\beta y)\,dy .
$$

$S$ 的主项系数为 $\mu(d)/\varphi(d)$，因此只需考虑平方自由的 $d$。写 $d=sm$，$s\mid k$，$(m,k)=1$。在 $T_a$ 的主项中，限制 $b\bmod k$ 给出 $1/\varphi(k)$。模 $s$ 的乘积固定为 $r$，模 $m$ 的乘积在单位中均匀，因为 $a>Q$ 为素数。与[双坐标篇式 (4)](RESIDUE-PAIR-DISTRIBUTION.md)一样，乘上 $e(-Yu/d)$ 并遍历既约分子，主项因子为

$$
\frac1{\varphi(k)}
\frac{\mu(s)c_s(r-Y)}{\varphi(s)}
\frac{\mu(m)^2 c_m(Y)}{\varphi(m)^2},\qquad
c_j(x)=\sum_{u\bmod j}^{*}e(ux/j).
\tag{3}
$$

积分中的相位总变差为 $O(Q)$，模数至多 $Qk$，都只损失固定对数幂。对任意预定的精度，可在确定 $C$ 后让两个素数和的余项分别为 $O(XL^{-T'})$ 和 $O(FL^{-T'})$。总大弧长度为 $O(Q^3/X)$。$I_1,I_a$ 依次为 $O(X/(1+X|\beta|)),O(F/(1+X|\beta|))$，延长积的积分至全实轴误差为 $O(F/Q)$，反演值为 $J$ 的长度，因为 $Y-ay$ 全落在 $(0,3X)$。

对 (3) 取绝对值，模 $s$ 部分至多为 1，模 $m$ 部分至多为 $(m,Y)/\varphi(m)^2$。按[双坐标篇第 4 节](RESIDUE-PAIR-DISTRIBUTION.md)的求和，绝对系数和对 $Y$ 平均为 $O(k)$，$sm>Q$ 的尾和平均为 $O(k\sqrt{k/Q})$。这些界均与 $a$ 无关。故积分延长及系数补全的误差平均为 $O(F(k/Q+k\sqrt{k/Q}))$。

补全后，每个 $\ell\mid k$ 都满足 $\ell\nmid Y(r-Y)$。把原局部因子 $1-1/(\ell-1)^2$ 换成 $(1+1/(\ell-1))/(\ell-1)$，后一个分母来自 $1/\varphi(k)$。比值为 $1/(\ell-2)$。所以完整主项是 $\rho_Y\delta(k)$ 乘 $J$ 的长度。

## 4. 先选精度，再统一全部参数

由 (2) 和 Cauchy 不等式，小弧系数绝对值在 $Y,a$ 上求和为 $O(XAF L^{-T/2})$。大弧误差也能给出任意固定对数节省。用 $Z_I\gg AL^{-B}$、$Z_J\gg FL^{-B}$、$\rho_Y\gg1$ 及 $\log a\ll L$ 归一化，$Z_J$ 与长度之差同样由上述素数定理吸收。由 Markov 不等式，先得到固定参数的 (1)。

如[原平均度数篇第 4 节](REFLECTED-PRIME-DEGREES.md)，用相邻点比为 $1+L^{-D_0}$ 的网格对两区间内缩及外扩。对 $I$ 的绝对误差和可只取外扩，对 $J$ 用两侧的非负和夹住。相对长度误差 $O(L^{B-D_0})$，先让 $D_0$ 足够大。对网格区间可将乘积下界放宽到 $Y/3$，上端余量减半。网格盒数与 $k,r$ 的取法都只有固定对数幂种，再增大 $T,C,T'$ 即可支付全部并集。结论不需要对 $Y'$ 另取并集，因为它仅通过 $r$ 出现。

这个引理用到对 $Y$ 和 $a$ 的平均。不能由此推出某个指定反例或某个事先指定乘数的逐点下界。
