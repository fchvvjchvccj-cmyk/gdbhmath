# 中心三角和的单侧判据和趋近于零的短区间平均

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [反射窗](REFLECTED-WINDOWS.md) · [同一区间内的正负大值](TRIANGLE-OSCILLATION.md)

**可以取走两条推论。** 对真实的冯·曼戈尔特权减 1，三角和再累加一次，只要求这个累加量有单侧上界 $O_\varepsilon(X^{2+\varepsilon})$，就能反推黎曼猜想（RH）。另一方面，无须 RH，也能在无穷多段相对长度趋零的区间里，让三角和的有符号平均为 $o(X)$。第二条只涉及一列精选的终点。

这里沿用[反推界第 1 节](REVERSE-WINDOW-ENERGY.md)的生成函数。原推导在圆周上取模，本篇只在正实半径上使用平方的非负性。下文为纸面推导，尚待独立复核，未作 Lean 核验。

## 1. 多累加一次得到前缀的自卷积

对正整数令 $z(n)=\Lambda(n)-1$，在非正整数处补零，保留高次素数幂。写

$$
P(t)=\sum_{1\le n\le t}z(n),\quad
T(N)=\sum_{\substack{a,b\ge1\\a+b\le N}}z(a)z(b),\quad
S(X)=\sum_{N=1}^{X}T(N).
$$

除另有说明，终点均为整数。对 $t>0$ 记 $F(t)=\sum_{n\ge1}z(n)e^{-nt}$。逐项相乘给出

$$
\boxed{S(X)=\sum_{j=0}^{X}P(j)P(X-j),\qquad
\sum_{X\ge1} S(X)e^{-Xt}=\frac{F(t)^2}{(1-e^{-t})^2}\ge0.}
\tag{1}
$$

第一个等式两侧 $z(a)z(b)$ 的系数均为 $\max(0,X-a-b+1)$。第二个等式用到 $F(t)$ 为实数。它不要求每一个 $S(X)$ 为正。

## 2. 只限制正向偏大的值就能反推 RH

下列三个命题等价。

1. RH 成立。
2. 对所有 $X\ge1$ 有 $|S(X)|\ll X^2$。
3. 对每个 $\varepsilon>0$，存在 $C_\varepsilon$ 使所有 $X\ge1$ 都有 $S(X)\le C_\varepsilon X^{2+\varepsilon}$。这一行不限制很大的负值。

