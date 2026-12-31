# 保持小模数总数不变，掩盖一个分拆至少要改多少行

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[23　真实端点的最大歧义](../INDEX.md#t23)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [奇长迹公式](PRIME-ENDPOINT-TRAILS.md) · [真实半素数链](PRIME-ENDPOINT-CHAINS.md) · [本轮总表](PRIME-ENDPOINT-RESOLUTION.md)

**用途。** 两批数据如果已经大面积相同，整除计数相等还会允许多大误差？这里同时限制模数上限和允许变化的整数个数，得到对每个偶数成立的上界，以及对几乎所有偶数达到同阶的构造。本文为纸面推导，未作 Lean 核验。

## 1. 一个不需要平均的距离下界

取任意 $\mathcal R\subseteq[M/2,M)\cap\mathbb N$，只允许素数和两个不同素数的乘积。令 $\sqrt M\le D<M/2$，给定两个子集 $\mathcal A,\mathcal B$ 的整除计数在 $1\le d\le D$ 都相同。写

$$
t=|P(\mathcal A)-P(\mathcal B)|,\qquad
T=\log_2(D^2/M)\ge0 .
$$

这里 $P$ 计素数个数。则

$$
\boxed{\displaystyle
|\mathcal A\triangle\mathcal B|
\ \ge\ (4+2\lfloor T\rfloor)t.}
\tag{1}
$$

**证明。** 使用[奇长迹篇第 3 节](PRIME-ENDPOINT-TRAILS.md)对带正负号的差集作分解。没有孤立合数，因为两个因子至少有一个小于 $\sqrt M$。平方被排除，所以每个标记的可见顶点 $s$ 都满足 $s<M/D$，另一个因子大于 $D$。至少需要 $t$ 条不共用边和标记的奇长迹。

设一条迹的顶点为 $s_0,\ldots,s_{2h+1}$。每个相邻乘积在 $[M/2,M)$，所以 $s_{i+2}/s_i<2$。结合两个端点的标记条件，

$$
M/2\le s_{2h}s_{2h+1}<2^h(M/D)^2 .
$$

于是 $h>T-1$，即 $h\ge\lfloor T\rfloor$。这条迹至少占用 $2\lfloor T\rfloor+1$ 个边标签和两个标记。另有至少 $t$ 个素数行出现在对称差中，得到 (1)。

若也允许素数平方，令 $b$ 为对称差中的平方行数。至多 $b$ 条迹会使用这类标记，所以

$$
t\le b+\frac{|\mathcal A\triangle\mathcal B|}{4+2\lfloor T\rfloor}.
$$

不能直接删去 $b$。两个平方标记可以用一条可见边连接，见[偶数 180 的例子](PRIME-ENDPOINT-TRAILS.md)。若真实偶数 $M\equiv1\bmod3$，筛限超过 3，则 $b\le1$。

## 2. 对几乎所有偶数达到同阶

固定 $0<\alpha<1/2$。从真实补数集合 $\mathcal R_M$ 中只取素数和两个**不同**素数乘积，记所得全集为 $\mathcal R_M^{(2)}$。令 $\Delta^{(2)}_M(D,m)$ 表示两子集小模数总数相同、对称差至多为 $m$ 时，素数个数差的最大值。

记 $H=M^{1-\alpha}$、$L=\log X$，$U_M=(M/\varphi(M))M/\log^2 M$。对固定 $R>0$，除 $O_{\alpha,R}(XL^{-R})$ 个 $X\le M\le2X$ 的偶数外，同时对 $\sqrt M\le D\le H/2$、整数 $m\ge C(1+T)$ 有

$$
\boxed{\displaystyle
\Delta^{(2)}_M(D,m)
\asymp_{\alpha,R}
\min\left(\frac{U_M}{L},\ \frac{m}{1+T}\right).}
\tag{2}
$$

这里 $C$ 为足够大的绝对常数。若 $m<4+2\lfloor T\rfloor$，则由 (1) 可知最大差值恰为零。

**上界。** 除 (1) 外，还可用整批总数计算

$$
F(1)-\sum_{\ell<\sqrt M,\ \ell\ {\rm prime}}F(\ell).
$$

它等于素数个数减去两个因子都小于 $\sqrt M$ 的半素数个数。后一类的两个因子均在 $(\sqrt M/2,\sqrt M)$。固定其中一个 $\ell$，对另一个因子 $u$ 和 $M-\ell u$ 用[筛重合篇式 (1)–(2)](SIEVE-OVERLAP.md)，如[因子覆盖篇第 2 节](FACTOR-COVER-COST.md)取筛限 $\lfloor M^{1/16}\rfloor$，得 $O(U_M/\ell)$。在这段上求素数倒数和为 $O(1/L)$，故两子集的差至多 $O(U_M/L)$。这个步骤不要求 $\alpha\ge1/3$，因为已直接限定行的类型。

**下界。** 改动[真实半素数链](PRIME-ENDPOINT-CHAINS.md)的外层终点。令 $T_0=\sqrt{3M/4}$，$g=6/5$，取最小整数 $J\ge0$ 使 $T_0g^J>D$。按[原始链第 3 节](SEMIPRIME-CHAINS.md)用 $R_j=T_0g^j,S_j=T_0g^{-j}$ 及其上方相对长度 $1/100$ 的区间。两臂按实数中点各取半段。此时

$$
J\ll 1+T,\qquad
S_J\ge \frac{3M}{4gD}\ge\frac54 M^\alpha .
$$

因此各层素数均超过筛限，相邻乘积在 $[M/2,M)$，最外两端都超过 $D$。内部顶点即使也超过 $D$，只会少一条约束，原有的平衡仍成立。所有相邻层区间长度之积均 $\asymp M$。由[真实半素数链的流量证明](PRIME-ENDPOINT-CHAINS.md)，能同时取出 $\gg U_M/L$ 条互不共边的路径，并为每条路径另配一个不同的真素数行。

每条路径含 $4J+1$ 个半素数，加上添入的一个素数，每份使用 $4J+2\ll 1+T$ 行。取不超过 $\lfloor m/(4J+2)\rfloor$ 份，得到 (2) 的下界。路径只是从一批完整路径中选取，每一条内部已逐点平衡，因此删掉其他路径不会破坏等式。

**接近完整集合的两个例子。** 对上面任意一对不相交的构造 $\mathcal A,\mathcal B$，把 $\mathcal R_M\setminus(\mathcal A\cup\mathcal B)$ 同时并到两侧。两批新集合各自只比完整集合少 $|\mathcal A\triangle\mathcal B|/2$ 行，整除总数仍相等，素数差不变。共有部分可以包括三因子或更多因子的行。式 (1) 此时也仍然适用，因为做差后只余原来的两类行。

**限制。** 这里允许改变的是从同一目标中选取哪些行。若把整个偶数从 $M$ 改到 $M+h$，不能自动认为对称差只含素数和两个不同素数的乘积，也不能自动得到小模数总数一致。传播论证要另证这些前提。

## 3. 不必逐个模数相等，一个整数也能检验改动成本

取 $n=1+\lfloor T\rfloor$。在平方根附近放置 $n$ 个按二倍排列的截断点，

$$
t_i=\sqrt M\,2^{\,i-(n-1)/2}\qquad(0\le i<n).
$$

有 $t_i t_{n-1-i}=M$ 且最大端点不超过 $D$。对只含素数及两个不同素数乘积的集合，计算整数

$$
K(\mathcal A)=nF_{\mathcal A}(1)-
\sum_{i=0}^{n-1}\ \sum_{\ell<t_i,\ \ell\ {\rm prime}}F_{\mathcal A}(\ell).
\tag{3}
$$

对一个半素数 $ab$，把 $a<t_i$ 与 $b<t_{n-1-i}$ 配在一起。因为 $ab<M$，每一对至少命中一次。双重命中当且仅当 $a<t_i<M/b$。这个开区间的端点比为 $M/(ab)\le2$，所以至多含一个截断点。严格不等号保证在 $ab=M/2$ 时也成立。故每个半素数对 $K$ 的贡献只能是 $0$ 或 $-1$，每个素数贡献 $n$。特别地，$K>0$ 足以推出集合含素数。

对任意两组，不需要逐个模数计数相等，已有

$$
\boxed{\begin{aligned}
K(\mathcal A)-K(\mathcal B)-|\mathcal B\setminus\mathcal A|
&\le(n+1)(P(\mathcal A)-P(\mathcal B))\\
&\le K(\mathcal A)-K(\mathcal B)+|\mathcal A\setminus\mathcal B|.
\end{aligned}}
\tag{4}
$$

因为每行对 $(n+1)P-K$ 的贡献都在 $\{0,1\}$ 中，公共行相消。若只知道两组总大小相等且 (3) 相等，就能恢复 (1)。若知道两个整数分别相差多少，(4) 可直接保留这个有符号差值。

## 4. 把 (4) 用在两个不同的偶数上

取充分大的偶数 $N<M<2N$。对 $Y=N,M$ 定义

$$
\mathcal A_Y=\{q\in[M/2,M)\cap\mathbb N:Y-q\in\mathbb P,\ P^-(q)\ge M^{1/3}\}.
$$

共用同一个区间和同一筛限，所以每个 $q$ 都至多有两个素因子。允许平方时，先从 $K$ 中减去其贡献，

$$
K^\circ(\mathcal A)=K(\mathcal A)-
\sum_{a^2\in\mathcal A,\ a\ {\rm prime}}
\left(n-\#\{i:a<t_i\}\right).
$$

此时每个平方对 $(n+1)P-K^\circ$ 的贡献为 0，故 (4) 对 $K^\circ$ 仍然成立。$P(\mathcal A_M)=G(M)$，而 $P(\mathcal A_N)\le G(N)$。因此有无条件的单向增量界

$$
\boxed{\displaystyle
(n+1)(G(M)-G(N))
\le K^\circ(\mathcal A_M)-K^\circ(\mathcal A_N)
+|\mathcal A_M\setminus\mathcal A_N|.}
\tag{5}
$$

若 $G(N)=0$，且右边严格小于 $n+1$，就能推出 $G(M)=0$。若只求控制少表示点，也可把右边除以 $n+1$ 再向下取整。另一个方向上，$K^\circ(\mathcal A_M)>0$ 足以确认 $M$ 有分拆。

**缺口。** (5) 把反例传播所需的信息写成一个带符号的统计增量和新增行数。尚未证明能找到合适的位移让右边足够小。只知道每个模数的平均误差小，无法直接推出这一整数级条件。若筛限降低到允许三因子行，半素数的逐行证明也必须相应修改。

## 5. 检验这个充分条件到底要求多少

令 $c(q)=(n+1)\mathbf1_{q\ {\rm prime}}-K^\circ(\{q\})$。它只取 0 和 1。素数和发生双重命中的不同素数乘积给出 1，平方和其余半素数给出 0。记 $A=\mathcal A_M$，$B=\mathcal A_N$，则 (5) 右端精确等于

$$
(n+1)(P(A)-P(B))+
\#\{q\in A\setminus B:c(q)=0\}
+\#\{q\in B\setminus A:c(q)=1\}.
\tag{6}
$$

这是将 (4) 的逐行误差保留下来得到的。若旧目标无分拆，则 $P(B)=0$。要让右端小于 $n+1$，除了新目标也无分拆，还要让末两项合计至多为 $n$。因此这个条件是严格的，不能仅因统计量被压缩成一个整数就判定更容易证明。

两批行的交集还有一个一致上界。固定 $N<M<2N$，对素数 $s\le J=\lfloor M^{1/16}\rfloor$，在变量 $q$ 上禁用 $0,N,M\bmod s$，把 $N-q$ 或 $M-q$ 不超过 $J$ 的至多 $2J$ 行另计。若有一处禁类占满，只有这些例外。否则用[筛重合篇式 (1)–(2)](SIEVE-OVERLAP.md)，取三个参数均为 $\lfloor J^{1/3}\rfloor$。只在 $s\mid NM(M-N)$ 时发生碰撞，每处至多损失两次因子。与[有理式转移篇第 3 节](RATIONAL-TRANSFER.md)相同，得到

$$
|A\cap B|\ll M(\log\log M)^2/\log^3 M .
$$

这说明当某一侧的相关类型远多于该上界时，不能指望仅靠共同行把它们消掉。若试图直接传播零表示，应先检验 (6) 的最后两项。若只传播少表示点，则可把这两项按实际允许的损失一并计算。
