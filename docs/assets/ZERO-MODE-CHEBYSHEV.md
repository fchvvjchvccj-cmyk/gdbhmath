# 从相邻非零频率恢复零频，最佳误差的首项

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-z)　·　[08　固定频带与相位外推](../INDEX.md#t08)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [原有的上下界](MOBIUS-LOW-PHASES.md) · [非负权的稳定版本](POSITIVE-PHASE-WEIGHTS.md) · [整段低频缺失](MISSING-LOW-BAND.md)

**结论。** 在总绝对质量不超过 $E$ 的一般实列上，只给前 $m$ 个非零复相位，原有的两个指数界可配成同一个渐近式。连续弧上先求解，再转到与 2310 互素的组号。下面仅讨论纸面推导与精确读数，未作优先权判断。

## 1. 最坏误差与最佳逼近

固定 $0<a<1/2$，$P=\lceil(\log_2 R+1)/a\rceil$，$x_s=\log_2 s/P$，$e(x)=\exp(2\pi i x)$。读数为 $Z_k=\sum_s T_s e(kx_s)$，$1\le k\le m$。取 $1\le s\le R$ 中全部与 2310 互素的组号，也可取全体组号。只要求 $T_s$ 为实数，$\sum|T_s|\le E$。恢复 $V=\sum T_s$ 的最小最坏误差为

$$
\boxed{\displaystyle
E\,(1+o(1))\,2\sqrt{\frac{\pi m}{\cos(\pi a/2)}}
\tan^{2m}(\pi a/4),\qquad
m\longrightarrow\infty,\quad m^2=o(P).}
\tag{1}
$$

设 $\mathcal P_m$ 为常数项等于 1 的实三角多项式，次数至多 $m$。在支撑点集上，令 $\Delta$ 是 $\sup_s|p(x_s)|$ 对 $p\in\mathcal P_m$ 的下确界。误差恰为 $E\Delta$。上界用 $1-p$ 的非零频率作线性估计。下界用有限维范数对偶，在一范数单位球中取同时消去所有给定正弦余弦、作用于常数向量得到 $\Delta$ 的实向量。乘以 $\pm E$ 后记录相同，总和相差 $2E\Delta$。因此允许非线性后处理也不能降低这个误差。

## 2. 连续弧的极值只差一个有界加项

先把点集换成 $[0,a]$。平移到中心，写 $\theta=2\pi(x-a/2)$。将 $\theta$ 与 $-\theta$ 处平均不增最大误差，故可只看 $y=\cos\theta$ 的次数至多 $m$ 的实多项式 $Q$。常数项条件变为

$$
\Lambda(Q)=\frac1\pi\int_0^\pi Q(\cos\theta)\,d\theta=1 .
$$

记 $b=\cos(\pi a)$，$A=2/(1-b)$，$u(y)=A(1-y)-1$。目标区间 $b\le y\le1$ 映到 $[-1,1]$。最佳误差的倒数是

$$
S_m=\sup_{\deg Q\le m,\ \|Q\|_{[b,1]}\le1}|\Lambda(Q)|.
$$

取切比雪夫多项式 $T_m(\cos t)=\cos(mt)$，这里 $T_m$ 仅在多项式公式中表示该函数。对 $y<b$，所有候选都满足 $|Q(y)|\le T_m(u(y))$。否则把该候选在越界点缩放到与 $T_m$ 取同值，缩放后在目标段的范数严格小于 1。两多项式之差在 $m+1$ 个交错极值间至少有 $m$ 个根，连同段外相等点就超过次数。

设

$$
J_m=\frac1\pi\int_0^{\pi(1-a)}T_m\big(A(1+\cos t)-1\big)\,dt .
$$

段外积分至多 $J_m$，段内积分绝对值至多 $a$。取 $Q_m(y)=T_m(u(y))$，段外同时达到上界，故

$$
J_m-a\le\Lambda(Q_m)\le S_m\le J_m+a.
\tag{2}
$$

于是无需预先知道有限 $m$ 的精确极值多项式。

## 3. 算出首项和权重

置 $d=2A-1$，$\gamma=\operatorname{arcosh}d$，$\rho=e^\gamma=\cot^2(\pi a/4)$。在 $t=0$ 附近，

$$
\operatorname{arcosh}(A(1+\cos t)-1)
=\gamma-\lambda t^2+O_a(t^4),\qquad
\lambda=\frac{A}{2\sqrt{d^2-1}}=\frac1{4\cos(\pi a/2)} .
$$

由于 $T_m(z)=\cosh(m\operatorname{arcosh}z)$ 对 $z\ge1$ 成立，积分中离开 0 的固定距离后会指数变小。近处换元 $t=v/\sqrt m$，除以 $\rho^m$ 后被常数乘 $e^{-\lambda v^2/2}$ 控制，逐点趋于 $e^{-\lambda v^2}/2$。从而

$$
J_m=(1+o(1))\frac{\rho^m}{4\sqrt{\pi\lambda m}}
=(1+o(1))\frac{\rho^m\sqrt{\cos(\pi a/2)}}{2\sqrt{\pi m}} .
$$

这些估计在 $a$ 的任一固定紧子区间内一致。将 (2) 取倒数，得到 (1) 的连续弧版本。一个渐近最优的残差是 $Q_m(\cos\theta)/\Lambda(Q_m)$。

**噪声代价。** 在对面中心 $c=(1+a)/2$ 处展开，令 $z=\cos(2\pi(x-c))=-\cos\theta$，有

$$
Q_m(\cos\theta)=T_m\big(z+(A-1)(1+z)\big).
$$

按 $z$ 处的有限泰勒公式展开，每一项都有非负切比雪夫展开系数。确实 $T_j'(\cos v)=j\sin(jv)/\sin v$ 是非负系数的余弦和，反复求导保留此性，乘积用余弦积化和。故归一化后所有正频余弦权的和为

$$
\frac{T_m(d)}{\Lambda(Q_m)}-1
=(1+o(1))\sqrt{\pi m/\cos(\pi a/2)} .
$$

每个复数读数的误差至多 $\epsilon$ 时，该构造另付 $O_a(\sqrt m\,\epsilon)$。只追求有界总权和指数逼近时可用[非负折线构造](POSITIVE-PHASE-WEIGHTS.md)，两篇优化的指标不同。

## 4. 回到离散组号

离散最优误差不超过连续弧的误差。为证反向，令 $p\in\mathcal P_m$，$B=\sup_s|p(x_s)|$。在 $[a/2,3a/4]$ 等距选 $2m+1$ 点，舍入到最近允许的 $x_s$。由每 2310 个整数中有允许点，舍入误差 $O_a(1/(P\sqrt R))$，故圆上点间距至少 $c_a|i-j|/m$。将 $e(mx)p(x)$ 当作 $e(x)$ 的普通多项式插值，插值分子在单位圆上至多 $2^{2m}$，分母至少 $(c_a/m)^{2m}i!(2m-i)!$。由此

$$
\sup_{\mathbb R}|p|\le e^{C_a m}B,\qquad
\sup_{\mathbb R}|p'|\le e^{C'_a m}B .
$$

