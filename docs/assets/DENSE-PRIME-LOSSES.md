# 保留至少 1−δ 比例的素数，最多能让多少偶数失去分拆

整理　**Le Cao**　·　[首页](../../README.md)　·　[总索引](../README.md)　·　[数学笔记](README.md#file-d)　·　[01　稠密素数集的分拆损失](../INDEX.md#t01)

2026-12-16 · [数学资产库](../MATH-ASSETS.md) · [有限尺度删点代价](GOLDBACH-OVERLAP-COST.md) · [指数平滑转移](ABEL-PRIME-TRANSFER.md) · [余数高阶矩](RESIDUE-HIGH-MOMENTS.md)

**文献起点。** [Alsetri 与 Shao，Acta Arithmetica 218 (2025)](https://www.impan.pl/en/publishing-house/journals-and-series/acta-arithmetica/all/218/3/115837/density-versions-of-the-binary-goldbach-problem) 给出相对密度任意接近 1 而两两和漏掉正比例偶数的素数子集。其[定理 1.1 及第 2 节](https://arxiv.org/pdf/2405.18576#page=3)使用了局部余数障碍。本篇追问最大的遗漏比例如何依赖于删点比例，并同时考虑分拆损失一部分的情形。下列首项是项目内的纸面推导，待独立复核，未作优先权判断。

## 1. 结论和归一化

设 $A\subseteq\mathbb P$，$R_A(n)$ 为 $p+q=n$、$p,q\in A$ 的有序分拆数，$R=R_{\mathbb P}$。设 $\underline d_{\mathbb P}(A)=\liminf_{x\to\infty}|A\cap[1,x]|/\pi(x)$。固定 $0<\tau\le1$，定义

$$
\begin{aligned}
\beta_\tau(A)&=\limsup_{X\to\infty}\frac1{\lfloor X/2\rfloor}
\#\{2\le n\le X:2\mid n,\ R_A(n)\le(1-\tau)R(n)\},\\
M_\tau(\delta)&=\sup_{\underline d_{\mathbb P}(A)\ge1-\delta}\beta_\tau(A),\\
C_2&=\prod_{p>2}\left(1-\frac1{(p-1)^2}\right),\qquad c_*=e^{-\gamma}C_2 .
\end{aligned}
$$

其中 $\gamma$ 为欧拉常数。则

$$
\boxed{\displaystyle
\lim_{\delta\downarrow0}\delta\log\log\frac1{M_\tau(\delta)}
=\tau c_* .}
\tag{1}
$$

特别地，$\tau=1$ 时，漏掉的偶数所占上密度的上确界为
$\exp\{-\exp((c_*+o(1))/\delta)\}$。这里是两次取对数后的首项，不能把 $o(1)$ 移到双指数外声称相对误差。固定 $\delta$ 时先考察无限素数子集的上密度，再让 $\delta$ 下降。本篇不提供给定 $X$ 的有效起算点。

## 2. 先把计数换成对数权

令 $f(p)=\log p$，在非素数处补零，$G=f*f$，$G_A=(f\mathbf1_A)*(f\mathbf1_A)$，星号表示加法卷积。记 $S,S_W$ 为[指数平滑篇](ABEL-PRIME-TRANSFER.md)的奇异级数及其小素数乘积。对任意固定 $0<a<1$，在 $aX\le n\le X$ 的偶数中除 $o_a(X)$ 个例外外，有

$$
G(n)=n S(n)+o_a(X),\qquad G(n)\gg_a X,\qquad
\frac{R_A(n)}{R(n)}=\frac{G_A(n)}{G(n)}+o_a(1).
\tag{2}
$$

第一式由该篇式 (2) 的均方和一个充分缓慢趋零的阈值得到。$S(n)\ge2C_2$ 给出第二式。第三式对 $A$ 一致，因为含一个小于 $X/\log^4 X$ 端点的行至多 $2X/\log^4 X$ 个，乘回 $\log^2 X$ 仍为 $o(X)$。其余两端的对数都是 $(1+O(\log\log X/\log X))\log X$。用 $R(n)\log^2 X\ge G(n)$ 即可。

写 $D=\mathbb P\setminus A$，$b=f\mathbf1_D$。由[素数定理](https://dlmf.nist.gov/27.12#E5)及相对下密度，

$$
\sum_{p\le X}b(p)\le(\delta+o(1))X,\qquad
G-G_A=2b*f-b*b\le2b*f .
\tag{3}
$$

若 $R_A(n)\le(1-\tau)R(n)$ 且 (2) 成立，必有 $(b*f)(n)\ge(\tau/2-o_a(1))G(n)$。反向构造中会保证两端都落入 $D$ 的损失可忽略，以达到这个因子 2。

## 3. 对任意删法的上界

令 $\beta=\beta_\tau(A)>0$。先注意 $\beta\ll_\tau\delta$。在 $[X/2,X]$ 上对 (3) 求和，左侧每个合格损失目标至少贡献 $c_\tau X$，右侧不超过 $2\sum_{p\le X} b(p)\sum_{p\le X} f(p)$。故本段损失目标至多为 $O_\tau(\delta X)+o(X)$。按二倍区间求和得断言，有限初段可忽略。

再固定 $0<a<1$，有任意大的 $X$ 使 $[aX,X]$ 内的损失偶数集合 $\mathcal A$ 满足 $K=|\mathcal A|\ge\eta X$，其中 $\eta=(1-a)\beta/4$。否则按 $X,aX,a^2X,\ldots$ 分段，上密度至多为 $\beta/2$。可用实数截点并对端点取整，边界误差 $O_a(\log X)$ 不影响结论。

固定 $z\ge3$，$W=\prod_{p\le z}p$。由 (2)、(3) 及 $S(n)\ge(1-O(1/z))S_W(n)$，沿上述截点有

$$
\frac1{KX}\sum_{n\in\mathcal A}\frac{(b*f)(n)}{S_W(n)}
\ge\frac{a\tau}2(1-O(1/z))-o_{a,\eta}(1).
\tag{4}
$$

失效的 $o_a(X)$ 行只需丢弃，因为卷积非负。由[指数平滑转移式 (1)](ABEL-PRIME-TRANSFER.md)及 $S_W(n)\ge2C_2$，将第二列 $f$ 换成 $\rho_W$ 的误差绝对值的上极限至多为 $C\eta^{-1/2}z^{-1/4}$。

**保留第一列。** 令 $\nu$ 为从 $\mathcal A$ 均匀取样所得的模 $W$ 分布，$\nu(r)\le (X/W+1)/K\le2/(\eta W)$，对固定 $W$ 的充分大 $X$ 成立。记 $U=(\mathbb Z/W\mathbb Z)^\times$，$V_n=\{r\in U:n-r\in U\}$。有 $S_W(n)=(W/\varphi(W))(|V_n|/|U|)$。因此在第一列素数 $p$ 与 $W$ 互素时，

$$
\frac1K\sum_{n\in\mathcal A}
\frac{\rho_W(n-p)}{S_W(n)}
\le B(p\bmod W),\qquad
B(r)=\sum_{s\bmod W}\nu(s)\frac{\mathbf1_{r\in V_s}}{|V_s|/|U|}.
$$

左侧非正下标补零，右侧允许所有周期位置。第一列中整除 $W$ 的素数只贡献 $o_W(1)$ 的归一化误差。取 $d=\eta/2$，用[余数高阶矩篇](RESIDUE-HIGH-MOMENTS.md)的 $k,y,P(y)$。对权 $b(p)/X$ 用 Hölder，再在高次项中以 $f$ 代替 $b$，得到

$$
\begin{aligned}
\frac1X\sum_{\substack{p\le X\\p\nmid W}} b(p) B(p)
&\le (\delta+o(1))^{1-1/k}
 \left(\frac1X\sum_{\substack{p\le X\\p\nmid W}} f(p) B(p)^k\right)^{1/k}\\
&\le (\delta+o(1))^{1-1/k}
 \left(C P(y)^{k-1}+o_{W,k}(1)\right)^{1/k}.
\end{aligned}
$$

第二行由[固定模数的算术级数素数定理](https://www.math.tau.ac.il/~rudnick/courses/sieves2015/fixed%20progressions.pdf#page=2)和余数高阶矩式 (1)。虽然 $\nu$ 随 $X$ 改变，$0\le B\le P(z)$，故对固定 $W,k$ 的有限个余数类可统一取误差。

先令上述 $X\to\infty$，再令 $z\to\infty$。此时 $a,\tau,\beta,d,k,y$ 均已固定。代回 (4) 可得

$$
a\tau/2\le C^{1/k}(\delta P(y))^{1-1/k}.
$$

让 $\delta\downarrow0$，则 $\beta\ll_\tau\delta$、$d\to0$、$k\to\infty$。先将两边取 $k/(k-1)$ 次幂，再代入 $P(y)\sim\log\log(1/d)/(2c_*)$。对固定 $a$ 有 $\log\log(1/d)=\log\log(1/\beta)+o(1)$，所以 $\delta\log\log(1/\beta)\ge a\tau c_*-o(1)$。取 $\beta\ge M_\tau(\delta)/2$ 的集合即可，正性见下一节。最后令 $a\uparrow1$，得到 (1) 的下极限界。

## 4. 按一个余数类构造反向例子

取大的 $y$，改记 $Q=\prod_{p\le y}p$，$V=\{r\bmod Q:(r,Q)=(2-r,Q)=1\}$。有 $|V|=\varphi(Q)/P(y)$。在 $V$ 上 $r\mapsto2-r$ 恰有一个不动点 1，其余组成二元组。

**全部清空。** 取每个二元组中的一个类和不动点组成 $D_0$，从素数中删去 $D_0$ 内各类及整除 $Q$ 的素数。于是 $n\equiv2\bmod Q$ 的所有整数都失去分拆。由固定模数的素数定理和[余数高阶矩篇式 (2)](RESIDUE-HIGH-MOMENTS.md)，相对删点密度为

$$
\frac{|V|+1}{2\varphi(Q)}\sim\frac{c_*}{\log y}.
$$

**指定损失比例。** 若 $0<\tau<1$，先固定 $\tau<\tau'<1$。在 $\lceil\tau'|V|/2\rceil$ 个不同二元组中各删一类，不删不动点，仍去掉整除 $Q$ 的素数。$y$ 足够大时可行，删点相对密度为 $(\tau'+o(1))c_*/\log y$。写 $t=|D_0|/|V|$。对 $n\equiv2\bmod Q$ 有 $b*b(n)=O_Q(\log(2n))$，因为两端若都不整除 $Q$，被删的两类不能相配。

为核实每一类实际分担的权，固定 $z\ge y$，$W=\prod_{p\le z}p$。仍由固定模数的素数定理，对这些 $n$ 有

$$
(b*\rho_W)(n)=t\,n S_W(n)+o_W(n).
$$

因为中国剩余定理使模 $W$ 许可类投到模 $Q$ 的 $V$ 上时每类的纤维等大。故由[指数平滑篇式 (1)、(2)](ABEL-PRIME-TRANSFER.md)，先令 $X\to\infty$ 再令 $z\to\infty$，得

$$
\sum_{\substack{n\le X\\ n\equiv2\bmod Q}}
|(b*f)(n)-tG(n)|^2=o_Q(X^3).
$$

这里 $Q$ 已固定。由 (2)、(3) 在每个二倍区间去掉 $o_Q(X)$ 个例外，得到 $R_A(n)/R(n)=1-2t+o_Q(1)\le 1-\tau'+o_Q(1)$。因此对 $\tau<1$，这一整类中除相对密度零外都符合损失要求。不在 $\tau=1$ 处用近似值断言严格为零。

两种情况下均有 $\beta_\tau(A)\ge2/Q$。固定 $\epsilon>0$，取 $y=\exp((\tau+\epsilon)c_*/\delta)$，部分损失时预先取 $\tau'<\tau+\epsilon$。对充分小 $\delta$，删点密度小于 $\delta$。由素数定理 $\log Q\sim y$，故 $\limsup_{\delta\downarrow0}\delta\log\log(1/M_\tau(\delta))\le(\tau+\epsilon)c_*$。让 $\epsilon\downarrow0$ 证明 (1)。

**模 30 的手算核对。** $Q=30$ 时共有 8 个单位余数，$V=\{1,13,19\}$，其中 1 为不动点，13 和 19 互换。删去素数 $2,3,5$ 和余数为 1 或 13 的素数，删点相对密度为 $2/8$，所有 $n\equiv2\bmod30$ 都没有剩余分拆。这一类占偶数的 $1/15$。若仍删 $2,3,5$，但单位类只删 13，式 (3) 与本节的均方论证给出该类几乎所有目标的损失比例为 $2/3+o(1)$。这里的 $2/3$ 是极限比例，不保证每个目标都恰好达到。

## 5. 边界

上述定理控制密度。相对密度恰为 1 的子集也可能有无限多个例外，见[指定缺口](PRESCRIBED-GAPS.md)。另一方面，将一个素数删掉后仍允许其他素数任意加权，与本篇统计剩余无权分拆的设置不同。这里既未证明每个偶数的真实正表示，也未从零点对关联推出逐点下界。
