# 第四轮 · 每个短目标窗口内的反射估计与中段半素数

整理　**Le Cao**　·　[首页](../../README.md) · [总索引](../README.md) · [衍射、频谱与临界距离](../contents/research-diffraction.md)

2026-12-16 · [索引](README.md) · [截断变化](MULTISCALE.md) · [因子形状](FACTOR-BUDGET.md) · [有限高度公式](ZERO-FILTER.md)

B 类纸面推导。用一条外部短区间 Fourier 定理，先证明对任意共同输入的卷积算子估计，再处理随目标选择的因子区间。此处的平均变量是目标偶数，并未固定单点。与[量子相位方向的窗口一阶估计](../research-quantum/PHASE-WINDOW.md)相比，下面窗口较长，结论控制平方误差和例外集。

## 1. 结果和量词

记 $X$ 为大整数，$L=\log X$，$X^{1/3+\epsilon}\le H\le X^{1-\epsilon}$，$\mathcal J=(X,X+H]\cap\mathbb Z$，$R=\lfloor X^{1/4}\rfloor$。区间外零延拓，$f(n)=\mathbf1_{\mathbb P}(n)\log n$，$E_R=f-G_R$ 只取 $1\le n\le2X$。以下 $A>0$ 可任取。对任意复数列 $b$ 支撑在 $[1,2X]$，

$$
\boxed{\ \sum_{M\in\mathcal J}|(E_R*b)(M)|^2
 \ll_{\epsilon,A} XH L^{-A}\sum_n|b(n)|^2.\ } \tag{1}
$$

常数与 $b$ 无关。还可给每行任意固定实标签 $t_n$，在平方内将左侧换为
$\sup_I|(E_R*(b\mathbf1_{t_n\in I}))(M)|$ 的平方，$I$ 为实区间。固定个数的标签各取一个区间亦可。选择可随 $M$ 改变。

记 $S(M)=\mathfrak S(M)$，

$$
h_I(n)=\mathbf1_{n=ab,\ a<b\ {\rm primes},\ a\in I}\,\frac{\varphi(n)}n\log a,\qquad
 U_I(M)=\sum_{n<M}h_I(n).
$$

任给 $A,B>0$，每个上述窗口中除 $O_{\epsilon,A,B}(H L^{-A})$ 个偶数外，同时有

$$
\begin{aligned}
 (f*f)(M)&=MS(M)+O(X L^{-B}),\\
 \sup_{I\subset[X^{.009},\,X^{.491}]}
 |(f*h_I)(M)-S(M)U_I(M)|&\ll X L^{-B} .
 \end{aligned} \tag{2}
$$

$I$ 限区间，开闭均可。特别地，实际问题的 $I_M=(M^{.01},M^{.49})$ 在允许范围中，

$$
\boxed{\ \frac{(f*h_{I_M})(M)}{MS(M)}
   =\log(33/17)+o(1)< 2\log(33/17).\ } \tag{3}
$$

在同一批目标上，[多尺度篇式 (8)](MULTISCALE.md)给 $Q=\sqrt M\exp((\log M)^\beta)$、固定 $0\le\beta<1$ 时

$$
|(E_Q*E_Q)(M)|\ll_{\epsilon,\beta,d} M L^{-d},
 \qquad 0<d<(1-\beta)(3/2-\sqrt2).
 \tag{4}
$$

$Q=R$ 则可得任意对数负幂。式 (2)–(4) **不提供**排除某个指定 $M$ 落在例外集内的办法。

## 2. 由局部 Fourier 估计转到参考波

令 $K=2H$，整数端点，必要时将 $H$ 向下取整。用 $e(t)=\exp(2\pi i t)$，

$$
B(x)=\sup_{\alpha\in\mathbb R}\left|\sum_{x<n\le x+K} E_R(n)e(\alpha n)\right|.
$$

要证对任意 $D>0$，

$$
\sum_{-2X\le x\le 2X,\ x\in\mathbb Z} B(x)^2\ll_{\epsilon,D} X H^2 L^{-D}.
 \tag{5}
$$

