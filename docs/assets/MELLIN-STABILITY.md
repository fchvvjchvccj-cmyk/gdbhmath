# 负对数导数多出一个整函数时，怎样从竖线均方控制三角和

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-m)　·　[18　同零点改权与反推](../INDEX.md#t18)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [同零点构造](SAME-ZEROS.md) · [素数权平滑](PRIME-SMOOTHING.md) · [达到门槛的短块例子](SHORT-PRIME-BLOCKS.md)

**问题。** 若两个函数拥有相同的零点与极点及重数，它们的负对数导数之差 $D$ 可以是非零整函数。上一轮说明了省略它的风险。这里给出能把它的贡献限制到目标量级的两种竖线估计。两条都不要求黎曼猜想（RH）。以下为纸面推导，待独立复核。

## 1. 两条足够条件

记 $L_X=\log(2X)$，$z=\Lambda-1$，$T_f(N)=\sum_{a,b\ge1,\ a+b\le N}f(a)f(b)$。设实列 $e$ 满足 $|e(n)|\le C(1+\Lambda(n))$。设

$$
D(s)=\sum_{n\ge1}e(n)n^{-s}\quad(\Re s>1)
$$

可全纯延拓到闭带 $0\le\Re s\le2$ 的一个开邻域，且在该闭带内 $|D(s)|\ll\exp(A|\Im s|)$，其中 $A\ge0$ 固定。令 $P(x)=\sum_{n\le x}e(n)$，定义

$$
\begin{aligned}
Q(X)&=\int_1^X |P(x)|^2\,\frac{dx}{x},\\
J(\sigma)&=\frac1{2\pi}\int_{\mathbb R}
\left|\frac{D(\sigma+it)}{\sigma+it}\right|^2dt,\quad 0<\sigma\le1,\\
K(T)&=\frac1{2\pi}\int_{-T}^T
\left|\frac{D(it)-D(0)}{it}\right|^2dt .
\end{aligned}
$$

在 $t=0$ 取极限。对充分大的参数，有

$$
\boxed{\displaystyle
K(T)\ll L_T^4
\quad\Longrightarrow\quad
Q(X)\ll L_X^4
\quad\Longleftrightarrow\quad
J(\sigma)\ll\sigma^{-4}\quad(\sigma\downarrow0).}
\tag{1}
$$

任一条件都给出

$$
\boxed{\displaystyle
\max_{N\le X}|T_{z\pm e}(N)-T_z(N)|\ll X L_X^2 .}
\tag{2}
$$

同一推导允许将各式的上界全换成小 $o$。[两组分离例子](LOG-FREQUENCY-GAP.md)说明 (2) 不能反推 $Q$ 的界，$Q$ 的界也不能反推 $K$ 的界。这里 $K$ 取在虚轴，ζ 的临界线则是 $\Re s=1/2$。若 $Z=\zeta\exp E$，$D=-E'$，则 $D$ 正是 $-Z'/Z$ 相对 $-\zeta'/\zeta$ 的增加量。

**从 $Q$ 到三角和。** 各整数格上 $P(x)$ 恒定，故

$$
Q(X+1)=\sum_{n=1}^X |P(n)|^2\log(1+1/n)
\ge\frac1{X+1}\sum_{n=1}^X|P(n)|^2 .
$$

代入[素数权平滑式 (2)](PRIME-SMOOTHING.md)即得 (2)。

## 2. 为什么可以把梅林变换移到左边

下文采用 $\widehat f(t)=\int_{\mathbb R} f(u)e^{-itu}\,du$，相应的 [Parseval 等式](https://dlmf.nist.gov/1.14#i) 带因子 $1/(2\pi)$。先取 $c=2$。对任意常数 $b$ 有

$$
\int_0^\infty (P(e^u)-b)e^{-(c+it)u}\,du=\frac{D(c+it)-b}{c+it}.
$$

绝对收敛允许逐项积分。设 $R_b(u)=(P(e^u)-b)\mathbf1_{u\ge0}$，$F_b(s)=(D(s)-b)/s$。对 $W>0$ 取高斯核

$$
\phi_W(v)=\frac{W}{2\sqrt\pi}\exp(-W^2 v^2/4),\qquad
\int_{\mathbb R}\phi_W(v)e^{-sv}dv=\exp(s^2/W^2).
$$

后一式可先对实数 $s$ 配方，再作整延拓。对 $0<\sigma\le1$，或 $\sigma=0$ 且 $b=D(0)$，有

$$
e^{-\sigma v}(R_b*\phi_W)(v)
=\frac1{2\pi}\int_{\mathbb R} F_b(\sigma+it)
\exp((\sigma+it)^2/W^2)e^{itv}\,dt .
\tag{3}
$$

事实上，先在 $c=2$ 由傅里叶反演得到公式。乘回 $e^{cv}$ 后对 $F_b(s)\exp(s^2/W^2+sv)$ 移线。固定 $W,v$ 时，高斯衰减压过闭带内的 $\exp(A|t|)$，矩形水平边消失。移到 0 时，$b=D(0)$ 消去原点可能的极点。整个过程不用假设 $D$ 的原始级数在虚轴收敛。

**竖线均方。** 取 $b=0$、$\sigma>0$。若 $F_0(\sigma+it)$ 平方可积，令 $W\to\infty$，(3) 右边在平方均值意义下趋于它的逆变换，左边在 $R_0$ 的每个连续点趋于 $e^{-\sigma v}R_0(v)$。这里 $R_0(v)=O(e^v)$，远处的尾部受高斯衰减控制。取几乎处处收敛的子列，得到两个极限一致。反向若 $e^{-\sigma v}R_0(v)$ 平方可积，则 (3) 左端是该函数与 $e^{-\sigma v}\phi_W(v)$ 的卷积。对两端取傅里叶变换，消去处处非零的高斯乘子，就得到 $F_0(\sigma+it)$ 是其未平滑的傅里叶变换。于是允许两端同时为无穷地写

$$
\boxed{\displaystyle
J(\sigma)=\int_1^\infty |P(x)|^2\,x^{-2\sigma}\frac{dx}{x}.}
\tag{4}
$$

若 $J(\sigma)\ll\sigma^{-4}$，取 $\sigma=1/\log X$，有 $Q(X)\le e^2J(\sigma)$。反向若 $Q(X)\ll L_X^4$，由非负积分交换次序，

$$
J(\sigma)=2\sigma\int_0^\infty e^{-2\sigma u}Q(e^u)\,du\ll \sigma^{-4}.
$$

小 $o$ 版先截掉固定初段，尾部常数可任意小。由此得到 (1) 的等价部分。

## 3. 虚轴只需看到多高

对整数 $X\ge3$，有

$$
\boxed{Q(X)\ll K(X^2)+L_X.}
\tag{5}
$$

在 (3) 取 $\sigma=0$，$b=D(0)$ 和 $W=X/\sqrt{A+1}$。由 Parseval，

$$
\|R_b*\phi_W\|_2^2
=\frac1{2\pi}\int_{\mathbb R}
\left|\frac{D(it)-D(0)}{it}\right|^2 e^{-2t^2/W^2}\,dt
\le K(X^2)+O(1).
$$

事实上，$|t|>X^2$ 时 $t^2/W^2\ge(A+1)|t|$，所以尾积分有统一界。

**平滑跨过整数格的代价。** 当 $0\le v\le\log X$、$|\tau|\le1$ 时，$R_b(v)-R_b(v-\tau)$ 只涉及 $\log n$ 落在两端之间的跳点，另计 0 处的常数修正。跳点数至多 $C(1+X|\tau|)$，每个跳点只影响长 $|\tau|$ 的 $v$ 区间。由柯西不等式，

$$
\int_0^{\log X}|R_b(v)-R_b(v-\tau)|^2\,dv
\ll (1+X|\tau|)|\tau|\left(|b|^2+\sum_{n\le3X}|e(n)|^2\right).
$$

对 $\tau$ 用概率密度 $\phi_W$ 平均，右端是 $O(L_X)$，因为 $\sum_{n\le3X}(1+\Lambda(n))^2\ll XL_X$，且 $\int (1+X|\tau|)|\tau|\phi_W(\tau)d\tau\ll_A X^{-1}$。在 $|\tau|>1$ 用 $|R_b(v-\tau)|\ll X e^{|\tau|}$，高斯尾部只贡献 $O(1)$。由均值平方不超过平方均值，得到

$$
\int_0^{\log X}|R_b(v)-(R_b*\phi_W)(v)|^2\,dv\ll L_X .
$$

补回常数 $b$ 也只增加 $O(L_X)$，即证 (5)。这里 $X^2$ 只是方便的截断高度，没有断言其最优性。

## 4. 可直接代入的上界与适用范围

例如 $|D(it)|\ll (1+|t|)^{1/2}\log^{3/2}(2+|t|)$ 就给出 $K(T)\ll L_T^4$，因为平方除以 $t^2$ 后尾部至多为 $O(\log^3 t/t)$。若 $|D(it)|\ll(1+|t|)^{1/2-\delta}$，$\delta>0$，则 $K$ 有界，由 (5) 和[平滑界](PRIME-SMOOTHING.md)可得变化量 $O(XL_X)$。

[短块构造](SHORT-PRIME-BLOCKS.md)给出相反方向的测试。对任意趋于无穷的非减函数 $g\ge1$，可令 $Q(X)$、$K(X)$ 和 $J(1/\log X)$ **同时** 为 $O(L_X^4 g(X))$，而 (2) 失败。因而在这组假设下，四次对数的累计均方预算不能任意放宽。这个反例没有证明上述逐点的 $3/2$ 指数最优，也不说明实际 ζ 满足或违反任何对关联上界。
