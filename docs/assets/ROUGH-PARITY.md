# 筛后补数的重数、奇偶与两因子计数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[D04　五次方根筛与奇偶性](../five-research/D.md#d04)　·　[26　一般整除模型的碰撞](../INDEX.md#t26)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [筛后行数](FACTOR-COVER-COST.md) · [见证匹配](FACTOR-MATCHING.md) · [异常传播](EXCEPTION-PROPAGATION.md)

**用途。** 在每个偶数上，把素数分拆数写成筛后总数、单个素数幂整除次数、两个素数幂同时整除次数的线性组合。选在四次方根处，公式精确。把阈值向下放宽，公式只多算一类补数，其总量可得三次方误差界。这样可以检查一条平均估计究竟还缺多少精度。

**来源。** [官方的 `AlmostPrimeParityDetector`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/AlmostPrimeParityDetector.lean#L3-L5) 在指定下限以上，只保留素数和满足 $r^{10}\le q^9$ 的两素数乘积 $rq$，用总数减去 Liouville 和提取素数项。这里改为按最小素因子筛选，保留更多类型。证明沿用项目中 Erdős 876 的逐点检验方法，先逐行核对权重，再求和。下面的结论是纸面推导，未作 Lean 核验。

## 1. 一个四行表

取充分大的偶数 $M$，令 $1/5<\alpha\le1/4$，$z=M^\alpha$。照[覆盖篇](FACTOR-COVER-COST.md)取

$$
\mathcal R=\{p\in\mathbb P:p\le M/2,\ q=M-p\text{ 没有小于 }z\text{ 的素因子}\}.
$$

写 $S=|\mathcal R|$。以 $\Omega(q)$ 表示带重数的素因子个数，$C_j$ 表示 $\Omega(q)=j$ 的行数。由于 $z^5>M$，只有 $j=1,2,3,4$。所有无序素数分拆都保留下来，故分拆数 $G(M)=C_1$，相等的两个素数只算一次。

对每个 $q=M-p$ 定义

$$
t(q)=\sum_{\substack{\ell\in\mathbb P\\z\le\ell\le M^{1-\alpha}}}
\sum_{a=1}^4\mathbf 1_{\ell^a\mid q}.
$$

素数 $q\ge M/2>M^{1-\alpha}$ 给出 $t=0$。若 $q$ 是合数，每个素因子 $\ell$ 都满足 $\ell\le q/z<M^{1-\alpha}$，且 $\ell^a\mid q$ 时 $a\le4$，故 $t=\Omega(q)$。记

$$
D=\sum_{p\in\mathcal R}t(q),\quad
T=\sum_{p\in\mathcal R}\binom{t(q)}2,\quad
J=\sum_{p\in\mathcal R}(-1)^{\Omega(q)},\quad
O=\frac{S-J}2=C_1+C_3.
$$

这里 $D$ 是单项整除次数，$T$ 是两项同时整除的次数。两项分别为不同的素数幂 $d,e$ 时，用 $\operatorname{lcm}(d,e)\mid q$ 计数。即使两个幂的底数相同也要算这一对。例如 $\ell^2$ 这一行有 $\ell,\ell^2$ 两项，贡献 $t=2,T$ 中的一对。直接用 $de\mid q$ 会漏计。

定义两个组合

$$
A=2S+O-D,\qquad Z=3S-2D+T
=\sum_{p\in\mathcal R}\frac{(t(q)-2)(t(q)-3)}2.
$$

| $\Omega(q)$ | $t(q)$ | $(-1)^{\Omega(q)}$ | 对 $A$ 的贡献 | 对 $Z$ 的贡献 |
| --- | --- | --- | --- | --- |
| 1 | 0 | $-1$ | 3 | 3 |
| 2 | 2 | $+1$ | 0 | 0 |
| 3 | 3 | $-1$ | 0 | 0 |
| 4 | 4 | $+1$ | $-2$ | 1 |

逐行求和得到

$$
\boxed{\displaystyle A=3G(M)-2C_4,\qquad Z=3G(M)+C_4,\qquad
9G(M)=A+2Z.}
\tag{1}
$$

特别地，$3C_4=Z-A$。$G(M)=0$ 当且仅当 $A=-2Z$。只要 $A>0$ 或 $A$ 是奇数，就有分拆。一般有 $\max(0,A/3)\le G(M)\le Z/3$。

**端点。** 当 $\alpha=1/4$，四个素因子的乘积至少为 $M$，但 $q<M$。所以 $C_4=0$，得到不含 $J$ 的精确式

$$
\boxed{\displaystyle 3G(M)=3S-2D+T.}
\tag{2}
$$

这使用了筛后集合的整除次数。它们本身仍需估计。特别地，若 $q$ 为两个不同素数之积，这一对的最小公倍数就是整个 $q$，可能远大于 $\sqrt M$。不能把 $T$ 全部交给只在平方根以下有效的平均分布定理。若只求单侧下界，可以改用[平方根处的约数和](HALF-DIVISORS.md)。

## 2. 只知道部分统计量时，还能断言什么

只给 $S,D,J$，可算出 $O,A$。对来自非负整数行数的数据，可能的 $G$ 在抽象计数层面恰为

$$
\max(0,\lceil A/3\rceil)\le G\le
\min\left(O,\left\lfloor\frac{A+2(S-O)}3\right\rfloor\right),
\qquad G\equiv A\pmod2.
\tag{3}
$$

事实上，选定 $G$ 后必有

$$
C_1=G,\quad C_3=O-G,\quad C_4=(3G-A)/2,\quad C_2=S-O-C_4.
$$

它们为非负整数的条件正好是 (3)。反过来代回便恢复给定的 $S,D,J$。这个结论只针对允许四类的行数表，不保证每张表都来自真实偶数。

- $(C_1,C_2,C_3,C_4)=(0,3,2,0)$ 与 $(2,0,0,3)$ 都有 $S=5,D=12,J=1$，但分拆数分别为 0 和 2。
- $(0,6,0,3)$ 与 $(1,0,8,0)$ 都有 $S=9,D=24,\sum t^2=72$，故 $T=24,Z=3$，分拆数分别为 0 和 1。单看 $Z>0$，在四类都允许时仍不能断言有分拆。

若只统计不同素因子，重数出错的行至多为 $\sum_{\ell\ge z}M/\ell^2\ll M^{1-\alpha}$，因为每个 $q$ 只对应一行。每行权重有界，这个替换可用于容许相应误差的渐近式。判定是否恰好为零时应保留素数幂。

## 3. 四因子项的三次方上界

令 $\varepsilon=1/4-\alpha$，$0<\varepsilon<1/20$，$L=\log M$，$W(M)=\prod_{\ell\mid M,\ \ell\ {\rm prime}}(1-1/\ell)^{-1}$，$U_M=W(M)M/L^2$。则有绝对常数使

$$
\boxed{\displaystyle C_4\ll U_M(\varepsilon+1/L)^3.}
\tag{4}
$$

**证明。** 四个素因子都在 $[z,M^{1-3\alpha}]$ 中。选其中三个，记 $a=\ell_1\ell_2\ell_3$，允许重复，仍须满足 $a\le M^{1-\alpha}$。余下的素因子记为 $u$，于是 $p=M-au$。固定这三个因子，只需求 $u$ 的可能个数的上界。

取 $D_0=\lfloor M^{1/40}\rfloor$。对每个素数 $s\le D_0$，$a$ 可逆，$u\ge z>D_0$。除去至多 $D_0$ 行的 $p\le D_0$，其余 $u$ 必须避开 $0,Ma^{-1}\bmod s$ 两类，只在 $s\mid M$ 时合为一类。用[筛重合篇式 (1)–(2)](SIEVE-OVERLAP.md)，区间长度取 $O(M/a)$，得

$$
\#\{u\}\ll \frac{W(M)M}{a L^2}+D_0^6+D_0\ll \frac{U_M}{a}.
$$

最后一步用了 $D_0^6\le M^{3/20}$ 和 $M/a\ge M^\alpha>M^{1/5}$。现在才去掉 $a\le M^{1-\alpha}$ 的限制，向全部有序三元组求和。由 [Mertens 公式](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)，

$$
C_4\ll U_M\left(\sum_{z\le\ell\le M^{1-3\alpha},\ \ell\ {\rm prime}}\frac1\ell\right)^3,
\qquad
\sum_{z\le\ell\le M^{1-3\alpha},\ \ell\ {\rm prime}}\frac1\ell
=\log\frac{1-3\alpha}{\alpha}+O(1/L)
\ll\varepsilon+1/L.
$$

三重求和允许同一行重复出现，只会抬高上界。式 (4) 得证。

**相对误差。** 对固定 $\varepsilon>0$，在[覆盖篇第 3 节](FACTOR-COVER-COST.md)的线性筛中取 $\vartheta=1/2-\varepsilon$，则 $s_0=\vartheta/\alpha=2+\varepsilon/\alpha$。下筛函数 $f(s_0)=2e^\gamma\log(s_0-1)/s_0\gg\varepsilon$，且 $VP_M(z)\asymp U_M$ 的比较常数在该范围内一致。因此对 $M\ge M_0(\varepsilon)$，

$$
S\gg\varepsilon U_M,\qquad 0\le Z/S-3G(M)/S=C_4/S\ll\varepsilon^2 .
\tag{5}
$$

需先固定 $\varepsilon$，再让 $M$ 充分大。这里没有给出随 $M$ 任意缩小 $\varepsilon$ 时一致的下筛余项。

## 4. 用在反例传播时的检验

若 $M$ 是反例，则对每个上述固定阈值，$Z=C_4$。由 (4)–(5)，同时必须有 $Z/U_M\ll(\varepsilon+1/L)^3$ 和 $Z/S\ll\varepsilon^2$。若能沿一列趋于零的固定 $\varepsilon$，对所有充分大的偶数证明 $Z/S$ 有同一个正下界，就可选定其中一个足够小的 $\varepsilon$，推出 $G(M)\gg_\varepsilon U_M$。这个正下界仍待证明。

更精确地，记对应阈值的统计量为 $Z_\varepsilon$。由 $0\le Z_\varepsilon-3G(M)=C_4$ 和 (4)，对偶数取下极限得

$$
\liminf_{M\to\infty,\ 2\mid M}\frac{G(M)}{U_M}
=\frac13\lim_{\varepsilon\downarrow0}
\liminf_{M\to\infty,\ 2\mid M}\frac{Z_\varepsilon}{U_M}.
\tag{6}
$$

因为内层下极限与左边的三倍相差至多 $O(\varepsilon^3)$，外层极限存在。式 (6) 讨论正比例分拆，强于只要求至少一个分拆。即使相对误差很小，绝对误差仍可能超过 1。

**与匹配篇的分工。** [匹配余量](FACTOR-MATCHING.md)估算无法获得旧见证的行数。这里的 $Z$ 逐行消掉二因子与三因子补数，四因子项的大小可以单独控制。两条路线都还要在指定的偶数上排除零分拆。这里的两项同时整除计数也与黎曼零点对关联分属不同问题。
