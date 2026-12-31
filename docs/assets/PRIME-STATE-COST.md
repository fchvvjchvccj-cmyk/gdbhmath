# 一张素数态同时失去多组分拆，能否用统一测量发现

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[10　共享支撑下的量子判别](../INDEX.md#t10)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [删点代价](GOLDBACH-OVERLAP-COST.md) · [未知支撑定理](SUPPORT-STATE-TESTS.md) · [单目标与副本](PRIME-STATE-MATCHINGS.md)

本篇把原来的删点计数变成一个量子态判别问题。关键多出一步。删点少只保证某一个替代态接近原态。若允许混合和改权，要证明更小的距离上界，需要构造一族支撑并控制每个素数被保留的概率。以下为纸面推导，沿用项目内筛法估计，待独立复核。

## 1. 三个尺度

设 $P=\pi(2X)$，原态为 $2X$ 以内所有素数的均匀纯态。$N\in[X,2X]$ 为偶数，$S_N=\{p:N-p\in\mathbb P,\ p\in\mathbb P\}$，$F(N)=N/\varphi(N)$，$L=\log(2X)$。取

$$
\mathcal G=\{N:|S_N|\ge c_0 XF(N)/L^2\},\qquad
 \lambda_K=1+\log\log(3X/K),\qquad
 b_K=\min(K/L,1/\lambda_K).
$$

$c_0>0$ 固定且充分小，$X$ 充分大。由[分拆间距篇第 3 节](GOLDBACH-SPACING.md)可取 $|\mathcal G|\ge X/3$。从中选 $K$ 个不同目标组成公开的 $\mathcal A$。在素数表上以 $p+q\in\mathcal A$ 连边，允许自环。独立集即同时清空这批目标的保留表。表中有大于 $X$ 的素数，至少可取一个无自环点。

给定 $\mathcal A$，用[支撑篇](SUPPORT-STATE-TESTS.md)的 $D_{\rm del}(\mathcal A)$ 和 $D_{\rm free}(\mathcal A)$ 表示只删点和任意改权的统一距离。检验可依赖 $\mathcal A$，不知道实际保留表。对整个 $1\le K\le|\mathcal G|$ 有

$$
\boxed{\displaystyle
 \min_{\mathcal A} D_{\rm del}(\mathcal A)\asymp\sqrt{b_K},
 \qquad
 \min_{\mathcal A} D_{\rm free}(\mathcal A)\asymp b_K .}\tag{1}
$$

在共同支撑的 $m$ 份模型，两种承诺若要求对每批公开的目标都能达到等先验成功率 $2/3$，最坏所需份数均为 $\asymp b_K^{-1}$。这是[副本篇式 (4)](PRIME-STATE-MATCHINGS.md)的推论。只给同一个改权态的独立副本时，份数界也成立，因它夹在两种模型之间。

## 2. 图的度和着色如何控制改权

写 $\tau$ 为最少删点数除以 $P$。由[删点代价篇式 (1)](GOLDBACH-OVERLAP-COST.md)和素数定理，$\min_{\mathcal A}\tau\asymp b_K$。支撑篇式 (3)、(4) 立即给出 (1) 的两个下界和第一个上界。

为证明第二个上界，先记两个图论事实。任意等幅图若先删去比例 $u<1$ 的点，包括所有自环，转到剩余表的均匀态只损失 $\sqrt u$。在剩余图上，设 $q_i>0$ 为某随机独立集的保留概率，$\mathbb E_i$ 是剩余坐标均值。由支撑篇式 (2)，

$$
D_{\rm free}(\mathcal A)\le \sqrt u+\mathbb E_i(q_i^{-1}-1). \tag{2}
$$

这是因为 $1/(t+q_i)\le q_i^{-1}/(1+t)$。若随机集合可能为空，可在空时补一个顶点，只会提高对应位置的保留概率。

* 给各点独立连续优先级，保留闭邻域内优先级最小的点，$q_i=1/(1+\deg i)$。后一项就是剩余平均度。
* 若边全部落在一块占比 $v$ 的二分图中，保留块外全部点，在块内等概率保留一侧，后一项至多为 $v$。

当 $K/L\le1/\lambda_K$，按删点代价篇第 4 节选 $F(N)$ 有界的 $K$ 个合格目标。删自环至多 $K$ 点。由[有限筛](GOLDBACH-SPACING.md)，总度数至多 $\sum_N|S_N|\ll KX/L^2$，所以 (2) 给 $O(\sqrt{K/P}+K/L)=O(K/L)$。

## 3. 大批目标可以共用一个随机选择

记 $R=X/K$。若 $R$ 有界，距离至多 1 已够。否则沿用[删点代价篇第 4 节](GOLDBACH-OVERLAP-COST.md)的 $y=c\log R,\ W=\prod_{p\le y}p\le\sqrt R$。取 $c>0$ 充分小，再令 $R$ 充分大。对每个模 $W$ 偶类 $a$ 定义

$$
P_a=\{p\le2X:p\in\mathbb P,\ (a-p,W)=1\},\qquad
 Z_a=\{p\le2X:p\in\mathbb P,\ 2p\equiv a\bmod W\}.
$$

有 $\sum_a|P_a|\le P\varphi(W)$ 和 $\sum_a |Z_a|=P$。可使至多 $W/32$ 个类失去以下任一界

$$
|P_a|\ll P/\lambda_K,\qquad |Z_a|\ll P/W .
$$

两次 Markov 各留至多 $W/64$ 个例外即可，用了 $W/\varphi(W)\asymp\lambda_K$。坏类至多覆盖 $(W/32)(X/W+1)<X/8$ 个目标。余下某一类至少容纳 $X/(8W)\ge K$ 个合格目标，任选其 $K$ 个。

先去掉整除 $W$ 的素数和 $Z_a$。留下的边两端均在 $P_a$ 中，并落在两个不同的单位类 $r,a-r$ 中。这些二元组互不相交，故剩余图的非孤立部分是二分图。由 (2) 得

$$
D_{\rm free}\ll\sqrt{y/P+1/W}+1/\lambda_K\ll 1/\lambda_K .
$$

最后使用 $\log W\asymp y$ 和 $y\ll\log X$。单独控制不动类 $Z_a$ 很重要，若只知其大小为 $O(P/\lambda_K)$，先删点会产生过大的平方根损失。证明不要求对增长模数调用素数等分布。

## 4. 稀少目标的首项与随机选择

若 $K\lambda_K=o(L)$，对**任意指定**的这批合格目标，置 $f=P^{-1}\sum_{N\in\mathcal A}|S_N|$，则

$$
\boxed{\displaystyle D_{\rm free}=(1+o(1))f,\qquad
 D_{\rm del}=(1+o(1))\sqrt f/2 .}\tag{3}
$$

此时 $K\le L$，故 $\lambda_K\asymp 1+\log\log(3X)$。用 $F(N)\ll1+\log\log(3X)$ 及有限筛得 $K/L\ll f=o(1)$。[删点代价篇第 3 节](GOLDBACH-OVERLAP-COST.md)的独占端点界给出一组孤立的普通边，覆盖 $(1-o(1))fP$ 个点。其余非孤立点连同自环只有 $o(fP)$ 个。只要求破坏这些孤立边放宽了替代族，故[匹配篇式 (1)、(3)](PRIME-STATE-MATCHINGS.md)给所需下界。对只删点，删掉其余非孤立点，在孤立边上随机保留一端，由支撑篇式 (3) 得上界。对改权，只先删自环，付出 $\sqrt{K/P}=o(f)$，再用平均度界。若先删全部非孤立余项，所知的 $o(\sqrt f)$ 尚不足以得到 $o(f)$。

仍取指定的稀疏目标，若 $mf\to\lambda\in(0,\infty)$，则[多份判别的首项](PRIME-STATE-THRESHOLDS.md)给出等幅、可分改权和任意联合态的三条极限曲线，并可反解达到固定成功率所需的样本常数。

若改从 $\mathcal G$ 均匀无放回抽 $K\to\infty$ 个，则以趋于 1 的概率

$$
D_{\rm del}\asymp\sqrt{\min(K/L,1)},\qquad
 D_{\rm free}\asymp\min(K/L,1).
$$

由[反推共同余数篇第 3 节](GOLDBACH-LOSS-INVERSE.md)有对应的最少删点界和 $\sum_{N\in\mathcal A}F(N)\ll K$，再用 (2) 的平均度和距离至多 1 即得。

**使用边界。** 如果目标原本没有分拆，它给图增加零条边。上述合格条件不能由测量本身补出。最优检验可能已依赖全部配对关系，本篇没有给从 $N$ 直接实现这些检验的高效电路，也没有给出哥德巴赫猜想的逐点证明。
