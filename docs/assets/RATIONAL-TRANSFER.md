# 用一张有理式表搬动素数端点，需要多少条公式

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-r)　·　[28　条件归约和覆盖障碍](../INDEX.md#t28)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [因子覆盖代价](FACTOR-COVER-COST.md) · [自由匹配](FACTOR-MATCHING.md) · [异常传播](EXCEPTION-PROPAGATION.md)

**问题。** 把新偶数 $M$ 的候选素数 $p$ 换成旧偶数 $N$ 的素数 $p'$，希望 $M-p$ 和 $N-p'$ 有公共素因子。若每一行都能按数据任意选一条有理式，一张很短的公式表够不够？

**结论。** 即使允许看完目标和全部候选再造表，对固定次数、系数至多为 $M$ 的固定次幂的有理式，要覆盖正比例的筛后候选，所需公式数至少是 $M$ 的一个正幂。这个结论适用于指定的公共因子机制。允许引入全新的因子、调用另一个算术算法，或只处理某个孤立的点，都需另行分析。

**来源。** 素性证书仓库 `Collision.lean` 的 `factors_of_equality` 与 `collision_card` 将同余碰撞限制在固定非零整数的素因子集中。配合整除覆盖的乘积计数与本项目[禁用剩余类的上界](SIEVE-OVERLAP.md)，可得到以下推广。原文件涉及幂同余，下文是另行推导的纸面结论，未作 Lean 核验。

## 1. 允许怎样的选表

取充分大的偶数 $M$ 和 $M/2\le N<M$ 的偶数 $N$。令 $h=M-N$，沿用[覆盖篇](FACTOR-COVER-COST.md)的 $L=\log M$、$1/8\le\alpha<1/4$、$z=M^\alpha$、$U_M$ 和 $\mathcal R$。每行是一个 $p\in\mathcal R$，记 $q=M-p\ge M/2$。

表中每项为 $P_i(x)/Q_i(x)$，其中 $P_i,Q_i\in\mathbb Z[x]$，$Q_i$ 不是零多项式。若两者在 $M$ 处同时为零，就同时除去 $x-M$，直到至少一个在 $M$ 处非零。因 $p<M$，这不会改变任何行上的取值和可用性。

一行被表覆盖是指至少有一个 $i$ 满足

$$
Q_i(p)\ne0,\qquad p'=P_i(p)/Q_i(p)\in\mathbb P,\qquad
2\le p'\le N-2,\qquad \gcd(q,N-p')>1 .
\tag{1}
$$

我们允许不同的行复用同一素数 $p'$，也允许公共因子等于某个补数本身。这放宽了[自由匹配篇](FACTOR-MATCHING.md)对见证的要求。若想用公共因子证明合数，仍须核对它是真因子。

## 2. 每条公式只需记录一个非零整数

对每项记

$$
\Delta_i=NQ_i(M)-P_i(M),\qquad
d_i=\begin{cases}
|\Delta_i|&\Delta_i\ne0,\\
|Q_i(M)|&\Delta_i=0.
\end{cases}
$$

由预处理知 $d_i\ge1$。**若第 $i$ 项覆盖 $p$，则要么 $(q,d_i)>1$，要么 $p'=p-h$。**

**一般情形。** 取整除 $q$ 和 $N-p'$ 的素数 $\ell$。由 $p\equiv M$、$p'\equiv N\bmod\ell$，在整数等式 $Q_i(p)p'=P_i(p)$ 中代入，得 $\ell\mid\Delta_i$。当 $\Delta_i\ne0$ 就已足够。没有在模 $\ell$ 下对分母作除法。

**退化情形。** 若 $\Delta_i=0$，同一个整数等式模整个 $q$ 化简为

