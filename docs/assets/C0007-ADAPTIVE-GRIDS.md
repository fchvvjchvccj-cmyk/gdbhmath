# 反射素数对的分格误差，允许看过数据再选区间和模数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [数学笔记](README.md) · [59　可变分格与素数对判别](../INDEX.md#t59)

2026-12-18 · [数学资产库](../MATH-ASSETS.md) · [C0007](../conjectures/C0007.md) · [固定分格推导](../research-quantum/C0007-LITERATURE.md) · [分格判别试验](C0007-PAIR-TEST.md)

**结论的用法。** 同一份估计可控制左侧预先指定的向量权，也可给真素数对按格求和的局部主项。取范数、选择分格都在对目标求平均之前。允许每个偶数各选自己的分法。以下是纸面推导，待独立复核。

## 1. 一侧带向量权的替换

固定 $0<\eta<1/6$、$C>0$，$L=\log X$。令 $\mathcal J\subset[X,2X]$ 为任意 $T\ge X^{1/3+\eta}$ 个连续整数。对偶数 $M\in\mathcal J$ 用中段

$$
I_M=[\lceil M/4\rceil,M-\lceil M/4\rceil]\cap\mathbb Z .
$$

一份分格 $\mathcal P_M$ 先在 $I_M$ 内选至多 $C X^{2/3-\eta/2}$ 个两两不交的整数区间 $I$，允许留空。每个区间任选整数 $1\le q_I\le L^C$，保留全部格子 $B=I\cap(a+q_I\mathbb Z)$，$0\le a<q_I$。

记 $\vartheta(n)=\mathbf1_{n\text{ 为素数}}\log n$。对 $U=X/8,X/4,X/2,X$，当 $U<n\le2U$ 时令

$$
z_U=\exp((\log U)^{1/10}),\quad P_U=\prod_{p<z_U}p,\quad
f(n)=\frac {P_U}{\varphi(P_U)}\mathbf1_{(n,P_U)=1}.
$$

在任意实或复 Hilbert 空间内，固定一族 $\|v_n\|\le L^C$ 的向量。对每个固定 $A>0$，

$$
\boxed{\displaystyle
\sum_{\substack{M\in\mathcal J\\2\mid M}}
\sup_{\mathcal P_M}\sum_{B\in\mathcal P_M}
\left\|\sum_{n\in B}v_n\big(\vartheta(M-n)-f(M-n)\big)\right\|
\ll_{A,C,\eta}TXL^{-A}.}                                      \tag{1}
$$

常数与维数、向量选择和 $\mathcal J$ 的起点无关。向量可针对整个目标区间设计，不能在每个 $M$ 内重选。

