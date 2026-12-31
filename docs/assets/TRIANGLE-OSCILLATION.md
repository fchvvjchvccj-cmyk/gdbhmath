# 同一短区间内，中心三角和能否同时取到很大的正值与负值

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[03　中心三角和的短区间振荡](../INDEX.md#t03)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [实半径判据](TRIANGLE-ABEL.md) · [余数类偏差](RESIDUE-SAWTOOTH.md) · [真实素数分拆](PRIMORIAL-PAIRS.md)

**对象。** 本文只讨论 $z(n)=\Lambda(n)-1$，其中 $\Lambda$ 保留素数幂。定义

$$
T(N)=\sum_{\substack{a,b\ge1\\a+b\le N}}z(a)z(b),\qquad
L_2(X)=\log\log X,\qquad c_\triangle=e^\gamma/4
$$

其中 $\gamma$ 为欧拉常数。$T$ 是[反射窗篇](REFLECTED-WINDOWS.md)的累加量。由幂级数相乘，它也等于 [Goldston–Suriajaya 式 (12)](https://arxiv.org/pdf/2110.14250#page=3) 的 $E(N)$，其中积分提取前 $N$ 个自卷积系数之和。

**文献边界。** 平均哥德巴赫公式已有 $X\log\log X$ 量级的 $\Omega$ 结果，见 [Bhowmik、Ramaré、Schlage-Puchta 第 293 页](https://www.numdam.org/item/10.5802/jtnb.940.pdf#page=4)。其 $\Delta_2$ 与这里的 $T$ 在整数处相差 $O(X)$，可由上引 Goldston–Suriajaya 式 (13) 对照。下文具体推导区间、符号和余数类同时受控的版本，不判断优先权。以下为纸面论证，尚待独立复核，未作 Lean 核验。

## 1. 结论与量词

固定 $0<c<c_\triangle$。以下两种情形都能在**同一个** $I=(X-H,X]\cap\mathbb Z$ 内找到 $n_+,n_-$，使

$$
\boxed{T(n_+)\ge c\,n_+ L_2(X),\qquad
T(n_-)\le -c\,n_- L_2(X).}
\tag{1}
$$

| 前提 | 终点 $X$ | 区间长度 $H$ |
| --- | --- | --- |
| 无条件 | 无穷多个整数 $X\to\infty$ | $\lfloor X\exp(-\kappa\sqrt{\log X})\rfloor$，某个固定 $\kappa>0$ |
| 假设黎曼猜想（RH） | 所有充分大的整数 $X$ | $\lfloor X\exp(-a_c L_2(X)^{1/3})\rfloor$，某个固定 $a_c>0$ |

在两行中，正负两点**可以同时要求为偶数**。还可分别指定任意固定模数下的两个余数类，不要求互素。第 2 节给出更强的、随 $X$ 增长的模数版本。第 3 节说明 RH 如何使第二行覆盖每个充分大的终点。

因此对任意固定 $d\ge1$ 和 $a\bmod d$，无条件有

$$
\limsup_{\substack{N\to\infty\\N\equiv a\pmod d}}\frac{T(N)}{N\log\log N}\ge c_\triangle,
\qquad
\liminf_{\substack{N\to\infty\\N\equiv a\pmod d}}\frac{T(N)}{N\log\log N}\le -c_\triangle.
$$

这里没有证明 $c_\triangle$ 最优，也没有给出 $|T(N)|$ 的同阶上界。

## 2. 先从整体平均中分出两组相反的偏差

令 $W=H(X-H/2)$，$B=W^{-1}\sum_{n\in I}T(n)$。取[余数类篇式 (6)](RESIDUE-SAWTOOTH.md)的偶模数 $q$，其中 $\kappa$ 缩小到也适用于[实半径篇式 (6)](TRIANGLE-ABEL.md)。本节只要求 $\frac12 X e^{-\kappa\sqrt{\log X}}\le H\le X/2$。由余数类篇式 (3) 至 (6)，对每个整数 $j\ge0$ 同时有

$$
\begin{aligned}
\frac qW\sum_{\substack{n\in I\\n\equiv j\pmod q}} T(n)
&\ge B+(c_\triangle+o(1))L_2(X)-j,\\
\frac qW\sum_{\substack{n\in I\\n\equiv -1-j\pmod q}} T(n)
&\le B-(c_\triangle+o(1))L_2(X)+j .
\end{aligned}
\tag{2}
$$

设 $\delta=(c_\triangle-c)/4$。若 $|B|\le\delta L_2(X)$，则对每个 $0\le j\le\delta L_2(X)$，两行右端分别至少为 $(c+\delta)L_2(X)$、至多为 $-(c+\delta)L_2(X)$。而对任意 $r$，

$$
\frac qW\sum_{\substack{n\in I\\ n\equiv r\pmod q}}n
=1+O(q/H)=1+o(1).
\tag{3}
$$

确实，单一余数类在任意子区间的计数与区间长度除以 $q$ 相差至多 1，分部求和后加权误差为 $O(X)$。将 (2) 除以 (3)，得到 $T(n)/n$ 以 $n$ 为权的平均。故每个指定的正向类和负向类都至少有一个满足 (1) 的点。取正向的 $j=0$、负向的 $j=1$，两点都为偶数。当 $d$ 不整除 $q$ 时，指定固定模数的结论还需第 4 节的连续段论证。

**无条件的一行。** 取第 1 节表中的第一个窗长。[实半径篇式 (5)](TRIANGLE-ABEL.md)给出无穷多个 $X$ 使 $B=o(1)$，故可套用以上结论。这里没有把沿子列成立的平均估计外推到每个 $X$。

## 3. 反射窗给出任意长度的移动平均上界

**局部平均引理。** 假设 RH。对任意整数 $X\ge2,\ 1\le H\le X$，有

$$
\boxed{\left|\frac1H\sum_{X-H<n\le X}T(n)\right|
\ll X\log^3(2X/H).}
\tag{4}
$$

这条估计控制有符号平均。若把绝对值移到求和号内，以下证明中交换两次滑窗的步骤便不再适用。

取最小的二次幂 $M\ge X$，在 $t\le0$ 处补零。对 $1\le h\le M$ 写

$$
A_h(t)=\sum_{r=0}^{h-1}z(t-r),\quad
i_h=\frac1h\sum_{t=1}^M |A_h(t)|^2,\quad
R_h(n)=\frac1h\sum_t A_h(t)A_h(n-t).
$$

由 RH 下的 [Cramér 均方界及 Saffari–Vaughan 方差界，Goldston–Suriajaya 式 (16)、(17)](https://arxiv.org/pdf/2110.14250#page=3)，

$$
i_h\ll M\log^2(2M/h).
\tag{5}
$$

其中 $t<h$ 的部分用前缀均方界，除以 $h$ 后为 $O(h)$。其余部分令 $s=t-h$，在每个 $[s,s+1)$ 上整数窗长的差分恰好等于连续积分的被积差分。

对全体 $n\le X$ 使用[反射窗恒等式 (1)](REFLECTED-WINDOWS.md)，取同一个末尺度 $M$。直接用柯西不等式有 $|R_h(n)|\le i_h$。平均以后还有第二个上界。由两个有限窗口可交换顺序，

$$
\begin{aligned}
\frac1H\sum_{v=0}^{H-1}R_h(X-v)
&=\frac1{hH}\sum_{r=0}^{h-1}\sum_t A_h(t)A_H(X-r-t),\\
\left|\frac1H\sum_{v=0}^{H-1}R_h(X-v)\right|
&\le \min\{i_h,\sqrt{h/H}\sqrt{i_h i_H}\}.
\end{aligned}
\tag{6}
$$

每个内积有效的两个下标均在 $[1,M]$。第二行用到内积至多为 $\sqrt{h i_h}\sqrt{H i_H}$，外层共 $h$ 项。式 (6) 对一般实列也成立。

对 $h\ge H$ 的二次幂加总第一项，(5) 给出 $O(M\log^3(2M/H))$。对 $h<H$ 加总第二项，令 $L=\log(2M/H)$，按 $2^{-j-1}H<h\le2^{-j}H$ 分组，所得至多为常数乘

$$
M L\sum_{j\ge0}2^{-j/2}(L+j+1)\ll M L^2 .
$$

反射窗恒等式各系数至多为 1，且 $X\le M<2X$，即证 (4)。

**RH 下的一行。** 由 (4) 和 $W\ge XH/2$，有 $|B|\le C\log^3(2X/H)$。取表中第二个 $H$，则 $\log(2X/H)=a_c L_2(X)^{1/3}+O(1)$。选 $a_c>0$ 足够小使 $C a_c^3<\delta/2$，便使 $|B|\le\delta L_2(X)$ 最终处处成立。这个 $H$ 也满足第 2 节要求的下限。

**点数补充。** 在 RH 下，对 (4) 取 $H=1$ 得 $|T(n)|\ll X\log^3 X$，$n\in I$。对第 2 节的每一类，将满足 (1) 的点用该上界控制，其余点按阈值 $c n L_2(X)$ 控制。由 (2)、(3) 留出的 $\delta$ 余量，每类至少有 $\gg_c H L_2(X)/(q\log^3 X)$ 个合格点。负向类对 $-T$ 做同样估计。

## 4. 正向往后延续，负向往前延续

对任何 $n$，由 $\Lambda\ge0$ 和素数定理，

$$
T(n)-T(n-1)=\sum_{a=1}^{n-1}\Lambda(a)\Lambda(n-a)-2\psi(n-1)+n-1
\ge -(1+o(1))n .
\tag{7}
$$

因而正的大值不能立刻下降，负的大值之前也不能立刻更高。为让延续后的点仍在 $I$ 中，先在两端各删去 $\lceil L_2(X)\rceil$ 个位置。由[实半径篇式 (6)](TRIANGLE-ABEL.md)，对任一余数类，删去部分对 (2) 左侧的影响至多

$$
O\left(\frac{q L_2(X) X^2e^{-c_0\sqrt{\log X}}}{W}\right)=o(1)
$$

这里预先取 $2\kappa<c_0$。对 (3) 的影响也为 $o(1)$。故可在内段选出分别达到 $(c+\delta/2)n L_2(X)$ 和 $-(c+\delta/2)n L_2(X)$ 的点。

由 (7)，正向点之后、负向点之前各取 $\lfloor \delta L_2(X)/16\rfloor$ 个位置仍满足 (1)，因为每步损失至多 $2X$，$n\ge X/2$，移动阈值的总变化为 $O_c(L_2(X)^2)$。这两段长度都趋向无穷，故能分别命中任意固定余数类。这也解释了为何不必假定指定模数整除 $q$。

**对原问题的含义。** 在 $o(N\log\log N)$ 量级寻找统一的绝对上界会碰到真实算术振荡。这里的下界与题目所求的 $O(N\log^2 N)$ 相容。$T$ 的正负与某个指定偶数的表示数是否为零是不同问题。进一步利用[局部总变差](TRIANGLE-VARIATION.md)可以给出两种符号各自的点数下界。[余数类偏差的尾部](RESIDUE-TAILS.md)则估计能提供这种偏差的类有多少。
