# 用对数比的奇次矩消掉全部双因子命中

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[22　因子取整与临界精度](../INDEX.md#t22)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [有理权方案](RATIONAL-FACTOR-WEIGHT.md) · [多项式次数下界](FACTOR-MOMENT-DEGREE.md)

如果只能处理 $q$ 和 $v$ 分别带权的和，可以把有理权换成多项式。下面给出只使用非负系数合并观测的方案。本文为纸面证明，未作 Lean 核验。

## 1. 一个带间隔的符号问题

用[有理权篇](RATIONAL-FACTOR-WEIGHT.md)的集合 $\mathcal A$。允许保留平方，仍记平方数为 $s_2$。取 $\sqrt M<D<H=M^{2/3}$，令

$$
T=\tfrac13\log M,\quad d=\frac{\log(D^2/M)}{T}\in(0,1),\quad
x(q,v)=\frac{\log(q/v^2)}T .
$$

下文 $\sum_{q,v}$ 遍历 $q\in\mathcal A$ 及整除它的可见素数 $v\le D$。记 $S=\sum_{v\le D,\ v\in\mathbb P}F(v)$，令 $B=2|\mathcal A|-S-s_2$。由[区间计数篇式 (1)](DIVISOR-TAIL-OBSERVATIONS.md)，$B=2P+m$，其中 $m$ 为只有一个因子可见且非平方的合数数目。

- 若 $q=uv$ 的两端都可见且不同，两次出现的 $x$ 互为相反数。
- 平方只出现一次，$x=0$。素数没有命中。
- 若 $q=ub$ 且 $u\le D<b$，则 $x(q,u)=\log(b/u)/T>d$，因为 $b/u=b^2/q>D^2/M$。又 $b<H,\ u\ge M^{1/3}$，所以 $x<1$。

所有 $x$ 均在 $[-1,1]$ 中。由此对每个奇函数 $p$ 都有

$$
\sum_{q,v}p(x(q,v))=\sum_{\text{单次命中的非平方合数}}p(x(q,u)).
\tag{1}
$$

若 $|p(x)-1|\le\epsilon$ 在 $[d,1]$ 上成立，就得到 $|B-\sum p-2P|\le m\epsilon$。将右边压到严格小于 1，再除以 2 取最近整数，即可恢复 $P$。若 $p\le1$，还保留一个方向的误差。

## 2. 只用非负系数组合的有限展开

令 $c_j=\binom{2j}{j}/4^j$，定义

$$
U_j=\sum_{q,v}x(q,v)(1-x(q,v)^2)^j,\qquad
A_J=\frac12\left(B-\sum_{j=0}^{J-1}c_j U_j\right).
$$

每个 $U_j$ 的充分抵消来自 (1)，单次命中行的贡献在 $[0,1]$。由二项级数 $(1-t)^{-1/2}=\sum_{j\ge0}c_j t^j$，且 $c_{j+1}/c_j=(2j+1)/(2j+2)<1$，对于 $d\le x\le1$ 有

$$
0\le1-x\sum_{j=0}^{J-1}c_j(1-x^2)^j
=x\sum_{j\ge0}c_{J+j}(1-x^2)^{J+j}
\le(1-x^2)^J.
$$

所以

$$
\boxed{\displaystyle
0\le A_J-P\le\frac m2(1-d^2)^J.}
\tag{2}
$$

对任意输入可取 $m\le M$。例如取 $J=\lceil\log(8M)/(-\log(1-d^2))\rceil$，截断误差不超过 $1/16$。若 $D=cH$，固定 $0<c<1$，则 $1-d^2\asymp_c1/\log M$，所以 $J=(1+o(1))\log M/\log\log M$。若 $D=M^\theta$，$1/2<\theta<2/3$ 固定，则 $J=O_\theta(\log M)$。

**观测误差。** 假设 $B$ 精确，$U_j$ 每项的绝对误差不超过 $\xi$。由 $c_j\le(j+1)^{-1/2}$，有 $\sum_{j<J}c_j\le2\sqrt J$。合并后对 $A_J$ 的误差不超过 $\xi\sqrt J$。例如 $\xi\le1/(8\sqrt J)$ 时，连同上面的截断误差仍可安全取最近整数。这里要求的是每个总和的绝对误差，非每一行的误差。

## 3. 对新旧目标共用同一组矩

若新旧两批采用共同窗口、共同 $D$ 和筛限，直接给出 $B_M-B_N$ 和各 $U_{j,M}-U_{j,N}$ 即可。令由这些差构成的值为 $\Delta A_J$。则

$$
-\tfrac12 m_N(1-d^2)^J
\le\Delta A_J-\big(G(M)-G(N)+R_N\big)
\le\tfrac12 m_M(1-d^2)^J .
$$

因此在旧目标零表示时，若 $\Delta A_J+\tfrac12 m_N(1-d^2)^J<1$，便能传递零表示。这里 $m_N$ 可用粗上界 $M$，尚需控制 $\Delta A_J$。同一符号隔离也可用于[有理权篇式 (6)](RATIONAL-FACTOR-WEIGHT.md)。

## 4. 数据能否从整批命中恢复

若提供混合对数矩

$$
V_{s,t}=\sum_{q,v}(\log q/T)^s(\log v/T)^t,
$$

则 $U_j$ 可用 $s+t\le 2j+1$ 的这些和线性合成。具体地，

$$
U_j=\sum_{i=0}^j(-1)^i\binom ji
\sum_{t=0}^{2i+1}\binom{2i+1}t(-2)^t V_{2i+1-t,t}.
$$

每项都可把 $q$ 权和 $v$ 权分开。只给每个 $v$ 的 $F(v)$ 时，只知道 $s=0$ 的部分，不能直接读出其余矩。合成式里有大系数，上一节的稳定性保证直接针对 $U_j$，不能等量套用到各 $V_{s,t}$。

若想知道 $J$ 的增长是否必要，见[次数篇](FACTOR-MOMENT-DEGREE.md)。那里比较在整段 $[d,1]$ 都有一致误差的奇多项式，范围比真实离散点更大。
