# 反射空位的算术供给与余项

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [几何恢复、观测与容量](../contents/research-geometry.md)

第五轮 · [临界尺度定理](BLOCK-SCALES.md) · [有限定义](BLOCK-FLOW.md)

下文 $M=4^k,\ H=\sqrt M,\ L=\log M$，$c>0$ 固定，所有 $o$ 与隐常数可依赖 $c,\theta$。取长度 $\ell\asymp h=M^\theta$ 的整区间 $K\subset[1,M)$，允许任意整数起点 $x$。记 $A(K)$ 为其中 $pq$ 的数目，$p,q>cH$ 均为素数，按乘积计一次，允许平方。足够大时这恰为允许合数数。记 $t=x/M$。以下三项相互独立，均不要求 $M$ 存在素数分拆。

1. 若 $\theta>17/30$，则对所有这样的 $K$ 一致成立

$$
A(K)=\frac{2\ell}{L^2}\left([\log(t/c^2)]_++o(1)\right). \tag{1}
$$

2. 若 $\theta=1/2$，对任意一族互不相交的这类 $K$，对每个固定 $A>0$，除 $O_{A,c}(H/L^A)$ 个外 (1) 成立。例外数可以在每个固定 $M$ 内计，不需要在偶数间取平均。
3. 若 $\theta>1/3$，所有块都满足

$$
0\le A(I_j)+A(J_j)-B_j(c)\ll_{c,\theta} h/L^3. \tag{2}
$$

因此前两条均可用于真实可替换位置。**没有得到 $\theta=1/2$ 的全部块下界。** 第二条的例外不能用于保证最小块，尤其首块。

## 1. 从几乎所有素数短区间推出全部乘积区间

