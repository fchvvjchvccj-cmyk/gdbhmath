# 随机删点附录，覆盖概率从低到高的过渡区间

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [跨学科方法](../contents/cross-field.md)

2026-12-16 · [硬核模型和一阶阈值](RANDOM-THINNING.md) · [调研总览](../RESEARCH-CROSS-FIELD.md)

**待复核的纸面推论。** 保持前篇式 (3) 定义的同一批目标 $\mathcal T_X$，不再因下文使用的第二份平均估计而改变它。每颗不超过 $2X$ 的真素数独立以概率 $p$ 保留一次。设 $L=\log X$，$\gamma$ 为欧拉常数，$C_2=\prod_{\ell>2}(1-(\ell-1)^{-2})$，各处均用自然对数。固定实数 $t$，取

$$
\tau=\frac{C_2Xp^2}{L^2}
=L-\log L-\log\log L-\gamma-2+t .
\tag{1}
$$

则缺失的目标数应依分布趋于 $\operatorname{Poisson}(e^{-t})$，所有目标都保有分拆的概率趋于 $\exp(-e^{-t})$。下文给出推导。这里 $-\gamma$ 来自小素数筛掉的比例，$-2$ 来自分拆两端的对数权，$-\log L$ 来自最危险的一段目标只有 $X/L$ 长。没有给出有限 $X$ 的有效误差常数。

## 1. 为什么必须多算一项

记 $u=N/X$、$f(N)=\prod_{\ell\mid N,\ell>2}(\ell-1)/(\ell-2)$。沿用前篇的异端无序对数 $m_N$、中点指示 $e_N$、缺失概率 $q_N$。在 $\mathcal T_X$ 上，先用定义中的加权下界，扣掉高次幂，对其余每对取权重上限 $\log^2(2X)$，得到一致界

$$
\frac{m_NL^2}{C_2X}\ge u f(N)(1-O(1/L)).
\tag{2}
$$

这足以控制不典型目标。要算出式 (1) 的常数，还需对绝大部分目标多保留一项。下证除 $O(X/L^5)$ 个目标外，在 $\mathcal T_X$ 上有

$$
\frac{m_NL^2}{C_2X}
=u f(N)\left(1+\frac{2-2\log u}{L}
+O\left(\frac{(\log L)^2}{L^2}\right)\right).
\tag{3}
$$

### 1.1 用相同的主弧因子消去未知级数

令 $g(v)=\log\max(v,L^{-5})$，$0\le v\le2$。对 $w=1,g$ 写

$$
S_w(\alpha)=\sum_{1\le n\le 2X}\Lambda(n)w(n/X)e(n\alpha),\qquad
A_w(N)=\sum_{a+b=N}\Lambda(a)\Lambda(b)w(a/X),
$$

其中 $e(v)=\exp(2\pi i v)$。目标是对除去的少量例外以外的 $N$ 证明

$$
A_g(N)=(\log u-1)A_1(N)+O(X/L^2).
\tag{4}
$$

