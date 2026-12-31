# 只命中一次的素数能排出多少种可区分的窗口

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [耦合长度](COUPLING-SCALES.md) · [用小素数余数限制长度](PRIME-RESIDUE-RECOVERY.md) · [随机余数模型](GOLDBACH-INCREMENT-PROCESS.md)

**用途。** 给定至多 $N$ 条确定数列，随机余数模型能否以指定逐项误差落在其中某一条附近？下面先证明一个与算术起点无关的覆盖界，再取 $N\le X$。关键是同时计算哪些行被单个素数命中，以及这些素数如何在行之间排列。本文为纸面推导，未作 Lean 核验。

## 1. 结论

令 $k\to\infty$，$\tau=e^{-b}/(10^4k)$，$0\le b\le\infty$，$\beta=\min(b,\log k)$，$u=\log k$，$\ell=\log u$。对独立余数模型的 $G=(G_1,\ldots,G_{2k})$，任取至多 $N$ 个确定向量的集合 $\mathcal V\subset\mathbb R^{2k}$，有绝对常数 $c>0$ 使

$$
\boxed{\quad
\Pr\left(\min_{x\in\mathcal V}\|G-x\|_\infty\le\tau\right)
\ll\frac{u}{k}+N\exp(-c\Phi),\qquad
\Phi=\frac{k(1+\beta)(\ell+\beta)}{u}.
\quad}
\tag{1}
$$

这里 $N$ 可以随 $k$ 变化，$\mathcal V$ 在抽样前给定。第一项只计一次。特别地，只要 $\log N\le c\Phi/2$，任意取值于 $\mathcal V$ 的随机向量即使和 $G$ 依赖，也不能以不趋零的概率做到整段逐项接近。

## 2. 独立素数在有效位置上的分配

给定奇偶，取 $j_0+2i$，$0\le i<k$ 为有效位置。如[预测总览](PREDICTION-RISK.md)，固定一切带外余数，令 $B_i\ge2C_2>1$ 表示这些余数给出的有效值。考虑素数带

$$
\mathcal P=\{p:k<p\le T\},\qquad T=2k\exp(\beta/8).
$$

每个 $p$ 至多命中一个有效位置，命中指定一行的概率为 $1/p$，不命中的概率为 $1-k/p$。这对不同素数独立。写

$$
\lambda=\sum_{p\in\mathcal P}1/p\asymp\frac{1+\beta}u,\qquad
\lambda\le\log(9/8)+o(1).
$$

第一式把区间拆成 $[2^j k,2^{j+1}k]$，用素数定理估计完整区间，最后一段用完整区间作上界。这里至少有一个完整区间。第二式由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)取对数，因 $\log T/u\le 9/8+o(1)$。

记 $E$ 为空行数，$S$ 为恰被一个带内素数命中的行数。对一行计算后求和，

$$
\mathbb E E=k\prod_{p\in\mathcal P}(1-1/p)
=k e^{-\lambda+O(1/k)},\qquad
\mathbb E S=(\mathbb E E)\sum_{p\in\mathcal P}\frac1{p-1}\asymp k\lambda.
$$

两者方差均为 $O(k\lambda)$。逐个揭示素数的去向，取行数对已揭示信息的条件期望。相邻两步之差条件均值为零，故这些差两两正交。揭示当前素数时，与令它不命中相比，任何一个行数最多变动 2。取未揭示部分的相同抽样再平均，此差仍至多 2。新条件期望在给定过去时的方差至多是它相对“不命中”取值的均方差，即 $4k/p$。累加即得所述方差界。

于是除去概率 $O(1/(k\lambda))=O(u/k)$ 后，存在绝对常数 $c_1,C_1>0$ 使

$$
E\ge k/2,\qquad c_1 k(1+\beta)/u\le S\le C_1 k(1+\beta)/u .
\tag{2}
$$

## 3. 先决定哪些行非空，再决定行上的素数

进一步给定带内哪些素数有命中，以及所有被至少两个素数命中的行和这些行的完整分配。于是还剩 $S$ 个不同的素数，须放入剩余 $K=E+S$ 行，每行至多一个。给定这些信息，所有

$$
(K)_S=K(K-1)\cdots(K-S+1)
$$

种单射等概率。理由是固定命中素数集合后，每个素数的行号都独立均匀，补足上述分配的条件恰为单射。事件 (2) 也已由这些信息决定。

固定一个候选向量 $x$。某个剩余行若为空，值为 $B_i$，若收到 $p$，值为 $B_i e^{w_p}$。两者至少相差 $1/T>2\tau$。因此只要拟合成功，每一剩余行是否为空已由 $x$ 和 $B_i$ 唯一决定。如果拟合要求的非空行数不等于 $S$，成功概率为零。

对每个要求非空的行，两个允许权重之差至多 $2\tau$，因为 $B_i\ge1$ 且指数函数在非负实轴上的导数至少为 1。由 $|w'(t)|\ge T^{-2}$，可用素数数目至多

$$
M=1+2\tau T^2\le1+0.0008 k e^{-3\beta/4}
\le 0.01 k e^{-3\beta/4}
$$

对充分大的 $k$ 成立。最后一步用 $k e^{-3\beta/4}\ge k^{1/4}$。忽略行间冲突，成功的单射最多 $\min(S,M)^S$ 种。在 (2) 上，成功条件概率至多

$$
\frac{\min(S,M)^S}{(K)_S}\le
\left(\frac{2\min(S,M)}{k}\right)^S .
$$

- 若 $\beta\le\ell$，由 $S$ 的上界，$\log(k/(2S))\ge\ell-\log(1+\ell)-O(1)\gg\ell$。
- 若 $\beta>\ell$，由 $M$ 的上界，$\log(k/(2M))\ge3\beta/4$。

再用 (2) 中 $S$ 的下界，两个范围的条件概率均至多 $e^{-c\Phi}$。在同一个条件空间内对全部 $N$ 条数列取并集，再把 (2) 失败的概率加回一次，得到 (1)。

## 4. 真实整数的直接推论

任取 $J\subseteq(X/2,X]$ 和一个按 $n\in J\cap\mathbb Z$ 确定的 $2k$ 维向量 $V(n)$。这包含奇异级数、三角和增量和无权分拆数的归一化窗口。只要 $\Phi\ge C\log X$，$C$ 足够大，取 $\mathcal V=\{V(n)\}$ 即得

$$
\Pr(\|G-V(n)\|_\infty\le\tau)=o(1)
$$

对任意耦合成立，不用对 $n$ 的分布作假设，也没有用到真实分拆数的解析估计。若 $\tau=k^{-1-\delta}$、$\delta>0$ 固定，则 $\Phi\asymp_\delta k\log k$。这给出 $k\ge C_\delta\log X/\log\log X$ 的障碍，和[耦合尺度篇](COUPLING-SCALES.md)的可行长度同阶。

本界针对覆盖整段的上确界误差。若只比较平均值或一个加权和，行的排列可能不再可分辨，不能直接用此计数。
