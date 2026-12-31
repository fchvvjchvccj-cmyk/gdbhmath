# 随机抽多少个邻近偶数，才要删掉固定比例的中段素数

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[61　随机和值、匹配与删点比例](../INDEX.md#t61)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [原有量级界](GOLDBACH-LOSS-INVERSE.md) · [局部树极限](RANDOM-SUM-TREES.md) · [量子判别](NEARBY-PRIME-STATES.md)

**结论。** 在无需事先筛选好目标的邻窗里，抽取的偶数个数与 $\log M$ 同阶时，最少删点比例有显式极限。以下给出从抽取很少到占满窗口的三个区间，以及固定偏差的概率界。纸面推导，待独立复核。

## 1. 三个区间

以 $M$ 为任意大偶数，$L=\log M$，$T\le\sqrt M$ 为偶数。无条件要求 $T\ge M^{2/15+\epsilon}$。以 RH 为前提则只要求 $T/L^2\to\infty$。在一个方向的 $Q=T/2$ 个邻近偶数中均匀无放回抽 $K$ 个成 $\mathcal A$。令 $\tau$ 为同时消灭这些和值在 $V=\mathbb P\cap[M/4,3M/4]$ 内全部分拆的最少删点数除以 $P=|V|$，含自配。记 $\xrightarrow{p}$ 为依概率收敛。则

$$
\boxed{\begin{aligned}
 K\to\infty,\ K/L\to0 &: \quad \tau/(K/L)\xrightarrow{p}1,\\
 2K/L\to\lambda\in(0,\infty)&:\quad \tau\xrightarrow{p}\gamma(\lambda),\\
 K/L\to\infty &:\quad \tau\xrightarrow{p}1/2 ,
 \end{aligned}}                                                       \tag{1}
$$

其中

$$
\gamma(\lambda)=\frac{1-\max_{0\le t\le1}\Phi_\lambda(t)}2,\qquad
 \Phi_\lambda(t)=(1+\lambda t)e^{-\lambda t}
                 +\exp(-\lambda e^{-\lambda t})-1 .                    \tag{2}
$$

**一个能手算的取值。** 若 $K\sim(\log 2)\log M$，则

$$
\boxed{\gamma(2\log2)=\frac12-\frac{\log2}4\ \approx\ 0.3267.}         \tag{3}
$$

因为 $\Phi_\lambda'(t)=\lambda^2 e^{-\lambda t}(\exp(-\lambda e^{-\lambda t})-t)$。括号内的第一项导数至多 $\lambda/\mathrm e$，在本例小于 1，且 $t=1/2$ 为不动点，故唯一最大点就在此处。代回得 (3)。同一次抽样中被分拆触及的顶点比例趋于 $1-e^{-2\log2}=3/4$。被触及的比例和必须删除的比例不同。

## 2. 常数来自哪一步

对[跨侧图](NEARBY-PRIME-MATCHINGS.md)应用[泊松树式 (1)](RANDOM-SUM-TREES.md)。[Bordenave、Lelarge、Salez 定理 1、2](https://arxiv.org/pdf/1102.0712#page=3)给出，若有限图按均匀根局部弱收敛到给定的单模 Galton–Watson 树，则最大匹配边数除以顶点数有确定极限。其[第 4 页的公式](https://arxiv.org/pdf/1102.0712#page=4)取根度母函数 $\phi(s)=e^{\lambda(s-1)}$ 时，非根子代的母函数 $\phi'(s)/\phi'(1)$ 仍相同，且

$$
t\phi'(1-t)+\phi(1-t)+\phi(1-\phi'(1-t)/\phi'(1))-1=\Phi_\lambda(t).
$$

该定理使用的分子是匹配**边数**。若改为被匹配顶点数，须乘 2。这里局部收敛是依概率的，可沿任意子列用可数个有限根球的对角抽取，取一条几乎必然同时收敛的子子列，逐样本用确定性定理，故原列依概率收敛。最后用[图与删点式 (1)](NEARBY-PRIME-MATCHINGS.md)支付 $O(T/P)$，得到中间一行。随机的是和值，原论文没有研究这些素数图。

函数 $\gamma$ 连续。$\lambda\to\infty$ 时 $\max\Phi_\lambda\to0$。确实，固定大 $A$，在 $\lambda t\ge A$ 时上界为 $(1+A)e^{-A}$，在 $\lambda t<A$ 时上界为 $\exp(-\lambda e^{-A})$，另有 $\Phi_\lambda(0)>0$。用同一随机排列的前缀耦合所有 $K$，任意大的固定 $\lambda$ 给第三行下界，删掉一侧再删中间 $O(T)$ 个位置给上界。由同一耦合和连续性，在 $2K/L$ 的任意固定紧子区间内，绝对误差也可对全部前缀同时趋零，取有限网格后用单调性即可。

## 3. 稀少抽样为何得到首项 1

记全图各颜色边数为 $e_m$。由[邻窗图式 (2)、(3)](NEARBY-PRIME-MATCHINGS.md)，均匀抽一色的边数均值为 $(1+o(1))P/L$，二次矩为 $O(P^2/L^2)$。无放回抽样和的方差至多为 $K$ 倍单次方差（展开协方差即得）。因此 $K\to\infty$ 时总边数除以 $KP/L$ 依概率趋于 1。

先使用[同篇式 (4)](NEARBY-PRIME-MATCHINGS.md)的全窗修剪，抽中的修剪损失期望为 $o(PD)K/Q=o(KP/L)$，其中 $D=T/L$。修剪图最大度 $\le\lceil D\rceil$。共端点的两条边必异色，故抽中的冲突边对期望至多

$$
P\binom{\lceil D\rceil}{2}\frac{K(K-1)}{Q(Q-1)}
 \ll P(K/L)^2=o(KP/L).
$$

每对冲突至多再删一条边即可留下匹配。Markov 不等式和 $T/P=o(1/L)$ 给第一行。固定 $K$ 时没有上述相对方差节省，未声称单个随机和值也有这一精确首项。

## 4. 固定比例偏差有指数小的概率

若 $2K/L\to\lambda\in(0,\infty)$，对每个固定 $\eta>0$，存在 $c_{\lambda,\eta}>0$，使充分大时

$$
\Pr\{|\tau-\gamma(\lambda)|>\eta\}\le 2\exp(-c_{\lambda,\eta} L).
                                                                      \tag{4}
$$

这里指数来自抽样的集中性，不要求前篇的局部收敛有速度。

先证单个均匀颜色满足 $\mathbb E\exp(sF(m))=O(1)$，$F(m)=m/\varphi(m)$，$s>0$ 为足够小的绝对常数。只乘 $p\le L$ 得 $F_L$，其余因子由素因子个数给 $F\le C F_L$。置 $a=sC$。展开 $\exp(aF_L(m))=\sum_{d\mid m}c_d$，系数非负且支撑在 $\prod_{p\le L}p$ 的约数上。这由逐次幂展开 $F_L^j$ 可见。每个 $d$ 的整除概率至多 $2/d+2/T$，且 $\sum c_d=\exp(a\prod_{p\le L}(1-1/p)^{-1})\le L$，最后一步用 Mertens 界并把 $a$ 取小。主和满足

$$
\sum_d c_d/d
 =\sum_{j\ge0}\frac{a^j}{j!}
  \prod_{p\le L}\left(1+\frac{(1-1/p)^{-j}-1}{p}\right)\ll_a1.
$$

因为 $p\le 2j$ 部分至多 $(C_1\log(2+j))^j$，$p>2j$ 用 $O(j/p^2)$ 估计每项偏离 1 的量，乘积有界。故单色指数矩有界。

考虑 $Y=L\nu(G(\mathcal A))/P$。换掉一种颜色 $m$ 为 $m'$，由单色边数界，$Y$ 至多变化 $C_2'(F(m)+F(m'))$。依次揭示前 $K$ 个颜色，取条件期望鞅。给定过去的结果，两个候选下一色的未来用交换这两色耦合，最后集合至多相差上述一次替换。尚余至少 $Q/2$ 种颜色，故下一色的条件指数矩至多为原来的两倍。由交换界对另一候选色再取平均，鞅增量 $Z$ 满足

$$
\mathbb E(Z\mid\text{过去})=0,\qquad
 \mathbb E(e^{s_0|Z|}\mid\text{过去})\le C_3
$$

其中 $s_0>0$ 固定。由 $|e^x-1-x|\le x^2e^{|x|}/2$，在 $|v|\le s_0/2$ 上条件母函数至多 $\exp(C_4v^2)$。迭代 $K$ 次，取足够小的固定正、负 $v$ 得偏离均值 $\eta L/2$ 的概率至多 $2\exp(-c_{\lambda,\eta}L)$。由 (1) 和有界性，$\mathbb EY/L\to\gamma(\lambda)$，同侧边再付 $o(1)$，即得 (4)。

**对异常传播的含义。** 若某种机制用不足 $(\gamma(\lambda)-\eta)P$ 个公共删点消灭一批和值，容许它看过全部图再选删法，能成功的 $K$ 元批次在全体批次中的比例仍满足 (4) 的上界。它可以特选一批，也可能只涉及单个中心。这个结论不排除这些情形。