采用 [Guth–Maynard，Corollary 1.4](https://arxiv.org/pdf/2405.20552#page=3) 的几乎所有短区间素数定理。只需其固定正幂长度 $Y\ge X^{2/15+\epsilon},\ Y\le X^{.99}$ 时，除 $O_A(X/\log^A X)$ 个整数起点外主项为 $Y/\log X$、相对误差 $o(1)$。若 $\theta\ge .99$，先分解成长度 $M^{4/5}$ 的子区间，最后不足一段对整数计数的贡献至多 $O(M^{4/5})$，主项的相对位置变化为 $o(1)$。下面取 $17/30<\theta<.99$。

先数有序对。对 $p\in(cH,H/c]$，$q$ 落在以 $x/p$ 为起点、长度 $\ell/p\asymp H^{2\theta-1}$ 的区间，截于 $cH$ 以上。若 $x+\ell\le c^2M$ 则没有贡献。其余情形 $x\gg_c M$，所有相关 $x/p\asymp_c H$。穿越 $q=cH$ 的 $p$ 至多 $O_c(\ell/H+1)$ 个整数，各自即使全计也只共贡献 $O_c((\ell/H+1)^2)=o(\ell/L^2)$。因此只需考虑 $cH<p\le x/(cH)$ 的完整区间。两端开闭及向下取整产生 $O_c(H)$ 项，亦为 $o(\ell/L^2)$。

重点在于对**每个** $x$，映射 $p\mapsto\lfloor x/p\rfloor$ 重数一致有界，因为 $x/p^2\gg_c1$。把所有可能的长度用比值 $1+1/L$ 的上下网格夹住，共 $O_c(L)$ 个长度，且 $2\theta-1>2/15$。起点只需有限个可比于 $H$ 的二进区间。以上定理给出的所有坏起点总数仍为 $O_{A,c}(H/L^A)$，可对长度预留一个额外对数幂。它们在任何一个乘积区间中至多对应同阶个 $p$，即使全部使用平凡上界，损失也为 $O_{A,c}(\ell/L^A)$。此处不需要将例外数再乘乘积区间的个数。

其余 $p$ 的有序贡献相加为

$$
\frac{2\ell}{L}(1+o(1))\sum_{cH<p\le x/(cH)}\frac1p
 =\frac{4\ell}{L^2}\left([\log(t/c^2)]_++o(1)\right).
$$

最后一步为素数定理分部求和，对可比范围中的可变端点是加性一致估计。平方至多 $O_c(\ell/H+1)$ 个，除二后得 (1)。对固定宏观区间也可直接分两次用素数定理，或分成长度 $M^{4/5}$ 后求黎曼和，故[尺度篇式 (5)](BLOCK-SCALES.md)中的合数上界不依赖细分指数。

## 2. 平方根长度上的均方控制

取 $\theta=1/2$。在对数坐标中定义

$$
\nu=\sum_{cH<p\le H/c}\frac{\delta_{\log(p/H)}}p,\qquad
 d\mu(v)=\frac{[\,\log c<v\le-\log c\,]}{\log H+v}\,dv .
$$

取 $0<c<1$，$c=1$ 时为空。以 $F,U$ 记两者 Fourier 变换，核 $e^{-itv}$。有 $\|F\|_\infty+\|U\|_\infty\ll_c1/L$。证明所需的一致界为

$$
\sup_{|t|\le H^3}|F(t)-U(t)|\ll_{A,c} L^{-A}\quad(\forall A>0). \tag{3}
$$

在 $|t|\le\exp(2(\log H)^{1/3})$ 用经典素数定理余项 $O(x\exp(-a\sqrt{\log x}))$ 和分部求和，误差只多一个 $O_c(1+|t|)$ 因子。以上范围之外，$U(t)\ll_c1/(L|t|)$。对 $F$ 用 [Teräväinen，Lemma 8，取单个素数多项式](https://arxiv.org/pdf/1510.06005#page=10)。该引理给完整二进段，以下说明截取子段。分解成有限个 $N\asymp_c H$ 的二进段。在每段以对数变量中的光滑截断代替子段指示，过渡宽度 $L^{-D}$，误差至多 $O_c(L^{-D}+1/H)$。截断的变换模长为 $O_{D,c}(L^{2D}/(1+s^2))$。作 Fourier 反演，$|s|\le |t|/2$ 的频率平移仍在引理范围，随意多的对数节省可吸收 $L^{2D}$。其余用平凡界和尾积分，取 $D>A+2$。这证明 (3)。

取 $\psi$ 为非负光滑单位积分核，支撑 $[-1,1]$，$\epsilon=H^{-1}L^{-D}$，记 $\psi_\epsilon(v)=\epsilon^{-1}\psi(v/\epsilon)$。对任意固定 $D$ 和 $A$，

$$
\left\|\psi_\epsilon*(\nu*\nu-\mu*\mu)\right\|_2^2\ll_{A,D,c} L^{-A}. \tag{4}
$$

由 Plancherel，被积函数为常数倍 $|\widehat\psi(\epsilon t)|^2|F-U|^2|F+U|^2$。直接展开平方积分有

$$
\int_{-T}^{T}|F(t)|^2dt\ll_c T/H+\log H .
$$

对角用 $O(T/H)$，不同下标 $p\ne q$ 的积分模长至多 $2/|\log(p/q)|\ll_c H/|p-q|$，用全整数调和和即可。$U$ 的平方可积。先到 $\epsilon^{-1}$ 再按倍增拆到 $H^3$，核的快速衰减使 $|F+U|^2$ 的加权积分至多为对数幂，(3) 给任意对数节省。$H^3$ 以上直接用核的快速衰减。这证明 (4)。

对 $K$ 对应的对数区间 $J$ 积分时乘回 $Me^v$ 即恢复有序整数计数。只考虑产品支撑附近，$|J|\ll_c1/H$。平滑引起的边界误差为 $O_c(M\epsilon+1)$，因为每个整数最多两种有序分解，连续密度也有界。核内因子 $e^v$ 的相对变化为 $O(\epsilon)$，同样可吸收。对不交区间分别 Cauchy，再在 (4) 上求和，平滑误差函数对应的计数误差平方和至多 $O_{A,D,c}(M^2H^{-1}L^{-A})$。取 $D>4$，单块边界误差 $o(H/L^3)$。故误差超过 $H/L^3$ 的块数是 $O_{A,c}(H/L^A)$，可预留额外对数幂。连续卷积密度在 $v\le0$ 为

$$
\frac4{L^2}[v-2\log c]_++O_c(L^{-3}).
$$

除二并去掉至多 $O_c(1)$ 个平方即得第二条。忽略起点接近零的区间没有问题，那里两种卷积均无支撑。

## 3. 扣除与另一端重合的位置

若乘积 $pq$ 在 $K$ 中却未给新的完整可替换位置，或者同一位置被两端的合数重复计算，则另一端 $M-pq$ 是素数或允许合数。对小素数上筛 $p,q,M-pq$ 即可。以下给出在 $\theta>1/3$ 仍适用的薄带误差。

令 $X$ 为 $K$ 的起点，只需 $X\asymp_c M$。暂将 $p,q$ 放大为整数 $r,s$，要求 $cH<r\le H/c,\ X\le rs<X+\ell$。于是 $s\asymp_c H$。对 $d\le H^\epsilon$ 及任意两个指定余类 $r\equiv a,s\equiv b\bmod d$，计数为

$$
\frac{\ell}{d^2}\int_{cH}^{H/c}\frac{dy}{y}
 +O_c\left((H/d)^{2/3}+1+\ell/(Hd)\right). \tag{5}
$$

确实，按 $r=a+dm$ 求和，内层长度为 $\ell/(dr)$，积分误差 $O_c(\ell/(Hd))$。余下是两条端曲线的锯齿和。相位 $(X'/(a+dm)-b)/d$，$X'=X$ 或 $X+\ell$，二阶导数可比 $d/H$。设 $N=H/d$，对第 $l$ 个谐波，[van der Corput 二阶导数估计](https://people.math.harvard.edu/~elkies/M229.19/vdc.pdf)给 $O_c(\sqrt{Nl}+\sqrt{N/l})$。用 [Erdős–Turán 差异度不等式](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/5F477D0891318DC5B434FC2A7A6E4EA8/S1446788700000860a.pdf/notes-on-erdos-turan-inequality.pdf) 截到 $N^{1/3}$，得到 $O_c(N^{2/3})$。对分数部的区间指示积分即控制锯齿和，取左闭或右闭版本都成立。

对每个奇素数 $p_0$，$rs(M-rs)\equiv0\bmod p_0$ 有 $3p_0-2$ 个余类对，因为 $p_0\nmid M$。在 2 处有 3 个。对平方自由 $d$ 用中国剩余定理合并，密度为 $g(d)$，$g(p_0)=3/p_0+O(p_0^{-2})<1$。用 (5) 逐类相加，粗略余项 $O_c(d^2(H^{2/3}+1+\ell/H))$ 已足够。取 Selberg 上筛参数 $z=H^\kappa$，$\kappa>0$ 充分小，余项总计至多

$$
O_c(z^{6+o(1)}(H^{2/3}+1+\ell/H))=o(\ell/L^3)
$$

只须 $6\kappa<\min(2\theta-2/3,1)$。筛权的大小与下节同。主项 $O_c(\ell/\log^3 z)$。$M-pq$ 若为不超过 $z$ 的小素数，另加 $O(z)$ 个乘积。故所有重合位置共 $O_{c,\theta}(\ell/L^3)$，得 (2)。同法只筛 $rs$ 得到所有块 $A(K)\ll_{c,\theta}\ell/L^2$。上筛不提供全部块的匹配下界。

## 4. 真素数对的逐块上界及所用筛常数

这里仅使用 [Selberg 上筛的平方权公式，Theorem 1.1](https://web.math.princeton.edu/~gyujino/Selbergsieve.pdf)。对除数局部密度 $g(p)=r/p+O(p^{-2})<1$，参数 $z$ 的主项分母为

$$
V(z)=\sum_{d\le z}\mu^2(d)\prod_{p\mid d}\frac{g(p)}{1-g(p)}
 \ \sim\ \frac{\log^r z}{r!}\prod_p\frac{(1-1/p)^r}{1-g(p)}.
$$

证明把系数的 Dirichlet 级数除以 $\zeta(1+s)^r$，余乘积在 $s=0$ 绝对收敛，局部一次项的差为 $O(p^{-2})$。与 $\tau_r(n)/n$ 卷积，用迭代调和和 $\sum_{n\le z}\tau_r(n)/n\sim\log^r z/r!$ 及支配收敛即可。标准平方权由同一公式给 $|\lambda_d|\le\prod_{p\mid d}(1-g(p))^{-1}=d^{o(1)}$，且只用 $d\le z$。筛集合可带重数，平方展开按输入求和即可。

在一个长度 $\ell$ 块内对 $n(M-n)$ 上筛，奇素数处 $g(p)=2/p$，$g(2)=1/2$。每个平方自由 $d$ 的简单余项 $O(2^{\omega(d)})$，权展开总余项 $O(z^{2+o(1)})$。欧拉积为 $1/(2C_2)$，于是 $V(z)\sim(\log z)^2/(4C_2)$。先取 $z=\ell^{1/2-\epsilon}$，加上至多 $2z$ 个小素数例外，再令固定 $\epsilon$ 趋近 0，得到

$$
\boxed{R_j\le(16C_2+o(1))\ell_j/(\log\ell_j)^2.}
$$

这里保留足够使用的常数，未调用更强的平均分布输入。所有估计均为纸面推导。第 1、2 节的均匀性和例外量词不同，均没有把真实二素数下界当作输入。

**同期结果对照。** 式 (2) 在平方根尺度与[联合筛法的双曲线计数](../research-quantum/CROSS-PAIR-HYPERBOLA.md)、[衍射方向的窄带证明](../research-diffraction/CRITICAL-STRIP.md)重合。第 2 节只取对数节省，便于复核。另见[联合筛法的分块均方估计](../research-quantum/CROSS-PAIR-BLOCK-MEAN.md)，其给出更强的幂次例外数。本文其余部分不依赖该加强。
