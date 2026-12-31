# 真实反射列只需固定个数的非零相位就能检验固定余量

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-17 · [数学资产库](../MATH-ASSETS.md) · [上轮的大值集](REFLECTION-PHASE-MEASURE.md) · [非负折线](POSITIVE-PHASE-WEIGHTS.md) · [算术增长估计](TWISTED-SMALL-DIVISORS.md) · [积分门槛](PHASE-ENERGY-THRESHOLD.md)

**改进。** 对两种实际对数标签，原判据里的 $m=O_B(\log\log M)$ 可以换成只依赖固定参数的整数。若局部分拆不足，阈值 $19/20$、大值集总长度 $1/40$ 都能保留，多个区间中同频同号的比例也变为固定正数。这里只给出存在性与选取规则，未算出可实际使用的最小整数。纸面推导，待独立复核。

## 1. 相位单位与逐点界

取充分大的偶数 $M$，$L=\log M$，$D=\lfloor M^{1/3}\rfloor$，$R=\lfloor(M-1)/(D+1)\rfloor$。$I\subset[1,M)$，$|I|\ge M/(2L^B)$，$S_I=\mathfrak S(M)|I|$。$s(r)$ 取 $r$ 或剥去固定素集 $S$ 全部幂后的部分，也允许[带相位小约数篇](TWISTED-SMALL-DIVISORS.md)的两种有界菜单。记 $e(x)=\exp(2\pi i x)$，

$$
F_r(I)=\log r\sum_{\substack{d>D\\rd\in I}}\mu(d)\Lambda(M-rd),\qquad
C_I(y)=\sum_{2\le r\le R}F_r(I)\cos\left(2\pi y\left(\frac{\log s(r)}{\log R}-\frac12\right)\right).
$$

$G_w(I)$ 是 $p+p'=M,\ p\in I$ 的有序真素数对的 $\log p\log p'$ 加权数。由[算术增长式 (1)](TWISTED-SMALL-DIVISORS.md)以及[原主项式 (1)、(3)](../research-quantum/CROSS-PAIR-DIVISOR-MAIN.md)，有

$$
C_I(0)=G_w(I)-S_I+o(S_I),\qquad
|C_I(y)|\le C_* S_I(1+|y|)^3\quad (y\in\mathbb R).
\tag{1}
$$

事实上 $C_I(y)$ 是 $e(-y/2)Z_S(2\pi i y L/\log R)$ 与把 $y$ 换成 $-y$ 后的平均，故是偶整函数，在每个固定复圆盘上除以 $S_I$ 后一致有界。所有常数允许依赖 $B$ 和菜单限制。第一式的误差对这些选择一致。

## 2. 将非负权做成快速衰减的无限列

取 $a=1/10$，$b=(1-a)/2$，$h=1/10000$。用[非负权篇第 3、4 节](POSITIVE-PHASE-WEIGHTS.md)的周期折线及扩宽修正得到实偶函数 $g$，常数项为 1，傅里叶系数非负，在 $[b-h,1-b+h]$ 为零。用[参数核算](REFLECTION-PHASE-MEASURE.md)可取

$$
g(0)-1\le W_*=\frac{41}{39}+\frac1{1000},\qquad
1-\frac{19}{20}W_*>\frac1{5000}.
$$

在圆上选支撑于 $(-h/3,h/3)$ 的实非负光滑概率密度 $\psi$，例如适当缩放平移后归一化的标准光滑凸起函数。令 $\check\psi(u)=\psi(-u)$。卷积 $g*\psi*\check\psi$ 在 $[b,1-b]$ 上仍为零，展开为

$$
1+\sum_{k\ge1} w_k\cos(2\pi k u),\qquad
w_k=2\widehat g(k)|\widehat\psi(k)|^2\ge0,\qquad
\sum_{k\ge1}w_k\le W_*.
$$

分部积分给每个固定 $j$ 都有 $\sum k^j w_k<\infty$。这些权与 $M$、$I$ 无关。对任意 $\theta\in[1/20,1/10]$，在 $u=1/2+\theta(\log s(r)/\log R-1/2)$ 代入上式，乘 $F_r(I)$ 并求和，得精确恒等式

