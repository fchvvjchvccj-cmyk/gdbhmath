# 覆盖一批补数，至少要动用多少种大素因子

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-f)　·　[28　条件归约和覆盖障碍](../INDEX.md#t28)

2026-12-15 · [数学资产库](../MATH-ASSETS.md) · [前一轮的因子替换问题](EXCEPTION-PROPAGATION.md) · [自由匹配](FACTOR-MATCHING.md) · [有理式表](RATIONAL-TRANSFER.md) · [奇偶与重数](ROUGH-PARITY.md)

**用途。** 若要用合数因子证明某个偶数没有素数分拆，先允许免费处理带小因子的补数。剩余候选中，一种大素因子能处理多少？本篇证明，想处理固定正比例的剩余候选，所用素数的倒数和必须有固定正下界。这个约束允许看完全部数据再选因子。

**来源。** 自适应覆盖 `Patches.bound`把重叠的点只记入一个组，再用组内关联计数。整除覆盖 `volume`用整除关系给整数乘积的位长设下界。这里按每种因子的实际容量计数，结合项目的[有限 Selberg 上界筛](SIEVE-OVERLAP.md)。所用解析数论输入在下文单列。这是纸面推导，原有 Lean 文件不包含本篇结论。

## 1. 问题、记号和结论

取充分大的偶数 $M$，固定 $1/8\le\alpha<1/4$，记

$$
L=\log M,\qquad z=M^\alpha,\qquad
W(M)=\prod_{\ell\mid M,\ \ell\ {\rm prime}}(1-1/\ell)^{-1},\qquad
U_M=W(M)M/L^2.
$$

下文 $\ell$ 表示素数。定义

$$
\mathcal R=\{p\in\mathbb P:p\le M/2,\ q=M-p\text{ 没有小于 }z\text{ 的素因子}\},
\qquad B_\ell=\{p\in\mathcal R:\ell\mid M-p\}.
$$

称每个 $p$ 为一行。$q$ 可以是素数。因为 $q\ge M/2>z$，全部真实分拆的小端都在 $\mathcal R$，包括 $p=q$ 的情形。$W(M)$ 在不同目标之间会改变，不宜只在上界中保留它。由 [Mertens 公式](https://personal.science.psu.edu/rcv4/571s25/Class571-01.pdf#page=109)有 $1\le W(M)\ll\log\log M$，后一估计也见[重合篇第 4 节](SIEVE-OVERLAP.md)。

**三个估计。** 隐含常数允许依赖固定的 $\alpha$。

$$
|\mathcal R|\asymp_\alpha U_M,\qquad
|B_\ell|\ll U_M/\ell\quad(z\le\ell\le\sqrt M).
\tag{1}
$$

若 $\mathcal T\subseteq[z,\sqrt M]$ 是一组素数，覆盖了至少 $\rho U_M$ 行，$\rho>0$ 固定，则存在 $c_\rho,\eta_\rho>0$ 使

$$
\boxed{\displaystyle
\sum_{\ell\in\mathcal T}\frac1\ell\ge c_\rho,\qquad
|\mathcal T|\gg_{\alpha,\rho} M^{\alpha+\eta_\rho}.}
\tag{2}
$$

这里 $\eta_\rho$ 也可依赖 $\alpha$。这些素数必须在 $\gg_\rho\log M$ 个不同的二倍区间出现。第 4 节还给出一个不依赖任何假想反例的实例，取 $\alpha=1/8$ 时确有 $\gg U_M$ 行的补数为合数。

## 2. 单个素因子的容量

先证 (1) 中两个上界。取 $D=\lfloor M^{1/16}\rfloor<z$。对有 $Y$ 个整数的区间和筛选素数 $s\le D$，若有 $\nu_s=1$ 或 $2$ 个禁用类且 $\nu_s<s$，由[重合篇式 (1)–(2)](SIEVE-OVERLAP.md)取 $m_1=m_2=\lfloor\sqrt D\rfloor$ 得

$$
\#\{\text{避开所有禁类的整数}\}
\ll\frac{Y}{L^2}\prod_{\substack{s\le D\\\nu_s=1}}(1-1/s)^{-1}+D^6.
\tag{3}
$$

对整批行，在变量 $p$ 上禁用 $0,M\bmod s$。当 $s\mid M$ 时恰合为一个类，特别是 $s=2$。真素数 $p\le D$ 单列至多 $D$ 行。由 (3) 得 $|\mathcal R|\ll U_M$。

对固定 $\ell\in[z,\sqrt M]$ 写 $q=\ell t$，以 $t$ 为变量。若 $p>D$，则 $t$ 和 $M-\ell t$ 均不能被 $s\le D$ 整除。此时 $\ell$ 可逆，两个禁用类为 $0,M\ell^{-1}\bmod s$，仍只在 $s\mid M$ 时合并。区间长度 $O(M/\ell)$，故

$$
|B_\ell|\ll W(M)\frac{M}{\ell L^2}+D^6+D\ll U_M/\ell .
$$

最后一步用 $D^6\le M^{3/8}$ 和 $M/\ell\ge\sqrt M$。这里不用假设 $\ell$ 与 $M$ 互素。

## 3. 剩余行数的下界

只取 $M/4<p\le M/2$ 的素数。记 $V=\operatorname{Li}(M/2)-\operatorname{Li}(M/4)\asymp M/L$。对平方自由的 $d\le M^\vartheta$、固定 $\vartheta<1/2$，$d\mid M-p$ 的主项为 $Vg(d)/d$，其中 $g$ 乘性且

$$
g(s)/s=\begin{cases}
0 & s\mid M,\\
1/(s-1)&s\nmid M.
\end{cases}
$$

若 $(d,M)>1$，同余会迫使 $p$ 等于 $d$ 的某个素因子，而 $p>d$，故计数恰为零。其余 $d$ 的总绝对误差由 [Bombieri–Vinogradov 定理，Kumchev 讲义定理 3](https://tigerweb.towson.edu/akumchev/distributionofprimesnotes.pdf#page=11) 得 $O_A(M/L^A)$，任意固定 $A>0$ 均可。取 $A>102$ 即满足下述筛引理的误差要求。

写 $P_M(y)=\prod_{s<y}(1-g(s)/s)$。对 $s>2$，用
$1-1/(s-1)=(1-1/s)(1-1/(s-1)^2)$。第二因子的乘积收敛到正数。因子 $s=2$ 的处理固定，删去所有 $s\mid M$ 的项只减小区间逆乘积。故由 Mertens 公式，

$$
\frac{P_M(w)}{P_M(y)}
\le (1+O(1/\log w))\frac{\log y}{\log w}\quad(2\le w<y),
\qquad
P_M(M^a)\asymp_a W(M)/L
$$

对固定 $a>0$ 成立。第二式中 $s\mid M$ 且 $s\ge M^a$ 的项至多 $1/a$ 个。更精确地，对固定 $0<a<b$，

$$
P_M(M^a)/P_M(M^b)=(b/a)(1+o(1)).
\tag{4}
$$

这核对了 [Matomäki–Zuniga-Alterman 定义 2.4、式 (2.5) 与引理 2.5](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/986429394BA969687D48224E177E2F1C/S0305004125000258a.pdf/weighted_sieves_with_switching.pdf#page=5) 所需的一维筛条件。记 $S(y)$ 为本节半段区间内 $M-p$ 不含小于 $y$ 的素因子的行数。取 $2\alpha<\vartheta<1/2$，令 $s_0=\vartheta/\alpha$。有 $2<s_0<4$，故

$$
S(z)\ge(f(s_0)+o(1))VP_M(z),\qquad
f(s_0)=\frac{2e^\gamma}{s_0}\log(s_0-1)>0.
$$

这里 $\gamma$ 为欧拉常数。由 $S(z)\le|\mathcal R|$ 得到 (1) 的下界。$\alpha=1/4$ 会使 $s_0<2$，这个推导不再提供正下界。

## 4. 从两个阈值之间提取真正的合数

取 $\alpha=1/8,\ \vartheta=49/100$。在 $z_1=M^{1/8}$ 用上节下界，在 $z_2=M^{1/4}$ 用同一引理的上界 $F(s)=2e^\gamma/s$（$0<s\le3$）。由 (4)，

$$
\begin{aligned}
S(z_1)-S(z_2)
&\ge VP_M(z_2)\big(2f(3.92)-F(1.96)+o(1)\big)\\
&=VP_M(z_2)\left(\frac{2e^\gamma}{1.96}(\log(2.92)-1)+o(1)\right)
\gg U_M .
\end{aligned}
$$

常数为正，因为 $2.92>e$。差集每一行的 $q\ge M/2$ 有一个素因子落在 $[M^{1/8},M^{1/4})$，所以必为合数。这个例子给下一篇的[见证匹配](FACTOR-MATCHING.md)提供一批确实存在的输入。它没有给出素数补数的正下界。

## 5. 自适应分组与乘积代价

把每个被覆盖的 $p$ 只分给一个实际整除 $q$ 的 $\ell\in\mathcal T$，各组大小记为 $a_\ell$，已覆盖行数记为 $R$。这是 `Patches.bound` 所用的去重步骤。除简单的并集上界外，还有一条可在有限表上直接检验的带权式

$$
R^2\le \left(\sum_{\ell\in\mathcal T}\ell^{-1}\right)
\sum_{\ell\in\mathcal T}\ell a_\ell^2
\le\left(\sum_{\ell\in\mathcal T}\ell^{-1}\right) C U_M R .
$$

第一步是柯西不等式，第二步用 $\ell a_\ell\le C U_M$。因此 $R\ge\rho U_M$ 迫使倒数和至少为 $\rho/C$。对任一足够小的固定 $\eta>0$，若 $\alpha+\eta<1/2$，Mertens 公式给出

$$
\sum_{M^\alpha\le\ell\le M^{\alpha+\eta}}\ell^{-1}
=\log(1+\eta/\alpha)+o(1).
$$

选 $\eta$ 使右端小于 $\rho/(2C)$。其余素数每个贡献至多 $M^{-\alpha-\eta}$，故至少需要 $\gg_\rho M^{\alpha+\eta}$ 个。每个 $[K,2K)$、$K\ge z/2$ 内素数的倒数和为 $O_\alpha(1/L)$，由此也得到二倍区间数下界。

**与整除覆盖的联系。** 若一组非零整数 $d_i$ 满足每个所用的 $\ell$ 都整除至少一个 $d_i$，则 $\prod_{\ell\in\mathcal T}\ell\mid\prod_i |d_i|$。因此

$$
\sum_i\log |d_i|\ \ge\ \sum_{\ell\in\mathcal T}\log\ell
\ \gg_{\alpha,\rho}\ M^{\alpha+\eta}\log M.
\tag{5}
$$

`RaceCoverBarrier.volume` 的原声明以 $1,\ldots,T$ 的全部约数要求为前提，本篇改为只对实际用到的不同素数收费。式 (5) 不给出程序运行时间下界。若某个 $d_i=0$，须先单独处理，见[有理式表的退化情形](RATIONAL-TRANSFER.md)。

**回到异常传播。** 若 $M$ 真无分拆，每个 $p\in\mathcal R$ 都有小于等于 $\sqrt M$ 的素因子见证。即使任意小因子已免费处理，对剩下的行仍有 (2)。允许所有 $\ell\le\sqrt M$ 时这并不矛盾。真正的用途是检验某个具体变换能提供的因子表是否太小。
