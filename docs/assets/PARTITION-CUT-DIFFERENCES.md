# 只禁止一族差集，仍能逼近中央层

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [A40　分拆、区分与匹配极值](../five-research/A.md)

[按题型选工具](PARTITION-CUT-GUIDE.md) · [更强的误差界](PARTITION-CUT-SPREAD.md) · [净覆盖主项](PARTITION-CUT-CHORE-PANEL.md) · [局部链约束](PARTITION-CUT-GUARDS.md) · [核验记录](../worklog/2026-12-28-partition-cuts.md)

**后续改进。** 当密度至少是多项式的倒数，且长度 $w$ 至少为 $4\sqrt{n\ln n}$ 时，[删坐标定理](PARTITION-CUT-SPREAD.md)给出相对误差 $O((L+1)/n)$，该阶一般不能提高。本文对 $L$ 与 $w$ 的限制更宽，且只用初等概率。

## 1　定理

设 $\mathcal D\subseteq 2^U$ 非空并对取子集封闭，$n=|U|\ge1$。把它看作禁止出现的差集。令

$$
\rho=2^{-n}|\mathcal D|,\qquad L=\ln(1/\rho),\qquad
 c_n=2^{-n}\binom n{\lfloor n/2\rfloor}.
$$

给定 $1\le w\le n$，设 $\mathcal F\subseteq 2^U$ 满足

$$
X,Y\in\mathcal F,\quad X\subsetneq Y,\quad |Y\setminus X|\le w
      \quad\Longrightarrow\quad Y\setminus X\notin\mathcal D .               \tag{1}
$$

则有以下有限界

$$
\boxed{\quad
 \frac{|\mathcal F|}{2^n}\le c_n+
                  \frac{128(L+1)}{n}+\frac1{w+1}.\quad}                    \tag{2}
$$

若不限距离，即 $w=n$，可省去最后一项。特别地，若 $L=o(\sqrt n)$ 且 $w/\sqrt n\to\infty$，则最大值为 $(1+o(1))c_n$。下界取一个中央层。这对任意形状的 $\mathcal D$ 一致成立。$\mathcal D$ 在整个布尔格中的占比允许趋于零，甚至小于任意固定的负次幂。

更一般地，在 $[n/4,3n/4]$ 内每段连续的秩 $a,\ldots,b$，记 $p_k$ 为第 $k$ 层入选比例。当 $n\ge128$、$L\le n/64$ 时，

$$
\sum_{k=a}^b p_k
 \le 1+\left(\frac{96(L+1)}{n}+\frac1{w+1}\right)(b-a).                  \tag{3}
$$

若 $w\ge b-a$，可去掉 $1/(w+1)$ 项。这个式子可按任意层权再求和。

## 2　怎样估计一条链上变化的点

均匀抽一个排列，记前 $k$ 个点组成的集合为 $C_k$。固定 $a\le k\le b$，条件于 $C_k=X$。那么 $W=C_b\setminus C_a$ 在 $X$ 中均匀取 $k-a$ 个点，在 $U\setminus X$ 中独立均匀取 $b-k$ 个点。两部分的大小可以不同。

令 $\ell=b-a$。下面只假定 $n/4\le k\le3n/4$，$n\ge128$，$L\le n/64$。如果 $1\le\ell\le n/16$，令 $r=\lfloor n/(16\ell)\rfloor$。则

$$
\boxed{\qquad \Pr(W\in\mathcal D\mid C_k=X)\ \ge\ (\rho/2)^{1/r} .\qquad} \tag{4}
$$

证明在上述条件下独立取 $r$ 份 $W$，令 $R$ 为它们的并。在 $X$ 及其补集内各自置换，$R$ 的分布不变。给定 $R$ 在这两侧的大小，它就是两边各自独立抽出的均匀子集。每边大小都至多 $r\ell\le n/16$。

另取普通均匀子集 $Z\subseteq U$。它在每侧的大小以至少 $1-e^{-n/32}$ 的概率达到 $n/16$。确实，对 $m\ge n/4$ 的一侧，二项下尾界给 $e^{-2(m/2-n/16)^2/m}\le e^{-n/32}$。给定两侧大小，若都达到 $n/16$，可用两份独立排列的前缀将 $R$ 耦合为 $Z$ 的子集。向下封闭性给出

$$
\Pr(R\in\mathcal D)\ge \rho-2e^{-n/32}\ge\rho/2.
$$

最后一步由 $L\le n/64$ 和 $n\ge128$ 得到。若 $R$ 在 $\mathcal D$ 中，每一份 $W$ 也在其中。独立性便给出 (4)。若 $\ell=0$，空集一定在 $\mathcal D$ 中。这个论证只用两侧的置换对称性、独立复取和向下封闭性，无须给 $\mathcal D$ 分类。

## 3　一段链上的逐层不等式

