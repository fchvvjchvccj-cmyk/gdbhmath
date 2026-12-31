# 把一整段真实增量与独立素数余数配在一起

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[17　增量过程与联合分布](../INDEX.md#t17)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [增量过程](GOLDBACH-INCREMENT-PROCESS.md) · [从数据读回余数](PRIME-RESIDUE-RECOVERY.md) · [分布下端点](TRIANGLE-LOWER-EDGE.md)

**结论。** 给定任意固定的精度指数 $B>0$，可对长达 $c_B\log X/\log\log X$ 的整段增量安排一个共同概率空间，使所有位置同时达到误差 $(\log X)^{-B}$，失败概率也至多为这个量级。证明的有限部分只比较素数在哪些位置整除，避免把全部素数的乘积当成一个可遍历的短周期。本文是纸面推导，真实增量部分使用[增量过程篇式 (2)](GOLDBACH-INCREMENT-PROCESS.md)，起算点非有效，未作 Lean 核验。

## 1. 命中表和长度范围

记 $L=\log X$，$J\subseteq(X/2,X]$ 为长 $H\ge X/R$ 的区间，$R$ 取[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)的参数。$n$ 在 $J$ 内的整数上均匀，$r_p$ 是相互独立的模 $p$ 均匀余数。对预先给定的 $h$ 个不同整数位移组成的集合 $I$，建立两张有限表

$$
A_p(n)=\{j\in I:p\mid n+j\},\qquad
A_p(r)=\{j\in I:p\mid r_p+j\},\qquad p\le Z .
$$

表的一项可以是空集。对每个素数，非空取值至多有 $\min(h,p)$ 个，每个非空取值指定起点的一个模 $p$ 余数。不同位移即便落在同一个类，也只算一次指定。

**有限引理。** 设 $Z=L^C$，$C>1$ 固定。存在 $c_C>0$，使得 $h\le c_C L/\log L$ 时，两张表的分布的总变差距离满足

$$
d_{\rm TV}\big(\mathcal L(A(n)),\mathcal L(A(r))\big)
\ll_C\exp(-c'_C L/\log L).
\tag{1}
$$

这里总变差距离取全部事件概率差绝对值的上确界。位移无须连续，也没有假设同一素数下不同位置的事件相互独立。

## 2. 只展开少数非空项

记 $N$ 为表中非空项的个数，$\mu=\sum_{p\le Z}\min(1,h/p)$。给定 $j$ 个不同素数及其各自的一个非空取值，中国剩余定理给出模这 $j$ 个素数之积的一个类。算术概率与独立余数概率相差 $O(1/H)$。特别地，在两种分布下分别有

$$
\mathbb E_r\binom Nk\le\frac{\mu^k}{k!},\qquad
\mathbb E_n\binom Nk\le\frac{\mu^k}{k!}+O((Zh)^k/H).
\tag{2}
$$

对任意事件取指示函数 $f$。给定表 $A$，令 $A_S$ 只保留 $S$ 内的项，其余全置空。若某些全空配置在真实表上不可能出现，先把 $f$ 在这些配置上任意延拓为 $0$ 或 $1$。在子集格上展开

$$
f(A)=\sum_{S\subseteq\{p:A_p\ne\varnothing\}}\Delta_S f(A),
\qquad \Delta_S f(A)=\sum_{T\subseteq S}(-1)^{|S|-|T|}f(A_T).
$$

保留 $|S|<k$。当 $N<k$ 时完全准确。当 $N\ge k$ 时，截断误差至多

$$
1+\sum_{j<k}2^j\binom Nj\le 2\cdot3^k\binom Nk.
$$

这是因为 $\binom Nj\le\binom Nk\binom kj$。每个保留项只在相应坐标非空时计入，绝对值至多 $2^{|S|}$。枚举它们的非空取值并用上面的同余误差，两个期望之差至多

$$
O\left(3^k\frac{\mu^k}{k!}+\frac{(6Zh)^k}{H}\right).
\tag{3}
$$

取 $k=\lfloor L/(16(C+2)\log L)\rfloor$，第二项小于 $X^{-1/2}$。要控制第一项，可把 $h$ 放大到 $h_*=\lfloor c_C L/\log L\rfloor$。因 $\log h_*\sim\log L$，由 [Mertens 乘积公式](https://dms.umontreal.ca/~andrew/Courses/Chapter2.pdf#page=16)取对数，

$$
\mu\le h_*+h_*\sum_{h_*<p\le Z}\frac1p\ll_C c_C L/\log L .
$$

选 $c_C$ 足够小使 $3e\mu/k\le1/2$，利用 $k!\ge(k/e)^k$ 即证 (1)。

## 3. 恢复奇异级数和真实增量

令 $h\le c_B L/\log L$，$I=\{1,\ldots,h\}$。记 $Z_n(j)=1+\Delta T(n+j)/n$、$G_j$ 如[增量过程篇](GOLDBACH-INCREMENT-PROCESS.md)。有一种保持这两列各自边缘分布的联合抽取办法，使

$$
\boxed{\qquad
\mathbb P\left(\max_{j\in I}|Z_n(j)-G_j|>L^{-B}\right)
\ll_B L^{-B}.
\qquad}
\tag{4}
$$

同样可以取 $I\subseteq[-L^A,L^A]$ 内至多 $h$ 个指定位置，常数可再依赖固定的 $A$。

**配对。** 取 $C=3B+10$、$Z=L^C$，将 $c_B$ 取为第 1 节对此 $C$ 允许的常数。对每张可能的有限表，按两分布概率的较小者让两边取同一张表，再分别分配剩余概率。这使表不同的概率等于 (1) 的总变差。给定表后分别按各自原来的条件分布补齐 $n$ 和所有 $r_p$。

**尾部。** 保留常数 $2C_2$ 和模 2 条件，只在整除增益 $\sum_{p\mid m,\ p>2}w_p$ 中删去 $p>Z$ 的项，两张表相等时得到完全相同的截断值。其绝对值为 $O(\log Z)$，因为 $\prod_{2<p\le Z}(1+1/(p-2))\ll\log Z$。对每个位置，独立余数下被删去的非负对数项期望为 $O(1/Z)$。算术一侧则至多为常数乘

$$
\sum_{Z<p\le2X}\frac1p\left(\frac1p+\frac1H\right)
\ll 1/Z+L/H.
$$

在所有位置上取并集，除去概率 $O(hL^{B+2}(1/Z+L/H))$，两边的每个对数尾项均至多 $L^{-B-2}$。因此恢复乘积的误差均为 $o(L^{-B})$。最后[增量过程篇式 (2)](GOLDBACH-INCREMENT-PROCESS.md)第一行配合 Markov 不等式，把算术一侧的 $\mathfrak S(n+j)$ 换成 $Z_n(j)$，即得 (4)。

**也可控制路径差。** 将 (4) 的 $B$ 换成 $B+2$ 后逐项求和，便可让 $(T(n+k)-T(n))/n$ 与 $B_k-B_0$ 在全部 $0\le k\le h$ 上同时达到 $O(L^{-B})$ 精度，相应减小长度常数即可。这里 $B_k$ 表示锯齿极限过程。

**边界。** (1) 对比离散的命中表，(4) 对比数值相近的概率。真实起点只有有限多个，连续极限的某些分量没有原子，不能把 (4) 加强解释为数值分布的总变差趋零。[余数恢复篇](PRIME-RESIDUE-RECOVERY.md)还给出对更长窗口的一种障碍。

**后续。** [耦合尺度篇](COUPLING-SCALES.md)按所需精度重新选择 (3) 中的截断参数。在逐项误差为 $1/(10^4 k)$ 时可把 $2k$ 项的可行范围延至 $k\le c L/\log\log L$。逐项误差为 $k^{-1-\delta}$、固定 $\delta>0$ 时，[覆盖数的下界](WINDOW-COVERING-NUMBERS.md)说明 $L/\log L$ 已是最佳长度量级。
