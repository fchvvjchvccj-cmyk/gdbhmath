# 减去窗口平均后，真实三角和的数值怎样分布

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[04　中心三角和的局部分布与极值](../INDEX.md#t04)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [锯齿极限的密度](SAWTOOTH-DENSITY.md) · [平移均方](TRIANGLE-SHIFT-VARIANCE.md) · [局部近似](TRIANGLE-LOCAL-MODEL.md) · [极值与高点](TRIANGLE-TYPICAL-EXTREMES.md)

**两种抽样。** 第一种在一个长区间里抽起点，只看它相对后面窗口平均值的偏差。第二种先固定一个典型起点，再统计这个窗口内部的全部偏差。两者有同一个对称光滑极限分布。本篇给出两种分布函数误差的上界。以下为纸面推导，依赖[局部近似](TRIANGLE-LOCAL-MODEL.md)和[密度篇](SAWTOOTH-DENSITY.md)，未作 Lean 核验，起算点非有效。

## 1. 可观测量与结论

令 $T(N)=\sum_{a,b\ge1,\ a+b\le N}(\Lambda(a)-1)(\Lambda(b)-1)$。沿用[局部近似篇](TRIANGLE-LOCAL-MODEL.md)中 $\theta=1/2$ 的 $y=a\sqrt{\log X}$、$Q=P(y)=\prod_{p\le y}p$ 和 $R$。在任意长度 $H\ge X/R$ 的 $J\subseteq(X/2,X]$ 内等概率抽取整数 $n$。设 $h=h(X)\to\infty$，$h\le(\log X)^A$，$A>0$ 固定。定义

$$
\overline T_h(n)=\frac1h\sum_{j=0}^{h-1}T(n+j),\qquad
Y_j(n,h)=\frac{T(n+j)-\overline T_h(n)}n\qquad (0\le j<h).
$$

定义 $F(x)=\mathbb P(B\le x)$，其中 $B$ 为[锯齿极限](SAWTOOTH-DENSITY.md)。它关于 0 对称，具有有界光滑密度，支撑为全体实数。则

$$
\boxed{\ \sup_{x\in\mathbb R}
\left|\mathbb P_J(Y_0(n,h)\le x)-F(x)\right|
\ll_A y^{-1/6}+h^{-1/3}.\ }
\tag{1}
$$

进一步，记每个窗口自身的经验分布函数为 $F_{n,h}(x)=h^{-1}\#\{0\le j<h:Y_j(n,h)\le x\}$。则

$$
\boxed{\quad
\mathbb E_J\sup_{x\in\mathbb R}|F_{n,h}(x)-F(x)|
\ll_A\left(\frac{(\log\log h)^2}{\log h}\right)^{1/3}
\quad(h\text{ 充分大}).
\quad}
\tag{2}
$$

常数也可依赖固定的 $a$。例如对比例趋于 1 的起点，窗内超过本窗平均值的点占 $1/2+o(1)$，低于平均值的点也占 $1/2+o(1)$。对于任意非空固定开区间 $(u,v)$，相应的归一化偏差落在其中的比例依概率趋向 $F(v)-F(u)>0$。这些量都允许原窗平均值很大。

## 2. 去掉窗口中的共同项

写 $A_h(n)=h^{-1}\sum_{j=0}^{h-1}b_Q(n+j)$，$b_Q$ 是[周期偏差篇](RESIDUE-SAWTOOTH.md)的锯齿函数。由[局部近似式 (1)](TRIANGLE-LOCAL-MODEL.md)，存在误差 $\varepsilon_j$ 使

$$
Y_j(n,h)=b_Q(n+j)-A_h(n)+\varepsilon_j,\qquad
\left\|\max_{0\le j<h}|\varepsilon_j|\right\|_{L^2(J)}
\ll_A y^{-1/4}.
$$

这是先对 $T(n+j)-T(n)$ 应用近似，再减去这些差的平均。误差最大值至多翻倍。由[平移均方篇式 (6)](TRIANGLE-SHIFT-VARIANCE.md)并把模 $Q$ 的全周期换成 $J$ 中的样本，$\mathbb E_J A_h(n)^2\ll 1/h+(Q/H)\log^2 y$。于是

$$
\mathbb E_J\max_{0\le j<h}|Y_j(n,h)-b_Q(n+j)|^2
\ll_A y^{-1/2}+h^{-1}.
\tag{3}
$$

同一窗口里的每一项都减去了同一个平均。这里没有把两个单独的 $T$ 值当成独立变量。

## 3. 分布函数之间的比较

若两个实随机变量 $U,V$ 定义在同一个概率空间上，且 $V$ 具有密度上界 $C$，则对每个 $\tau>0$，

$$
\sup_x|\mathbb P(U\le x)-\mathbb P(V\le x)|
\le C\tau+\tau^{-2}\mathbb E|U-V|^2 .
\tag{4}
$$

只需在 $|U-V|\le\tau$ 时用 $V\le x\pm\tau$ 夹逼。这里总是把有界密度用在极限 $B$ 上，有限周期的分布本身有原子。

对 (1)，$b_Q(n)$ 的分布换成模 $Q$ 的均匀分布只花费 $O(Q/H)$，因为各个余数的计数相差至多 1。用[密度篇第 1 节](SAWTOOTH-DENSITY.md)的同一组随机余数，有 $\mathbb E|b_Q(r)-B|^2\ll\log^2 y/y$。在 (3) 和这一步中分别容许位移 $\tau$，夹逼得总误差

$$
O_A\left(\tau+Q/H+
 \tau^{-2}\left(y^{-1/2}+h^{-1}+\frac{\log^2 y}{y}\right)\right).
$$

取 $\tau=(y^{-1/2}+h^{-1})^{1/3}$ 即证 (1)。

## 4. 用窗口自身遍历的小周期估计经验分布

取 $v=\tfrac14\log h$，$q=P(v)$，则对充分大 $X$，$q\mid Q$ 且 $q\le h^{1/2}$。对每个起点，$b_q(n+j)$ 在 $0\le j<h$ 上的经验分布与模 $q$ 的均匀分布比较，任一事件的概率差至多 $q/h$。这一步不用抽起点。

另一方面，按 $n$ 平均，利用 (3) 和[余数鞅篇式 (4)](RESIDUE-TAILS.md)，

$$
\mathbb E_J\frac1h\sum_{j=0}^{h-1}|Y_j(n,h)-b_q(n+j)|^2
\ll_A y^{-1/2}+h^{-1}+\frac{\log^2 v}{v}+\frac QH\log^2 y .
\tag{5}
$$

对每个 $n$，以 $\tau^{-2}$ 乘括号内的经验平方误差来控制偏差大于 $\tau$ 的位置比例。这一比例一次控制所有阈值 $x$。将剩余位置与 $b_q(n+j)\le x\pm\tau$ 比较，先换到模 $q$ 的均匀分布，再用 $\mathbb E|b_q(r)-B|^2\ll\log^2 v/v$ 和 (4)。最后对 $n$ 取平均，得到

$$
\mathbb E_J\sup_x|F_{n,h}(x)-F(x)|
\ll_A q/h+\tau+\tau^{-2}\left(y^{-1/2}+h^{-1}+\frac{\log^2 v}{v}+\frac QH\log^2 y\right).
$$

因为 $v\le(A/4)\log\log X$，取 $\tau=(\log^2 v/v)^{1/3}$ 就得到 (2)。这里要求 $h$ 预先给定，可以随 $X$ 改变。上界对范围内的 $h$ 一致，不自动给出在取过所有 $h$ 的上确界之后仍有相同误差。

**与高点篇的分工。** (2) 控制整个分布函数的绝对误差，适于固定阈值。考察随窗口一起增长的罕见大值时，真实比例可能小于此误差，此时需要[典型区间极值篇](TRIANGLE-TYPICAL-EXTREMES.md)的分层计数。