**正向。** 由 RH 下的 [Cramér 均方界，见 Goldston–Suriajaya 式 (16)](https://arxiv.org/pdf/2110.14250#page=3) 得 $\sum_{j\le X}|P(j)|^2\ll X^2$。连续积分转为离散和时，在每个 $[j,j+1)$ 上只多出至多 1 的取整误差。对 (1) 用柯西不等式即得第二行，第二行显然推出第三行。

**反向。** 由第三行和 (1)，对 $0<t\le1$ 有

$$
0\le F(t)^2\le C_\varepsilon(1-e^{-t})^2
\sum_{X\ge1}X^{2+\varepsilon}e^{-Xt}\ll_\varepsilon t^{-1-\varepsilon}.
\tag{2}
$$

最后一步可将 $Xt$ 按单位区间分组。因而下式左侧在 $\Re s>1/2$ 全纯。在 $\Re s>1$ 先逐项积分，再用 Euler 乘积的对数导数，得到

$$
\int_0^\infty F(t)t^{s-1}\,dt
=\Gamma(s)\left(-\frac{\zeta'(s)}{\zeta(s)}-\zeta(s)\right).
\tag{3}
$$

无穷远处指数衰减。靠近零点 $t=0$ 的积分在每个紧子集上选足够小的 $\varepsilon$ 使用 (2)。右侧在 $s=1$ 的两个主部相消。在任意 $\Re\rho>1/2$ 的 $\zeta$ 零点处，对数导数有非零留数，$\Gamma(\rho)$ 有限且非零，无法与左侧全纯性相容。故该半平面无零点。由[黎曼函数方程和解析延拓，Strömbergsson 定理 9.1](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf)及零点对称性即得 RH。

这只给出一个等价条件。特别地，若无条件证出 $T(N)\le C N\log^2(2N)$，对 $N$ 求和便推出 RH。在已经假定 RH 的题目中，这条反推不能提供所缺的对数节省。

## 3. 不假定 RH 时，实半径上有任意小的归一化平方

**引理。** 无条件有

$$
\liminf_{t\downarrow0} \sqrt t\,|F(t)|=0,
\qquad
\liminf_{t\downarrow0}t^3\sum_{X\ge1}S(X)e^{-Xt}=0.
\tag{4}
$$

第二式由第一式和 (1) 直接得到。证明第一式时，假设相反，则在某个 $(0,t_0]$ 上有 $|F(t)|\ge c t^{-1/2}$，其中 $0<t_0<1$。由连续性，$F$ 在该区间固定符号。乘以适当的 $\pm1$ 得正函数 $f$。

考虑 $J(s)=\int_0^{t_0}f(t)t^{s-1}\,dt$ 的实收敛横坐标 $\sigma_c$。由下界及 $F(t)=O(t^{-1}\log(2/t))$ 得 $1/2\le\sigma_c\le1$。但 (3) 在 $\Re s>1$ 的等式给出 $J$ 沿整个正实轴的解析延拓。确实，删去 $[t_0,\infty)$ 上的积分只减掉一个整函数。正实轴上 $s=1$ 的主部相消，$s>1$ 时 $\zeta(s)>0$，而 $0<s<1$ 时

$$
(1-2^{1-s})\zeta(s)=\sum_{n\ge1}(-1)^{n-1}n^{-s}>0
$$

由交错级数两两配对可见，所以这段也无实零点。

为说明矛盾，取延拓在 $\sigma_c$ 附近的全纯圆盘，选 $\sigma_0>\sigma_c$ 充分接近圆心，使 $J$ 在 $\sigma_0$ 的 Taylor 级数能到达某个 $\sigma_0-h<\sigma_c$，$h>0$。因 $f\ge0$ 且 $t_0<1$，单调收敛给出

$$
\sum_{k\ge0}\frac{(-h)^k}{k!}J^{(k)}(\sigma_0)
=\int_0^{t_0} f(t)t^{\sigma_0-1}
\sum_{k\ge0}\frac{(h\log(1/t))^k}{k!}\,dt
=J(\sigma_0-h)<\infty .
$$

这与收敛横坐标矛盾。整个论证没有将 (3) 左侧的原始积分无条件延伸到复半平面 $\Re s>1/2$。

## 4. 从实半径回到同一段连续整数

设整数窗长 $1\le h_X\le X$，最终满足 $h_{X+1}-h_X\in\{0,1\}$。记

$$
W_X=h_X(X-h_X/2),\qquad
B_X=\frac{S(X)-S(X-h_X)}{W_X}.
$$

若 $|T(X)|+|T(X-h_X)|=o(Xh_X)$，则

$$
\boxed{\liminf_{X\to\infty}|B_X|=0.}
\tag{5}
$$

**证明。** 若最终 $B_X\ge c>0$，从任意大整数 $X$ 起反复走到 $X-h_X$，直到落入固定有限区间。由 $W_X=(X^2-(X-h_X)^2)/2$，各步下界相加得到 $S(X)\ge cX^2/2-O(1)$。代入 (4) 第二式矛盾，因为 $t^3\sum X^2 e^{-Xt}\to2$。若最终 $B_X\le-c$，同理得 $S(X)\le-cX^2/2+O(1)$，与 (1) 的非负性矛盾。

最后排除在两种符号之间直接跳过零附近的可能。设 $D_X=S(X)-S(X-h_X)$。右端前进一格，左端至多前进一格，所以 $|D_{X+1}-D_X|\le |T(X+1)|+|T(X+1-h_{X+1})|$，为 $o(W_X)$。又 $W_{X+1}/W_X\to1$，因为窗长有界时最终为常数，无界时相邻比趋于 1。若最终 $|B_X|\ge c$，相邻两项便不能再异号。结合前两种矛盾即证。

**可用的窗长。** 由[经典素数定理余项，Strömbergsson 定理 13.8](https://www2.math.uu.se/~ast10761/analtalt08/www_notes.pdf) 得 $\max_{t\le X}|P(t)|\ll X e^{-c_0\sqrt{\log X}}$，其中 $c_0>0$ 可缩小。又 $\sum_{a\le X}|z(a)|\ll X$，故

$$
\max_{N\le X}|T(N)|
\le\sum_{a\le X}|z(a)|\max_{t\le X}|P(t)|
\ll X^2e^{-c_0\sqrt{\log X}}.
\tag{6}
$$

取 $h_X=\lfloor X e^{-\kappa\sqrt{\log X}}\rfloor$，其中 $0<\kappa<c_0$，即满足 (5) 的条件。取整前的函数最终导数介于 0 和 1。故沿同一列 $X\to\infty$ 有 $\sum_{X-h_X<n\le X}T(n)=o(Xh_X)$。这一步只让**全体余数类的平均**很小。[余数类分解](RESIDUE-SAWTOOTH.md)保留了各类相对于全体平均的偏差。
