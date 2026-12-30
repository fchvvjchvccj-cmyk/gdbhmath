# 多个素数条件有多少重合，怎样保留每个素数处的碰撞

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [35　覆盖、检查点与通用引理](../INDEX.md#t35)

[数学资产库](../MATH-ASSETS.md) · [反射染色](../worklog/2026-12-13-reflection-entropy.md) · [局部根数与偏移表](SHIFT-TABLES.md)

**用途。** 当误差只来自两个条件同时成立的地方，可以单独给重合部分估价。以下用 Selberg 上界筛的平方权推导一个有限不等式。关键是给截断分母构造下界时，把模每个素数还剩几个不同条件分别保留下来。全篇对数为自然对数。

## 1. 有限筛不等式

取含 $X$ 个整数的任意区间 $I$ 和整数 $D\ge2$。对每个 $p\le D$ 指定 $\nu_p$ 个禁止剩余类，其中 $1\le\nu_p<p$。令 $\mathcal D$ 为不超过 $D$ 的正平方自由整数集合，在其中定义

$$
f(d)=\prod_{p\mid d}\frac{\nu_p}{p},\quad
g(d)=\prod_{p\mid d}\frac{\nu_p}{p-\nu_p},\quad
G(D)=\sum_{d\in\mathcal D}g(d).
$$

公式也用来定义超过 $D$ 但素因子均不超过 $D$ 的平方自由数上的 $f,g$。空积取 1。则

$$
\boxed{\#\{x\in I:\text{避开所有禁类}\}\le X/G(D)+D^6.} \tag{1}
$$

**平方权。** 写 $d\mid_* x$ 表示 $x$ 对每个 $p\mid d$ 都落入该素数的禁类。取实数 $\lambda_d$，$\lambda_1=1$。通过筛选的点上 $(\sum_{d\mid_* x,\ d\in\mathcal D}\lambda_d)^2=1$，其余点上非负。展开求和，利用中国剩余定理，每对 $d,e$ 的计数为 $Xf([d,e])$ 加绝对值不超过 $\prod_{p\mid[d,e]}\nu_p\le D^2$ 的误差，其中 $[d,e]$ 为最小公倍数。

因 $1/f((d,e))=\sum_{r\mid(d,e)}1/g(r)$，这里 $(d,e)$ 为最大公因数，主项系数可对角化为

$$
\sum_{d,e}\lambda_d\lambda_e f([d,e])
=\sum_{r\in\mathcal D}\frac{Y_r^2}{g(r)},\qquad
Y_r=\sum_{d\in\mathcal D:\ r\mid d}f(d)\lambda_d.
$$

取 $Y_r=\mu(r)g(r)/G(D)$，其中 $\mu(r)=(-1)^{\#\{p:p\mid r\}}$。由容斥反演

$$
f(d)\lambda_d=\sum_{r\in\mathcal D:\ d\mid r}\mu(r/d)Y_r .
$$

于是 $\lambda_1=1$，主项系数恰为 $1/G(D)$，且 $|\lambda_d|\le1/f(d)\le D$。至多 $D^2$ 个误差项各至多 $D^4$，得到 (1)。这组权在主项上取到最小值，因为 $1=\sum_r\mu(r)Y_r$，用 Cauchy 不等式即可。

## 2. 把不同禁类数变成多个调和和

设 $1\le\nu_p\le k$，取任意正整数 $m_1,\ldots,m_k$，只要求 $\prod_jm_j\le D$。设 $H_m=\sum_{a=1}^m1/a$。有

$$
\boxed{\displaystyle
G(D)\ge
\prod_{j=1}^k H_{m_j}\;\prod_{p\le D}(1-1/p)^{k-\nu_p}.} \tag{2}
$$

**证明。** 考虑 $k$ 个整数 $a_j\le m_j$，第 $j$ 个只允许使用满足 $\nu_p\ge j$ 的素因子，按 $1/(a_1\cdots a_k)$ 加权。按乘积的不同素因子之积 $d$ 分组，必有 $d\in\mathcal D$。对固定 $d$，放宽大小限制后，每个 $p\mid d$ 至少要出现一次，可分配给前 $\nu_p$ 个整数。局部权重和为

$$
(1-1/p)^{-\nu_p}-1\le (1-\nu_p/p)^{-1}-1=g(p).
$$

不等式由 $(1-t)^a\ge1-at$ 得到。所以整个加权和至多 $G(D)$。

反过来，对第 $j$ 个整数，将任一 $a\le m_j$ 唯一分成允许部分和禁用素因子部分。把后者的范围放宽到任意幂次，得到

$$
H_{m_j}\le
\left(\sum_{\substack{a\le m_j\\p\mid a\Rightarrow\nu_p\ge j}}\frac1a\right)
\prod_{\substack{p\le D\\\nu_p<j}}(1-1/p)^{-1}.
$$

对所有 $j$ 相乘即得 (2)。这个论证只需各素数的禁类**个数**，它们不必来自同一个多项式。若某个素数完全没有禁类，可以把该素数从筛权中删掉，同时在 (2) 右端保留它对应的 $\nu_p=0$ 因子。

## 3. 同时要求多个一次式为素数

令 $a_1,\ldots,a_k$ 为互异整数，要求 $|x-a_j|$ 全部为素数，记合格数为 $T(I)$。取 $\nu_p$ 为这 $k$ 个偏移在模 $p$ 下的不同剩余类数。若某个 $p\le D$ 满足 $\nu_p=p$，所有合格点都须满足某个 $|x-a_j|=p$，故至多 $2k$ 个。否则合格点中没有避开全部禁类的，必有某一项恰等于某个 $p\le D$，合计至多 $2kD$ 个例外。

取 $D=\lfloor X^{1/8}\rfloor$ 和 $m_j=\lfloor D^{1/k}\rfloor$。由 (1)、(2) 及 $H_m\ge\log(m+1)$，固定 $k$，对充分大的 $X$ 有

$$
T(I)\ll_k\frac{X}{(\log X)^k}
\prod_{p\le D}(1-1/p)^{-(k-\nu_p)} . \tag{3}
$$

这里 $D^6+2kD=O_k(X^{3/4})$ 已被吸收。只有整除某个非零差 $a_j-a_l$ 的素数才可能增加乘积。

**应用一，任意重选的公共偏移表。** 固定互异整数 $h_1,\ldots,h_k$，要求对每个 $b\in I$ 都能从同一张表 $S$ 选一个 $s$，使所有 $|b-s-h_j|$ 同时为素数。对给定 $s$ 使用 (3)，所有差值与 $s$ 无关，所以每个 $s$ 至多处理 $O_h(X/(\log X)^k)$ 个目标。由并集上界

$$
|S|\gg_h(\log X)^k.
$$

若存在完全占满的模数 $p$，甚至有 $|S|\ge X/(2k)$。这与[逐项分配素数](SHIFT-TABLES.md)互补。这里限制了一次式的形状，却允许一项偏移承担多个同步素性要求。

## 4. 两个偏移之差也随区间增大

**应用二，反射重合。** 取 $I=[1,N]$，$a_1=0,a_2=N$，$N$ 为充分大的偶数。此时 $\nu_p=1$ 当且仅当 $p\mid N$，其余素数处为 2。故

$$
\#\{x:x,N-x\text{ 均为正素数}\}
\ll \frac{N}{\log^2 N}\prod_{p\mid N}(1-1/p)^{-1}
\ll \frac{N\log\log N}{\log^2 N}.
$$

最后一步可初等核对。取 $y=\log N$。大于 $y$ 的不同素因子至多 $\log N/\log y$ 个，每个对乘积的对数贡献至多 $1/(y-1)$，故这部分有界。对 $p\le y$ 令 $\delta=1/\log y$。两种乘积之比满足

$$
\log\prod_{p\le y}\frac{1-p^{-1-\delta}}{1-p^{-1}}
\le\delta\sum_{p\le y}\frac{\log p}{p-1}=O(1).
$$

这里用到 $\sum_{p\le y}\log p/(p-1)=O(\log y)$，直接由 $\lfloor\lfloor y\rfloor/p\rfloor\ge\lfloor y\rfloor/(2p)$ 和 $\log(\lfloor y\rfloor!)$ 即得。另一份乘积 $\prod_{p\le y}(1-p^{-1-\delta})^{-1}$ 至多为 $\sum_{a\ge1}a^{-1-\delta}\le1+1/\delta$。合并即得所需估计。

为与[端点抽样](ONE-ENDPOINT.md)中 $W=\sum_{p\le N}(\log p)^2$ 比较，再证 $W\gg N\log N$。取 $m=\lfloor N/2\rfloor$，$\binom{2m}m\ge4^m/(2m+1)$。每个素数幂 $p^l\le2m$ 在阶乘指数之差中至多贡献一次，故每个素数对该二项式的对数至多贡献 $\log(2m)$。于是 $\pi(N)\gg N/\log N$。删去至多 $\sqrt N$ 个小素数，余者每项的对数至少为 $(\log N)/2$，结论成立。

这些估计只给重合数上界，没有假设或推出任何偶数必有素数表示。