$$
C_I(0)+\sum_{k\ge1}(-1)^k w_k C_I(k\theta)=0.
\tag{2}
$$

## 3. 为什么可以固定截断

固定 $m$ 足够大使 $C_*\sum_{k>m}w_k(1+k)^3<1/25000$。由 (1)，式 (2) 中尾项一致小于 $S_I/25000$。再取 $M$ 足够大使零频主项误差也小于 $S_I/25000$。若所有 $k\le m$ 且 $w_k>0$ 都有 $(-1)^k C_I(k\theta)\le(19/20)S_I$，那么

$$
G_w(I)/S_I\ge1-(19/20)W_*-2/25000>1/10000 .
$$

于是

$$
\boxed{
G_w(I)\le S_I/10000
\ \Longrightarrow\
\forall\theta\in[1/20,1/10]\ \exists\, k\le m,\quad
w_k>0,\quad (-1)^k C_I(k\theta)>\tfrac{19}{20}S_I .}
\tag{3}
$$

上轮直接以 $\sum_r|F_r|$ 乘截断残差，使最高编号随 $M$ 增长。这里先在真实反射和上合并，再用 (1) 求尾。任意标签和任意实列不享有这个交换后的统一界。

- 取 $\mathcal Y=[1/20,m/10]$。令 $H_I$ 是其中 $|C_I(y)|>(19/20)S_I$ 的点。对 (3) 覆盖的 $\theta$ 取长度，换元 $y=k\theta$，用 $\sum_{10y\le k\le20y,\ k\ge1}1/k\le2$ 可得 $|H_I|\ge1/40$。此时 $\mathcal Y$ 长度固定，大值占比至少 $1/(4m)$。
- 给 $J$ 个低于分拆门槛的区间，只需固定一个 $\theta$。按 (3) 分桶，某一个 $k$ 同时见到至少 $J/m$ 个区间、同一个方向的大值。若允许改变 $k$，按[原篇第 4 节](REFLECTION-PHASE-MEASURE.md)积分，更有长度至少 $1/80$ 的频率集合，其中每点至少有 $J/(16m)$ 个区间同方向命中。两处比例都与 $M$ 无关。

## 4. 两个独立用法

**单个足够小的频率。** 在 $|y|\le1$ 上以 $C_{**}$ 统一控制 $|C_I(y)|/S_I$，这里取复圆盘。偶性与柯西估计给

$$
|C_I(y)-C_I(0)|/S_I\le C_{**}\frac{|y|^2}{1-|y|^2}\qquad (|y|<1).
$$

故存在固定 $y_0>0$，使所有分拆不足的区间都在 $0<y\le y_0$ 上满足 $-C_I(y)>(19/20)S_I$。这一点直接保留方向，但 $y_0$ 未必达到 $1/20$，故仍需第 3 节。

**预定任意固定频带。** 对 $0<u<v$，取 $q$ 个不同实点 $y_j\in[u,v]$。设 $P_{q-1}$ 对 $C_I$ 作拉格朗日插值。在半径 $3v$ 的圆上取上界 $C_{3v}S_I$。将 $C_I(z)\prod_j(-y_j)/(z\prod_j(z-y_j))$ 沿圆周积分取留数，得

$$
|C_I(0)-P_{q-1}(0)|\le C_{3v}S_I\,2^{-q}.
$$

因此只要固定误差比例，也可在任意给定的归一化频带用固定个数的点恢复总和。读数误差另乘插值系数绝对和，节点太近会严重放大误差。

**剩余问题。** 对数上的实际角频率为 $2\pi y/\log R$，对任何固定 $y$ 仍趋于零。上面没有给出任何一个方向的排除性上界。这里提出的预测条件与黎曼零点的对关联函数分别作用于不同数据。若允许非等距采样并想精细控制噪声，可对照[缺失低频时的采样](REFLECTION-GAP-SAMPLING.md)。该篇使用指数 $e^{itx}$，比较前须先换相位单位。
