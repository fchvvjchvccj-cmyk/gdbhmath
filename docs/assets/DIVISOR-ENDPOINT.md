# 从全部真约数退回一点，误差为什么按宽度的平方增长

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[26　一般整除模型的碰撞](../INDEX.md#t26)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [最大差值的定义](DIVISOR-TOTALS.md) · [半素数链](SEMIPRIME-CHAINS.md) · [真约数与素数幂](PROPER-DIVISOR-POWERS.md)

**用途。** 固定 $0<\alpha<1/2$，记 $z=M^\alpha$，$H=M/z$，$L=\log M$。取 $[M/2,M)$ 中最小素因子至少为 $z$ 的整数集 $\mathcal Q$。当模数上限 $D$ 达到 $H$ 时，所有真约数都可见。把 $D$ 从 $H$ 向下调一个相对宽度 $\eta$，有多大影响？以下是纸面推导，未作 Lean 核验。

## 1. 一段可以定阶的过渡范围

固定 $A>0$。对充分大的 $M$ 及 $L^{-A}\le\eta\le1/2$，令 $D=(1-\eta)H$。用 $\Delta(D)$ 表示在 $1\le d\le D$ 的所有整除总数都相同的两批 $\mathcal Q$ 子集之间，素数个数能相差的最大值。则

$$
\boxed{\displaystyle
\Delta((1-\eta)H)\asymp_{\alpha,A}\frac{\eta^2 M}{L^2}.}
\tag{1}
$$

若只取每个 $M-q$ 都为素数的子集，$M$ 偶，下面的上界证明还给出更小的估计误差。令 $U_M=W(M)M/L^2$，$W(M)=\prod_{\ell\mid M,\ \ell\ {\rm prime}}(1-1/\ell)^{-1}$。沿用[真约数篇](PROPER-DIVISOR-POWERS.md)的系数 $\lambda(d)$，记

$$
V_D(\mathcal A)=\sum_{d\le D}\lambda(d) F_{\mathcal A}(d).
$$

对这类真实素数端点的输入，有

$$
\left|P(\mathcal A)-V_D(\mathcal A)\right|
\ll_{\alpha,A} \frac{\eta^2 U_M}{L}+\frac{\sqrt M}{L}.
\tag{2}
$$

式 (1) 的下界不要求 $M-q$ 是素数，不能转用于 (2)。

## 2. 上界的两个宽度因子

由[真约数篇式 (2)](PROPER-DIVISOR-POWERS.md)，$V_H$ 与素数个数相差 $O_\alpha(\sqrt M/L)$。若某个 $d\in(D,H]$ 整除一行 $q$，写 $q=ad$，必有

$$
z\le a<\frac{z}{1-\eta}\le2z .
$$

由于 $a>1$ 的所有素因子均至少为 $z$，$a$ 本身是素数。由[带误差的素数定理，Kumchev 讲义定理 1](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=9)，该区间中的素数至多 $O_{\alpha,A}(\eta z/L)$ 个。这里用到 $\eta\ge L^{-A}$。第一个宽度因子来自这个范围。

固定 $a$，变量 $d$ 所在区间长度至多为 $\eta H$，给出第二个宽度因子。对 $J=\lfloor M^{\alpha/12}\rfloor$ 以下的每个素数 $s$，禁用 $d\equiv0\bmod s$。若还要求 $M-ad$ 是素数，再禁用 $d\equiv Ma^{-1}\bmod s$，将 $M-ad\le J$ 的行单列。与[总数篇第 2 节](DIVISOR-TOTALS.md)相同，一维、二维上界筛分别给出

$$
\#\{d\}\ll_{\alpha,A}\eta H/L,\qquad
\#\{d:M-ad\in\mathbb P\}\ll_{\alpha,A} W(M)\eta H/L^2.
$$

两处的 $J^6+J$ 都可吸收，因为 $\alpha/2<1-\alpha$，$\eta$ 至少是固定对数负幂。每个 $d$ 的因子数有界，所以 $|\lambda(d)|\ll_\alpha1$。乘上可能的 $a$ 的数目，就是 $|V_H-V_D|$ 的上界。一般输入得 $O_{\alpha,A}(\eta^2 M/L^2)$，足以吸收素数幂误差，对两批输入相减即得 (1) 的上界。另一种输入得到 (2)。

## 3. 下界，给原来的两臂各加两个窄层

用[半素数链第 2 节的平衡选边引理](SEMIPRIME-CHAINS.md)。令 $T=\sqrt{3M/4}$，$g=6/5$，$R_j=Tg^j$，$S_j=Tg^{-j}$。选最大整数 $J_0\ge0$ 使 $R_{J_0}\le27H/40$。固定 $\alpha<1/2$ 时最终 $J_0\ge1$，且

$$
9H/16<R_{J_0}\le27H/40,\qquad S_{J_0}\ge10z/9 .
$$

对每一臂，从外向内先放两层素数

$$
\begin{aligned}
E &: ((1-\eta/2)H,(1-\eta/3)H),\\
B &: ((1+\eta/12)z,(1+\eta/6)z).
\end{aligned}
$$

然后依次接上 $R_{J_0},S_{J_0},\ldots,R_1,S_1,R_0$，这些符号仍表示取 $(X,1.01X)$ 内的素数。两臂同一尺度的素数平分，最后把两个 $R_0$ 层相连。

**检查位置。** $E$ 中每个素数都大于 $D$，且最小端点至少为 $3H/4>1.01R_{J_0}$。$B$ 的最大端点至多 $13z/12<S_{J_0}$，所有层互不相交。两窄层的乘积大于 $M/2$，且

$$
(1-\eta/3)(1+\eta/6)<1 .
$$

从 $B$ 到 $R_{J_0}$ 的乘积在 $9M/16$ 与 $(13/12)\cdot1.01\cdot(27/40)M$ 之间，后者小于 $M$。其余各段按原链的计算都落在 $[M/2,M)$。

**检查容量。** 由第 2 节同一素数定理，两个窄层分别有 $\gg_{\alpha,A}\eta H/L$ 和 $\gg_{\alpha,A}\eta z/L$ 个顶点。它们之间有 $\gg_{\alpha,A}\eta^2 M/L^2$ 条可选边。第二层到第三层则有 $\gg_{\alpha,A}\eta M/L^2$ 条，内部各段有 $\gg_\alpha M/L^2$ 条。因而可以在每段同时选择

$$
K=\left\lfloor c_{\alpha,A}\eta^2 M/L^2\right\rfloor
$$

条边，使每个内部顶点的左右度数相同。各段交替着色。共有奇数段，在边数少的一色补入 $K$ 个不同的区间素数。两个外端都大于 $D$，其余顶点对两色的贡献相同。与[半素数链第 4 节](SEMIPRIME-CHAINS.md)相同，所有整除总数相等而素数个数相差 $K$。式 (1) 得证。

## 4. 哪些精度仍未确定

若 $\alpha$ 取[总数篇](DIVISOR-TOTALS.md)的范围，$k\ge2$，$\gamma=1-1/k$，那么对 $M^\gamma\le D\le H/2$，由 (1) 取 $\eta=1/2$ 的下界及总数篇在 $D=M^\gamma$ 的上界，配合 $\Delta(D)$ 随 $D$ 不增，可知整个区间上 $\Delta(D)\asymp_{k,\alpha}M/L^2$。

再往上，(1) 给出了直到 $\eta=L^{-A}$ 的变化。当 $D\ge H$ 且 $D<M/2$，由[真约数篇](PROPER-DIVISOR-POWERS.md)知差值只有 $\asymp\sqrt M/L$。本篇没有定出 $\eta$ 比所有固定对数负幂都小且仍为正时的完整过渡规律。尤其不能把 $\eta=0$ 代入 (1)。

下表汇总一般子集的最大差值。取 $k=\lceil1/\alpha\rceil-1$，$\delta_0$ 如[总数篇第 1 节](DIVISOR-TOTALS.md)。最小模数一行用总数篇在 $\delta=\delta_0$ 的下界、单调性和 $|\mathcal Q|\ll_\alpha M/L$。所有行只给每个模数的整批总数。

| 模数上限 $D$ | $\Delta(D)$ 的量级 |
| --- | --- |
| $1\le D\le M^{\gamma-\delta_0}$ | $M/L$ |
| $D=M^{\gamma-\delta}$，$0\le\delta\le\delta_0$ | $(M/L)(\delta^{k-1}+1/L)$ |
| $M^\gamma\le D\le H/2$ | $M/L^2$ |
| $D=(1-\eta)H$，$L^{-A}\le\eta\le1/2$ | $\eta^2M/L^2$ |
| $H\le D<M/2$ | $\sqrt M/L$ |

在未定阶的窄区间 $0<\eta<L^{-A}$，单调性仍给出 $\sqrt M/L\ll_\alpha \Delta(D)\ll_{\alpha,A}M/L^{2+2A}$。表中相邻已知区间若共享端点，两条估计在该处相符。