所用外部输入为 [Matomäki、Radziwiłł、Shao、Tao、Teräväinen，定理 1.1(ii) 和式 (1.1)](https://arxiv.org/pdf/2411.05770#page=3)，另见[期刊版本](https://link.springer.com/article/10.1007/s00222-026-01408-6)。取一维环上的线性相位，复杂度固定。$x\in[Y,2Y]$，$Y^{1/3+\epsilon'}\le K\le Y^{1-\epsilon'}$ 时，除测度 $O_{D',\epsilon'}(Y\log^{-D'}Y)$ 的起点外，

$$
\sup_\alpha\left|\sum_{x<n\le x+K}(\Lambda(n)-C_y(n))e(\alpha n)\right|
 \ll_{D',\epsilon'} K\log^{-D'}Y,\quad
 C_y(n)=\frac{P_y}{\varphi(P_y)}\mathbf1_{(n,P_y)=1},\quad
 P_y=\prod_{p<y}p,\quad y=\exp((\log Y)^{1/10}).
$$

$K$ 为整数时整段和在每个 $[j,j+1)$ 不变，故也得到整数起点版本，边界多付常数个。对 $X/L^F\le Y\le2X$ 取 $\epsilon'=\epsilon/2$ 即够，$F$ 为任意预定常数。高次素数幂的去除在每段至多 $O((K/\sqrt Y+1)L^2)$，按指数 $j\ge2$ 数区间内的整数 $j$ 次幂即可。

**确定性的模型比较。** 在任一长 $K$ 的区间上，

$$
\sup_\alpha\left|\sum_{x<n\le x+K}(C_y(n)-G_R(n))e(\alpha n)\right|
 \ll_{\epsilon,D',F} K L^{-D'} . \tag{6}
$$

写 $J_y=P_y/\varphi(P_y)\ll\log y$，$k=\lceil(\log L)^2\rceil$，$D_0=y^k=X^{o(1)}$。在 $J_y\sum_{d\mid(n,P_y)}\mu(d)$ 中只留 $\nu(d)\le k$。若有 $m>k$ 个命中，截尾误差为 $J_y\binom{m-1}{k}\le J_y\binom m k$。整个区间的代价至多

$$
J_y\left[K\frac{(\sum_{p<y}1/p)^k}{k!}+D_0\right]\ll_{D'} K L^{-D'}.
$$

将留下的每项按 $d^{-1}\sum_{a\bmod d} e(an/d)$ 展开。固定既约分母 $q\le D_0$ 后，每个既约分子系数为

$$
b_q=J_y\sum_{\substack{d\mid P_y,\ q\mid d\\\nu(d)\le k}}\frac{\mu(d)}d.
$$

不截断时相应系数 $c_q=\mathbf1_{q\mid P_y}\mu(q)/\varphi(q)$，由 Euler 乘积逐因子得到。在 $q\le D_0$ 上

$$
\sum_q|b_q-c_q|
 \le J_y\sum_{\substack{d\mid P_y\\\nu(d)>k}}\frac{\tau(d)}d
 \le J_y\sum_{j>k}\frac{(2\sum_{p<y}1/p)^j}{j!}\ll_{D'} L^{-D'}.
$$

单个 $q$ 的所有分子对应的区间几何和绝对值之和 $\ll K+q\log(2q)$，由距 $-\alpha$ 的次序求和，故可无损换系数。到此始终只比较 $q\le D_0$。

取 $V=L^{D'+5}$。$q\le V$ 时两份模型的系数相等，因为 $V<y$，非平方自由项均为零。对任一模型的更高分母，在 $U<q\le2U$ 的既约频率间距至少 $1/(4U^2)$，每个系数 $\ll L/U$。同一几何和界给整块

$$
\ll (L/U)(K+U^2\log(2U)).
$$

从 $V$ 到 $\max(D_0,R)$ 作倍长求和，代价 $\ll LK/V+L^2\max(D_0,R)$，因 $R=X^{1/4}$ 得 (6)。

**例外与端部。** 全部起点均有 $B(x)\ll K L^3$，利用[参考波约数展开](ARITHMETIC-BISPECTRUM.md)中 $|a_d|\ll L^2$ 和 $\sum_{d\le R}(K/d+1)\ll K L$。负起点中只有 $O(K)$ 个区间可能非空，右端跨界同样处理。再删去 $x\le X/L^F$ 的正起点。其余按 $Y$ 倍长分组用上述输入和 (6)。取 $F,D'>D+10$，得 (5)。

## 3. 从短段到任意共同表，再到移动区间

写 $b_j=b\mathbf1_{j<n\le j+H}$，每行被覆盖 $H$ 次。$M\in\mathcal J$ 时与 $b_j$ 卷积只用 $E_R$ 在 $(X-j-H,X-j+H]$ 的值。对这段截断后在全整数轴上用 Parseval，故

$$
\|(E_R*b_j)|_{\mathcal J}\|_2\le B(X-j-H)\|b_j\|_2.
$$

对 $j$ 用三角不等式再 Cauchy，结合 $\sum_j\|b_j\|_2^2=H\|b\|_2^2$，

$$
\|(E_R*b)|_{\mathcal J}\|_2\le
 H^{-1}\Big(\sum_x B(x)^2\Big)^{1/2} \sqrt H\|b\|_2 .
$$

这里用到的起点都在 (5) 内。这证明 (1)，没有要求 $b$ 与 $E_R$ 独立。

按 $t_n$ 排序后，补零至二的幂。每个区间的行可分解成 $O(L)$ 个不交二进区间。对每个目标先用 Cauchy，再把选中块的平方和放大为全部块的平方和。对全部 $M$ 求和时可以逐块用 (1)，每个深度的行能量和为 $\|b\|_2^2$，总损失 $O(L^2)$。这证明了最大值形式，任意目标各重选一份无结构表则不在内。

## 4. 逐点校准中段参考项

还需证明对每个偶数 $M\in\mathcal J$，一致于第 1 节中的区间 $I$，

$$
(G_R*h_I)(M)=S(M)U_I(M)+O_B(X L^{-B}).
 \tag{7}
$$

这步不使用窗口平均。给出模数细节，避免把素数的 BV 直接套给半素数。

设 $X_d(I)=\sum_{n<M,\ n\equiv M\bmod d}h_I(n)$。任给 $B_1>0$ 有

$$
\sum_{d\le R}
 \left|X_d(I)-\frac{\mathbf1_{(d,M)=1}}{\varphi(d)}U_I(M)\right|
 \ll_{B_1} X L^{-B_1}. \tag{8}
$$

非互素情形要求 $a$ 或 $b$ 是 $M$ 的大素因子，故总共至多 $O(X^{1-.009})$ 行，每行付 $L\tau(M-n)=X^{o(1)}$。互素情形先弃 $n<X/L^F$，用每模数 $O(L(X/(d L^F)+1))$ 及 $\sum1/\varphi(d)\ll L$，取 $F>B_1+6$。其余 $b\gg X^{.509}/L^F>a$。以比值 $1+L^{-K_0}$ 分几何盒，$K_0>B_1+8$，可按 $I$ 两端额外切盒。权 $\varphi(n)\log a/n$ 可逐盒用一个常数替换，逐行误差 $O(L^{-K_0}+LX^{-.009})$，按每个余数类至多 $O(X/d+1)$ 行求和。与两条乘积边界相交的盒只涉及总长 $O(X L^{-K_0})$ 的两个整数区间，同法计费。每个有序积只出现一次。

其余盒用[因子预算第 2.1 节的两列乘法大筛证明](FACTOR-BUDGET.md)。两列上界 $X_1,X_2\gg X^{.009}$、$X_1 X_2\ll X$。小导子 $r\le L^J$ 在第一列用 Siegel–Walfisz，$r\asymp U>L^J/2$ 的非主项拆 $d=mr$，每个 $m$ 与倍长块的代价至多

$$
\ll\frac{1}{\varphi(m)}
 \frac{\sqrt{X_1 X_2(X_1+U^2)(X_2+U^2)}}U
 \ll\frac X{\varphi(m)}(U^{-1}+X^{-.009/2}+U/\sqrt X).
$$

剔除主特征中与 $d$ 不互素的底数按每模数 $O(X^{1-.009}/\varphi(d))$ 计。先定 $F,K_0$，再把 $J$ 和小导子的节省取大于盒数、外权与求和的全部对数损失。此证同样允许 $R\le\sqrt X/L^{B_2}$，只需 $B_2$ 依赖 $B_1$ 充分大。得到 (8)。用 $G_R=\sum_{d\le R,d\mid n}a_d$、$|a_d|\ll L^2$，逐素数还原主项并以[参考波篇式 (3)](ARITHMETIC-BISPECTRUM.md)控制奇异级数尾，即得 (7)。

## 5. 应用和对照

取共同的所有允许半素数行，$b(n)=\varphi(n)\log a/n$，标签为 $a$。由 (1) 的最大值形式及 $\|b\|_2^2\ll X L^2$，Chebyshev 给出 (2) 第二式。取 $b=f$，参考项用[首轮定理 1](ARITHMETIC-BISPECTRUM.md)，同样给出第一式。两次例外集合并即可。对 $R$ 用同一篇的参考 Gram 界，再对更高 $Q$ 用多尺度式 (8)，得 (4)。

对 $I_M$，丢掉 $b\le a$ 的代价至多 $O(M^{.98}L)$，$\varphi(ab)/(ab)$ 可换成 1，任意高的对数节省足够。由素数定理两次分部求和，

$$
\frac{U_{I_M}(M)}M
 =\sum_{M^{.01}<a<M^{.49}\atop a\ {\rm prime}}
   \frac{\log a}{a\log(M/a)}+O(1/L)
 =\int_{.01}^{.49}\frac{dt}{1-t}+O(1/L).
$$

这给出 (3)。同一证明对中段内任意移动子区间给相应积分及一致加性 $O(1/L)$，短到主项本身更小时宜保留 (2) 的精确 $U_I$。

固定光滑对称 $w$ 时，在 (1) 用共同表 $f(n)w(n/X)^2$，换 $X$ 为 $M$ 的逐项总误差 $O(H L^2)$，参考项用 BV 的区间形式与分部求和。故在同类例外集以外 $G^p_w=c_w S(M)+O(L^{-B})$。由[有限高度式 (2)](ZERO-FILTER.md)得实际低零点的滤波平方均值为

$$
c_w\log M+\ell_w-c_w S(M)+O(L^{-B}).
$$

不需要验证临界线。只保留纵坐标时需另满足低处在线条件。在给定固定个权、任意预设对数幂个检验且误差常数一致时，可先增大 $A$ 再取例外并集。以上推论均没有声称由零点统计独立推出逐偶数正性。
