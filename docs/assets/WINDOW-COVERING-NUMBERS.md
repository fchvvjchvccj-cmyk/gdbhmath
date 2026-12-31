# 覆盖大多数分拆窗口需要多少条代表数列

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-w)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [重复命中](REPEATED-PRIME-COVER.md) · [单次命中](PERMUTATION-OBSTRUCTION.md) · [整段耦合](COUPLING-SCALES.md)

**结论。** 模型中给定固定的成功比例，所需代表数列条数的对数可以确定到常数倍。低精度的下界来自一批反复命中的素数，高精度的下界来自只命中一次的素数。上界可用同一套代表数列覆盖模型和大多数整数样本。下文为纸面推导，未作 Lean 核验。

## 1. 数值窗口的覆盖数

对长 $2k$ 的随机向量 $V$、$0<\rho<1$，定义

$$
N_\rho(V,\tau)=\min\left\{\#\mathcal V:
\Pr\left(\min_{x\in\mathcal V}\|V-x\|_\infty\le\tau\right)\ge\rho\right\}.
$$

允许中心取任意确定实向量。取 $k\to\infty$，$u=\log k$，$\ell=\log u$，固定 $A>0$，令

$$
0\le b\le Au,\qquad \tau=e^{-b}/(10^4k),\qquad m=\ell+\min(b,u).
$$

对于[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的共享随机余数列 $G$，每个固定 $\rho\in(0,1)$ 都有

$$
\boxed{\qquad
\log N_\rho(G,\tau)\asymp_{A,\rho}\frac{k m^2}{u}.
\qquad}
\tag{1}
$$

例如 $\tau=1/(10^4 k)$ 时对数条数为 $\asymp k(\log\log k)^2/\log k$。若误差为 $k^{-1-\delta}$，$\delta>0$ 固定，则对数条数为 $\asymp_\delta k\log k$。结论针对固定正比例，所给上界构造实际覆盖概率趋于 1。

**下界。** $b\le\ell$ 时用[重复命中篇式 (1)](REPEATED-PRIME-COVER.md)，有 $m\asymp\ell$。$b>\ell$ 时用[单次命中篇式 (1)](PERMUTATION-OBSTRUCTION.md)，有 $1+\min(b,u)\asymp m$。两者合并给出更强的统一形式，对任意至多 $N$ 个中心，

$$
\Pr\left(\min_x\|G-x\|_\infty\le\tau\right)
\ll u^{-1/4}+N e^{-c k m^2/u}.
\tag{2}
$$

覆盖概率上界 (2) 也允许 $b>Au$，包括 $\tau=0$。在半径 $2\tau$ 时 (2) 仍成立，常数可减小。若 $b\le 2\ell$，仍在重复命中篇的半径内。若 $b>2\ell$，将单次命中篇的 $b$ 减去 $\log 2$ 即可。

## 2. 代表数列的构造

令

$$
z=k\ell/u,\qquad T=k e^b u^4,\qquad a=\tau/(C_A u),
$$

其中 $C_A$ 充分大。完整记录 $p\le z$ 的余数，含奇偶性。由素数定理，这一步最多有 $\exp(O(z))$ 种取值。另对每个有效位置 $j_i=j_0+2i$，$0\le i<k$，记录两个非负整数

$$
N_i=\sum_{z<p\le T}\mathbf1_{p\mid r+j_i},\qquad
Q_i=\left\lfloor a^{-1}\sum_{\substack{z<p\le T\\p\mid r+j_i}}w_p\right\rfloor.
$$

用已知小素数乘积乘上 $\exp(aQ_i)$ 作为代表值，其他行置零。记 $S=\sum_iN_i$。给定奇偶，单个 $p$ 在 $k$ 行上的命中数只取 $\lfloor k/p\rfloor$ 和 $\lceil k/p\rceil$，均值 $k/p$，方差至多 $k/p$。各素数相互独立，故

$$
\mathbb E S=k\sum_{z<p\le T}1/p\ll_A k m/u,\qquad
\operatorname{Var}S\le\mathbb E S .
$$

倒数和用倍长区间，段数 $O(b+\ell)=O_A(m)$，每段至多 $O(1/u)$。取 $H_*=\lceil C_A'km/u\rceil$，其中 $C_A'$ 充分大。由 Chebyshev 不等式，$S\le H_*$ 的概率趋于 1。

**计算条数。** 允许一切满足 $\sum_iN_i\le H_*$ 的非负整数列，共 $\binom{k+H_*}{H_*}$ 种。对给定计数，$Q_i\le 2N_i/(az)$，故代表数列条数的对数至多

$$
O(z)+H_*\log\left(e(1+k/H_*)\right)
+H_*\log\left(1+\frac2{az}\right)
\ll_A k m^2/u.
\tag{3}
$$

这里用 $1+2N_i/(az)\le(1+2/(az))^{N_i}$，以及 $\log(1+2/(az))=O_A(b+\ell)=O_A(m)$。计入不一定能由真实余数实现的组合只增大上界。

## 3. 一次控制整段舍入误差

每行保留 $p\le T$ 的截断乘积均至多 $C_A'' u$，因为 $\log T=O_A(u)$，见 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)。单行记 $W=\sum_{p>T,\ p\mid r+j_i}w_p$。独立性和 $T w_p\le2$ 给出

