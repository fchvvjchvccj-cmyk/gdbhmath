# 同一份抽样怎样服务多个目标

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[盒族穿刺、局部检验与配额](../contents/2027-01-01.md#area-6)

2027-01-01 · [少盒与分区](FEW-BOX-PIERCING.md) · [固定份数取整](FINITE-QUOTA-RANK.md) · [乘积测度上的网](PRODUCT-PIERCING.md)

以下按同一版本的原文核对。这些工作提供方法线索，下面关于多列抽样、配额及乘积混合的结论另给证明。

## 一　先暴露记录位置

[Finite tests for Euclidean distance colorings，引理 17.1，第 72 至 74 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Finite-tests-for-Euclidean-distance-colorings-December-9-2026/paper.pdf#page=72) 的容器计数利用了抽样必须包含记录本身这一条件。若从互不相同的底点独立按概率 $\delta$ 保留，指定 $s$ 个不同底点都保留的概率就是 $\delta^s$，其余点仍可独立处理。[Saxton 与 Thomason](https://arxiv.org/abs/1204.6595)也有这一类计数。下述版本适用于有放回、每行多列的表。

独立生成 $N$ 行，每行 $k$ 列，**全部单元独立**。第 $j$ 列的每格按同一分布 $\pi_j$ 取值。若一批行在第 $j$ 列满足坏性质，则能从这批行实际出现的不同值中选出至多 $h_j$ 个，每个附至多 $L_j$ 种标签之一，凭这些带标签记录就能恢复一个容器。容器包含该列全部坏值，$\pi_j$ 质量至多 $\alpha_j$。对于空记录也需固定解码，若另有不依赖记录个数的分支，另乘其数目。

**位置版估计。** 存在 $b$ 个不同行在每列同时坏的概率至多

$$
\binom Nb\prod_{j=1}^k
 \sum_{s=0}^{\min(h_j,b)} \binom bs L_j^s \alpha_j^{b-s}.
 \tag{1}
$$

先固定 $b$ 个行号。每列每个记录值只指定一个代表位置，同一个值的多次出现不需多记。固定代表位置和标签后暴露其值，检查能否解码且质量合格。剩余格仍是原分布，要求它们都在容器中，代价至多 $\alpha_j^{b-s}$。这是必要事件的并界。不能条件在“算法最后恰好输出这份记录”上，因为该事件可能已涉及未暴露位置。不同列可以使用同一个行号，暴露的仍是不同的格。

若实验是对**已有整行**作独立伯努利保留，$k$ 列所需的代表行集合为 $T_j$，代价应为 $\delta^{|\bigcup_j T_j|}$。两列都要求同一行时只有 $\delta$，写成 $\delta^2$ 就会低估。若每行只作一次联合抽样且各列相关，条件在所有记录行后，未暴露整行的代价需用联合分布下容器交事件的概率，还要舍弃已暴露的全部行。若固定要抽到若干不同的值而有放回抽了 $b$ 次，出现概率亦不能直接写成 $\delta^s$。式 (1) 已改用位置计数。

## 二　和前缀盒的二点共度分开处理

沿用[少盒下界](FEW-BOX-PIERCING.md#sec-6)的 $M_0,W,r,t$。这里可利用前缀盒本身的包含序进一步缩减记录。

对每列的每个坐标选定包含方向，所有方向一起反转给出同样的可比性。若没有 $q$ 重交点，则每个方向向量给出的链长小于 $q$。按[最长链向量](RECURSIVE-BOXES.md#sec-5)分组，最多 $(q-1)^{k2^{d-1}}$ 组，同组任意两个下标在每列都不相交。于是只需对各列的**图独立集**作记录。重复盒在偏序内按下标排成链。

一列当前有 $m>2M_0$ 个不同候选盒。记 $c(x)$ 为点深度，$\int c=m/M_0$，用二阶矩与不同盒交集体积上界 $1/(M_0 r)$，得交图边数至少

$$
M_0 r\int\binom{c(x)}2\,d\lambda(x)
 \ge \tfrac12 r m (m/M_0-1).
$$

最大度至少 $rm/(2M_0)$。依次问最大度点是否属于目标独立集。否就删点，是则记下它且删闭邻域。每次肯定，候选数乘以至多 $1-r/(2M_0)$。只要 $r\le M_0$，至多

$$
h=1+\lceil 2M_0\log W/r\rceil
$$

次肯定就停在 $2M_0$ 以内。记录与剩余点一起作为容器。确定平手次序后，无序记录足够重放。$r\gg\log W$ 时容器大小至多 $3M_0$。式 (1) 可取 $L_j=1$ 和 $\alpha_j=3/W$。

更具体地，令 $N=M_0$，$b=\lceil A N/W^k\rceil$。若 $r\ge C W^k(\log W)^2$，则 $h=O(b/(AC\log W))$。由

$$
\sum_{s\le h}\binom bs (3/W)^{b-s}
 \le (3/W)^b (ebW/(3h))^h
$$

可知 $A$ 足够大时 (1) 指数趋零。上式用 $\sum_{s\le h}\binom bs\le(eb/h)^h$，在 $h\le b,\ W\ge3$ 时使用。故对单层构造，任意固定 $C_0>k(d-1)$，取 $r\asymp t^{C_0}$ 就够，不需再把幂次乘上 $q-1$。

还可以取 $N=\lceil M_0t^{1-\xi}\rceil$，其中 $0<\xi<1$ 固定。此时只需 $r\asymp t^{C_0}$ 且 $C_0>k(d-1)-1+\xi$ 即有 $h\log W=o(b)$。每点期望深度为 $O(t^{1-\xi})$，尾界 $(eN/(M_0 u))^u$ 在 $u=C_1t$ 时仍足以对 $kM_0^d$ 个格点并界，取 $C_1\xi>dC_0$ 即可。只用这一层，穿刺下界与无重交子族上界同时乘同一数量级，最终比值仍为 $\Omega(W^k/t)$。

**结论。** 记录计数变便宜，二点交体积仍由 $1/r$ 控制。$r$ 取 $t$ 的正次幂时，$\log M_0=t\log r$ 仍是 $t\log t$ 量级。只用此次记录缩减不能消除进制带来的双对数。[递归构造](RECURSIVE-BOXES.md)额外使用了粗盒内部的形状与任意子区域上的期望估计。

<a id="sec-4"></a>

## 三　平均测试与整数配额

[推论 16.2，第 69 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Finite-tests-for-Euclidean-distance-colorings-December-9-2026/paper.pdf#page=69) 对有限多个颜色数使用同一有理权重的测试，目标为最小同色边权这一类平均指标。[定理 19.1，第 81 至 83 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Finite-tests-for-Euclidean-distance-colorings-December-9-2026/paper.pdf#page=81) 转到笛卡尔幂，按原权重确定抽边概率并清除短圈和过大度数，得到高围长的等权新图及近似的平均值保证。顶点与边的数量可由证明选择。[定理 8.1，第 30 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Finite-tests-for-Euclidean-distance-colorings-December-9-2026/paper.pdf#page=30) 中闭关系、紧标签和平均化也不负责指定数目的逐行整数分配。这份配套论文的上述结论未当作七色证明的 Lean 已验内容使用。

[Navier–Stokes I，引理 9.4，第 52 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-I-Vorticity-preparation-by-potential-flows-December-28-2026/paper.pdf#page=52) 在紧群传递作用、$D$ 维不变连续零均值函数空间等条件下，用至多 $1000D^2$ 个可重复点做正权精确求积，权重比至多 3。即使权重完全相等，也只能直接得到该表长或其整倍数。按给定份数交付需要额外取整。[The arithmetic tensor curve X，引理 7.1，第 32 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/The-arithmetic-tensor-curve-December-30-2026/X/paper.pdf#page=32) 的共轭检验在维数至多 $n^2$ 的空间中逐次选出真正减少解空间的原方程。这种有限消元思路能用于失败矩阵，所得[原约束证书及逐项取整](FINITE-QUOTA-RANK.md)另有独立证明。这里使用实际失败列的秩，不要求群作用，也不把该秩解释为 VC 维。

<a id="sec-5"></a>

## 四　分层与确定性选择

[Navier–Stokes I，备注 9.6，第 53 页](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-I-Vorticity-preparation-by-potential-flows-December-28-2026/paper.pdf#page=53) 对置换逐个指定像，以条件期望控制一个低次多项式。[Vacuum gravitational collapse IV，第 459 页式 (71.3) 的证明](https://github.com/openai/math/blob/a2bbc6fd79ca59f967fa6599169d1e688ca75185/preprints/Vacuum-gravitational-collapse-IV-Stabilization-by-focused-gravitational-waves-December-30-2026/paper.pdf#page=459) 在波动算子的估计中按极大函数水平集归组后积分。对应到[乘积盒网](PRODUCT-PIERCING.md)时可复用选择方式和按层求和的顺序，具体用到的盒网与有限区间估计另证。