$$
q\mid (N-p')Q_i(M).
$$

若 $(q,Q_i(M))>1$，用 $d_i$ 记录即可。否则 $q\mid N-p'$。又 $0<N-p'<M\le2q$，故只能是 $N-p'=q$，也就是 $p'=p-h$。这是移动素数端点而完全保持补数的唯一剩余分支。

**手算检查。** 取 $M=52,N=28,p=7$，则 $q=45$。公式 $p'=p+6$ 给 $13$，旧补数为 $15$，$\Delta=28-58=-30$。公式 $p'=(p+32)/3$ 也给 $13$，但 $\Delta=84-84=0$。后一情形分母在 $M$ 的值为 3，确实与 45 有公因子。若把零差当作普通的有限素因子表，就会漏掉这一分支。

## 3. 保持补数的分支有多少行

该分支同时要求 $p,p-h$ 为素数，且 $M-p$ 没有小于 $z$ 的素因子。记这类行数为 $T_0$。对 $D=\lfloor M^{1/16}\rfloor$，除去 $p$ 或 $p-h$ 不超过 $D$ 的至多 $2D$ 个例外，须避开模每个素数 $s\le D$ 的 $0,h,M$ 三个剩余类。

若某一处三个类已占满，则只余上述例外。否则记不同类数为 $\nu_s$。用[重合篇式 (1)–(2)](SIEVE-OVERLAP.md)，取三个参数均为 $\lfloor D^{1/3}\rfloor$，得

$$
T_0\ll\frac{M}{L^3}
\prod_{s\le D}(1-1/s)^{-(3-\nu_s)}+D^6+2D.
$$

只有 $s\mid hMN$ 时可能发生碰撞，每处损失的指数至多为 2。因 $0<hMN\le M^3$，由 [Mertens 公式](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)，上式给出

$$
T_0\ll M(\log\log M)^2/L^3=o(U_M).
\tag{2}
$$

这里上界对 $N$ 一致。$h=0$ 会让两条素数条件重合，故必须排除。所有零差公式共用这一个例外集合，不能按公式数重复累加。

## 4. 长度下界与次数代价

记 $\mathcal T$ 为 $\prod_i d_i$ 的不同素因子中不小于 $z$ 的那些。若表覆盖至少 $\rho U_M$ 行，$\rho>0$ 固定，则

$$
\boxed{\displaystyle
|\mathcal T|\gg_{\alpha,\rho} M^{\alpha+\eta},\qquad
\sum_i\log d_i\gg_{\alpha,\rho}M^{\alpha+\eta}\log M}
\tag{3}
$$

对某个 $0<\eta<1/2-\alpha$ 成立。

**证明。** 扣去 (2) 后，至少 $\rho U_M/2$ 行的 $q$ 含 $\mathcal T$ 中的素因子。若其中至少 $\rho U_M/4$ 行有 $[z,\sqrt M]$ 中的因子，直接用[覆盖篇式 (2)](FACTOR-COVER-COST.md)。否则有至少 $\rho U_M/4$ 行只能靠大于 $\sqrt M$ 的因子处理。每个这样的素数在 $1,\ldots,M$ 中至多有 $\sqrt M$ 个倍数，故至少有 $\gg_\rho\sqrt M/L^2$ 个不同因子。适当缩小 $\eta$，两种情况都给出第一式。第二式由 $\prod_{\ell\in\mathcal T}\ell\mid\prod_i d_i$ 及 $\log\ell\ge\alpha L$ 得到。

若预处理后的次数至多为 $d$、系数绝对值至多为 $H\ge1$，则 $d_i\le (M+1)(d+1)HM^d$。由 (3)，表长 $K$ 满足

$$
K\big((d+1)\log M+\log(2(d+1)H)\big)
\gg_{\alpha,\rho}M^{\alpha+\eta}\log M.
\tag{4}
$$

特别地，$d$ 有界且 $H\le M^C$，$C$ 固定时，$K\gg M^{\alpha+\eta}$。对原始次数有界、系数多项式有界的表，预处理后仍属同类，因为除以 $x-M$ 每步仅作有限次乘 $M$ 与加法。

## 5. 三个可以实际使用的结论

**要求每一行都能转移时，表长至少接近四次方根。** 固定次数上界和系数增长指数。若表必须覆盖所有 $p\le M/2$ 的素数，甚至只要求覆盖所有 $M-p$ 不带小于 $M^{1/8}$ 的素因子的行，则对每个固定的 $0<\delta<1/8$ 都有

$$
K\gg_\delta M^{1/4-\delta}.
$$

取 $\alpha=1/4-\delta$。所要求的行包含这一更高阈值下的全部 $\mathcal R$，由[覆盖篇式 (1)](FACTOR-COVER-COST.md)有 $|\mathcal R|\gg_\delta U_M$，故可用 (4)。常数允许依赖 $\delta$ 及次数、系数的限制。这个结论可用于检验试图从旧反例推出新反例的全覆盖方案。若只覆盖低阈值下的固定比例，则未必覆盖高阈值的行，不能这样换阈值。

**任意重选的平移表。** 若只许 $p'=p-b$，$|b|\le M$，则 $\Delta=b-h$。$b=h$ 只能处理第 3 节的行。要覆盖固定正比例，即使按每个目标重新选允许位移、再让每行自行挑选位移，仍需要 $\gg M^{\alpha+\eta}$ 个不同位移。固定 $p$ 是 $b=0$ 的特例，与[上一轮沿用原因子的问题](EXCEPTION-PROPAGATION.md)一致。

**自由选择与固定公式有差别。** 取 $\alpha=1/8$，由[匹配篇第 5 节](FACTOR-MATCHING.md)，存在 $\gg U_M$ 个确实能找到不同旧素数端点的合数行。对如此多的行，少量低次有理式无法提供全部配对。式 (4) 也允许一条次数很高或系数很大的式子付出较大代价，故不能解释成所有程序的运行时间下界。若机制允许不共享任何素因子，(1) 就不适用。