$$
\log\mathbb E e^{TW}\le\sum_{p>T}\frac{e^{T w_p}-1}{p}
\ll T\sum_{p>T}1/p^2=O(1).
$$

先对有限乘积估计再用单调收敛即可。故各行 $W\le a$ 同时成立的失败概率为 $O(k e^{-Ta})=o(1)$，因为 $Ta=u^3/(10^4 C_A)$。在好样本上，舍去尾部和向下取整合计造成的数值误差至多 $C_A''u(e^a-e^{-a})\le\tau/2$，这里先选定充分大的 $C_A$。结合 (3) 得到 (1) 的上界。

## 4. 真实分拆数哪些地方也能用

取[预测总览第 3 节](PREDICTION-RISK.md)的整数样本和三个归一化输入，另设 $k\le L^D$，$L=\log X$，$D>0$ 固定。

**同一套中心给出上界。** 把 $N_i,Q_i$ 的整除条件换成 $n+j_i$。由[命中表篇式 (1)](PRIME-HIT-COUPLING.md)，一次比较一个或两个有效位置即可将 $S$ 的前两阶矩转到算术平均。具体地，对每对 $i,i'$ 先列出两种奇偶下的对应位置，并加入位置 1 来确定奇偶。$T\le k^{A+2}$，各项和乘积都至多 $O(T^2)$。$O(k^2)$ 个总变差误差乘这些多项式因子仍为 $o(1)$。所以仍有 $S\le H_*$ 以趋于 1 的概率成立。

对尾部先截至 $Y=k^{2A+12}$。每行 $T<p\le Y$ 上的超限事件用同一命中表比较，模型阈值取 $a/2$，全部行的误差仍为 $o(1)$。整数样本 $p>Y$ 的期望权重每行 $O(1/Y+L/H)$，对 $k$ 行取并集后有 $k(1/Y+L/H)/a=o(1)$，故这部分也不超过 $a/2$ 的概率趋于 1。最后在[增量过程篇第 2、4 节](GOLDBACH-INCREMENT-PROCESS.md)中取足够高的对数精度，真实列与奇异级数之差至多 $\tau/2$ 的概率趋于 1。这样 (3) 的同一套中心也覆盖真实输入，实际素数部分起算点非有效。

**整数下界要缩短窗口。** 当 $k\le c_{A,D}L/m$ 时，选 $B>D(1+A)+1$ 使 $\tau\ge L^{-B}$，再用[耦合尺度篇式 (2)](COUPLING-SCALES.md)。若整数列可用半径 $\tau$ 覆盖比例 $\rho$，模型列就能用同一套中心以半径 $2\tau$ 覆盖至少 $\rho-o(1)$ 的比例。由上面的 (2) 得相应下界。故这个范围内三种算术列也满足 (1)。

**逻辑边界。** 全部真实整数起点至多给出 $X$ 条序列，所以 (2) 限制了任何整段模拟的可能长度。反过来，共用少量中心无法保证不同分布在每个中心附近给出相近质量。可行的耦合仍须使用命中表比较等额外信息。这里的覆盖概率也不涉及某个指定偶数一定有素数分拆。