**证明。** 沿用[固定分格第 3 节](../research-quantum/C0007-LITERATURE.md)的分段卷积。取 $h=\lfloor X^{1/3+\eta/4}\rfloor$，在右侧四段上应用 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen 定理 1.1(ii)](https://arxiv.org/pdf/2411.05770#page=4) 的一次相位情形，可用短区间指数参数 $\eta/8$。对任意固定 $D>0$，除测度 $O_{D,\eta}(XL^{-D})$ 的起点外，完全落入 $(U,2U]$ 的右段 $K=(x,x+h]\cap\mathbb Z$ 满足

$$
\sup_\xi\left|\sum_{m\in K}(\Lambda(m)-f(m))e^{2\pi i m\xi}\right|
\ll_{D,\eta} h L^{-D}.
$$

每个二倍区间在 $[0,h)$ 内平均网格起点的平移，可固定分法使坏段合计 $O((X/h)L^{-D})$ 个，未覆盖的端点合计 $O(h)$ 个整数。左侧用任意固定的长 $h$ 整数段 $J$ 划分。

对固定段对、模数、余类，取卷积

$$
c_{J,K,q,a}=(\mathbf1_{J\cap(a+q\mathbb Z)}v)*
                \big(\mathbf1_K(\Lambda-f)\big).
$$

右段好时，向量 Parseval 和支撑长度至多 $2h$ 依次给出

$$
\|c_{J,K,q,a}\|_{\ell^2}\ll h^{3/2} L^{C-D},\qquad
\|c_{J,K,q,a}\|_{\ell^1}\ll h^2 L^{C-D}.
$$

只涉及有限个向量，取其张成空间的正交基即可。坏段用 $\ell^1$ 界 $O(h^2L^{C+1})$，这里由 [Mertens 乘积估计](https://personal.science.psu.edu/rcv4/FACPRIM.pdf#page=154) 有 $f\ll L^{1/10}$。每个右段至多与 $O(T/h)$ 个左段配对。即使把所有 $q,a$ 的绝对代价都加起来，总量也只有 $O(TXL^{3C+1-D})$。

具体地，对每个 $M$，整段落在某个选定区间内的 $J$ 只会用到一个模数。先逐格用三角不等式，再用上述所有 $J,K,q,a$ 的 $\|c_{J,K,q,a}(M)\|$ 之和控制，就可同时处理任意分法。左侧跨区间端点的段及右侧漏下的两端，每个 $M$ 共损失

$$
O\big((1+X^{2/3-\eta/2})h L^{C+1}\big)
=O(X^{1-\eta/4}L^{C+1}).
$$

删去右侧高次素数幂再付 $O(\sqrt X L^{C+2})$。取 $D>A+3C+3$ 得 (1)。

## 2. 每个余类的真素数对主项

令 $\nu_p(M)$ 是 $0,M$ 模 $p$ 占据的余类数。写

$$
\mathfrak S_q(M,a)=
\mathbf1_{(a(M-a),q)=1}
\left(\frac q{\varphi(q)}\right)^2
\prod_{p\nmid q}\frac{1-\nu_p(M)/p}{(1-1/p)^2}.
$$

任意固定 $A,J_0>0$，除 $\mathcal J$ 内至多 $O_{A,J_0,C,\eta}(T L^{-J_0})$ 个偶数外，同一 $M$ 的全部允许分法满足

$$
\boxed{\displaystyle
\sup_{\mathcal P_M}\sum_{B=I\cap(a+q\mathbb Z)\in\mathcal P_M}
\left|\sum_{n\in B}\vartheta(n)\vartheta(M-n)
-\frac{|I|}{q}\mathfrak S_q(M,a)\right|
\ll_{A,J_0,C,\eta}XL^{-A}.}                                  \tag{2}
$$

$|I|$ 是分余类前的整数个数。格子可以很短，误差只保证合计值。

**证明。** 先在 (1) 取 $v_n=\vartheta(n)$，再反射 $n\mapsto M-n$、取 $v_n=f(n)$，必要时把向量界的指数增大到至少 1。反射将区间送到区间，将 $a$ 送到 $M-a$，因而第二次也在同一类分法里。两步把 $\vartheta\vartheta$ 换成 $ff$。对两个误差用指数 $A+J_0+1$ 和 Markov 不等式即可。

剩下的 $ff$ 可逐个 $M$ 处理。按两侧二倍区间把 $I$ 切成有界个子区间。其上两侧的截点固定，所有 $p\mid q$ 都小于较小截点 $z$。禁用余类的乘积恒零。可用余类上每个 $p\mid q$ 贡献 $(1-1/p)^{-2}$，更高次幂已由模 $q$ 的步长处理。其余素数若双侧都筛，排除 $\nu_p(M)$ 个余类，若仅单侧筛，排除一个余类，抵消该侧归一化。

在长度 $b$ 的子区间上，按 $n=a+qk$ 作相邻两阶 Bonferroni 截断，取阶数 $l=\lfloor L^{1/3}\rfloor$ 与 $l+1$。每项按中国剩余定理把计数换成 $b/q$ 乘密度，单项取整误差 $O(1)$。设 $z'$ 为较大截点，项数至多 $(1+2z')^{l+1}=X^{o(1)}$。密度上下界之差至多

$$
\frac{(2\sum_{p\le z'}1/p)^{l+1}}{(l+1)!},
$$

比任意固定对数负幂小，两侧归一化至多 $O(L^{1/5})$。补入 $p\ge z$ 的双侧局部因子只产生相对误差 $O(L/z)$，因为 $p\mid M$ 的至多 $O(L)$ 个，其余的偏差为 $O(p^{-2})$。局部乘积至多为对数的固定次幂。合计主项误差用 $\sum_B |I|/q\le |I_M|$，取整误差用格数 $O(X^{2/3-\eta/2}L^C)$，即得 (2)。

## 3. 能读出什么

- 取 $q=1$ 和整个中段，主项为 $|I_M|\mathfrak S_1(M,0)$。偶数时奇素数的因子至少为 $1-1/(p-1)^2$，其乘积有正下界。故在 (2) 的好目标上，真素数对总权 $\gg X$。由第一步替换，混合总权 $\sum_n\vartheta(n)f(M-n)$ 也有同一下界，必要时合并两个例外集。
- [C0007](../conjectures/C0007.md) 原来的 $\lfloor\sqrt M\rfloor$ 分块和模 35 只是其中一种分法。由于 (2) 控制逐格绝对误差，对每格分别作斜率绝对值至多 1 的截断再相加，误差照旧。还可以在固定细网格与原分块的公共细分上使用 (1)，见[判别试验](C0007-PAIR-TEST.md)。
- 此处的局部主项保留了 $M$ 的素因子以及余类限制。例外集依旧允许包含个别没有任何分拆的偶数。证明既未给出这种例外，也未将其排除。
