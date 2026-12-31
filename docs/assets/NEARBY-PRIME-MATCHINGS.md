# 一段邻近偶数的真分拆能同时覆盖多少互异素数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-n)　·　[61　随机和值、匹配与删点比例](../INDEX.md#t61)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [短段转移](SHORT-REFLECTION-TRANSFER.md) · [原来的多目标删点代价](GOLDBACH-OVERLAP-COST.md) · [随机选和值](RANDOM-SUM-TREES.md) · [量子检验](NEARBY-PRIME-STATES.md)

**结论。** 任取中心，窗口内允许事后剔除任意 $o(T)$ 个和值，其余和值的分拆仍能把中段除 $o(1)$ 比例外的素数两两配好。再者，能取出约 $T/\log M$ 份这样的匹配，彼此不重复用边。这个结果不需要预先假定中心或任何指定邻居已有分拆。纸面推导，待独立复核。

## 1. 图和两个不同的问题

沿用[短段转移](SHORT-REFLECTION-TRANSFER.md)的任意大偶数 $M$，$L=\log M$，$\sigma\in\{-1,1\}$，$T$ 为偶数。无条件取 $M^{2/15+\epsilon}\le T\le\sqrt M$，或在 RH 前提下取 $L^2=o(T)$、$T\le\sqrt M$。记

$$
\mathcal N=\{M+\sigma h:1\le h\le T,\ 2\mid h\},\qquad
 V=\mathbb P\cap[M/4,3M/4],\qquad P=|V|\sim M/(2L),\qquad D=T/L .
$$

按 $p<M/2$ 和 $p\ge M/2$ 把 $V$ 分成左右两侧。对任意 $\mathcal A\subseteq\mathcal N$，记 $G(\mathcal A)$ 为跨侧简单图，$p+q\in\mathcal A$ 时连边，边的颜色就取和值。每一种颜色单独是一份匹配。同一素数在不同颜色下可以有不同邻点。

* $\nu(G)$ 为最多能选出的两两不共用顶点的边数。
* $\tau(\mathcal A)$ 为从 $V$ 中最少删除的比例，使得同一张剩余表内没有任何一对的和在 $\mathcal A$。这里连同侧边和 $p=q$ 也要破坏。

任一同侧边的两端都在 $[M/2-T,M/2+T]$。删去该段的全部点至多花 $2T+1$。故

$$
\frac{\nu(G(\mathcal A))}{P}\le\tau(\mathcal A)
 \le\frac{\nu(G(\mathcal A))+2T+1}{P}.                              \tag{1}
$$

所用的二分图覆盖等式可直接看出。取最大匹配，从未匹配左点沿非匹配边向右、匹配边向左搜索。没有未匹配右点可达，否则能增广。不可达左点与可达右点覆盖全部边，并恰好在每条匹配边上取一端。反向每条匹配边至少要删一端。

## 2. 窗口内的度数在总绝对误差下接近常数

令 $d(p)$ 为 $G(\mathcal N)$ 的度数。有

$$
\boxed{\sum_{p\in V}|d(p)-D|=o(PD).}                               \tag{2}
$$

[转移式 (1)](SHORT-REFLECTION-TRANSFER.md)中取 $W=\Theta=\vartheta$。先允许右端不限位置，$\log p=L+O(1)$，所见右端素数也都在 $[M/5,4M/5]$，其对数同样为 $L+O(1)$。用这些对数在 $L+O(1)$ 内的上下界，得到 (2)，此时相对误差为 $O(\Delta+1/L)$。限定中段并只保留异侧时，只有到 $M/4,M/2,3M/4$ 之一距离至多 $T+1$ 的左端会变化，额外损失 $O(T^2)=o(PD)$。这里对每个顶点都把它当作左端求一次，故度数总和是边数的两倍。

设 $\mathcal R\subseteq\mathcal N$，$|\mathcal R|\le\alpha T$，可依赖整张表。由[有限筛式 (3)](SIEVE-OVERLAP.md)和[短段二次矩](NEARBY-PHASE-AVERAGES.md)，

$$
\# E(G(\{m\}))\ll\frac{P}{L}F(m),\quad
 \sum_{m\in\mathcal N}F(m)^2\ll T,\quad
 \# E(G(\mathcal R))\ll PD\sqrt\alpha,\qquad F(m)=m/\varphi(m).       \tag{3}
$$

故任意剔除 $o(T)$ 种颜色后 (2) 仍成立。只知道 (2) 本身时，要另查 (3) 才能允许这样的事后剔除。

## 3. 从近似度数到很多份匹配

设 $\mathcal A=\mathcal N\setminus\mathcal R$。取 $b=\lceil D\rceil$，只要某点度数超过 $b$ 就任删一条入射边，删边数至多 $\sum_p(d(p)-b)_+=o(PD)$。所得图 $G_*$ 最大度至多 $b$，若 $\alpha=o(1)$ 则

$$
|E(G_*)|=(1-o(1))Pb/2,\qquad
 \sum_{p\in V}|\deg_{G_*}(p)-D|=o(PD).                               \tag{4}
$$

两侧补虚点至一样大，再将两侧缺少的度数逐个配对，允许新增平行边，得到 $b$ 正则二分多重图。每个左点集合的邻点数至少等于自身大小，由 Hall 定理有完美匹配。反复移走这样的匹配，最后去掉新增边，即把原保留边分为 $b$ 份匹配。

每份至多有 $P/2$ 条边。由 (4)，这些上限与实际边数之差的总和为 $o(Pb)$，故有 $(1-o(1))b$ 份匹配各含 $(1-o(1))P/2$ 条边，误差可统一选取。例如对平均相对缺口取平方根作为剔除线。结合 (1)，

$$
\boxed{\displaystyle
 \tau(\mathcal N\setminus\mathcal R)=\tfrac12+o(1)
 \quad\text{只要}\quad |\mathcal R|=o(T).}                          \tag{5}
$$

保留 $\alpha$ 的费用，最大一份匹配还给出 $\tau\ge1/2-O(\sqrt\alpha)-o(1)$。各份之间允许重复用顶点，但不会重复用任何一对素数。新的匹配通常需要混用许多颜色。

## 4. 异常传播能从这里拿到什么

若先在 $V$ 中删点，再要求窗口内除了 $o(T)$ 个和值都无分拆，至少要删半数减去 $o(P)$ 个素数。删点限制在这一中段内，且目标只查两端都在固定 $V$ 的分拆。对邻居改用自己的中段，先删去两个边界附近 $O(T)$ 个位置即可得到相同首项。

对任何固定正比例的原端点子集，每份上述大匹配都能同时给其中除 $o(P)$ 外的点找到不同的搭档。可以把子集取为[原来亏损格](NEARBY-CELL-RECOVERY.md)中的素数。由于不同边的和值可不同，不能据此把搭档搬回中心 $M$。给窗口额外加上 $M$ 作为一种颜色，(3) 的单色界说明增加的边数至多 $O(P(1+\log L)/L)=o(P)$。因此这些首项本身无法识别中心究竟有没有分拆。
