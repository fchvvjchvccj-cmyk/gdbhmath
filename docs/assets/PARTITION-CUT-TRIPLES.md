# 三元集非平凡匹配问题的全参数公式

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A64　分拆、区分与匹配极值](../five-research/A.md)

[统一压缩与传播](PARTITION-CUT-TWO-LAYERS.md) · [有限证书及重放](PARTITION-CUT-MATCHING-CORE.md) · [覆盖转移](PARTITION-CUT-COVER-TRANSFER.md) · [计算记录](../worklog/2026-12-28-partition-cuts.md)

## 1　结论和证明范围

设 $s\ge3,\ n\ge3s$。三元集族中没有 $s$ 条两两不交的边，且任意 $s-1$ 个点都无法命中全族。最大大小为

$$
\boxed{\max\{Q,A_2,H\}},\qquad
 \begin{aligned}
 Q&=\binom{3s-1}3,\\
 A_2&=\binom{2s-1}3+(n-2s+1)\binom{2s-1}2,\\
 H&=\binom n3-\binom{n-s+1}3-\binom{n-s-2}2+1 .
 \end{aligned}                                                      \tag{1}
$$

所有取等者恰是下面达到最大值的类型，允许置换点。并列时要保留每种。

* $Q$ 取定 $3s-1$ 点上的全部三元集。
* $A_2$ 取至少含固定 $2s-1$ 点中两点的全部三元集。
* $H$ 先取全部命中固定 $s-2$ 点的行。在余下点上，有两种尾族。一种为指定点 $e$ 与不含它的三元集 $X$，取 $X$ 和所有过 $e$ 且碰到 $X$ 的三元集。另一种取含固定三点中至少两点的全部三元集。证书中分别记为 `H` 和 `T`。

