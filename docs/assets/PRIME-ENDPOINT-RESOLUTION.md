# 加上真实素数端点后，整除总数仍能漏掉多少分拆

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-p)　·　[23　真实端点的最大歧义](../INDEX.md#t23)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [上一轮的一般子集](DIVISOR-TOTALS.md) · [从一个反例走向下一个](EXCEPTION-PROPAGATION.md)

**先区分三个问题。** 本专题研究从同一个偶数的真实候选中选出两批行，保持整除总数相同，素数补数个数最多能相差多少。完整候选集合只有一份。比较两个子集、比较两个偶数的全部分拆、证明每个偶数至少有一组分拆，是三个不同的问题。以下结论为纸面论证，特别是四因子构造和统一的解析误差需要独立复核。未作 Lean 核验，未作发表优先权判断。

**2026-12-16 补充。** 取 $\alpha=0.24$ 时，若同时给出六项分箱联合计数，见[跨立方根筛权与非负余量](CROSS-CUBE-SIEVE.md)。[整数交换](CROSS-CUBE-COLLISIONS.md)给出不含双可见半素数的碰撞和两个加强观测的匹配下界。[计数熵与判别](PRIME-OBSERVATION-CHANNELS.md)另算均匀子集的平均信息量。允许一般二进制伪素数位置时，改见[真实块计数与零配对](RH-BLOCK-FIBERS.md)。

## 1. 哪些结论对单个偶数成立

固定充分大的偶数 $M$，取 $0<\alpha<1/2$，用 $P^-$ 表示最小素因子。定义

$$
\mathcal R_M=\{q\in[M/2,M)\cap\mathbb N:M-q\in\mathbb P,\ P^-(q)\ge M^\alpha\}.
$$

对 $\mathcal A\subseteq\mathcal R_M$ 写 $F_{\mathcal A}(d)=\#\{q\in\mathcal A:d\mid q\}$，$P(\mathcal A)=\#(\mathcal A\cap\mathbb P)$。于是 $G(M)=P(\mathcal R_M)$ 恰为无序素数分拆数。记

$$
\Delta_M^*(D)=\max_{\substack{\mathcal A,\mathcal B\subseteq\mathcal R_M\\
F_{\mathcal A}(d)=F_{\mathcal B}(d)\ (1\le d\le D)}}
 |P(\mathcal A)-P(\mathcal B)|.
$$

给两个集合删掉共同部分，上式中的差值和等式都保持不变。用不相交集合求最大值也一样。

- [奇长迹公式](PRIME-ENDPOINT-TRAILS.md)对最多两个素因子的情形给出准确的图论答案。$M=180$ 时，$\{121,169\}$ 与 $\{143,173\}$ 的另一端都是素数，整除总数对 $d=1,\ldots,31$ 完全相同，素数个数相差 1。
- 若 $M\equiv1\bmod3$，所有能出现的素数平方与四次幂合计至多一行。$\alpha\ge1/3$、$M^{1-\alpha}\le D<M/2$ 时有 $\Delta_M^*(D)=0$。$\alpha\ge1/5$ 时再提供素数立方的个数就能精确恢复。
- [改动成本篇式 (3)–(5)](PRIME-ENDPOINT-EDITS.md)只用一个汇总整数、平方修正和新增行数就能给出两个偶数的分拆增量上界。若已知 $G(N)=0$，寻找严格大于 $N$ 的 $M$ 使式 (5) 右侧小于 $n+1$，是接入[反例传播](EXCEPTION-PROPAGATION.md)的一条具体充分条件。这里还没有证明这样的 $M$ 存在。

## 2. 几乎所有偶数上的最大差值

固定 $1/5\le\alpha<1/2$。令 $k=\lceil1/\alpha\rceil-1\in\{2,3,4\}$，$\gamma=1-1/k$，$H=M^{1-\alpha}$，$L=\log X$，$U_M=(M/\varphi(M))M/\log^2 M$。设

$$
\delta_0=\min\left(\frac1{4k(k-1)},\frac{1/k-\alpha}{4}\right).
$$

对任意固定 $A,R>0$，除 $O_{\alpha,A,R}(XL^{-R})$ 个 $[X,2X]$ 内的偶数外，以下各行同时成立。表中量级表示上下界相差固定常数倍。

| $D$ 的范围 | $\Delta_M^*(D)$ 的量级 | 下界来自哪里 |
| --- | --- | --- |
| $1\le D\le M^{\gamma-\delta_0}$ | $U_M$ | 取下行 $\delta=\delta_0$ 并用单调性 |
| $D=M^{\gamma-\delta}$，$0\le\delta\le\delta_0$ | $U_M(\delta^{k-1}+1/L)$ | [二、三因子](PRIME-ENDPOINT-TRIPLES.md)与[四因子](PRIME-ENDPOINT-QUADS.md)的分配 |
| $M^\gamma\le D\le H/2$ | $U_M/L$ | [真实半素数链](PRIME-ENDPOINT-CHAINS.md) |
| $D=(1-\eta)H$，$L^{-A}\le\eta\le1/2$ | $\eta^2 U_M/L$ | [最外两层缩短后的链](PRIME-ENDPOINT-CHAINS.md) |

第一行的上界用 $|\mathcal R_M|\ll_\alpha U_M$，见[整除总数篇式 (2)](DIVISOR-TOTALS.md)取 $d=1$。后面三行的上界也适用于每个充分大的偶数。下界都能让一侧全为合数。单独的第三、四行对固定 $0<\alpha<1/2$ 也有[相应证明](PRIME-ENDPOINT-CHAINS.md)。本表没有给出 $0<\eta$ 比任意固定对数负幂还小的全部过渡，也未把第一、二行推广到 $k\ge5$。

## 3. 为什么真实端点的构造可行

1. [平均度数篇](REFLECTED-PRIME-DEGREES.md)对 $M=ab+p$ 同时平均乘数和目标。固定一个好目标，只有很小比例的乘数缺乏邻点。它还引用经典二元圆法为同一目标提供足够多的素数行。
2. [平衡分配篇](REFLECTED-FACTOR-FLOWS.md)先按整数分配用途，消除重复使用，再把带权度数变成单位容量的整数流。跨层的同一顶点，进出次数完全相等。
3. [半素数链](PRIME-ENDPOINT-CHAINS.md)把每条路径的端点送到模数上限之外。若还限制改动行数，见[奇长迹的最短长度和达到该量级的构造](PRIME-ENDPOINT-EDITS.md)。
4. [三因子篇](PRIME-ENDPOINT-TRIPLES.md)对每个可见小因子分别分配新的大因子。[四因子篇](PRIME-ENDPOINT-QUADS.md)再用三组整数流消掉全部六种两因子约数。两篇最后都用已有的真分拆补足两侧总行数。

**独立复核优先顺序。** 先检查平均度数篇式 (3)–(5) 中小弧能否承受乘数区间的缩短、大弧的乘积变量能否逐项替换。再检查分配篇第 4 节的余量和辅助边容量。最后核对四因子篇第 3–5 节，尤其是每个整数的分配概率之和、所有分组共用同一批基准行以及备用链的交替符号。

**不能倒用的地方。** 如果 $M$ 是反例，按定义 $\Delta_M^*(D)=0$ 对所有 $D$ 成立。上表的好目标已由圆法保证有很多真分拆，理论上所有反例都可以落在被排除的偶数中。最大差值的下界刻画了从局部统计量推断子集分拆数的困难。它没有缩小哥德巴赫例外集，也没有绕过圆法。