先取 $\ell\le w$。若一次命中 $C_k=X\in\mathcal F$，且 $W\in\mathcal D$，就称为一次有效命中。该段链上两个不同集合的差集总是 $W$ 的子集，因此每条链至多有一次有效命中。

当 $1\le\ell\le n/(32(L+1))$ 时，$r\ge n/(32\ell)$，于是 (4) 给出

$$
\sum_{k=a}^b p_k\le
 \exp\left(\frac{L+\ln 2}{r}\right)
 \le 1+64(L+1)\ell/n.                                                    \tag{5}
$$

用到了 $0\le x\le1$ 时 $e^x\le1+2x$。单层也满足 (5)。

对任意长的区间，令 $s=\min(w,\lfloor n/(32(L+1))\rfloor)$。把这段秩从左至右分成各有 $s+1$ 个秩的短段，最后一段可以更短。段数至多 $1+\ell/(s+1)$，各段跨度之和至多 $\ell$。相加即得 (3)。当原跨度不超过 $w$ 时，分段时不必把 $s$ 限在 $w$ 内。

这还给出一个限高版本。如果 $W$ 属于 $\mathcal D$ 时每段可有至多 $h$ 次命中，则 (5)、(3) 的右侧乘上 $h$ 即可。

## 4　怎样保留中央层的准确系数

令 $q_k=\binom nk/2^n$。按权重从大到小取阈值 $t$，中央带 $n/4\le k\le3n/4$ 中满足 $q_k\ge t$ 的各秩形成一段。用 (3) 再对 $0<t\le c_n$ 积分，常数 1 的积分为 $c_n$。跨度的积分不超过段内秩数的积分，后者至多 $\sum_k q_k=1$。因此中央带贡献至多

$$
c_n+96(L+1)/n+1/(w+1).
$$

带外由方差界至多 $4/n$。若 $n<128$ 或 $L>n/64$，直接以 1 为上界。这样得到 (2)。不限距离时上述分段可去掉 $1/(w+1)$。同理，若给出任意非负层权且其每个阈值以上至多分成 $s_0$ 段，中央带的 1 项可用 $s_0$ 乘以最高层权，其余项乘总层权。

这一步避免了先截断单一中央窗口再统一收费造成的对数损失。若 $L=0,w=n$，可直接用[研究台的普通 Lubell 计数](PARTITION-CUT-LOCAL.md)，得到精确的 $c_n$。

## 5　如何转成别的问题

若若干个集合 $A_j$ 可以分别补齐任意包含在其中的差集，取 $\mathcal D=\bigcup_j 2^{A_j}$。只要两次出现可比且差集落进某个 $A_j$ 就能导致矛盾，即满足 (1)。下界 $\rho\ge 2^{-n}|\{A_j\}|$ 经常已经足够。可以先投影到部分坐标，再对其余坐标逐个截面使用。选用[跨列净覆盖的例子](PARTITION-CUT-CHORE-PANEL.md)时，还需排除同一列内的切分相互包含，这一步在那里单列证明。

[标记区间的计数](PARTITION-CUT-GUARDS.md)适合每个事件自选一批必须保留的点。这里可供一次差集选用的集合很多，选择可以随一对事件同时变化。两种条件各有用处。本文未对相同或等价的不等式作首创断言。

## 6　对给定的差集族计算整数界

有限核算用一个更细的条件化。先固定所有不出现在任何生成元中的坐标，剩下 $m$ 个。在一段 $a,\ldots,b$ 里，令 $\ell=b-a$，$\mathcal G_\ell$ 为允许用来排除碰撞的全部 $\ell$ 元差集。若 $\ell\le w$ 且该族非空，可直接条件在 $W\in\mathcal G_\ell$。此时先均匀取 $W$，再在补集均匀取 $a$ 个起点，最后把 $W$ 排成均匀顺序。一个 $a+j$ 元集 $X$ 在链段上出现的条件概率恰好为

$$
\frac{|\{T\in\mathcal G_\ell:|T\cap X|=j\}|}
 {|\mathcal G_\ell|\binom{m-\ell}a\binom\ell j}.
$$

以这个数作价格，所选集合的总价不超过 1。把段内所有集合按价格升序排列，买到再买一个就超过 1 为止，即得该段可选个数的上界。用动态规划选择总上界最小的分段。另一个可用上界是只在最大生成元的至多 $w$ 个点上应用反链界。下界取活跃点上大小模 $w+1$ 的一个最大余数类，其余位随意。两者相等时就得到精确最优值。

`certificate(n, generators, w)` 输入位集组成的列表，返回区间和费用。`verify` 用两侧直接抽样的另一公式按有理数验算每段，允许非最优区间划分。枚举器限制在 13 个坐标以内。样例  可用 `[7,11,13]` 作为 JSON 输入。穷举结果和错误证书测试见[复核记录](../worklog/2026-12-28-partition-cuts.md)。