这也给出任意域上对应外幂问题的精确最大维数和全部等号，见第 5 节。集合版本对应 [Frankl 与 Kupavskii 的猜想 2](https://arxiv.org/pdf/1607.06126#page=4)的三元情形，这里用 $s$ 表示禁止的匹配大小。我们允许实际匹配数小于 $s-1$。每个给出下界的族都能取到 $s-1$ 条不交边，且没有 $s-1$ 点覆盖。前两类直接在指定点内给每行分配三点或两点即可。后一类先取一条尾行，再给完整点分配其余行。覆盖必须用到所有完整点，尾族单点盖不住。各类大小按命中指定点的个数计算。

本篇使用研究台 P1020 源码中的中间定理、有限证书和纸面推导。没有用[渐近证明](PARTITION-CUT-MATCHING-TRANSITION.md)中的稳定性预印本，也不把整个证明称作已由 Lean 检查。有限证书由本机独立程序逐项核验。下文给出将有限结果扩成无限参数的全部步骤。

## 2　有限部分和交替层

由[压缩与下影递推](PARTITION-CUT-TWO-LAYERS.md)，可假设一个取等族完全左移。若在一个底集大小上只有整块胜出，更小的底集只需补孤立点，若在某一层只有上述两种加星族胜出，更大的底集用缺行的 Kruskal–Katona 递推。两个方向同时传递等号。这里只需处理 $3\le s\le20$ 的下表。每一行从左端到右端**逐个整数**做过核验，端点包括在内。未列在中间两栏的值在这段内只能是首端或末端。

| $s$ | 最后仅 $Q$ | 仅 $A_2$ | $A_2$ 与 $H$ 并列 | 首次仅 $H$（两种尾族） |
|---:|---:|---:|---:|---:|
|3|9|10, 11|12|13|
|4|13|14, 15|无|16|
|5|16|17, 18|无|19|
|6|20|21|22|23|
|7|23|24, 25|无|26|
|8|27|28|无|29|
|9|31|无|无|32|
|10|34|35|无|36|
|11|38|无|无|39|
|12|41|无|无|42|
|13|45|无|无|46|
|14|48|无|无|49|
|15|52|无|无|53|
|16|55|无|无|56|
|17|59|无|无|60|
|18|62|无|无|63|
|19|66|无|无|67|
|20|69|无|无|70|

[分支证书](PARTITION-CUT-MATCHING-CORE.md)共 49 份，4,915 个节点，2,411 处给出不交匹配矛盾。检查器用容斥和精确整数，不根据搜索结果猜测缺失的等号类型。比如 $s=5,n=17$ 时，三个数依次为 $364,372,350$，少了第二项会直接得到错误的上界。特别地，从 $s=20$ 开始归纳时，只需取整块与两种加星族为候选。

## 3　没有完整点时，利用研究台证明内部的弦不等式

令 $s\ge21$。在完全左移的最优族 $\mathcal F$ 中，可假定所有[截断逆像](PARTITION-CUT-MATCHING-CORE.md)都取满。称含一个点的所有三元集均在族中时，该点完整。先排除存在完整点的情况，令

$$
q=3s-1,\quad m=n-q,\quad B=\binom{2s}3,\quad
 L=\binom q2-\binom{2s}2=\frac{(s-1)(5s-2)}2 .
$$

记 $G$ 为前 $q$ 点上的行，$Y$ 为配上 $q+1$ 即在族中的前 $q$ 点上的二元集，$g=|G|,\ y=|Y|$。一条行若有两个点在 $[q]$ 外，左移得到 $(1,q,q+1)$，因而在 $[q+1]$ 中点 1 完整，取满逆像后在全部点中也完整，矛盾。所以

$$
|\mathcal F|\le g+my .                           \tag{2}
$$

对任意 $a\in Y$，在 $[q]$ 中用任一点补全都属于 $G$。且 $G$ 中与 $a$ 不交的行不能有 $s-1$ 匹配，否则加上 $a\cup\{q+1\}$ 即矛盾。这两条正是 [P1020 的 `ls_iff_pairs`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer1.lean#L176-L205) 中的假设。代入源码参数 $(k,r)=(s,3)$，得到

$$
gL+yB\le QL .                              \tag{3}
$$

具体地，沿[入口使用的证明对象](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020.lean#L69-L85)取 [`Averages.step Averages.models Averages.excluded`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Avg3.lean#L530-L535)，再用 [`FixedLayer.Step.chord`](https://github.com/CGandGameEngineLearner/goldbach-proofs/blob/86efa1c3606dc86a8b8dbd7b0a41b50cf8cb8d43/lean/Conjectures/Erdos/P1020/Layer7.lean#L296-L303)。这一中间结果保留了旧行和新链接两项，能计入完整点缺失造成的损失。关于原证明参看 [Rasmus Hjulskov 的仓库](https://github.com/rasmushjulskov/erdos-1020-lean)。

$Y$ 本身不能有 $s$ 匹配。否则给该匹配配上 $[3s]$ 中余下的 $s$ 个点，按补全条件可得三元匹配。故由[图版普通匹配界](PARTITION-CUT-SHIFTED-MATCHING.md)，$y\le\max\{\binom{2s-1}2,L\}=L$。合并 (2)、(3) 得

$$
|\mathcal F|\le Q+\max\{0,mL-B\}.                 \tag{4}
$$

这里 $B/L=4s(2s-1)/(3(5s-2))>s/2$，并且不是整数。若是整数，$5s-2$ 整除 $4s(2s-1)$，乘以 25 后模 $5s-2$ 等于 $-8$，矛盾。故 $mL<B$ 时，(4) 中取到 $Q$ 就要求 $y=0$ 且 $g=Q$，只剩整块。

若 $mL>B$，用二项式分解得到

$$
H-(Q+mL-B)=(s-1)\binom m2-\binom{2s+m-3}2+1=:R_s(m).
$$

相邻差是 $(s-2)m-2s+3$，在 $m\ge s/2$ 时为正。视为二次多项式时，导数在同一段也为正。对 $s\ge26$，

$$
R_s(s/2)=(s^3-28s^2+72s-40)/8>0
$$

（在 $s=26$ 及往后的各阶导数均为正）。对 $s=21,22,23,24,25$，首个 $m=\lfloor B/L\rfloor+1$ 依次是 $12,12,13,13,14$，代入得 $46,9,177,142,355$，仍严格为正。这一支严格小于 $H$。

## 4　完整点归纳

设已对 $s-1\ge20$ 的所有底集证明只有整块和加星族可能胜出。在有完整点的情形，去掉一个完整点和所有过它的行。余族没有 $s-1$ 匹配，因为该匹配外还可给这个点配足两点。也没有 $s-2$ 点覆盖，否则加回这个点就是 $s-1$ 点覆盖。按归纳假设，加回完整点后上界取下面两个数中的较大者

$$
T_*=\binom{n-1}2+\binom{3s-4}3,\qquad
        \binom{n-1}2+H(n-1,s-1)=H(n,s).
$$

前一个数严格小于 $\max\{Q,H\}$。

* $n\le4s$ 时，$Q-\binom{3s-4}3\ge3\binom{3s-4}2>\binom{4s-1}2$。最后一步两边差乘 2 等于 $11s^2-69s+58$，在所用范围为正。
* $n\ge4s$ 时，用 $s-3$ 个完整点本身给出的行数即可得到

$$
H(n-1,s-1)\ge\binom{n-1}3-\binom{n-s+2}3
      \ge(s-3)\binom{3s+2}2
      > (s-2)\binom{3s-4}2=\binom{3s-4}3 .
$$

  严格不等式两边差乘 2 等于 $27s^2-99s+34$。

因此取等时只能在余族的加星型上取等，再加完整点仍为同一种类型。与第 3 节合并即由 $s=20$ 推到任意 $s$，且 $s\ge20$ 时 $A_2$ 不会并列。实际上 $A_2$ 不含完整点，却使用全部 $n$ 点，故不能落在第 3 节的整块等号中。

## 5　撤销压缩，回到任意域

设 $V$ 是任意域上的 $n$ 维空间。对 $L\le\bigwedge^3 V$，要求任取 $s$ 个元素外积为零，且不存在 $s-1$ 维子空间 $P$ 使 $L$ 在 $\bigwedge^3(V/P)$ 中像为零。则 $\dim L$ 的精确最大值仍为 (1)。

由[覆盖转移](PARTITION-CUT-COVER-TRANSFER.md)与[统一压缩](PARTITION-CUT-TWO-LAYERS.md)，取等时只能沿保维数的退化到达所列终点。具体恢复分三种。

1. $Q$ 取 $\bigwedge^3 U,\ \dim U=3s-1$。
2. $A_2$ 取 $\bigwedge^2 U\wedge V,\ \dim U=2s-1$。前两条都用[满投影及降域](PARTITION-CUT-MATCHING-CORE.md)。
3. $H$ 取商去 $s-2$ 维完整方向后的[非平凡三次两行取等空间](PARTITION-CUT-PAIR-CLASSIFICATION.md)的完整逆像。这里要求商空间维数 $n-s+2\ge9$，在 $s\ge4$ 时由 $n\ge3s$ 保证，在 $s=3$ 时由第 2 节的表保证。故[逆像恢复定理](PARTITION-CUT-FULL-LIFT.md)适用，细节见[量词和外幂结论](PARTITION-CUT-MATCHING-TRANSITION.md)。非单项输入的尾族应使用两行的外幂分类。

反过来，前两种在适配的基中是坐标模型，第三种按完整逆像的乘积与覆盖性质验证。若输入就是集合族，完整方向由所有完整点张成，前两种的 $U$ 也必为坐标子空间，因此恰好得到第 1 节所列的集合分类。