这里只借用 [Bhowmik–Grimmelt 第 4 节的 Siegel–Walfisz 估计及命题 4.1](https://arxiv.org/pdf/2607.27282v2#page=13)。有权的比较步骤在下面展开。令 $R=L^{40}$，在单位圆上以每个既约 $a/q,\ q\le R$ 为中心，取半宽 $2R/X$ 的主弧。充分大时它们互不相交。

**次弧。** Dirichlet 逼近给出 $R<q\le X/R$、$|\alpha-a/q|\le 1/q^2$ 的既约逼近。取逼近上限 $\lfloor X/R\rfloor$，若分母不超过 $R$，就已落在主弧内。由[式 (4.8)](https://arxiv.org/pdf/2607.27282v2#page=16)，$|S_1|\ll XL^{-16}$。另一方面 $\int_0^1|S_w|^2\ll XL^2(\log L)^2$。所以 $S_1 S_w$ 在次弧的傅里叶系数平方和至多 $O(X^3L^{-30}(\log L)^2)$。超过 $X/L^2$ 的系数只有 $O(X/L^5)$ 个，两个 $w$ 一起排除。

**主弧。** 记 $I_w(\beta)=\int_0^{2X} w(v/X)e(v\beta)\,dv$。当 $\alpha=a/q+\beta$ 在上述主弧上时，

$$
S_w(\alpha)=\frac{\mu(q)}{\varphi(q)}I_w(\beta)+O(XL^{-200}).
$$

确实，对各互素余数类的前缀用 Siegel–Walfisz。长度小于 $\sqrt X$ 的前缀用平凡界，其余前缀的模数至多是该长度对数的固定幂。非互素项只能是整除 $q$ 的素数的幂。各类主项相加得到 Ramanujan 和 $\mu(q)$。分部求和损失至多常数倍 $(1+X|\beta|)\log L$，再乘类数仍只损失固定对数幂。起初取足够大的节省即可。主弧总长度 $O(R^3/X)$，所以两因子展开的误差合计 $o(X/L^2)$。

$w$ 的最大值绝对值与总变差均为 $O(\log L)$，故 $|I_w(\beta)|\ll\log L\min(X,1/|\beta|)$。把 $\beta$ 积分延至全实轴，每个既约分数的积分尾部在乘算术系数前至多 $O(X(\log L)^2/R)$。系数绝对值求和至多 $\sum_{q\le R}1/\varphi(q)\ll(\log(2R))^2$，最后一步可用 $q/\varphi(q)\ll\log(2q)$。总尾项仍为 $o(X/L^2)$。

实轴积分按卷积反演等于 $\int_0^N w(v/X)\,dv$。两种 $w$ 前面的有限算术和完全相同，故可直接相减。两积分之比为 $\log u-1+O(L^{-5})$，且 $A_1(N)\ll XL^2$，得到式 (4)。这里没有假定误差对所有 $N$ 都小。

### 1.2 从对数权还原无序计数

去掉任一端小于 $X/L^5$ 的项和高次素数幂。前者在 $A_1$ 中损失 $O(X/L^3)$，后者损失 $O(\sqrt X L^3)$，在 $A_g$ 中再乘 $O(\log L)$ 即够。被去掉的真素数对的无权个数至多 $O(X/L^5)$。其余真素数对有

$$
\frac1{\log a\log b}
=L^{-2}\left(1-\frac{g(a/X)+g(b/X)}{L}
+O\left(\frac{(\log L)^2}{L^2}\right)\right).
$$

乘回 $\Lambda(a)\Lambda(b)$ 求和，两端对称产生 $2A_g$。代入式 (4) 及 $\mathcal T_X$ 的定义 $A_1(N)=2C_2N f(N)+O(X/L^2)$，扣掉至多一个中点再除以 2，得到式 (3)。一阶相对误差若只知道 $o(1)$，乘上 $\tau\sim L$ 后不足以确定极限常数。

## 2. 主要贡献来自哪些偶数

令 $x=L(N/X-1)$。先固定 $0\le a<b<\infty$，只看 $a\le x<b$，对应目标区间长 $(b-a)X/L$。令

$$
y_0=L/(\log L)^2,\qquad y_1=L/10 .
$$

对 $y=y_0,y_1$，数其中没有奇素因子 $\le y$ 的偶数。模 $Q_y=\prod_{\ell\le y}\ell$ 逐周期计数，它们占全体整数的比例为 $\tfrac12\prod_{2<\ell\le y}(1-1/\ell)=\prod_{\ell\le y}(1-1/\ell)$。素数定理给 $Q_{y_1}=X^{1/10+o(1)}$，一段内余下的不完整周期可忽略。由 [Mertens 乘积公式，Lichtman 定理 1.1](https://arxiv.org/pdf/2002.03361#page=1)，两个截点得到的个数都渐近于

$$
(b-a)\frac{e^{-\gamma}X}{L\log L}.
\tag{5}
$$

两者之差是低阶量。前篇用均值定理排除的 $O(X/L^4)$ 个目标和式 (3) 的 $O(X/L^5)$ 个额外例外相对式 (5) 也可忽略。**额外例外仍属于原随机试验**，须用式 (2) 控制其贡献。

在通过 $y_1$ 的集合上，$\log f(N)$ 的平均为 $O(1/(L\log L))$。事实上，对每个 $\ell>y_1$，每个保留的模 $Q_{y_1}$ 余数类中被 $\ell$ 整除的比例为 $1/\ell+O(Q_{y_1}L/X)$，常数可依赖 $a,b$。乘 $1/(\ell-2)$ 求和至 $2X$，总的计数误差可忽略。主项 $\sum_{\ell>y_1}1/(\ell(\ell-2))\ll1/(y_1\log y_1)$，按二倍段使用素数计数上界即得。于是除去相对比例 $o(1)$ 的点，$f(N)=1+o(1/L)$，例如可把 $\log f$ 的阈值取为 $1/(L\sqrt{\log L})$。

## 3. 把误差放回概率

$Xp^4+p=o(1)$，所以 $\log q_N=-p^2m_N+o(1)$ 一致成立。在上节典型的有界 $x$ 区间内，式 (3) 给出

$$
p^2m_N=\tau+x+2+o(1),\qquad
q_N=(1+o(1))\frac{L\log L}{X}e^{\gamma-t-x}.
\tag{6}
$$

有两类剩余贡献需要控制。

1. 若有奇素因子 $\ell\le y_0$，则 $f(N)\ge1+1/y_0$。式 (2) 使 $q_N\ll e^{-\tau}\exp(-c(\log L)^2)$，全区间求和趋零。
2. 对其余目标，式 (2) 给 $q_N\ll e^{-\tau}e^{-x/2}$。每段 $j\le x<j+1$ 通过 $y_0$ 的数至多 $O(X/(L\log L))$，由周期计数一致成立。因此有界区间内前述低阶例外贡献趋零，$x\ge A$ 部分至多 $O_t(e^{-A/2})$。

先在固定有界区间上用式 (5)、(6) 作分段求和，再令区间扩大，得到 $\sum_{N\in\mathcal T_X}q_N\to e^{-t}\int_0^\infty e^{-x}\,dx=e^{-t}$。又 $\max q_N\to0$ 且 $Xp^3\to0$，代入[前篇第 3 节](RANDOM-THINNING.md)即得开头的覆盖概率。

**检查边界。** 若在前篇取 $p^2=L^3/(C_2X)$，则比式 (1) 中任一固定 $t$ 的保留率都高，故由单调性，全部所选目标存活的概率趋于 1。以上结论只涉及指定好目标集，不能把原来的例外目标加入。尤其不能由此推出无条件逐点哥德巴赫结论。
