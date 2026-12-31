# 全部真约数都看得见时，素数幂还能造成多大歧义

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[22　因子取整与临界精度](../INDEX.md#t22)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [整除总数](DIVISOR-TOTALS.md) · [半素数链](SEMIPRIME-CHAINS.md) · [高次素数幂与窗口](PRIME-POWER-WINDOWS.md)

**结论。** 只知道每个真约数的整批计数，可以精确算出素数个数加上所有高次素数幂的 $1/j$ 权重。用循环上的间距构造可见，这个修正项给出的最坏误差只差一个有界整数。最多四个素因子时，连取整后的最大差值也能精确写出。本文是纸面推导，未作 Lean 核验。

**来源。** [官方三重有序分解计数](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/c6a5a42cd0b842eec733443a0beacaa839792dba/lean/Conjectures/Goldbach/ExploreTau3ExactTripleFactorizationCount.lean#L111-L120)把约数和展开为三元组。素性证书仓库的 `Coverage.rare`通过首次越界的素数幂为例外计数。这里把有序分解推广到任意长度，逐项消去含不同底数的合数，再单列每个指数的素数幂。两处原定理都没有声称下述恢复公式。

## 1. 一个真约数恒等式

记 $b_j(d)$ 为把 $d$ 写成 $j$ 个大于 1 的整数的有序乘积的方法数，$b_0(1)=1$，$d>1$ 时 $b_0(d)=0$。定义

$$
\lambda(d)=\sum_{j=0}^{\Omega(d)}\frac{(-1)^j}{j+1} b_j(d).
$$

例如 $\lambda(1)=1$，不同素数 $p,r$ 给出 $\lambda(p)=-1/2$，$\lambda(p^2)=-1/6$，$\lambda(pr)=1/6$。对任何整数 $q>1$，

$$
\boxed{\displaystyle
\sum_{\substack{d\mid q\\d<q}}\lambda(d)=
\begin{cases}
1/j & q=p^j,\ p\text{ 为素数},\ j\ge1,\\
0 & q\text{ 含至少两个不同素因子}.
\end{cases}}
\tag{1}
$$

**证明。** 给 $d$ 的有序分解末尾加上最后一项 $q/d>1$，左边成为 $\sum_{i\ge1}(-1)^{i-1}b_i(q)/i$。对 $q=\prod_{\nu=1}^s p_\nu^{e_\nu}$，设

$$
B=\prod_{\nu=1}^s(1-X_\nu)^{-1}-1.
$$

在 $B^i$ 中，单项式 $\prod X_\nu^{e_\nu}$ 的系数正是 $b_i(q)$，因为每个因子对应一组非全零的指数。因此所求等于该单项式在

$$
\log(1+B)=\sum_{\nu=1}^s\sum_{j\ge1} X_\nu^j/j
$$

中的系数。这里只在有理系数形式幂级数中算固定次数，所有取系数的和都有限。右边没有混合单项式，故得 (1)。

## 2. 只用每个模数的一个总数

固定 $0<\alpha<1/2$，记 $K=\lceil1/\alpha\rceil-1$。令 $M$ 充分大，$\mathcal Q$ 为 $[M/2,M)$ 中不带小于 $M^\alpha$ 的素因子的整数。每个 $q\in\mathcal Q$ 有 $\Omega(q)\le K$。这包括 $1/\alpha$ 为整数的边界，因为 $q<M$。

取 $M^{1-\alpha}\le D<M/2$。于是 $q$ 的所有真约数都不超过 $D$，而 $q$ 本身都大于 $D$。对任意 $\mathcal A\subseteq\mathcal Q$，记 $N_j(\mathcal A)$ 为其中恰为素数 $j$ 次幂的数的个数，$P=N_1$。求和 (1) 得

$$
\boxed{\displaystyle
V(\mathcal A)=\sum_{d\le D}\lambda(d) F_{\mathcal A}(d)
=P(\mathcal A)+\sum_{j=2}^K\frac{N_j(\mathcal A)}{j}.}
\tag{2}
$$

这里 $F_{\mathcal A}(d)$ 为 $d$ 的倍数个数。只要输入都平方自由，就由 $V$ 精确恢复素数个数。更一般地，只需单独核对各次幂的计数，其他含平方因子的合数只要有两个不同素因子就已在 (1) 中消掉。

## 3. 最大差值和循环构造

简记 $N_j=N_j(\mathcal Q)$。对 $2\le j\le K$，底数为 $[(M/2)^{1/j},M^{1/j})$ 内的素数。固定 $\alpha$ 后这些区间最终全在 $M^\alpha$ 以上，且彼此不相交。沿用[总数篇](DIVISOR-TOTALS.md)的 $\Delta(D)$，即在所有整除总数相同的两批子集之间，素数个数可能相差的最大值。则

$$
\boxed{\displaystyle
\sum_{j=2}^K\left\lfloor\frac{N_j}j\right\rfloor
\le\Delta(D)\le
\left\lfloor\sum_{j=2}^K\frac{N_j}j\right\rfloor.}
\tag{3}
$$

上界直接来自 (2) 和整数性。下面给出每个指数的独立构造。取同一指数 $j$ 的 $j$ 个不同底数 $p_1,\dots,p_j$，把标号按顺序排成一个有方向的圆。对每个非空位置集 $S$，令 $g_i(S)$ 为从 $i\in S$ 沿正向走到下一个选中位置的步数。若 $S$ 只有一项，步数为 $j$。定义

$$
q_S=\prod_{i\in S}p_i^{g_i(S)} .
$$

所有步数之和为 $j$，所以每个数在 $[M/2,M)$ 中，是恰有 $j$ 个带重数素因子的合数。由素因子支撑可读出 $S$，这些数彼此不同。把奇数大小的 $S$ 放在一侧，偶数大小的非空 $S$ 放在另一侧。

**核对任意 $1<d\le D$。** 若它出现，写 $d=\prod p_i^{u_i}$，必须有 $\sum u_i<j$，否则不可能是真约数。对每个 $u_i>0$，$d\mid q_S$ 的要求正好是选中位置 $i$，随后 $u_i-1$ 个位置不选。这些要求若矛盾，则两侧都没有。若相容，至多指定了 $\sum u_i<j$ 个位置。翻转一个自由位置，仍有至少一个强制选中的位置，因此非空条件保留，奇偶性翻转。两侧的 $d$ 倍数个数完全相同。

奇数侧有 $2^{j-1}$ 个数，偶数侧少一个。在偶数侧另加一个 $[M/2,M)$ 内的素数，既补齐 $d=1$ 又不改变其他计数。由此每用 $j$ 个不同底数，可以造成 1 个素数的差值。对各个 $j$ 分别分组，所有组所用底数不重合，新加素数也各不相同。由[素数定理，Kumchev 讲义定理 1](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=9)，区间中有 $\gg M/\log M$ 个素数，足够供应全部 $O_\alpha(\sqrt M)$ 组。这就证明下界。

两界相差至多 $K-2$。特别地，

$$
\Delta(D)\sim (1-1/\sqrt2)\frac{\sqrt M}{\log M},
$$

因为 $N_2/2$ 给出主项，$j\ge3$ 的总量为 $O_\alpha(M^{1/3})$。这和[半素数链](SEMIPRIME-CHAINS.md)中 $D=\frac12 M^{1-\alpha}$ 时至少 $M/\log^2 M$ 量级的差值相差很大。参见[真约数上限附近的过渡范围](DIVISOR-ENDPOINT.md)。

## 4. 至多四个素因子时的精确最大值

若 $2\le K\le4$，缺少的 $N_j$ 置零。则

$$
\boxed{\displaystyle
\Delta(D)=\left\lfloor N_3/3\right\rfloor+
\left\lfloor N_2/2+N_4/4\right\rfloor.}
\tag{4}
$$

**上界。** 令 $s_j=N_j(\mathcal A)-N_j(\mathcal B)$。由 (2)，$s_2/2+s_3/3+s_4/4$ 是整数。乘以 12 再模 3，知 $3\mid s_3$。所以三次幂的差额须单独取整，另外两种幂合起来取整。取绝对值即得上界。

**下界。** 第 3 节已经提供各自取整的部分。只在 $N_2$ 为奇数并且 $N_4\bmod4$ 至少为 2 时还需增加 1。此时尚余两个不同四次幂底数 $a,b$ 和一个平方底数 $s$。另取一个未使用的素数 $r\in[M/2,M)$，将下列两组分别并入原来全合数的一侧和含素数的一侧，

$$
\mathcal A_0=\{a^4,b^4,a^2b^2,abs,s^2\},\qquad
\mathcal B_0=\{a^3b,ab^3,a^2s,b^2s,r\}.
$$

这里 $abs$ 表示 $a\cdot b\cdot s$。每个合数都是 $a^4,b^4,s^2$ 的加权几何平均，故都落在指定区间。两组各有五个数。下表逐项列出所有可能出现的非平凡真约数，每列的数值对两组相同。

| 约数 | $a$ | $b$ | $s$ | $a^2$ | $b^2$ | $ab$ | $as$ | $bs$ | $a^3$ | $b^3$ | $a^2b$ | $ab^2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 两组各自的倍数个数 | 3 | 3 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 |

故可再增加 1 个素数差值，得到 (4)。当 $K=3$，这给出的正是 $\lfloor N_2/2\rfloor+\lfloor N_3/3\rfloor$，没有混合取整的增益。

## 5. 回到指定偶数

取全部满足 $M-q$ 为素数的 $q\in\mathcal Q$ 作为 $\mathcal A$，其中 $M$ 为充分大的偶数。则

$$
G(M)=V(\mathcal A)-
\sum_{j=2}^K\frac1j
\#\{p\in\mathbb P:M/2\le p^j<M,\ p\ge M^\alpha,\ M-p^j\in\mathbb P\}.
$$

因此 $V(\mathcal A)>\sum_{j=2}^KN_j/j$ 就足以确认分拆存在，若知道实际高次幂行数还可进一步降低门槛。这个判据仍然需要估计真实素数端点的整除总数。第 3、4 节的最大差值允许任意选择补数，不能直接当作对真实分拆的下界或上界。它也不限制[递推篇](ORDERED-DIVISORS.md)使用按区间细分的数据。
