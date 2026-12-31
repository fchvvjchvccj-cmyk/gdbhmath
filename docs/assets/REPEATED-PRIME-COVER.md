# 反复命中的素数怎样限制整段覆盖

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[16　带噪预测与覆盖数](../INDEX.md#t16)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [只命中一次的素数](PERMUTATION-OBSTRUCTION.md) · [覆盖数的同阶上下界](WINDOW-COVERING-NUMBERS.md) · [耦合长度](COUPLING-SCALES.md)

**问题。** 当观测误差为常数乘 $1/k$，只命中一次的素数给出的覆盖代价为 $\exp(c k\log\log k/\log k)$。这里利用 $p\le k$ 的重复命中，把指数再提高一个 $\log\log k$ 因子。关键是固定一条有代表性的可行样本，让第二条样本的每个素数都受第一条的非空行集合约束。以下为纸面推导。

## 1. 结论和用到的素数

取[共享随机余数模型](GOLDBACH-INCREMENT-PROCESS.md)的 $G=(G_1,\ldots,G_{2k})$，$k\to\infty$，$u=\log k$，$\ell=\log u$。任给至多 $N$ 个确定向量的集合 $\mathcal V\subset\mathbb R^{2k}$，有绝对常数 $c>0$ 使

$$
\boxed{\quad
\Pr\left(\min_{x\in\mathcal V}\|G-x\|_\infty\le1/(4k)\right)
\ll u^{-1/4}+N\exp\left(-c\frac{k\ell^2}{u}\right).
\quad}
\tag{1}
$$

固定奇偶，取 $j_0+2i$，$0\le i<k$ 为有效位置。设

$$
z=32k\ell/u,\qquad \mathcal P=\{p:z<p\le k\},\qquad
s_p=\lfloor k/p\rfloor,\qquad \lambda=\sum_{p\in\mathcal P}1/p .
$$

各 $p$ 在有效位置上命中一个独立均匀的类 $U_p\bmod p$。每个类在窗口中有 $s_p$ 或 $s_p+1$ 行。由素数定理把 $(z,k]$ 拆成倍长区间，完整区间个数 $\asymp\log(k/z)\asymp\ell$，每段倒数和 $\asymp1/u$。因此

$$
\lambda\asymp\ell/u,\qquad
S=\sum_{p\in\mathcal P}s_p\asymp k\ell/u,\qquad
1\le s_p\le u/(32\ell).
\tag{2}
$$

第二个关系也可由 $k/(2p)\le s_p\le k/p$ 直接得到。

## 2. 已知哪些行非空，能容纳多少条等差数列

记 $U$ 为至少有一个带内素数命中的行集合。对每个 $p$，令

$$
D_p(U)=\frac1p\,\#\{a\bmod p:\{0\le i<k:i\equiv a\bmod p\}\subseteq U\}.
$$

该量是独立重抽一次 $p$ 的命中类时，全部命中仍留在 $U$ 内的条件概率。这里先在原样本上估计

$$
\mathbb E D_p(U)\le 1/p+\lambda^{s_p}.
\tag{3}
$$

固定候选类 $a$。若 $U_p=a$，其概率为 $1/p$。否则该类最初 $s_p$ 行必须全由其他素数覆盖。每个 $q\ne p$ 至多覆盖其中一行，因为行差为 $pj$ 且 $0<|j|<s_p<z<q$。为这些行各指定一个不同的命中素数，独立性给出各 $1/q$ 的乘积，再放开互异限制求和，得到 $\lambda^{s_p}$。将各类取平均得 (3)。

充分大的 $k$ 有 $\lambda\le u^{-3/4}$ 且 $1/p\le k^{-1/2}\le e^{-3\ell s_p/4}$。称 $D_p(U)>e^{-\ell s_p/2}$ 的素数为例外。由 (3) 和 Markov 不等式，

$$
\Pr(p\text{ 例外})\le 2e^{-\ell s_p/4}\le 2u^{-1/4}.
$$

对例外素数的 $s_p$ 之和再用一次 Markov 不等式，可知除去概率至多 $4u^{-1/4}$，例外的总权重不超过 $S/2$。称余下为好样本。无须假设不同 $D_p$ 独立。对每个好样本，

$$
\prod_{p\in\mathcal P}D_p(U)\le e^{-\ell S/4}
\le \exp(-c k\ell^2/u).
\tag{4}
$$

## 3. 用好样本控制同一球里的所有样本

固定带外余数和奇偶，固定球心 $x$，半径取 $1/(4k)$。若球中没有好样本，其能覆盖的好样本概率为零。否则任选一个球内好样本作参照，其非空行集合记为 $U$。在 $i\notin U$ 的有效行上，参照值就是带外乘积 $B_i\ge2C_2>1$。

若另一个同球样本有 $p\in\mathcal P$ 命中这样的行，则该行增幅至少为 $B_i/(p-2)>1/k$，超过球直径 $1/(2k)$，矛盾。由此，另一个样本中每个 $p$ 的全部命中都须落在固定的 $U$ 中。给定带外余数后，各素数独立取类，满足这些要求的条件概率就是 (4) 左边。

这里仅用参照样本选定一个集合。计算概率时没有再以抽到参照样本或落在球中为条件。在带外余数固定后，带内只有有限多个配置，可按固定顺序选取参照。对 $N$ 个球取并集，再加回一次坏样本概率，得到 (1)。

**可复用之处。** 在其他乘积模型中，只要各因子只会抬高数值，单个命中的最小增幅超过球直径，且其余因素固定后各类仍独立均匀，以上“空行不能被新命中”的步骤仍成立。要更换行集或模数族，需单独验证 (3) 中同一干扰源不能覆盖两行的条件。
