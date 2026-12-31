# 连续若干步的最小累计变化及其附近的概率

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-t)　·　[17　增量过程与联合分布](../INDEX.md#t17)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [增量过程](GOLDBACH-INCREMENT-PROCESS.md) · [零维与支撑](INCREMENT-DIMENSION.md) · [命中表耦合](PRIME-HIT-COUPLING.md)

**目标。** 对固定正整数 $h$，考虑 $V_h=B_h-B_0=\sum_{j=1}^h G_j-h$，它描述 $(T(n+h)-T(n))/n$ 的极限分布。本篇以一个有限同余最小化问题给出该分布的下端点，再计算靠近它的概率。所得下端点属于极限分布，不能据此对每个指定整数作下界。以下为纸面推导，未作 Lean 核验。

## 1. 先数偶数位置

记 $C_2=\prod_{p>2}(1-1/(p-1)^2)$。对 $d\ge1$，取各奇素数处独立均匀的余数 $v_p$，定义

$$
S_d=2C_2\sum_{i=0}^{d-1}\prod_{\substack{p>2\\p\mid v+i}}
  \left(1+\frac1{p-2}\right),\qquad S_0=0 .
$$

$2\mid r+j$ 的位置每次相隔 2。把第一个有效位置加上 $r$ 后在每个奇素数处除以 2，得到上述 $v$。固定 $r_2$ 不影响其余分量。因此

$$
\begin{aligned}
V_{2d}&\ \stackrel{\rm law}=\ S_d-2d,\\
\mathcal L(V_{2d+1})&=\tfrac12\mathcal L(S_d-2d-1)
+\tfrac12\mathcal L(S_{d+1}-2d-1).
\end{aligned}
\tag{1}
$$

这里第二行是两份概率分布的混合。两个分支的概率各为一半。

## 2. 下端点可以用有限模数确定

令 $q_d=\prod_{2<p\le d}p$，空积为 1。定义

$$
A_d(x)=2C_2\sum_{i=0}^{d-1}
  \prod_{\substack{2<p\le d\\p\mid x+i}}\left(1+\frac1{p-2}\right),
\qquad
a_d=\min_{x\bmod q_d}A_d(x),\qquad
u_d=\frac{\#\{x\bmod q_d:A_d(x)=a_d\}}{q_d}.
$$

当 $d=0$ 时，$q_0=1$、$a_0=0$、$u_0=1$。空和 $S_0$ 恒为零，支撑为 $\{0\}$。

当 $d\ge1$ 时，$S_d$ 的支撑为整个 $[a_d,\infty)$。大素数处的乘子均至少为 1，故 $S_d\ge a_d$。反过来，先固定一个使 $A_d$ 最小的余数类。对每个 $p>\max(2,d)$，恰有 $d$ 个类分别命中一个坐标，也总有不命中的选择。固定一个坐标，只增大它就能使总和逼近任意给定的 $x\ge a_d$，因为可选的对数增量 $\log(1+1/(p-2))$ 趋于零而总和发散。可从足够大的素数开始累加到首次达到所需的对数增量，其余已指定的素数均避开所有坐标。

上述有限个余数条件有正概率。继续指定各素数直至 $y$ 都不命中，未指定部分在每个坐标的对数增量期望为

$$
\sum_{p>y}\frac1p\log\left(1+\frac1{p-2}\right)\longrightarrow0 .
$$

由独立性和 Markov 不等式，取 $y$ 充分大后，所有坐标的剩余增量同时足够小仍有正条件概率，故 $x$ 的每个邻域都有正概率。参见[零维增量篇第 4 节](INCREMENT-DIMENSION.md)。

对所有 $d\ge0$，在同一组余数上有 $S_{d+1}\ge S_d+2C_2$，所以 $a_{d+1}\ge a_d+2C_2$。

因此 $h\ge2$ 时，$V_h$ 为无原子的奇异分布，支撑为 $[a_{\lfloor h/2\rfloor}-h,\infty)$。$h=1$ 时在 $-1$ 处有一半质量，余下支撑为 $[2C_2-1,\infty)$。

| 有效位置数 $d$ | $a_d$ | $u_d$ | 局部原因 |
| --- | --- | --- | --- |
| 1 | $2C_2$ | $1$ | 没有必须命中的奇素数 |
| 2 | $4C_2$ | $1$ | 模 3 仍能避开两处 |
| 3 | $8C_2$ | $1$ | 模 3 恰好命中一处，该处乘 2 |
| 4 | $10C_2$ | $2/3$ | 四连数中 3 的倍数最少一个，三个起点类中有两个达成 |

例如 $(T(n+2)-T(n))/n$ 的极限下端为 $2C_2-2$，四步的极限下端为 $4C_2-4$。这类计算只用数个局部条件。

## 3. 接近最小值的精确概率

设 $d\ge1$ 固定，$d_0=\max(2,d)$。记

$$
K_d=e^{-d\gamma}
 \prod_{p\le d_0}(1-1/p)^{-d}
 \prod_{p>d_0}\frac{1-d/p}{(1-1/p)^d}>0.
$$

最后一个乘积各项为 $1+O_d(p^{-2})$。当 $\varepsilon\downarrow0$ 时，

$$
\boxed{\quad
\mathbb P(S_d\le a_d+\varepsilon)
\sim\frac{u_d K_d}{(\log(1/\varepsilon))^d}.
\quad}
\tag{2}
$$

**必要条件。** 有限表中大于 $a_d$ 的值与 $a_d$ 有正间隔，故充分小时只可取最小类。如果 $d_0<p\le1/\varepsilon$ 命中任一位置，单是这个因子就会使总量增加至少 $2C_2/(p-2)>\varepsilon$。这里用了 $2C_2>1$。所以这些素数全部避开才行，概率至多

$$
u_d\prod_{d_0<p\le1/\varepsilon}(1-d/p).
\tag{3}
$$

**充分性达到同一主项。** 给定上述条件，更大素数依然独立。在任一位置，其剩余乘法因子的期望为

$$
\prod_{p>1/\varepsilon}\left(1+\frac1{p(p-2)}\right)
=1+O\left(\frac{\varepsilon}{\log(1/\varepsilon)}\right).
$$

末步用 $\sum_{p>t}p^{-2}\ll1/(t\log t)$，由素数定理上界分倍区间求和。将各位置加起来，非负的剩余增量超过 $\varepsilon$ 的条件概率为 $O_d(1/\log(1/\varepsilon))$。故 (3) 已给出渐近主项。由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)得到 (2)。

## 4. 真实增量，容许阈值随尺度缩小

沿用[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的 $J$ 和均匀起点 $n$，$L=\log X$。固定 $h\ge2$、$d=\lfloor h/2\rfloor$。对任意固定 $B>0$ 和满足 $\varepsilon\to0$、$\varepsilon\ge L^{-B}$ 的阈值，有

$$
\boxed{\quad
\mathbb P_J\left(\frac{T(n+h)-T(n)}n\le a_d-h+\varepsilon\right)
\sim
\begin{cases}
u_d K_d/(\log(1/\varepsilon))^d & h=2d,\\
u_d K_d/(2(\log(1/\varepsilon))^d) & h=2d+1 .
\end{cases}
\quad}
$$

用[命中表耦合式 (4)](PRIME-HIT-COUPLING.md)，取精度指数 $B+2$。除去概率 $O(L^{-B-2})$，累计误差至多 $hL^{-B-2}=o(\varepsilon)$。上下分别用 $\varepsilon\pm hL^{-B-2}$ 夹逼，式 (2) 的主项不变，失败概率也更小。奇数长度时另一分支的最小值至少高出 $2C_2$，故只能来自一半起点。$h=1$ 的相同左侧概率则趋于 $1/2$。

**附带推论。** $h\ge2$ 时，极限分布函数在左端点对任何正指数都不满足 Hölder 上界，因为 $(\log(1/\varepsilon))^{-d}$ 比任意正次幂的 $\varepsilon$ 衰减得慢。这与[单点锯齿极限有光滑密度](SAWTOOTH-DENSITY.md)同时成立。