第二式逐个傅里叶系数用第一式控制再求导，吸收 $O(m^2)$ 因子即可。

取 $h=C''_a m/P$，常数充分大。在 $[h,a-h]$ 上，$2^{Px}\ge2^{C''_a m}$，且上端离 $R$ 有足够余量，因为 $Pa\le\log_2 R+1+a$。到最近允许点的距离至多 $O_a(2^{-C''_a m}/P)$。乘上导数界得到

$$
\sup_{[h,a-h]}|p|\le(1+o(1))B .
$$

将第 3 节的连续下界用于长度 $a-2h$ 的弧。因 $mh=O_a(m^2/P)=o(1)$，式 (1) 的指数部分和前因子都只改变 $1+o(1)$ 倍。于是离散下界也成立。

## 5. 可直接代入的读数预算

取 $L=\log M$，$R\asymp M^{2/3}$，$E=ML^2$。希望最坏误差至多 $M/L^{A_0}$，$A_0>0$ 固定。由 (1) 取对数，最少连续正频率个数为

$$
m_{\min}=
\frac{(A_0+2)\log L+\frac12\log\log L}{2\log\cot(\pi a/4)}
+O_{a,A_0}(1).
$$

此时自然满足 $m^2=o(P)$。这个次项针对只给总绝对质量的实列，未证明实际莫比乌斯表必须用这么多读数，更没有把读一个相位和等同于读一个原始整数行。
